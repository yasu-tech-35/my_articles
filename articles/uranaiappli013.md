---
title: 【amplify】「作ったあと」個人開発者が保守から解放されるためのサーバーレス設計パターン
emoji: 🐡
type: tech
topics:
  - aws
  - amplify
  - lambda
  - react
  - 個人開発
published: true
published_at: 2026-12-29 00:00
---
## はじめに

Webアプリや業務ツールを開発していて、個人開発や少人数運用が途中で止まってしまう最大の原因は「機能不足」ではありません。多くの場合、**「作ったあとの保守疲れ」と「セキュリティ事故への不安」**です。

* 「APIキーがブラウザから漏洩していないか心配」
* 「ユーザーが画像をアップロードしてデータベースの容量上限エラーが出た」
* 「認証や権限周りのコードが複雑すぎて、少し改修するのが怖い」

こうした「本筋ではないトラブル対応」から解放され、**放置しても壊れにくく、安全に運用し続けられる構成**を作るための4つの設計原則を、私が実際にAWS Amplify Gen 2とReactで構築したAI占いアプリの実装例をもとに整理します。

---

## 保守コストを最小化する4つの設計原則

### 原則1：所有者ベースの自動アクセス制御（`allow.owner()`）

自前でバックエンドAPIを構築すると、すべてのエンドポイントで「今リクエストを送ってきた人が、本当にそのデータの所有者か？」を検証する認可ロジックを書き続ける必要があります。書き漏れが1箇所あるだけで、他人のデータが見えてしまう重大なインシデントにつながります。

AWS Amplify Gen 2では、スキーマ定義（`amplify/data/resource.ts`）に `.authorization((allow) => [allow.owner()])` と1行書くだけで、Amazon DynamoDBとAWS AppSync側に「ログインしている本人だけが自分のデータを読み書き・削除できる」という保護ルールが自動適用されます。

```typescript
Fortune: a
  .model({
    theme: a.string().required(),
    userProfile: a.json().required(),
    imageUrls: a.string().array(),
    resultText: a.string().required(),
    parentId: a.string(),
    chatHistory: a.json(),
  })
  .authorization((allow) => [allow.owner()]),
````

認可のチェックコードを各画面やAPIに散らばらせないことで、改修時のミスと心理的負担を大幅に減らすことができます。

  

---

### 原則2：環境変数1つで切り替えるストレージ設計（400KB上限対策）

Amazon DynamoDBのようなNoSQLデータベースは手軽で高速ですが、「1アイテムあたり最大400KB」という容量上限があります。テスト段階では軽量なBase64文字列としてDBに直接画像を保存できても、本番でスマートフォンの高画質写真を複数枚保存しようとすると、すぐに容量超過エラーが発生します。

  

そこで、`src/amplify.js` のような共通モジュール内に画像保存関数（`saveImage`）と表示用URL解決関数（`resolveImageUrl`）を用意し、環境変数（`VITE_USE_PAID_STORAGE`）のフラグ1つで **Base64保存** と **Amazon S3保存** を自動で切り替えられるように設計します。

  

```javascript
export async function saveImage(file, fileName, useS3Storage = false) {
  if (useS3Storage) {
    // 本番・大容量向け：Amazon S3 のログインユーザー専用フォルダへ保存
    const result = await uploadData({
      path: ({ identityId }) => `fortunes/${identityId}/${fileName}`,
      data: file,
      options: { contentType: file.type },
    }).result;
    return result.path;
  } else {
    // テスト向け：Base64 に変換して文字列として保持
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => resolve(reader.result);
      reader.onerror = (error) => reject(error);
      reader.readAsDataURL(file);
    });
  }
}
```

画面側のコードを一切書き換えることなく、テストから本番運用へ安全に移行できる「壊れにくい」構成です。あわせて履歴削除時にはS3上の画像もクリーンアップする `deleteImage` 関数をセットにしておくと、不要なストレージ課金も防げます。

  

---

### 原則3：APIキーをフロントに置かないLambdaプロキシ構成

Vite（React）で `VITE_OPENAI_API_KEY` のように `VITE_` 接頭辞をつけて環境変数を参照すると、ビルド時にその文字列がJavaScriptファイル内にそのまま埋め込まれます。個人検証のうちは手軽ですが、一般公開や本番運用でこれを行うと、第三者にAPIキーを抜き取られて不正利用・高額請求につながるリスクがあります。

  

本番運用では、**ブラウザ側にAPIキーを一切持たせず、AWS Lambda（Amplify Functions）とSecret Manager経由で外部APIを中継するプロキシ構成**に切り替えます。

  

```text
【本番・一般公開向けプロキシ構成】
[ブラウザ (React)] ──(Cognito認証必須)──> [AWS Lambda (Amplify Functions)]
   ※APIキー不要                             │ (Secretから安全にキー取得)
                                            ▼
                                       [OpenAI API]
```

シークレット（`OPENAI_API_KEY`）はAWS Systems Manager Parameter Storeに暗号化して保管されるため、ソースコードやGitHub、配信されたJSファイルからキーが完全に消え、デベロッパーツールで確認しても `api.openai.com` への直接通信は一切発生しなくなります。

  

---

### 原則4：バックエンドデプロイとフロントビルドのシンプルな分離

CI/CDパイプラインでバックエンドとフロントエンドをすべて自動で流そうとすると、IAM権限の不足やビルドコンテナ側の仕様変更でデプロイが突然止まり、その調査だけで半日を溶かしてしまうことがあります。

  

個人開発や少人数運用では、あえて役割をシンプルに割り切るのが保守性を保つコツです。

  

1. **バックエンド構築（Cognito / DynamoDB / S3 / Lambda）：** 変更があったときだけ、ローカルの認証済みターミナルから `npx ampx pipeline-deploy` でデプロイし、本番用の `amplify_outputs.json` を生成する。
    
2. **フロントエンド公開：** AWS Amplify Hosting側のビルドコマンドは `npm run build` のみに保ち、GitHubへのプッシュをトリガーにシンプルにビルド・配信する。
    

仕組みをシンプルに保っておくことで、数ヶ月後に久々にアプリを改修するときでも「どこで何が動いているか」をすぐに思い出せます。

  

---

## 保守から解放されると、開発はどう変わるか

これら4つの原則を組み込んでおくと、「インフラや認証のトラブル対応に追われる時間」や「APIキー漏洩への漠然とした不安」がなくなります。

  

その分、本来の楽しい部分――新しい機能のアイデアを試すことや、ユーザーにとって使いやすいUIを磨くこと、そして次の技術探究へ、自分の時間と気力を温存できるようになります。

  

---

### 参考：解説書

ゼロからの環境構築、画面実装、本番デプロイ、セキュリティ強化までを省略なしで解説した技術書（KDP）も出版しています。壊れにくく運用しやすいサーバーレス構成を手元で再現してみたい方は、ぜひあわせてご覧ください。


「AI占いアプリ（Vite + React + Bootstrap 5 + マルチモーダルAI）」の Amplify版。

* **[Kindle版](https://www.amazon.co.jp/dp/B0HW32KXZG) 『ゼロから作る！React×AWS Amplify AI占いアプリ開発講座（Amplify＋ChatGPT）』（Amazon）**


   React・Amplify・ChatGPT APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるスキルを身につけます。



「AI占いアプリ（Vite + React + Bootstrap 5 + マルチモーダルAI）」の Firebase版。

* **[Kindle版](https://www.amazon.co.jp/dp/B0HMD48B7G) 『ゼロから作る！React×Firebase AI占いアプリ開発講座』（Amazon）**
  

   React・Firebase・Gemini APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるスキルを身につけます。

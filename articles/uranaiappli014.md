---
title: 【firebase】「作ったあと」React × Firebase × Geminiで保守から解放されるサーバーレス設計パターン
emoji: 🐡
type: tech
topics:
  - firebase
  - react
  - gemini
  - cloudfunctions
  - 個人開発
published: true
published_at: 2027-01-08 00:00
---
## はじめに

Webアプリや業務ツールを開発していて、個人開発や少人数運用が途中で止まってしまう最大の原因は「機能不足」ではありません。多くの場合、**「作ったあとの保守疲れ」と「セキュリティ事故・課金爆発への不安」**です。

* 「Gemini APIキーがブラウザから漏洩していないか心配」
* 「ユーザーが画像をアップロードしてFirestoreの容量上限エラーが出た」
* 「他人のデータが見えてしまうような認可ミスをしていないか怖い」

こうした「本筋ではないトラブル対応」から解放され、**放置しても壊れにくく、安全に運用し続けられる構成**を作るための4つの設計原則を、私が実際にReact × Firebase × Google Gemini APIで構築したAI占いアプリの実装例をもとに整理します。

---

## 保守コストを最小化する4つの設計原則

### 原則1：Firestoreセキュリティルールによる所有者ベースの一元保護

自前でバックエンドAPIを構築すると、すべてのエンドポイントで「今リクエストを送ってきた人が、本当にそのデータの所有者か？」を検証する認可ロジックを書き続ける必要があります。書き漏れが1箇所あるだけで、重大な情報漏洩につながります。

Firebase（Cloud Firestore）では、`firestore.rules` に **ログイン中ユーザーのUID（`request.auth.uid`）とデータ内の `userId` を突き合わせるルール** を1箇所に集約するだけで、データベース側が不正アクセスを自動で遮断してくれます。

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /fortunes/{fortuneId} {
      // 作成時は自分自身の userId であることを強制
      allow create: if request.auth != null
                    && request.resource.data.userId == request.auth.uid;
      // 読み取り・更新・削除はデータ所有者本人のみ許可
      allow read, update, delete: if request.auth != null
                                  && resource.data.userId == request.auth.uid;
    }
  }
}
````

認可のチェックコードを各画面に散らばらせないことで、機能追加や画面改修の際の心理的負担を大きく減らすことができます。

  

---

### 原則2：無料枠（Spark）と本番（Blaze）を切り替えるストレージ設計

Cloud Firestoreは手軽で高速ですが、「1ドキュメントあたり最大1MB」という容量上限があります。テスト段階では軽量なBase64文字列としてFirestoreに画像を直接保存できても、本番でスマートフォンの高画質写真を複数枚保存しようとすると、すぐに容量上限エラーにぶつかります。

  

そこで、`src/firebase.js` などの共通モジュールに画像保存関数と表示URL解決関数を用意し、環境変数（例：`VITE_USE_PAID_STORAGE`）のフラグ1つで **Base64保存（Spark無料枠向け）** と **Cloud Storage保存（Blazeプラン向け）** を自動で切り替えられるように設計します。

  

```javascript
export async function saveImage(file, userId, fileName, useCloudStorage = false) {
  if (useCloudStorage) {
    // 本番・高画質向け：Cloud Storage のユーザー専用フォルダへ保存
    const storageRef = ref(storage, `fortunes/${userId}/${fileName}`);
    await uploadBytes(storageRef, file);
    return await getDownloadURL(storageRef);
  } else {
    // テスト・無料枠向け：Base64 文字列に変換して保持
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => resolve(reader.result);
      reader.onerror = (error) => reject(error);
      reader.readAsDataURL(file);
    });
  }
}
```

画面側のコードを一切書き換えることなく、「まずは完全無料で動かす」状態から「高画質画像を扱う本番運用」へ安全に移行できる壊れにくい構成です。

  

---

### 原則3：APIキーをフロントに置かないCloud Functions v2プロキシ構成

Vite（React）で `VITE_GEMINI_API_KEY` のように `VITE_` 接頭辞をつけて環境変数を参照すると、ビルド時にその文字列がJavaScriptファイル内にそのまま埋め込まれます。手元での動作確認のうちは手軽ですが、一般公開や本番運用でこれを行うと、第三者にAPIキーを抜き取られて不正利用・高額請求につながるリスクがあります。

  

本番運用では、**ブラウザ側にAPIキーを一切持たせず、Cloud Functions for Firebase（第2世代）とSecret Manager経由でGemini APIを中継するプロキシ構成**に切り替えます。

  

```text
【本番・一般公開向けプロキシ構成】
[ブラウザ (React)] ──(Firebase Auth認証必須)──> [Cloud Functions v2]
   ※APIキー不要                                   │ (Secretから安全にキー取得)
                                                   ▼
                                              [Gemini API]
```

シークレット（`GEMINI_API_KEY`）はGoogle Cloud Secret Managerに暗号化されて保管されるため、ソースコードやGitHub、配信されたJSファイルからキーが完全に消え、安全な状態でAI機能を公開できます。

  

---

### 原則4：環境構築とデプロイのコマンドをシンプルに保つ

複雑なCI/CDパイプラインを最初から組み上げようとすると、権限エラーやビルドコンテナ側の仕様変更でデプロイが止まり、その調査だけで半日を溶かしてしまうことがあります。

  

個人開発や少人数運用では、Firebase CLIを使ったシンプルな運用が最も壊れにくく長続きします。

  

1. **ローカルビルド：** `npm run build` でフロントエンドのビルド結果（`dist/`）を出力する。
    
2. **一括または対象別デプロイ：** `firebase deploy --only hosting` や `firebase deploy --only functions` のように、変更した対象だけを確実に反映する。
    

仕組みをシンプルに保っておくことで、数ヶ月後に久々にアプリを改修するときでも「どこを直せば反映されるか」をすぐに思い出せます。

  

---

## 保守から解放されると、開発はどう変わるか

これら4つの原則を組み込んでおくと、「APIキー漏洩への漠然とした不安」や「容量エラー・認可ミスのトラブル対応に追われる時間」がなくなります。

  

その分、本来の楽しい部分――新しいプロンプトの工夫や、スマホでの操作性を磨くこと、そして次のアイデアを形にすることへ、自分の時間と気力を温存できるようになります。

  

---

### 参考：解説書

ゼロからの環境構築、画面実装、本番デプロイ、セキュリティ強化までを省略なしで解説した技術書（KDP）も出版しています。壊れにくく運用しやすいサーバーレス構成を手元で再現してみたい方は、ぜひあわせてご覧ください。


「AI占いアプリ（Vite + React + Bootstrap 5 + マルチモーダルAI）」の Firebase版。

* **[Kindle版](https://www.amazon.co.jp/dp/B0HMD48B7G) 『ゼロから作る！React×Firebase AI占いアプリ開発講座』（Amazon）**
  

   React・Firebase・Gemini APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるスキルを身につけます。


「AI占いアプリ（Vite + React + Bootstrap 5 + マルチモーダルAI）」の Amplify版。

* **[Kindle版](https://www.amazon.co.jp/dp/B0HW32KXZG) 『ゼロから作る！React×AWS Amplify AI占いアプリ開発講座（Amplify＋ChatGPT）』（Amazon）**


   React・Amplify・ChatGPT APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるスキルを身につけます。



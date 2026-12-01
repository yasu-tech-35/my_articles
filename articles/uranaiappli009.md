---
title: "【Firebase】Cloud Firestoreのセキュリティルール設計：本人（request.auth.uid）のみアクセスを許可する鉄板パターン"
emoji: "👏"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["React","Firebase","ReactRouter","セキュリティ","個人開発"]
published: true
published_at: 2026-12-08 00:00
---
Zennや技術系ブログにそのままコピー＆ペーストして投稿できる構成案を作成しました。

---

## 📋 ブログ登録用メタ情報（Zenn / 技術系ブログ設定案）

* **記事タイトル案（いずれかを選択）:**
* 【Firebase】Cloud Firestoreのセキュリティルール設計：本人（`request.auth.uid`）のみアクセスを許可する鉄板パターン
* テストモード卒業！サブコレクション（`users/{userId}/...`）の個人データを安全に守るFirestoreパーミッション設定


* **推奨トピック（タグ）:** `Firebase` `Firestore` `セキュリティ` `React` `個人開発`
* **記事タイプ:** Tech（技術記事）

---

## 📝 記事本文（Markdownコピー＆ペースト用）

```markdown
こんにちは！FirebaseのNoSQLデータベースである **Cloud Firestore** を開発初期に「テストモード」で立ち上げたまま、そのまま実装を進めていませんか？

テストモードは開発を素早く始められる反面、**「URL（プロジェクトID）さえ分かれば、世界中の誰でもデータの読み書き・削除ができてしまう」**という非常に危険な状態です。本番公開はもちろん、開発中であっても早い段階で適切なアクセス制限（セキュリティルール）を設定しておく必要があります。

本記事では、ユーザーごとにデータを分離するサブコレクション構造（`users/{userId}/...`）を前提に、**「ログイン済みの本人（`request.auth.uid`）のみが自分のデータを読み書きできる」安全なセキュリティルールの設計と実装手順**を解説します[cite: 1]。

---

## 1. 今回のゴールとデータ構造

今回保護するFirestoreのデータベース構造は、ユーザーID（UID）を親ドキュメントとし、その配下に機能ごとのサブコレクションをぶら下げる設計です[cite: 1]。

```text
users (コレクション)
 └─ {userId} (ユーザーごとのドキュメントID = AuthenticationのUID)
     ├─ customPrompts (サブコレクション：ユーザー個別のプロンプト設定)
     │   └─ default (ドキュメント)
     └─ fortunes (サブコレクション：ユーザー個別の履歴・鑑定データ)
         └─ {fortuneId} (ドキュメント)

```

この構造において、「`{userId}` とログイン中のユーザーのUID（`request.auth.uid`）が一致する場合のみ、その配下のすべての操作を許可する」というルールを構築します。

---

## 2. 本人専用データを守るセキュリティルール（`firestore.rules`）

Firebaseコンソールの「Firestore Database」＞「ルール」タブ、またはローカルの `firestore.rules` ファイルに以下のルールを記述します。

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // users/{userId} 配下の全サブコレクションは、本人(認証UIDが一致)のみアクセス許可
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}

```

### 設定手順（Firebaseコンソールから直接反映する場合）

1. [Firebase コンソール](https://console.firebase.google.com/) で該当プロジェクトを開きます。


2. 左メニューの **「構築」＞「Firestore Database」** をクリックします。


3. 画面上部の **「ルール」** タブを開き、上記のコードに書き換えて **「公開」** ボタンを押します。



---

## 3. ルールコードの重要ポイント解説

たった数行のルールですが、実務でもそのまま通用する重要な要素が詰まっています。

### ① `request.auth != null`（ログイン必須化）

まず大前提として、「Firebase Authentication でログイン済みのユーザーであること」をチェックしています。未ログイン（匿名・ゲスト）状態からのリクエストはすべてこの時点で遮断されます。

### ② `request.auth.uid == userId`（本人一致の検証）

ログイン済みであっても、「AさんがBさんのデータ（`users/BのUID/...`）を覗き見たり書き換えたりすること」を防がなければなりません。パスに含まれる変数 `{userId}` と、認証トークン内の `request.auth.uid` を厳密に比較することで、**他人のデータへのアクセスを100%ブロック**します。

### ③ ワイルドカード `{document=**}` の意味

`match /users/{userId}/{document=**}` のように末尾に `{document=**}` を指定すると、指定したパスの直下だけでなく、**そのさらに深い階層にあるすべてのサブコレクションやドキュメントに対しても再帰的に同じルールが適用**されます。
これにより、`customPrompts` や `fortunes` など、今後ユーザー配下に新しいサブコレクションを追加しても、ルールを書き足すことなく自動的に同じセキュリティ水準で保護されます。

---

## 4. よくあるエラーとトラブルシューティング

セキュリティルールを適用した直後に遭遇しやすいエラーと解決策です。

### `FirebaseError: Missing or insufficient permissions.` が発生する

* **原因1：未ログイン状態でFirestoreにアクセスしている**
* 画面ロード直後など、Firebase Auth の認証状態が確定する前に `getDoc` や `setDoc` が走ると権限エラーになります。React側では `onAuthStateChanged` を利用した保護ルート（`ProtectedRoute`）でログイン完了を待ってからコンポーネントを描画するようにしましょう。




* **原因2：React側の参照パスが `users/{user.uid}/...` と一致していない**
* ルール側で `users/{userId}` と定義しているのに、フロントエンド側で `doc(db, 'user', user.uid, ...)`（単数形）のようにパスをタイプミスしていると、一致するルールがないとみなされ拒否されます。



---

## まとめ

今回は、Cloud Firestore のサブコレクション構造（`users/{userId}/...`）に対して、**本人（`request.auth.uid`）のみアクセスを許可するセキュリティルール**の設計と実装を解説しました。

「ユーザーIDをパスの起点にし、ワイルドカード `{document=**}` で配下を一括保護する」という設計パターンを覚えておくと、どのようなWebアプリ開発でも安全かつシンプルにデータベースを運用できるようになります。テストモードのまま開発を進めている方は、ぜひ今すぐ設定してみてください！

---

> **🚀 さらに高度なアプリ開発・全コードを学びたい方へ**
> 
> 全コードや詳しい解説をまとめた技術書も公開していますので、ぜひあわせてチェックしてみてください！
> 📚 **『ゼロから作る！React×Firebase AI占いアプリ開発講座』**
> 👉 [Kindle / Zennのリンクをここに配置]

>この記事は、KindleおよびZennにて販売中の電子書籍『ゼロから作る！React×Firebase AI占いアプリ開発講座』の第4章から一部抜粋して再編集したものです。
* `onAuthStateChanged` を使った未ログインユーザーの自動リダイレクト制御（`ProtectedRoute`）
* ユーザーごとにカスタマイズ可能な「プロンプト管理画面」のFirestore保存・復元ロジック
* 公式 SDK `@google/genai` を使った画像＋プロフィールのマルチモーダルAI鑑定・対話型チャット
* Firebase Hosting への本番デプロイ手順と、Cloud Functions によるAPIキー完全秘匿化構成

全体の設計や実践的なコード一式は、各書籍ページよりご覧いただけます。

* **[Zenn本](https://zenn.dev/yasu-tech-35/books/ai-fortune-app-book) 『ゼロから作る！React×Firebase AI占いアプリ開発講座』**
  * Zenn上でブラウザからサクサク読み進めたい方はこちら
* **[Kindle版](https://www.amazon.co.jp/dp/B0HMD48B7G) 『ゼロから作る！React×Firebase AI占いアプリ開発講座』（Amazon）**
  * Kindleアプリや端末でオフライン読書・ハイライト管理したい方はこちら

> **書籍版の限定コンテンツ:**
> * アプリ全体の完全ソースコード（GitHubリポジトリ）
> * エラーハンドリングと環境構築の徹底解説

### 🚀 React × Gemini API 実践開発シリーズ（好評発売中）

本記事の技術スタック（React / Gemini API）をベースに、さらに高度なAIエージェント開発や業務・分析アプリへステップアップできる実践書シリーズです。

「次に何を作ろうか？」と考えている方は、以下の実践開発ガイドもぜひチェックしてみてください。

1. **kintone上でAI同士に議論・改善させて成果物を作るなら**
   📘 **『kintone × LangGraph × Gemini 『AI事業企画書自動生成システム』実践講座』**
   「提案役」と「承認」のAIエージェントをLangGraphで連携させ、承認が出るか最大試行回数に達するまで自動で往復改善、事業企画書が出来上がる仕組みをハンズオンで構築します。
   🔗 [Amazonで詳細を見る](https://www.amazon.co.jp/dp/B0HFBSZ4Y6)

2. **AI同士に議論・改善させて成果物を作るなら**
   📘 **『LangGraph×Geminiで構築する「AIマルチエージェント事業企画作成システム」開発ガイド』**
   「提案役」と「承認・レビュー役」のAIエージェントをLangGraphで連携させ、納得のいく事業企画書が自動で出来上がる仕組みをハンズオンで構築します。
   🔗 [Amazonで詳細を見る](https://www.amazon.co.jp/dp/B0HS2VCXD9)

3. **同じ技術スタック（React×Firebase×Gemini 2.5 Flash-Lite）で別アプリを作るなら**
   📘 **『React × Firebase × Gemini 2.5 Flash-Liteで作る！ AIエージェント駆動型・技術記事生成＆管理Webアプリ開発入門』**
   認証・Firestore保存・Gemini 2.5 Flash-Lite連携という本記事の王道構成を活かし、日々のアウトプットを劇的に効率化する「記事生成＆管理アプリ」を完成させます。
   🔗 [Amazonで詳細を見る](https://www.amazon.co.jp/dp/B0HPWN9PPW)

4. **数値データの可視化×AI分析に挑戦するなら**
   📘 **『React × Gemini APIで作る Webマーケティング&マクロ経済分析ダッシュボード』**
   ReactでのダッシュボードUI構築とGeminiによるインサイト抽出を組み合わせ、データ分析Webアプリの開発スキルを身につけます。
   🔗 [Amazonで詳細を見る](https://www.amazon.co.jp/dp/B0HKDLRB2P)
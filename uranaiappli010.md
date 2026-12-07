---
title: "【Firebase】ユーザーごとのAIプロンプト設定をCloud Firestoreで永続化・復元する実装パターン"
emoji: "😎"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["React","Firebase","Firestore","生成AI","プロンプトエンジニアリング"]
published: true
published_at: 2026-12-15 00:00
---

こんにちは！Gemini API などの生成AIを組み込んだWebアプリケーションを開発する際、システムプロンプト（AIへの役割やルールの指示）をコード内にハードコーディング（固定記述）していませんか？

アプリを実用レベルに引き上げるには、**「AIの話し方（ペルソナ）」や「専門用語の誤解を防ぐ補正ルール」を、ユーザー自身が画面から自由にカスタマイズし、クラウド上に保存・復元できる仕組み**が非常に有効です。

本記事では、**Cloud Firestore のサブコレクションを使ったデータ設計**と、Reactでその設定を読み込み・保存（マージ更新）する**プロンプト管理画面（`PromptSettings.jsx`）の実装手順**を解説します。

---

## 1. 今回のゴールとデータ設計のポイント

今回構築するプロンプト管理機能では、ユーザーごとにデータを安全に分離・永続化するため、Cloud Firestore で以下のようなサブコレクション構造を採用します。

```text
users (コレクション)
 └─ {userId} (ユーザーごとのドキュメントID = AuthenticationのUID)
     └─ customPrompts (サブコレクション)
         └─ default (ドキュメント)
              ├─ correctionPrompt: "用語・解釈補正ルール文字列"
              ├─ fortunePrompt: "基本システム指示（ペルソナ）文字列"
              └─ updatedAt: サーバータイムスタンプ

```

### このデータ設計にするメリット

* **ドキュメントIDを `default` に固定する:** 1ユーザーにつき1つの設定プロファイルを扱う場合、ランダムIDを生成する `addDoc` ではなく、固定のドキュメントID（`default`）に対して `getDoc` / `setDoc` を使うことで、検索クエリなしでピンポイントかつ高速にデータを取得・上書きできます。


* **指示文を2つに分離する:** 「AIの基本ペルソナ（`fortunePrompt`）」と「専門用語の混同を防ぐ制約ルール（`correctionPrompt`）」を別フィールドに分けて保存することで、ユーザーがメンテナンスしやすくなり、API送信時にも柔軟に結合できます。



---

## 2. プロンプト管理画面（`src/pages/PromptSettings.jsx`）の実装

画面を開いたときにFirestoreから既存の設定を自動復元し、フォーム編集後に `{ merge: true }` で安全に保存・更新するコンポーネントの完全コードです。

```jsx
import React, { useState, useEffect } from 'react'
import { doc, getDoc, setDoc, serverTimestamp } from 'firebase/firestore'
import { db, auth } from '../firebase'

export default function PromptSettings() {
  const [correctionPrompt, setCorrectionPrompt] = useState('')
  const [fortunePrompt, setFortunePrompt] = useState('')
  const [loading, setLoading] = useState(true)
  const [saving, setSaving] = useState(false)
  const [message, setMessage] = useState({ type: '', text: '' })

  // 1. マウント時に保存済みプロンプトを Firestore から復元する
  useEffect(() => {
    async function loadPrompts() {
      const user = auth.currentUser
      if (!user) return

      try {
        // users/{userId}/customPrompts/default ドキュメントを参照
        const docRef = doc(db, 'users', user.uid, 'customPrompts', 'default')
        const docSnap = await getDoc(docRef)

        if (docSnap.exists()) {
          const data = docSnap.data()
          setCorrectionPrompt(data.correctionPrompt || '')
          setFortunePrompt(data.fortunePrompt || '')
        }
      } catch (err) {
        console.error('プロンプト読み込みエラー:', err)
        setMessage({ type: 'danger', text: 'プロンプトデータの読み込みに失敗しました。' })
      } finally {
        setLoading(false)
      }
    }

    loadPrompts()
  }, [])

  // 2. フォーム送信時に Firestore へ保存・更新する
  const handleSave = async (e) => {
    e.preventDefault()
    const user = auth.currentUser
    if (!user) return

    setSaving(true)
    setMessage({ type: '', text: '' })

    try {
      const docRef = doc(db, 'users', user.uid, 'customPrompts', 'default')

      // setDoc に { merge: true } を指定して新規作成と部分更新を両立
      await setDoc(
        docRef,
        {
          correctionPrompt,
          fortunePrompt,
          updatedAt: serverTimestamp(),
        },
        { merge: true }
      )

      setMessage({ type: 'success', text: 'プロンプト設定を保存しました！' })
    } catch (err) {
      console.error('プロンプト保存エラー:', err)
      setMessage({ type: 'danger', text: '保存に失敗しました: ' + err.message })
    } finally {
      setSaving(false)
    }
  }

  if (loading) {
    return (
      <div className="d-flex justify-content-center py-5">
        <div className="spinner-border text-primary" role="status">
          <span className="visually-hidden">読み込み中...</span>
        </div>
      </div>
    )
  }

  return (
    <div className="container py-3" style={{ maxWidth: '650px' }}>
      <h2 className="h4 mb-3 fw-bold">プロンプト管理設定</h2>
      <p className="text-muted small mb-4">
        AI（Gemini）が応答を生成する際の基本指示や、用語・誤解を補正するためのルールを自由に設定できます。
      </p>

      {message.text && (
        <div className={`alert alert-${message.type} py-2 small mb-3`} role="alert">
          {message.text}
        </div>
      )}

      <form onSubmit={handleSave} className="card p-3 shadow-sm border-0 rounded-3">
        {/* 用語・解釈補正プロンプト */}
        <div className="mb-4">
          <label className="form-label fw-bold text-dark mb-1">
            用語・解釈補正プロンプト
          </label>
          <div className="form-text text-muted mb-2 small">
            AIが混同しやすい用語の定義や、間違った出力・解釈を制限するための補正ルールを記述します。
          </div>
          <textarea
            className="form-control font-monospace"
            rows={4}
            value={correctionPrompt}
            onChange={(e) => setCorrectionPrompt(e.target.value)}
            placeholder="例: 専門用語を使う場合は、初心者にも分かりやすい言葉で補足説明を加えてください。"
          />
        </div>

        {/* 基本システムプロンプト */}
        <div className="mb-4">
          <label className="form-label fw-bold text-dark mb-1">
            基本プロンプト（システム指示・ペルソナ）
          </label>
          <div className="form-text text-muted mb-2 small">
            AIとしてのペルソナ（人格・話し方・トーン）や、出力フォーマットを指示します。
          </div>
          <textarea
            className="form-control font-monospace"
            rows={6}
            value={fortunePrompt}
            onChange={(e) => setFortunePrompt(e.target.value)}
            placeholder="例: あなたは思慮深く温かみのあるプロのアドバイザーです。相談者の情報から総合的に分析し、具体的なアドバイスを添えて回答してください。"
          />
        </div>

        <button
          type="submit"
          className="btn btn-primary w-100 py-2 fw-bold"
          disabled={saving}
        >
          {saving ? '保存中...' : '設定を保存する'}
        </button>
      </form>
    </div>
  )
}

```

---

## 3. 実装の重要ポイント解説

### ① 初回アクセス時もエラーにならない `docSnap.exists()` チェック

ユーザーが初めて設定画面を開いたタイミングでは、Firestore上にまだ `default` ドキュメントが存在しません。`if (docSnap.exists())` で存在確認を行うことで、初回は空欄のまま安全にフォームを表示し、保存ボタンを押したタイミングで自動的にドキュメントが生成される流れを作っています。

### ② `setDoc(..., { merge: true })` による安全な更新

`updateDoc` は対象ドキュメントがすでに存在しないとエラーになりますが、`setDoc` に第3引数 `{ merge: true }` を渡すことで、「初回は新規作成、2回目以降は既存フィールドを壊さずにマージ更新」という処理を1つの関数で完結させています。

### ③ AI API 呼び出し時の動的組み立て

保存した2つのプロンプトは、実際にAI（Gemini APIなど）へリクエストを送る直前にFirestoreから `getDoc` で取得し、次のように結合して `systemInstruction` へ渡します。

```javascript
let systemInstruction = fortunePrompt || "あなたは親切で高度な知識を持つプロのアドバイザーです。";
if (correctionPrompt) {
  systemInstruction += `\n\n【用語・誤り正し補正ルール】:\n${correctionPrompt}`;
}

```

---

## 4. トラブルシューティング

* **保存はできるが読み込み時に処理が止まる・エラーになる**
* Firestoreの `doc()` 関数に渡すパス要素は、コレクションとドキュメントが交互に並ぶため**必ず偶数個**（例：`doc(db, 'users', user.uid, 'customPrompts', 'default')` の4引数）になっているか確認してください。




* **`Missing or insufficient permissions.` エラーが出る**
* Firestoreのセキュリティルールで `match /users/{userId}/{document=**}` に対して `request.auth.uid == userId` が許可されているか確認してください。





---

## まとめ

今回は、ユーザーごとにカスタマイズ可能な「プロンプト管理機能」のFirestoreデータ設計とReact実装を解説しました。

「基本ペルソナ」と「用語補正ルール」をクラウド上に永続化できる仕組みを組み込むと、ユーザー自身がAIの回答精度を育てていく体験を提供でき、AIアプリケーションとしての付加価値が大きく高まります。ぜひ皆さんのAI開発プロジェクトにも取り入れてみてください！

---
> **🚀 さらに高度なアプリ開発・全コードを学びたい方へ**
> 全コードや詳しい解説をまとめた技術書も公開していますので、ぜひあわせてチェックしてみてください！
> 📚 **『ゼロから作る！React×Firebase AI占いアプリ開発講座』**

本記事は、React・Firebase・Google Gemini APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるハンズオン連載（全10回）の第5回をベースに再構成したものです。

完全版では、今回のプロンプト管理機能に加えて以下の実装まで網羅しています。

* onAuthStateChanged を使った未ログインユーザーの自動リダイレクト制御（ProtectedRoute）
* HTML5 File API を使ったスマホカメラ連携と、無料/有料プラン自動切替の画像保存ロジック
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

```
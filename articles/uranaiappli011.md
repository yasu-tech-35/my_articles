---
title: "【React HTML5】スマホのカメラ撮影・複数画像選択とサムネイルプレビューの実装ガイド"
emoji: "🐡"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["React","Firebase","Firestore","生成AI","プロンプトエンジニアリング"]
published: true
published_at: 2026-12-22 00:00
---

こんにちは！スマートフォン向けのWebアプリケーションを作る際、「その場でカメラ撮影して送信したい」「フォトライブラリから複数枚まとめて選びたい」といった画像入力の要件はよく登場します。

しかし、スマートフォン環境ではPCとは異なり、カメラ起動の挙動や複数選択の可否、さらには高画質写真を複数枚扱ったときのメモリや容量制限など、モバイルならではのポイントを押さえておく必要があります。

本記事では、HTML5 File API と `<input type="file" accept="image/*" multiple />` を活用し、**スマホでのカメラ・画像選択から、横スクロールのサムネイルプレビュー表示・個別削除までを行うReactコンポーネントの実装方法**を解説します。

---

## 1. 今回のゴールとモバイル画像入力のポイント

今回実装する画像入力まわりでは、以下の挙動を実現します。
* スマホの標準操作として「カメラ撮影」または「フォトライブラリから選択」を呼び出す
* 複数枚（`multiple`）の画像をまとめて選択・追加できるようにする
* 選択した画像を送信前にサムネイル表示し、不要な画像だけを「×」ボタンで個別削除する

### モバイルブラウザでの重要属性
* `accept="image/*"`: スマホの標準ブラウザで画像選択ダイアログを開いた際、カメラ起動やフォトライブラリ選択をスムーズに誘導します。
* `multiple`: 1枚ずつではなく複数枚の画像をまとめて選択できるようにします。
* `URL.createObjectURL(file)`: サーバーへアップロードする前段階でも、ブラウザ上で高速にプレビュー用URLを生成して画像を表示できます。

---

## 2. 画像選択・プレビュー・個別削除の実装（`src/pages/DivinationNew.jsx`）

フォームのステート管理とあわせて、画像ファイルの追加・プレビュー生成・個別削除を行うロジックの実装例です。

```jsx
import React, { useState } from 'react'

export default function DivinationNew() {
  const [theme, setTheme] = useState('総合運')
  const [profile, setProfile] = useState({
    name: '',
    birthDate: '',
    birthTime: '',
    gender: '未回答',
  })
  const [files, setFiles] = useState([])
  const [previews, setPreviews] = useState([])
  const [loading, setLoading] = useState(false)

  // ファイル選択時のイベントハンドラ
  const handleFileChange = (e) => {
    const selectedFiles = Array.from(e.target.files)
    if (selectedFiles.length === 0) return

    // 新しく選択されたファイルを既存リストに追加
    const newFiles = [...files, ...selectedFiles]
    setFiles(newFiles)

    // プレビュー用URLを生成
    const newPreviews = newFiles.map((file) => URL.createObjectURL(file))
    setPreviews(newPreviews)
  }

  // プレビュー画像の個別削除
  const handleRemoveImage = (index) => {
    const updatedFiles = files.filter((_, i) => i !== index)
    const updatedPreviews = previews.filter((_, i) => i !== index)
    setFiles(updatedFiles)
    setPreviews(updatedPreviews)
  }

  const handleSubmit = async (e) => {
    e.preventDefault()
    setLoading(true)
    try {
      console.log('選択中のファイル数:', files.length, { theme, profile })
      // ここで画像保存処理やAI API呼び出しへつなげる
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="container py-3" style={{ maxWidth: '600px' }}>
      <h2 className="h4 mb-3 fw-bold">新規鑑定・画像登録</h2>

      <form onSubmit={handleSubmit} className="card p-3 shadow-sm border-0 rounded-3">
        <div className="mb-3">
          <label className="form-label fw-bold small">テーマ</label>
          <select
            className="form-select"
            value={theme}
            onChange={(e) => setTheme(e.target.value)}
          >
            <option value="総合運">総合運</option>
            <option value="手相鑑定">手相鑑定</option>
            <option value="顔相鑑定">顔相鑑定</option>
          </select>
        </div>

        <div className="mb-3">
          <label className="form-label fw-bold small">氏名 / ニックネーム</label>
          <input
            type="text"
            className="form-control"
            required
            placeholder="例: 山田 太郎"
            value={profile.name}
            onChange={(e) => setProfile({ ...profile, name: e.target.value })}
          />
        </div>

        <div className="row g-2 mb-3">
          <div className="col-6">
            <label className="form-label fw-bold small">生年月日</label>
            <input
              type="date"
              className="form-control"
              required
              value={profile.birthDate}
              onChange={(e) => setProfile({ ...profile, birthDate: e.target.value })}
            />
          </div>
          <div className="col-6">
            <label className="form-label fw-bold small">出生時間（任意）</label>
            <input
              type="time"
              className="form-control"
              value={profile.birthTime}
              onChange={(e) => setProfile({ ...profile, birthTime: e.target.value })}
            />
          </div>
        </div>

        <div className="mb-3">
          <label className="form-label fw-bold small">性別（任意）</label>
          <select
            className="form-select"
            value={profile.gender}
            onChange={(e) => setProfile({ ...profile, gender: e.target.value })}
          >
            <option value="未回答">未回答 / 指定しない</option>
            <option value="女性">女性</option>
            <option value="男性">男性</option>
            <option value="その他">その他</option>
          </select>
        </div>

        {/* 画像アップロード & 横スクロールプレビュー */}
        <div className="mb-4">
          <label className="form-label fw-bold small">
            鑑定用画像（手相・顔・スクショ等）
          </label>
          <input
            type="file"
            className="form-control mb-2"
            accept="image/*"
            multiple
            onChange={handleFileChange}
          />
          <div className="form-text small text-muted mb-2">
            ※スマホのカメラでその場で撮影、またはフォトライブラリから複数枚選択できます。
          </div>

          {previews.length > 0 && (
            <div className="d-flex gap-2 overflow-auto py-2">
              {previews.map((src, index) => (
                <div key={index} className="position-relative flex-shrink-0">
                  <img
                    src={src}
                    alt={`プレビュー ${index + 1}`}
                    className="rounded border"
                    style={{ width: '80px', height: '80px', objectFit: 'cover' }}
                  />
                  <button
                    type="button"
                    className="btn btn-danger btn-sm position-absolute top-0 end-0 p-0 rounded-circle d-flex align-items-center justify-content-center"
                    style={{ width: '20px', height: '20px', transform: 'translate(30%, -30%)' }}
                    onClick={() => handleRemoveImage(index)}
                  >
                    ×
                  </button>
                </div>
              ))}
            </div>
          )}
        </div>

        <button
          type="submit"
          className="btn btn-primary w-100 py-2 fw-bold"
          disabled={loading}
        >
          {loading ? '処理中...' : '送信する'}
        </button>
      </form>
    </div>
  )
}
````

---

## 3. 実装のポイント解説

### ① 既存の選択画像に「追記」できる配列結合

`const newFiles = [...files, ...selectedFiles]` とすることで、1回目の選択後に再度ファイル選択を行った場合でも、前の画像を消さずにリストへ追加できるようにしています。

  

### ② `flex-shrink-0` と `overflow-auto` でスマホ横スクロールを実現

Bootstrapの `d-flex` と `overflow-auto` を組み合わせ、各サムネイルのラッパーに `flex-shrink-0` を指定することで、画像が増えても縦に伸びず、スマホ画面内で気持ちよく横スクロールできるプレビュー領域になります。

  

### ③ `filter((_, i) => i !== index)` によるインデックス指定削除

削除ボタン押下時は、対象の `index` だけを除外した新しい配列を作り、`files` と `previews` の両方を同時に更新しています。

  

---

## 4. よくあるつまずきポイント・注意点

- **スマホで複数画像が選べない:** `<input type="file">` に `multiple` 属性が付いているか確認してください。iOS / Android の標準ブラウザでも `multiple` を指定することで複数選択が可能になります。
    
- **高画質写真を複数枚選ぶと重くなる・容量上限に引っかかる:** 最近のスマホカメラは1枚あたり数MBになることも珍しくありません。Base64化してFirestoreに保存する構成などでは1ドキュメントあたり1MBの上限にかかる場合があるため、実運用ではクラウドストレージへのアップロードや事前リサイズ・圧縮の導入を検討すると安心です。
    

---

## まとめ

今回は、HTML5 File API と `accept="image/*" multiple` を活用し、**スマホでの画像選択から横スクロールプレビュー・個別削除までを実装する方法**を解説しました。

  

入力UIが整ったら、次は選択した画像をGemini APIなどのAIモデルへ送信したり、クラウドストレージへ保存したりする処理につなげて、実用的なモバイルアプリへと仕上げていきましょう！

  

---

## 🚀 さらに本格的なAI Webアプリ開発を学びたい方へ

本記事は、React・Firebase・Google Gemini APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるハンズオン連載（全10回）の第6回をベースに再構成したものです。

  

完全版では、今回の画像入力・プレビュー機能に加えて以下の実装まで網羅しています。

  

- Firebase Authentication（メール/パスワード・Googleログイン）と保護ルート（`ProtectedRoute`）
    
- Cloud Firestore でのデータ設計・セキュリティルールと、無料/有料プラン自動切替の画像保存ロジック
    
- 公式 SDK `@google/genai` を使った画像＋プロフィールのマルチモーダルAI鑑定・比較再鑑定・対話型チャット
    
- Firebase Hosting への本番デプロイ手順と、Cloud Functions によるAPIキー完全秘匿化構成
    

「コードの省略なしで、動くAIアプリを最初から最後まで作り切りたい！」という方は、ぜひ以下の書籍・教材もあわせてご覧ください。


 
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
   
  

5. **スマホ対応のAI占いWebアプリに挑戦するなら**

   📘 **『ゼロから作る！React×Firebase AI占いアプリ開発講座（Amplify＋ChatGPT）』**

   React・Amplify・Google ChatGPT APIを組み合わせて「スマホ対応のAI占いWebアプリ」をゼロから作り上げるスキルを身につけます。

   🔗 [Amazonで詳細を見る](https://www.amazon.co.jp/dp/B0HW32KXZG)
   
   
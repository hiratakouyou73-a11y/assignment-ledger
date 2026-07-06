# 課題台帳 (Assignment Ledger)

締切と進捗をひと目で管理する、スマホのホーム画面から開けるアプリ（PWA）です。

## これは何？

Reactで作られたWebアプリで、PWA（Progressive Web App）として設定済みです。
インターネット上に公開（ホスティング）すると、スマホのブラウザから「ホーム画面に追加」でき、
アイコンをタップして全画面アプリのように開けます。

データは端末のブラウザ内（localStorage）に保存されます。他のサーバーには送信されません。
※ ブラウザのキャッシュを消すとデータも消えるので注意してください。

---

## 公開手順（Vercelを使う場合・無料）

1. [vercel.com](https://vercel.com) にアクセスし、GitHubアカウントなどでサインアップ
2. このフォルダ一式をGitHubリポジトリにアップロード
   - GitHubのサイトで新規リポジトリを作り、このフォルダの中身をドラッグ＆ドロップでアップロードすればOK（gitコマンドを使わなくても可能）
3. Vercelの画面で「Add New → Project」→ 先ほどのリポジトリを選択
4. Framework Presetは自動で「Vite」になるはず。そのまま「Deploy」をクリック
5. 数十秒でURL（例: `assignment-ledger.vercel.app`）が発行される

## 公開手順（Netlifyを使う場合・無料）

1. [netlify.com](https://netlify.com) にサインアップ
2. 「Add new site → Import an existing project」からGitHubリポジトリを選択
3. Build command: `npm run build` / Publish directory: `dist` を指定
4. Deployをクリック

---

## スマホでホーム画面に追加する方法

**iPhone（Safari）**
1. 発行されたURLをSafariで開く
2. 共有ボタン（□に↑）をタップ
3. 「ホーム画面に追加」を選択

**Android（Chrome）**
1. 発行されたURLをChromeで開く
2. 右上の「⋮」メニューをタップ
3. 「アプリをインストール」または「ホーム画面に追加」を選択

これでホーム画面にアイコンが追加され、タップするとブラウザのUIなしで全画面で開きます。

---

## 自分のパソコンで動作確認したい場合

Node.js（18以上）がインストールされていれば：

```bash
npm install
npm run dev
```

表示されるURL（例: `http://localhost:5173`）をブラウザで開くと動作確認できます。

本番用ビルドを作る場合：

```bash
npm run build
npm run preview
```

---

## ファイル構成

```
assignment-app/
├── index.html          # エントリーHTML
├── package.json        # 依存パッケージ定義
├── vite.config.js       # ビルド設定 + PWA設定
├── public/
│   └── icons/           # アプリアイコン各サイズ
└── src/
    ├── main.jsx          # Reactエントリーポイント
    ├── App.jsx            # アプリ本体（課題の一覧・追加・進捗管理）
    └── index.css          # 全体スタイル・フォント読み込み
```

## カスタマイズしたいとき

- 色を変えたい → `src/App.jsx` 内の `TAB_COLORS` や各色コード（`#2F6E4F` など）を編集
- アプリ名を変えたい → `vite.config.js` の `manifest.name` / `manifest.short_name` と `index.html` の `<title>`
- アイコンを変えたい → `public/icons/` 内のPNGファイルを差し替え（192x192, 512x512, 180x180の3種類が必要）

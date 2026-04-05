# Development Guide (開発ガイド)

## 開発環境セットアップ

### 前提条件

```bash
node --version   # 18+
npm --version    # 9+
claude --version # 2.x (Claude Code CLI)
```

### インストール

```bash
git clone git@github.com:onsoku/WorldDashboard.git
cd WorldDashboard
npm install
```

### Claude CLI認証

```bash
npm install -g @anthropic-ai/claude-code
claude auth login
```

### 開発サーバー起動

```bash
npm run dev
```

http://localhost:5173 で起動します。

> **重要**: `claude auth login` を実行したのと同じターミナルセッションから `npm run dev` を実行してください。認証情報はOSのキーチェーンに保存され、同一プロセスツリーからアクセスする必要があります。

## 開発ワークフロー

### コンポーネント追加

1. `src/components/` にコンポーネントファイルを作成
2. テーマ対応: `theme-*` ユーティリティクラスを使用（ハードコード色は避ける）
3. i18n対応: 文字列は `t('key')` で参照
4. `src/i18n/translations.ts` に6言語分の翻訳を追加

### テーマ対応のコーディング規約

```tsx
// ✅ Good: CSS変数経由
<div className="theme-bg-card theme-border theme-text">

// ✅ Good: style属性でCSS変数参照
<Icon style={{ color: 'var(--color-primary)' }} />

// ❌ Bad: ハードコード色
<div className="bg-white border-gray-200 text-gray-900">
```

### i18n翻訳追加

```typescript
// src/i18n/translations.ts
const translations = {
  ja: { 'my.new.key': '日本語テキスト' },
  en: { 'my.new.key': 'English text' },
  zh: { 'my.new.key': '中文文本' },
  es: { 'my.new.key': 'Texto en espanol' },
  it: { 'my.new.key': 'Testo italiano' },
  fr: { 'my.new.key': 'Texte francais' },
};
```

## 主要依存パッケージ

| パッケージ | 用途 |
|-----------|------|
| react, react-dom | UIフレームワーク |
| recharts | Treemap・チャート描画 |
| lucide-react | アイコン |
| react-markdown | Markdownレンダリング |
| remark-gfm | GFM（テーブル、タスクリスト等）対応プラグイン |
| leaflet | 軽量インタラクティブ地図ライブラリ |
| react-leaflet | Leaflet の React バインディング |

```bash
npm install react-markdown remark-gfm leaflet react-leaflet
npm install -D @types/leaflet
```

## ビルド

```bash
npm run build    # TypeScript型チェック + Viteビルド
npm run preview  # ビルド結果のプレビュー
```

## スクリーンショット更新

```bash
npm run dev  # 別ターミナルで起動
node scripts/screenshot.mjs
```

`docs/screenshots/` に5枚のスクリーンショットが生成されます。

## トラブルシューティング

### "Not logged in" エラー

```bash
claude auth login
# 認証後、同じターミナルで:
npm run dev
```

### 調査が即完了するがデータが生成されない

Windows環境でのUTF-8問題の可能性。`server/research-api.ts` でプロンプトがファイル経由 (`--system-prompt-file`) で渡されていることを確認。

### ポート5173が使用中

```bash
npx kill-port 5173
npm run dev
```

### 進捗ログが表示されない

ジョブIDのURLエンコード問題の可能性。`toSlug()` がASCII英数字のみのIDを生成していることを確認。

## プロジェクト固有の注意点

1. **Vite middleware**: バックエンドAPIは `server/research-api.ts` でViteプラグインとして実装。本番環境では別途Express等のサーバーが必要。
2. **Claude CLI spawn**: `shell: true` でspawnするため、Windows (cmd.exe) と macOS/Linux (bash) でシェルの挙動が異なる。プロンプトはファイル経由が安全。
3. **public/data/**: Viteが自動配信。ビルド時に `dist/data/` にコピーされる。
4. **HMR**: `server/research-api.ts` の変更はViteが検知して自動再起動する。実行中のジョブは失われる。

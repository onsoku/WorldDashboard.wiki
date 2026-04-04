# Settings & Themes (設定・テーマ)

## 設定管理

### SettingsContext

`src/context/SettingsContext.tsx` がアプリ全体の設定を管理します。

```typescript
type Theme = 'light' | 'dark' | 'mono';
type Language = 'en' | 'ja' | 'zh' | 'es' | 'it' | 'fr';

interface Settings {
  theme: Theme;
  language: Language;
}
```

### 永続化

- **保存先**: `localStorage` (キー: `world-dashboard-settings`)
- **デフォルト**: `{ theme: 'light', language: 'ja' }`
- **タイミング**: 設定変更時に即座に保存
- **読込**: アプリ起動時に `localStorage` から復元

## テーマシステム

### 実装方式

CSS Custom Properties（CSS変数）ベース:

1. `src/index.css` に3テーマ分のCSS変数を定義
2. `<html data-theme="light|dark|mono">` でテーマ切替
3. コンポーネントはCSS変数を参照する `theme-*` ユーティリティクラスを使用

### CSS変数一覧

| 変数名 | 用途 |
|--------|------|
| `--color-bg` | ページ背景 |
| `--color-bg-card` | カード背景 |
| `--color-bg-sidebar` | サイドバー背景 |
| `--color-bg-header` | ヘッダー背景（半透明） |
| `--color-bg-hover` | ホバー状態背景 |
| `--color-bg-active` | アクティブ状態背景 |
| `--color-bg-input` | 入力フィールド背景 |
| `--color-bg-info` | 情報ボックス背景 |
| `--color-text` | 主テキスト色 |
| `--color-text-secondary` | 副テキスト色 |
| `--color-text-muted` | 薄いテキスト色 |
| `--color-text-link` | リンク色 |
| `--color-border` | ボーダー色 |
| `--color-primary` | プライマリカラー |
| `--color-success` | 成功色 |
| `--color-error` | エラー色 |
| `--color-warning` | 警告色 |

### テーマカラー

| 変数 | Light | Dark | Mono |
|------|-------|------|------|
| bg | #f9fafb | #0f1117 | #fafafa |
| bg-card | #ffffff | #1a1d27 | #ffffff |
| text | #111827 | #f3f4f6 | #1a1a1a |
| primary | #4f46e5 (indigo) | #818cf8 (indigo-light) | #171717 (black) |
| border | #e5e7eb | #2e3040 | #d4d4d4 |

### ユーティリティクラス

Tailwind CSS 4の `@utility` で定義:

```css
@utility theme-bg { background-color: var(--color-bg); }
@utility theme-bg-card { background-color: var(--color-bg-card); }
@utility theme-text { color: var(--color-text); }
@utility theme-border { border-color: var(--color-border); }
@utility theme-primary { background-color: var(--color-primary); }
/* ... etc */
```

## 設定UI

### SettingsPanel

ヘッダー右端の ⚙️ アイコンをクリックするとドロップダウンパネルが表示されます。

**テーマ選択**: 3つのアイコンボタン (☀️ Light / 🌙 Dark / 🖥️ Mono)
**言語選択**: ドロップダウン (6言語)

パネル外クリックで自動的に閉じます。

# Architecture (アーキテクチャ)

## システム構成図

```
┌─────────────────────────────────────────────────────┐
│                    Browser                          │
│  ┌───────────────────────────────────────────────┐  │
│  │              React Dashboard                  │  │
│  │  ┌──────────┐ ┌────────────────────────────┐  │  │
│  │  │ Sidebar  │ │ Main Content               │  │  │
│  │  │          │ │ ┌────────────────────────┐  │  │  │
│  │  │ Topics   │ │ │ StatsBar               │  │  │  │
│  │  │ + New    │ │ ├────────────────────────┤  │  │  │
│  │  │ Search   │ │ │ ThemeOverview          │  │  │  │
│  │  │ Progress │ │ ├────────────────────────┤  │  │  │
│  │  │          │ │ │ KeywordMap (Treemap)   │  │  │  │
│  │  │          │ │ ├────────────────────────┤  │  │  │
│  │  │          │ │ │ SourceList (Tabs)      │  │  │  │
│  │  └──────────┘ │ └────────────────────────┘  │  │  │
│  └───────────────────────────────────────────────┘  │
│         │ fetch /data/*.json    │ POST/GET /api/    │
└─────────┼───────────────────────┼───────────────────┘
          │                       │
┌─────────┼───────────────────────┼───────────────────┐
│         ▼                       ▼                   │
│  ┌─────────────┐   ┌──────────────────────────┐    │
│  │ public/data/ │   │ Vite Middleware API       │    │
│  │ index.json   │   │ POST /api/research        │    │
│  │ {slug}.json  │   │ GET  /api/research/:id    │    │
│  │              │   │ POST /api/import          │    │
│  └─────────────┘   └──────────┬───────────────┘    │
│                                │ spawn              │
│                     ┌──────────▼───────────────┐    │
│                     │ Claude CLI               │    │
│                     │ --system-prompt-file      │    │
│                     │ --output-format stream    │    │
│                     └──────────┬───────────────┘    │
│             Vite Dev Server    │                     │
└────────────────────────────────┼─────────────────────┘
                                 │
          ┌──────────────────────┼──────────────────┐
          ▼                      ▼                  ▼
   ┌─────────────┐   ┌───────────────┐   ┌──────────────┐
   │ WebSearch    │   │ WebFetch      │   │ Write        │
   │ (built-in)  │   │ (built-in)    │   │ (built-in)   │
   └─────────────┘   └───────┬───────┘   └──────────────┘
                              │
                    ┌─────────▼─────────┐
                    │ Semantic Scholar  │
                    │ API (free)        │
                    └───────────────────┘
```

## データフロー

```
1. User inputs topic in browser
        │
        ▼
2. POST /api/research { topic, language }
        │
        ▼
3. Vite middleware spawns: claude -p "..." --system-prompt-file ...
        │
        ▼
4. Claude CLI executes research skill:
   a. WebSearch × 3-5 queries
   b. WebFetch (Semantic Scholar API) × 2-3 queries
   c. WebFetch (promising web pages)
   d. Synthesize overview, keywords, ochiai summaries
   e. Write public/data/{slug}.json
   f. Update public/data/index.json
        │
        ▼
5. stream-json events parsed → job.logs updated
        │
        ▼
6. Frontend polls GET /api/research/:jobId (every 2s)
   → ResearchProgress displays logs in real-time
        │
        ▼
7. On completion: frontend refreshes topic list → loads new data
```

## 技術スタック

| レイヤー | 技術 | 選定理由 |
|---------|------|---------|
| Frontend | React 18 + TypeScript | 型安全性、豊富なエコシステム |
| Build | Vite 6 | 高速HMR、`public/` 自動配信、ミドルウェア拡張可能 |
| Styling | Tailwind CSS 4 | `@tailwindcss/vite` プラグインで設定不要 |
| Markdown | react-markdown + remark-gfm | GFM対応Markdownレンダリング |
| Charts | Recharts | React native、Treemapコンポーネント内蔵 |
| Maps | Leaflet + react-leaflet | 軽量、OSS、インタラクティブ地図 |
| Icons | Lucide React | 軽量、tree-shakeable |
| State | React Context + useState | 軽量、外部ライブラリ不要 |
| i18n | 自前実装 (translations.ts) | 軽量、6言語のみなので十分 |
| Theme | CSS Custom Properties | data-theme属性でクラス不要の切替 |
| Backend API | Vite configureServer | 別プロセス不要、HMR対応 |
| AI Agent | Claude Code CLI | サブスクリプション認証、ツール呼び出し可能 |
| Papers | Semantic Scholar API | 無料、APIキー不要、豊富なメタデータ |
| Persistence | localStorage | ブラウザ設定の永続化 |
| Data | JSON files in public/ | Viteが自動配信、手動編集可能 |

## コンポーネント構成

```
App (SettingsProvider)
├── Layout
│   ├── Sidebar
│   │   └── TopicSelector
│   │       └── ResearchProgress (conditional)
│   ├── Header
│   │   └── SettingsPanel
│   └── Main Content
│       ├── StatsBar
│       ├── ThemeOverview (uses MarkdownContent)
│       ├── KeywordMap
│       ├── ExtensionRenderer (table/chart/timeline/map/profile)
│       │   └── MapRenderer (Leaflet)
│       ├── VersionHistory
│       ├── TranslateDialog
│       └── SourceList
│           ├── PaperCard (default tab)
│           └── WebSourceCard
```

### 新規コンポーネント

| コンポーネント | ファイル | 役割 |
|--------------|---------|------|
| MarkdownContent | `src/components/MarkdownContent.tsx` | react-markdown + remark-gfm のラッパー。概要・発見事項等のMarkdownレンダリング |
| ExtensionRenderer | `src/components/ExtensionRenderer.tsx` | extensions配列の各拡張データ（table/chart/timeline/map/profile）を判別し描画 |
| MapRenderer | `src/components/MapRenderer.tsx` | Leaflet + react-leaflet によるインタラクティブ地図描画 |
| VersionHistory | `src/components/VersionHistory.tsx` | トピックの更新履歴一覧・差分表示 |
| TranslateDialog | `src/components/TranslateDialog.tsx` | トピック翻訳の言語選択ダイアログ |

## ファイル構成

```
WorldDashboard/
├── .claude/
│   ├── launch.json                 # Preview用サーバー設定
│   ├── skills/research/SKILL.md    # 調査スキル定義
│   └── tmp/                        # CLI用一時プロンプトファイル
├── server/
│   └── research-api.ts             # Vite middleware API
├── public/data/
│   ├── index.json                  # トピック一覧マニフェスト
│   └── {slug}.json                 # 各トピックのデータ
├── src/
│   ├── components/                 # UIコンポーネント (12ファイル)
│   │   ├── MarkdownContent.tsx     # Markdownレンダリングラッパー
│   │   ├── ExtensionRenderer.tsx   # 拡張データ描画コンポーネント
│   ├── context/SettingsContext.tsx  # テーマ・言語設定
│   ├── hooks/useResearchData.ts    # データ読込hook
│   ├── i18n/
│   │   ├── translations.ts         # 6言語の翻訳辞書
│   │   └── useTranslation.ts       # t() 関数hook
│   ├── types/research.ts           # 全TypeScript型定義
│   ├── App.tsx                     # エントリーポイント
│   ├── main.tsx                    # React root
│   └── index.css                   # CSS変数 + テーマ定義
├── docs/
│   ├── screenshots/                # スクリーンショット
│   └── README.{lang}.md            # 多言語README
├── scripts/screenshot.mjs          # スクリーンショット自動取得
├── SESSIONS/                       # 開発セッションログ
├── vite.config.ts
└── package.json
```

## SVGダイアグラム描画（v1.0.1追加）

### コンポーネント

`ExtensionRenderer.tsx` 内の `DiagramRenderer` がSVG図を描画します。

### セキュリティ

`sanitizeSvg()` 関数がXSS攻撃を防止:
- `<script>` タグ除去
- `<foreignObject>` タグ除去
- `on*` イベントハンドラ除去
- `javascript:` プロトコル除去

### テーマ対応

- SVGコンテナにベージュ背景（`#E2D8C3`）を設定
- ダーク・モノクロテーマでも図の視認性を確保
- SVG内テキストは `currentColor` で親テーマに追従可能

### JSON修復・削除（v1.0.1追加）

- `validateAndRepairJson()`: 4段階の自動修復戦略
- `DELETE /api/topic/:slug`: データファイルとindex.jsonエントリの削除
- `POST /api/repair/:slug`: UIからの修復トリガー
- フロントエンドはJSONパースエラー時に修復・削除ボタンを表示

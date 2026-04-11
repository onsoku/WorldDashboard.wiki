# Architecture

## System Diagram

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
   └─────────────┘   └───────┬───────┘   └──────────────┘
                              │
                    ┌─────────▼─────────┐
                    │ Semantic Scholar  │
                    │ API (free)        │
                    └───────────────────┘
```

## Data Flow

1. User inputs topic in browser
2. `POST /api/research { topic, language }` sent to Vite middleware
3. Middleware spawns Claude CLI with system prompt file
4. Claude CLI executes the research skill (WebSearch, WebFetch, Write)
5. `stream-json` events are parsed in real-time, updating `job.logs`
6. Frontend polls `GET /api/research/:jobId` every 2 seconds
7. On completion, frontend refreshes topic list and loads new data

## Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React 18 + TypeScript | Type safety, rich ecosystem |
| Build | Vite 6 | Fast HMR, serves `public/` automatically, middleware extensible |
| Styling | Tailwind CSS 4 | Zero-config via `@tailwindcss/vite` plugin |
| Markdown | react-markdown + remark-gfm | GFM-capable Markdown rendering |
| Charts | Recharts | React-native, built-in Treemap component |
| Maps | Leaflet + react-leaflet | Lightweight, OSS, interactive maps |
| Icons | Lucide React | Lightweight, tree-shakeable |
| State | React Context + useState | Lightweight, no external library needed |
| i18n | Custom (translations.ts) | Lightweight, sufficient for 6 languages |
| Theming | CSS Custom Properties | Theme switching via `data-theme` attribute |
| Backend API | Vite configureServer | No separate process, HMR-aware |
| AI Agent | Claude Code CLI | Subscription auth, tool calling support |
| Papers | Semantic Scholar API | Free, no API key, rich metadata |
| Persistence | localStorage | Browser-side settings storage |
| Data | JSON files in public/ | Auto-served by Vite, manually editable |

## Component Tree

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

### New Components

| Component | File | Purpose |
|-----------|------|---------|
| MarkdownContent | `src/components/MarkdownContent.tsx` | Wrapper around react-markdown + remark-gfm for rendering overview, findings, etc. |
| ExtensionRenderer | `src/components/ExtensionRenderer.tsx` | Renders each extension type (table/chart/timeline/map/profile) from the extensions array |
| MapRenderer | `src/components/MapRenderer.tsx` | Interactive map rendering using Leaflet + react-leaflet |
| VersionHistory | `src/components/VersionHistory.tsx` | Displays topic update history and diffs |
| TranslateDialog | `src/components/TranslateDialog.tsx` | Language selection dialog for topic translation |

## SVG Diagram Rendering (added in v1.0.1)

### Component

`DiagramRenderer` in `ExtensionRenderer.tsx` renders SVG diagrams.

### Security

The `sanitizeSvg()` function prevents XSS attacks:
- Removes `<script>` tags
- Removes `<foreignObject>` tags
- Removes `on*` event handler attributes
- Removes `javascript:` protocol references

### Theme Support

- SVG container has a beige background (`#E2D8C3`)
- Ensures diagram visibility in dark and monochrome themes
- SVG text can use `currentColor` to follow the parent theme

### JSON Repair & Delete (added in v1.0.1)

- `validateAndRepairJson()`: 4-strategy automatic repair
- `DELETE /api/topic/:slug`: Removes data file and index.json entry
- `POST /api/repair/:slug`: UI-triggered repair
- Frontend shows repair/delete buttons when JSON parse errors occur

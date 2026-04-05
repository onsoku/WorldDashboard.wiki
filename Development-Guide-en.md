# Development Guide

## Setup

### Prerequisites

```bash
node --version   # 18+
npm --version    # 9+
claude --version # 2.x (Claude Code CLI)
```

### Installation

```bash
git clone git@github.com:onsoku/WorldDashboard.git
cd WorldDashboard
npm install
npm install -g @anthropic-ai/claude-code
claude auth login
```

### Start Dev Server

```bash
npm run dev
```

Open http://localhost:5173

> **Important**: Run `npm run dev` from the same terminal session where you ran `claude auth login`. Authentication is stored in the OS keychain and must be accessible from the same process tree.

## Coding Conventions

### Theme Support

```tsx
// Good: CSS variable utilities
<div className="theme-bg-card theme-border theme-text">

// Good: inline style with CSS variable
<Icon style={{ color: 'var(--color-primary)' }} />

// Bad: hardcoded colors
<div className="bg-white border-gray-200 text-gray-900">
```

### i18n

All user-facing strings must use `t()`:

```tsx
const { t } = useTranslation();
return <button>{t('sidebar.refresh')}</button>;
```

Add translations to all 6 languages in `src/i18n/translations.ts`.

## Key Dependencies

| Package | Purpose |
|---------|---------|
| react, react-dom | UI framework |
| recharts | Treemap and chart rendering |
| lucide-react | Icons |
| react-markdown | Markdown rendering |
| remark-gfm | GFM plugin (tables, task lists, etc.) |
| leaflet | Lightweight interactive map library |
| react-leaflet | React bindings for Leaflet |

```bash
npm install react-markdown remark-gfm leaflet react-leaflet
npm install -D @types/leaflet
```

## Build

```bash
npm run build    # TypeScript check + Vite build
npm run preview  # Preview built output
```

## Screenshot Generation

```bash
npm run dev           # in one terminal
node scripts/screenshot.mjs  # in another
```

Saves 5 screenshots to `docs/screenshots/`.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Not logged in" error | Run `claude auth login` in the same terminal, then restart dev server |
| Research completes instantly with no data | UTF-8 shell issue — ensure prompts go through `--system-prompt-file` |
| Port 5173 in use | `npx kill-port 5173` then `npm run dev` |
| Progress logs not showing | Check job ID is ASCII-only (the `toSlug()` function should generate random IDs) |
| HMR restarts kill running jobs | Expected behavior — research jobs are lost on server restart |

## Architecture Notes

1. **Backend API** is a Vite plugin (`server/research-api.ts`), not a standalone server. For production, a separate Express/Fastify server would be needed.
2. **Claude CLI** is spawned with `shell: true`. On Windows (cmd.exe), non-ASCII arguments can break — always use `--system-prompt-file` for prompts.
3. **public/data/** is auto-served by Vite and copied to `dist/data/` on build.

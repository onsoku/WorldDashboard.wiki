# Settings & Themes

## Settings Management

### SettingsContext

`src/context/SettingsContext.tsx` manages app-wide settings.

```typescript
type Theme = 'light' | 'dark' | 'mono';
type Language = 'en' | 'ja' | 'zh' | 'es' | 'it' | 'fr';
interface Settings { theme: Theme; language: Language; }
```

### Persistence

- **Storage**: `localStorage` (key: `world-dashboard-settings`)
- **Default**: `{ theme: 'light', language: 'ja' }`
- **Save**: Immediately on change
- **Load**: Restored from `localStorage` on app startup

## Theme System

### Implementation

CSS Custom Properties with `data-theme` attribute:

1. Three theme definitions in `src/index.css`
2. `<html data-theme="light|dark|mono">` switches themes
3. Components use `theme-*` utility classes that reference CSS variables

### Key CSS Variables

| Variable | Purpose |
|----------|---------|
| `--color-bg` | Page background |
| `--color-bg-card` | Card background |
| `--color-text` | Primary text |
| `--color-text-secondary` | Secondary text |
| `--color-text-muted` | Muted text |
| `--color-text-link` | Link color |
| `--color-border` | Border color |
| `--color-primary` | Primary accent |
| `--color-success` | Success color |
| `--color-error` | Error color |

### Theme Colors

| Variable | Light | Dark | Mono |
|----------|-------|------|------|
| bg | #f9fafb | #0f1117 | #fafafa |
| bg-card | #ffffff | #1a1d27 | #ffffff |
| text | #111827 | #f3f4f6 | #1a1a1a |
| primary | #4f46e5 | #818cf8 | #171717 |
| border | #e5e7eb | #2e3040 | #d4d4d4 |

### Utility Classes

Defined with Tailwind CSS 4 `@utility`:

```css
@utility theme-bg { background-color: var(--color-bg); }
@utility theme-bg-card { background-color: var(--color-bg-card); }
@utility theme-text { color: var(--color-text); }
@utility theme-border { border-color: var(--color-border); }
```

## Settings UI

Click the gear icon (⚙️) in the header to open the settings dropdown:

- **Theme**: Three icon buttons (Sun / Moon / Monitor)
- **Language**: Dropdown with 6 language options

Panel closes automatically on outside click.

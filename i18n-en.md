# i18n (Internationalization)

## Overview

Both UI text and research content support 6 languages.

| Code | Language | UI | Content Generation |
|------|----------|-----|-------------------|
| en | English | Yes | Yes |
| ja | Japanese | Yes | Yes |
| zh | Chinese | Yes | Yes |
| es | Spanish | Yes | Yes |
| it | Italian | Yes | Yes |
| fr | French | Yes | Yes |

## UI Translation

### Implementation

- `src/i18n/translations.ts` — Translation dictionary (6 languages x ~60 keys)
- `src/i18n/useTranslation.ts` — Hook returning a `t(key)` function

### Usage

```tsx
import { useTranslation } from '@/i18n/useTranslation';

function MyComponent() {
  const { t } = useTranslation();
  return <h1>{t('app.title')}</h1>;
}
```

### Translation Key Prefixes

| Prefix | Scope |
|--------|-------|
| `app.*` | App title, subtitle |
| `sidebar.*` | Sidebar UI |
| `progress.*` | Research progress display |
| `stats.*` | Statistic cards |
| `overview.*` | Overview section |
| `keywords.*` | Keyword map |
| `sources.*` | Source list |
| `paper.*` | Paper cards, Ochiai summary labels |
| `source.*` | Source type badges |
| `settings.*` | Settings panel |
| `empty.*` | Empty state messages |

### Fallback

Untranslated keys fall back to English, then to the raw key:

```typescript
function t(key: string): string {
  return translations[lang]?.[key] ?? translations['en']?.[key] ?? key;
}
```

## Content Language

### How It Works

1. Frontend sends `language` parameter with the research POST request
2. Backend injects language instruction into the Claude CLI system prompt
3. Claude generates all content in the specified language

### Affected Fields

- `overview.summary` / `keyFindings` / `significance`
- `keywords[].term` / `relatedTerms`
- `academicPapers[].ochiaiSummary` (all 6 fields)
- `webSources[].snippet`

### Progress Log Localization

Backend maintains a `LOG_MESSAGES` dictionary with localized messages for all 6 languages. Each job stores a `lang` field used to select the appropriate message language.

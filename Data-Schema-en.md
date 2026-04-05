# Data Schema

## Overview

Research data is stored as JSON files in the `public/data/` directory.

- `index.json` — Topic manifest listing all researched topics
- `{slug}.json` — Full research results for each topic

## index.json

```typescript
interface TopicIndex {
  topics: TopicEntry[];
}

interface TopicEntry {
  slug: string;       // URL-safe ID ("quantum-computing")
  topic: string;      // Display name
  createdAt: string;  // ISO 8601
}
```

## {slug}.json (ResearchData)

```typescript
interface ResearchData {
  meta: {
    topic: string;           // Topic name (required)
    slug: string;            // URL-safe ID (required)
    createdAt?: string;      // ISO 8601
    queryTerms?: string[];   // Search queries used
    parentSlug?: string;     // Parent topic slug (for drilldown)
  };
  overview?: {
    summary?: string;        // 2-4 paragraphs (Markdown supported)
    keyFindings?: string[];  // 5-8 key findings
    significance?: string;   // Why this topic matters
  };
  keywords?: KeywordEntry[];
  webSources?: WebSource[];
  academicPapers?: AcademicPaper[];
  statistics?: {
    totalWebSources?: number;
    totalPapers?: number;
    yearRange?: { min: number; max: number };
    topAuthors?: string[];
  };
  extensions?: Extension[];  // Extended data (map/timeline/table/chart/profile)
}
```

## KeywordEntry

```typescript
interface KeywordEntry {
  term: string;
  relevance: number;      // 1-100
  category: 'method' | 'concept' | 'technology' | 'entity' | 'outcome';
  relatedTerms: string[];
}
```

| category | Meaning | Examples |
|----------|---------|----------|
| concept | Concepts, theories | Qubit, Entanglement |
| method | Methods, algorithms | Shor's Algorithm, VQE |
| technology | Technologies, tools | Superconductor, Quantum Cloud |
| entity | Organizations, people | IBM Quantum, Google Quantum AI |
| outcome | Applications, results | Drug discovery, Quantum ML |

## WebSource

```typescript
interface WebSource {
  title: string;
  url: string;
  snippet: string;
  sourceType: 'news' | 'blog' | 'organization' | 'government' | 'encyclopedia' | 'other';
  retrievedAt: string;
}
```

## AcademicPaper

```typescript
interface AcademicPaper {
  paperId: string;
  title: string;
  authors: string[];
  year: number | null;
  abstract: string | null;
  url: string;
  citationCount: number;
  openAccessPdfUrl: string | null;
  venue: string | null;
  ochiaiSummary?: OchiaiSummary;
}
```

## OchiaiSummary

```typescript
interface OchiaiSummary {
  what: string;        // What is it about?
  novelty: string;     // What's novel compared to prior work?
  method: string;      // Key technique or method?
  validation: string;  // How was it validated?
  discussion: string;  // Discussion points?
  next: string;        // What to read next?
}
```

## Extension (Discriminated Union)

The `type` field discriminates between extension variants:

```typescript
type Extension =
  | MapExtension
  | TimelineExtension
  | TableExtension
  | ChartExtension
  | ProfileExtension;

interface MapExtension {
  type: 'map';
  title?: string;
  markers: { lat: number; lng: number; label: string; description?: string }[];
}

interface TimelineExtension {
  type: 'timeline';
  title?: string;
  events: { date: string; label: string; description?: string }[];
}

interface TableExtension {
  type: 'table';
  title?: string;
  headers: string[];
  rows: string[][];
}

interface ChartExtension {
  type: 'chart';
  title?: string;
  chartType: 'bar' | 'line' | 'pie';
  data: { label: string; value: number }[];
}

interface ProfileExtension {
  type: 'profile';
  title?: string;
  name: string;
  description?: string;
  attributes?: Record<string, string>;
}
```

### Usage Notes

- The `extensions` array is optional. `ExtensionRenderer` only renders when it exists.
- The `type` field determines which rendering component is used.
- The AI research skill automatically generates appropriate extensions based on the topic.

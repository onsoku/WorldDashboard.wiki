# Data Schema (データスキーマ)

## 概要

調査データは `public/data/` ディレクトリにJSONファイルとして保存されます。

- `index.json` — トピック一覧のマニフェスト
- `{slug}.json` — 各トピックの調査結果

## index.json

トピック一覧を管理するマニフェストファイル。

```typescript
interface TopicIndex {
  topics: TopicEntry[];
}

interface TopicEntry {
  slug: string;       // URL安全なID ("quantum-computing")
  topic: string;      // 表示名 ("量子コンピューティング")
  createdAt: string;  // ISO 8601 ("2026-04-04T10:00:00Z")
}
```

## {slug}.json (ResearchData)

各トピックの調査結果を格納する完全なデータファイル。

```typescript
interface ResearchData {
  meta: {
    topic: string;         // テーマ名
    slug: string;          // URL安全なID
    createdAt: string;     // ISO 8601
    queryTerms: string[];  // 使用した検索クエリ一覧
  };
  overview: {
    summary: string;       // 2-4段落の概要（改行区切り）
    keyFindings: string[]; // 5-8個の主要な発見
    significance: string;  // テーマの重要性（1段落）
  };
  keywords: KeywordEntry[];
  webSources: WebSource[];
  academicPapers: AcademicPaper[];
  statistics: {
    totalWebSources: number;
    totalPapers: number;
    yearRange: { min: number; max: number };
    topAuthors: string[];  // 最大5人
  };
}
```

## KeywordEntry

```typescript
interface KeywordEntry {
  term: string;           // キーワード名
  relevance: number;      // 1-100の関連度スコア
  category: 'method' | 'concept' | 'technology' | 'entity' | 'outcome';
  relatedTerms: string[]; // 関連用語 2-4個
}
```

### カテゴリ定義

| category | 意味 | 例 |
|----------|------|-----|
| concept | 概念・理論 | 量子ビット、エンタングルメント |
| method | 手法・アルゴリズム | Shor's Algorithm、VQE |
| technology | 技術・ツール | 超伝導、量子クラウド |
| entity | 組織・人物 | IBM Quantum、Google Quantum AI |
| outcome | 応用・成果 | 創薬、量子機械学習 |

## WebSource

```typescript
interface WebSource {
  title: string;
  url: string;
  snippet: string;        // 概要テキスト
  sourceType: 'news' | 'blog' | 'organization' | 'government' | 'encyclopedia' | 'other';
  retrievedAt: string;    // ISO 8601
}
```

## AcademicPaper

```typescript
interface AcademicPaper {
  paperId: string;                // Semantic Scholar ID
  title: string;
  authors: string[];              // 著者名の配列
  year: number | null;
  abstract: string | null;
  url: string;                    // Semantic Scholar URL
  citationCount: number;
  openAccessPdfUrl: string | null;
  venue: string | null;           // 掲載誌名
  ochiaiSummary?: OchiaiSummary;  // 落合式要約（optional）
}
```

## OchiaiSummary

```typescript
interface OchiaiSummary {
  what: string;        // どんなもの？
  novelty: string;     // 先行研究と比べてどこがすごい？
  method: string;      // 技術や手法のキモ？
  validation: string;  // どうやって有効だと検証した？
  discussion: string;  // 議論はある？
  next: string;        // 次に読むべき論文は？
}
```

## データ例

```json
{
  "meta": {
    "topic": "量子コンピューティング",
    "slug": "quantum-computing",
    "createdAt": "2026-04-04T10:00:00Z",
    "queryTerms": ["quantum computing", "量子コンピューティング応用"]
  },
  "overview": {
    "summary": "量子コンピューティングは...\n2段落目...",
    "keyFindings": ["IBM、Googleが1000キュービット超のプロセッサを開発中", "..."],
    "significance": "量子コンピューティングは..."
  },
  "keywords": [
    { "term": "量子ビット", "relevance": 95, "category": "concept", "relatedTerms": ["キュービット", "超伝導量子ビット"] }
  ],
  "webSources": [
    { "title": "IBM Quantum Roadmap", "url": "https://...", "snippet": "...", "sourceType": "organization", "retrievedAt": "2026-04-04T10:05:00Z" }
  ],
  "academicPapers": [
    {
      "paperId": "abc123", "title": "Quantum Error Correction Beyond Break-Even",
      "authors": ["Google Quantum AI Team"], "year": 2025, "abstract": "...",
      "url": "https://...", "citationCount": 342, "openAccessPdfUrl": "https://...", "venue": "Nature",
      "ochiaiSummary": {
        "what": "量子エラー訂正のブレークイーブンポイントを超えた実証",
        "novelty": "論理量子ビットが物理量子ビットを上回るエラー率を初めて達成",
        "method": "表面符号を用いたフォールトトレラント量子計算",
        "validation": "複数の量子ビット数でのベンチマーク比較",
        "discussion": "スケーラビリティと実用的な量子計算への道筋",
        "next": "Scaling Superconducting Quantum Processors (Gambetta et al.)"
      }
    }
  ],
  "statistics": { "totalWebSources": 6, "totalPapers": 5, "yearRange": { "min": 2024, "max": 2025 }, "topAuthors": ["..."] }
}
```

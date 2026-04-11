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
    topic: string;           // テーマ名（必須）
    slug: string;            // URL安全なID（必須）
    createdAt?: string;      // ISO 8601
    queryTerms?: string[];   // 使用した検索クエリ一覧
    parentSlug?: string;     // ドリルダウン元トピックのslug
    sourceSlug?: string;     // 翻訳元トピックのslug
    sourceLang?: string;     // 翻訳元の言語コード
  };
  overview?: {
    summary?: string;        // 2-4段落の概要（Markdown対応）
    keyFindings?: string[];  // 5-8個の主要な発見
    significance?: string;   // テーマの重要性（1段落）
  };
  keywords?: KeywordEntry[];
  webSources?: WebSource[];
  academicPapers?: AcademicPaper[];
  statistics?: {
    totalWebSources?: number;
    totalPapers?: number;
    yearRange?: { min: number; max: number };
    topAuthors?: string[];   // 最大5人
  };
  extensions?: Extension[];  // 拡張データ（map/timeline/table/chart/profile）
  versions?: ResearchVersion[];      // 更新履歴
  corrections?: ResearchCorrection[]; // 修正内容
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

## ResearchVersion

```typescript
interface ResearchVersion {
  version: number;          // バージョン番号（1, 2, 3...）
  updatedAt: string;        // ISO 8601
  changeType: 'correction' | 'addition' | 'restructure';
  summary: string;          // 変更内容の要約
  fieldsChanged: string[];  // 変更されたフィールドパス
}
```

## ResearchCorrection

```typescript
interface ResearchCorrection {
  field: string;           // 修正対象フィールドパス（例: "overview.summary"）
  oldValue?: string;       // 修正前の値
  newValue: string;        // 修正後の値
  reason: string;          // 修正理由
  correctedAt: string;     // ISO 8601
}
```

## Extension（拡張データ型）

判別共用体（discriminated union）により、`type` フィールドで各拡張データの型を識別します。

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
  chartType: 'bar' | 'line' | 'pie' | 'area' | 'radar' | 'scatter' | 'treemap';
  data: { label: string; value: number }[];
  series?: ChartSeries[];  // 複数系列データ（オプション）
}

interface ChartSeries {
  name: string;
  dataKey: string;
  color?: string;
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

### 拡張データの使い方

- `extensions` 配列は省略可能。存在する場合のみ `ExtensionRenderer` が描画
- 各拡張の `type` フィールドで描画コンポーネントが決定される
- AIスキルが調査内容に応じて適切な拡張データを自動生成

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

### DiagramExtension（v1.0.1追加）

```typescript
interface DiagramExtension {
  type: 'diagram';
  title?: string;
  svg: string;  // SVGマークアップ文字列
}
```

SVG図はフロントエンドで以下のサニタイズ処理を経て描画されます:
- `<script>` タグの除去
- `<foreignObject>` タグの除去
- `on*` イベント属性の除去
- `javascript:` プロトコルの除去

描画時にはベージュ背景（`#E2D8C3`）のコンテナ内に表示され、ダークモードでも視認性が確保されます。

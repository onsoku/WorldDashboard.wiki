# API Reference (API仕様)

## 概要

`server/research-api.ts` がVite dev serverのミドルウェアとしてREST APIを提供します。

Base URL: `http://localhost:5173`

## Endpoints

### POST /api/research

新しい調査ジョブを開始します。

**Request Body:**
```json
{
  "topic": "quantum computing",
  "language": "en"
}
```

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| topic | string | ✅ | 調査テーマ |
| language | string | - | コンテンツ生成言語 (default: "ja") |
| mode | string | - | 実行モード: `'new'`（デフォルト）/ `'update'` |

**Response (202 Accepted):**
```json
{
  "jobId": "job-g8qu981o-1775278119828",
  "topic": "quantum computing",
  "status": "running"
}
```

**Error (409 Conflict):**
```json
{
  "error": "別の調査が実行中です",
  "runningTopic": "existing topic"
}
```

### GET /api/research/:jobId

特定ジョブのステータスとログを取得します。フロントエンドが2秒間隔でポーリングします。

**Response (200):**
```json
{
  "jobId": "job-g8qu981o-1775278119828",
  "topic": "quantum computing",
  "status": "running",
  "startedAt": "2026-04-04T03:06:09.526Z",
  "logs": [
    {
      "timestamp": "2026-04-04T03:06:09.527Z",
      "phase": "start",
      "message": "Research started: quantum computing"
    },
    {
      "timestamp": "2026-04-04T03:06:15.123Z",
      "phase": "web-search",
      "message": "Web search: quantum computing trends 2026"
    }
  ],
  "lang": "en"
}
```

**status の値:**

| status | 説明 |
|--------|------|
| running | 調査実行中 |
| completed | 正常完了 |
| error | エラー終了 |

**phase の値:**

| phase | 説明 | アイコン |
|-------|------|---------|
| start | 調査開始 | 🚀 Rocket |
| web-search | Web検索・ページ取得 | 🌐 Globe |
| paper-search | 論文データベース検索 | 📖 BookOpen |
| synthesis | データ分析・要約 | 🧠 Brain |
| writing | JSONファイル書き出し | 📤 FileOutput |
| done | 完了 | ✅ CheckCircle |
| error | エラー | ⚠️ AlertCircle |

### GET /api/research

全ジョブの一覧を取得します。

**Response (200):**
```json
{
  "jobs": {
    "job-g8qu981o-1775278119828": {
      "topic": "quantum computing",
      "status": "completed",
      "startedAt": "...",
      "logs": [...],
      "message": "Research complete: quantum computing",
      "lang": "en"
    }
  }
}
```

### POST /api/translate

既存トピックを別言語に翻訳します。

**Request Body:**
```json
{
  "sourceSlug": "quantum-computing",
  "targetLang": "en"
}
```

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| sourceSlug | string | ✅ | 翻訳元トピックのslug |
| targetLang | string | ✅ | 翻訳先言語コード（en/ja/zh/es/it/fr） |

**Response (202 Accepted):**
```json
{
  "jobId": "job-translate-1775278119828",
  "sourceSlug": "quantum-computing",
  "targetLang": "en",
  "status": "running"
}
```

**Error (404):**
```json
{
  "error": "Source topic not found",
  "sourceSlug": "nonexistent-topic"
}
```

### POST /api/import

外部JSONファイルをインポートします。ResearchData形式のJSONを受け取り、`public/data/` に保存してindex.jsonを更新します。

**Request:**

`Content-Type: multipart/form-data` または `application/json`

multipart/form-dataの場合:
- `file` フィールドにJSONファイルを添付

application/jsonの場合:
```json
{
  "meta": { "topic": "...", "slug": "..." },
  "overview": { ... },
  ...
}
```

**Response (200):**
```json
{
  "success": true,
  "slug": "imported-topic",
  "topic": "Imported Topic"
}
```

**Error (400):**
```json
{
  "error": "Invalid JSON format: meta.topic and meta.slug are required"
}
```

| フィールド | 説明 |
|-----------|------|
| success | インポート成功フラグ |
| slug | 保存されたトピックのslug |
| topic | トピック名 |

## データAPI (Static Files)

Viteが `public/` ディレクトリを自動配信します。

### GET /data/index.json

トピック一覧マニフェスト。

### GET /data/{slug}.json

個別トピックの調査データ（ResearchData形式）。

## Claude CLI 実行

バックエンドは以下のコマンドでClaude CLIを起動します:

```bash
claude \
  -p "Execute the research task described in the system prompt." \
  --system-prompt-file .claude/tmp/prompt-{jobId}.txt \
  --allowedTools "WebSearch,WebFetch,Read,Write,Skill" \
  --max-turns 30 \
  --output-format stream-json \
  --verbose
```

`--output-format stream-json` により、NDJSON形式でイベントがストリームされ、バックエンドがリアルタイムでパースしてログに記録します。

### DELETE /api/topic/:slug

指定トピックのデータファイルとindex.jsonエントリを削除します（v1.0.1追加）。

**Response (200):**
```json
{
  "slug": "topic-to-delete",
  "status": "deleted"
}
```

**Error (404):**
```json
{
  "error": "Topic not found"
}
```

### POST /api/repair/:slug

壊れたJSONデータファイルの自動修復を試みます（v1.0.1追加）。

修復戦略（順に試行）:
1. 末尾カンマの除去
2. 制御文字の除去
3. 文字列内エスケープされていない改行の修正
4. 最後の有効な閉じ括弧での切り詰め

**Response (200 — 修復成功):**
```json
{
  "slug": "broken-topic",
  "status": "repaired"
}
```

**Response (200 — 既に正常):**
```json
{
  "slug": "valid-topic",
  "status": "already_valid"
}
```

**Response (422 — 修復不可):**
```json
{
  "slug": "unrepairable-topic",
  "status": "unrepairable",
  "error": "Automatic repair failed. Consider deleting this topic."
}
```

### GET /api/research/:jobId の追加フィールド（v1.0.1）

| フィールド | 型 | 説明 |
|-----------|-----|------|
| slug | string \| undefined | ジョブが書き込んだデータファイルのslug。ジョブ完了後にフロントエンドが自動選択に使用 |

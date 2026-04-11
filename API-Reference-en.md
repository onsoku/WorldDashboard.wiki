# API Reference

## Overview

`server/research-api.ts` provides a REST API as Vite dev server middleware.

Base URL: `http://localhost:5173`

## Endpoints

### POST /api/research

Start a new research job.

**Request:**
```json
{ "topic": "quantum computing", "language": "en" }
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| topic | string | Yes | Research topic |
| language | string | No | Content language (default: "ja") |
| mode | string | No | Execution mode: `'new'` (default) / `'update'` |

**Response (202):**
```json
{ "jobId": "job-g8qu981o-1775278119828", "topic": "quantum computing", "status": "running" }
```

**Error (409):** Another job is already running.

### GET /api/research/:jobId

Get job status and progress logs. Frontend polls this every 2 seconds.

**Response (200):**
```json
{
  "jobId": "job-g8qu981o-1775278119828",
  "topic": "quantum computing",
  "status": "running",
  "startedAt": "2026-04-04T03:06:09.526Z",
  "logs": [
    { "timestamp": "...", "phase": "start", "message": "Research started: quantum computing" },
    { "timestamp": "...", "phase": "web-search", "message": "Web search: quantum computing trends 2026" }
  ],
  "lang": "en"
}
```

**Status values:** `running` | `completed` | `error`

**Phase values:**

| Phase | Description | Icon |
|-------|------------|------|
| start | Research started | Rocket |
| web-search | Web search / page fetch | Globe |
| paper-search | Academic database search | BookOpen |
| synthesis | Data analysis & summarization | Brain |
| writing | Writing JSON output | FileOutput |
| done | Completed | CheckCircle |
| error | Error occurred | AlertCircle |

### GET /api/research

List all jobs.

### POST /api/translate

Translate an existing topic into another language.

**Request:**
```json
{
  "sourceSlug": "quantum-computing",
  "targetLang": "en"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| sourceSlug | string | Yes | Slug of the source topic to translate |
| targetLang | string | Yes | Target language code (en/ja/zh/es/it/fr) |

**Response (202):**
```json
{
  "jobId": "job-translate-1775278119828",
  "sourceSlug": "quantum-computing",
  "targetLang": "en",
  "status": "running"
}
```

**Error (404):** Source topic not found.

### POST /api/import

Import an external JSON file. Accepts ResearchData-formatted JSON, saves it to `public/data/`, and updates index.json.

**Request:**

`Content-Type: multipart/form-data` or `application/json`

For multipart/form-data:
- Attach a JSON file in the `file` field

For application/json:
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

**Error (400):** Invalid JSON format — `meta.topic` and `meta.slug` are required.

## Static Data API

Vite auto-serves files from `public/`:

- `GET /data/index.json` — Topic manifest
- `GET /data/{slug}.json` — Topic research data

## Claude CLI Execution

```bash
claude \
  -p "Execute the research task described in the system prompt." \
  --system-prompt-file .claude/tmp/prompt-{jobId}.txt \
  --allowedTools "WebSearch,WebFetch,Read,Write,Skill" \
  --max-turns 30 \
  --output-format stream-json \
  --verbose
```

The `stream-json` format emits NDJSON events that the backend parses in real-time to populate progress logs.

### DELETE /api/topic/:slug

Deletes a topic's data file and its entry from index.json (added in v1.0.1).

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

Attempts automatic repair of a broken JSON data file (added in v1.0.1).

Repair strategies (tried in order):
1. Remove trailing commas
2. Remove control characters
3. Fix unescaped newlines in strings
4. Truncate at last valid closing brace

**Response (200 — repaired):**
```json
{
  "slug": "broken-topic",
  "status": "repaired"
}
```

**Response (200 — already valid):**
```json
{
  "slug": "valid-topic",
  "status": "already_valid"
}
```

**Response (422 — unrepairable):**
```json
{
  "slug": "unrepairable-topic",
  "status": "unrepairable",
  "error": "Automatic repair failed. Consider deleting this topic."
}
```

### GET /api/research/:jobId — additional field (v1.0.1)

| Field | Type | Description |
|-------|------|-------------|
| slug | string \| undefined | Slug of the data file written by the job. Used by the frontend to auto-select the topic after completion |

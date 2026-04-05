# Research Skill

## Overview

The research pipeline is defined in `.claude/skills/research/SKILL.md` and executed by the Claude Code CLI.

## Execution Flow

```
Phase 0: Mode Selection
  ├── mode:'update' → Load existing data, identify fields to correct/supplement
  ├── mode:'translate' → Load sourceSlug data, enter translation pipeline
  └── mode:'new' (default) → Proceed to standard new research flow
          │
Phase 1: Topic Analysis
  ├── Generate URL-safe slug from topic
  └── Create 3-5 search query variations
          │
Phase 2: Web Search
  ├── WebSearch x 3-5 (varied query angles)
  ├── Deduplicate → 10-15 unique web sources
  ├── WebFetch for promising results
  └── Classify each source (news/blog/org/gov/encyclopedia/other)
          │
Phase 3: Academic Paper Search
  ├── Semantic Scholar API x 2-3 queries
  ├── Deduplicate by paperId → 15-20 papers
  ├── Extract author names from [{authorId, name}]
  └── Extract openAccessPdf URL
          │
Phase 4: Analysis & Synthesis
  ├── Overview summary (2-4 paragraphs, Markdown)
  ├── Key findings (5-8 items, Markdown)
  ├── Significance statement
  ├── Keywords (15-25) with relevance/category/relatedTerms
  ├── Statistics
  ├── Ochiai-style summary for each paper (6 fields)
  └── Extensions: table/chart/timeline/map/profile as appropriate
          │
Phase 5: JSON Output
  ├── Write: public/data/{slug}.json
  └── Update: public/data/index.json
          │
Phase 6: Completion Report
```

## Semantic Scholar API

| Item | Value |
|------|-------|
| Endpoint | `GET https://api.semanticscholar.org/graph/v1/paper/search` |
| Params | `query`, `limit` (max 100), `offset`, `fields` |
| Fields | `title,abstract,year,authors,url,citationCount,openAccessPdf,venue` |
| Rate Limit | 100 requests / 5 min (unauthenticated) |
| Auth | Not required |

## Language-Aware Content Generation

The backend injects a language instruction into the system prompt:

```
CRITICAL LANGUAGE INSTRUCTION: ALL content you generate MUST be written in {language}.
```

This ensures the overview, key findings, keywords, and Ochiai summaries are all generated in the user's selected language.

## Ochiai-style Paper Summary

Each paper's abstract is analyzed to produce 6 structured fields:

| Field | Question | Purpose |
|-------|----------|---------|
| what | What is it about? | Quick understanding |
| novelty | What's novel? | Assess contribution |
| method | Key technique? | Core methodology |
| validation | How validated? | Credibility check |
| discussion | Discussion points? | Limitations awareness |
| next | What to read next? | Learning path |

## Markdown in Content

Text fields such as `summary`, `keyFindings`, and `significance` are generated in Markdown format. The frontend `MarkdownContent.tsx` component renders them using `react-markdown` + `remark-gfm`.

## Extension Generation

The research skill automatically generates extension data in the `extensions` array based on the topic:

| Type | When Generated | Example |
|------|---------------|---------|
| table | Comparative data exists | Method comparison, product specs |
| chart | Numeric data exists | Market size trend, citation distribution |
| timeline | Historical progression exists | Technology evolution timeline |
| map | Geographic data exists | Research institution locations |
| profile | Person/organization is the subject | Researcher profile |

## Update Mode (mode:'update')

Performs partial corrections and additions to an existing topic:

1. Phase 0 loads the existing `{slug}.json`
2. Identifies fields to correct, generates ResearchCorrection records
3. Applies changes and appends a ResearchVersion entry
4. Writes the updated JSON back to disk

## Translation Mode (mode:'translate')

Translates an existing topic into another language:

1. Phase 0 loads the `sourceSlug` data
2. Translates all text fields into the target language
3. Includes a cultural difference assessment
4. Saves as a new topic with `meta.sourceSlug` / `meta.sourceLang` set

# Requirements

## Project Overview

### Concept
"Your Personal Encyclopedia" — An app where an AI agent researches any topic and presents the findings in a dashboard. Topics can be added or switched at any time, and past dashboards are accumulated and always accessible.

### Target Users
- Researchers and students beginning to explore a new field
- Business professionals who need a quick overview of an unfamiliar topic
- Intellectually curious individuals building their own knowledge base

## Functional Requirements

### FR-1: Topic Research
| ID | Requirement | Priority |
|----|------------|----------|
| FR-1.1 | Users can enter a topic and start research from the browser | Required |
| FR-1.2 | AI agent automatically performs web search and academic paper search | Required |
| FR-1.3 | Research progress is displayed in real-time with step indicators | Required |
| FR-1.4 | Research results are saved as local JSON files | Required |
| FR-1.5 | Re-researching the same topic overwrites the existing data | Optional |

### FR-2: Dashboard Display
| ID | Requirement | Priority |
|----|------------|----------|
| FR-2.1 | Topic overview (2-4 paragraph summary) is displayed | Required |
| FR-2.2 | Key findings (5-8 items) are listed | Required |
| FR-2.3 | Topic significance is highlighted | Required |
| FR-2.4 | Keywords are visualized as a Treemap (color-coded by category) | Required |
| FR-2.5 | Statistics (web sources, papers, keywords, year range) are shown | Required |
| FR-2.6 | Web sources and academic papers are shown with tab switching | Required |
| FR-2.7 | Source list has a filter/search feature | Required |

### FR-3: Academic Papers
| ID | Requirement | Priority |
|----|------------|----------|
| FR-3.1 | Academic papers tab is the default view | Required |
| FR-3.2 | Citation count is the default sort order | Required |
| FR-3.3 | Each paper has an Ochiai-style 6-point summary | Required |
| FR-3.4 | Ochiai summary is expandable/collapsible | Required |
| FR-3.5 | Open Access PDF link is shown when available | Required |

#### Ochiai-style Paper Summary Format
1. **What is it?** — 1-2 sentence overview
2. **What is novel?** — Novelty compared to prior work
3. **Key technique/method?** — Core technical contribution
4. **How was it validated?** — Validation methodology
5. **Discussion points?** — Limitations or open questions
6. **What to read next?** — 1-2 related paper titles

### FR-4: Topic Management
| ID | Requirement | Priority |
|----|------------|----------|
| FR-4.1 | Past topics are listed in the sidebar | Required |
| FR-4.2 | Topics can be switched instantly by clicking | Required |
| FR-4.3 | Topic list can be filtered by keyword | Required |
| FR-4.4 | Refresh button loads new data | Required |

### FR-6: Drilldown Research
| ID | Requirement | Priority |
|----|------------|----------|
| FR-6.1 | Clicking keywords, findings, or paper "next" fields starts a new research | Required |
| FR-6.2 | Drilldown-generated topics retain a link to the parent via `meta.parentSlug` | Required |
| FR-6.3 | Before drilling down, existing topics are checked — if found, switch immediately | Required |

### FR-7: Import / Export
| ID | Requirement | Priority |
|----|------------|----------|
| FR-7.1 | Download button in the header exports the current topic data as JSON | Required |
| FR-7.2 | Upload button in the sidebar imports a JSON file | Required |
| FR-7.3 | Drag & drop onto the sidebar also triggers import | Required |
| FR-7.4 | POST /api/import endpoint handles server-side import | Required |

### FR-8: Rich Display
| ID | Requirement | Priority |
|----|------------|----------|
| FR-8.1 | Overview, findings, and other text fields render as Markdown | Required |
| FR-8.2 | GFM (GitHub Flavored Markdown) tables, lists, and code blocks are supported | Required |
| FR-8.3 | Extension data (tables, charts, timelines, etc.) is rendered by dedicated components | Required |

### FR-9: Flexible Schema
| ID | Requirement | Priority |
|----|------------|----------|
| FR-9.1 | All ResearchData fields are optional except `meta.topic` and `meta.slug` | Required |
| FR-9.2 | An `extensions` field supports map, timeline, table, chart, and profile data | Required |
| FR-9.3 | Extension types are defined as a discriminated union for type safety | Required |

### FR-10: Version Updates
| ID | Requirement | Priority |
|----|------------|----------|
| FR-10.1 | Existing topics can be partially corrected/updated (mode:'update') | Required |
| FR-10.2 | Update history is tracked using the ResearchVersion type | Required |
| FR-10.3 | Corrections are structured using the ResearchCorrection type | Required |
| FR-10.4 | VersionHistory.tsx displays update history in a browsable list | Required |

### FR-11: Translation
| ID | Requirement | Priority |
|----|------------|----------|
| FR-11.1 | Existing topics can be translated to another language (POST /api/translate) | Required |
| FR-11.2 | TranslateDialog.tsx provides a language selector for translation | Required |
| FR-11.3 | Translated topics link back to the source via meta.sourceSlug / meta.sourceLang | Required |
| FR-11.4 | Cultural difference assessment is included during translation | Required |

### FR-12: Extended Charts & Maps
| ID | Requirement | Priority |
|----|------------|----------|
| FR-12.1 | ChartExtension supports 7 chart types (bar/line/pie/area/radar/scatter/treemap) | Required |
| FR-12.2 | ChartSeries type enables multi-series data | Required |
| FR-12.3 | MapExtension is rendered by a Leaflet-based MapRenderer | Required |
| FR-12.4 | Interactive maps using react-leaflet | Required |

### FR-5: Settings
| ID | Requirement | Priority |
|----|------------|----------|
| FR-5.1 | Three themes switchable: Light / Dark / Monochrome | Required |
| FR-5.2 | Six UI languages: English / Japanese / Chinese / Spanish / Italian / French | Required |
| FR-5.3 | Generated content (research results) matches the selected language | Required |
| FR-5.4 | Progress messages during research match the selected language | Required |
| FR-5.5 | Theme and language settings are persisted in localStorage | Required |
| FR-5.6 | Settings are preserved after page reload | Required |

## Non-Functional Requirements

### NFR-1: Platform
| ID | Requirement |
|----|------------|
| NFR-1.1 | Runs on Windows 11 and macOS |
| NFR-1.2 | No native dependencies (pure Node.js/TypeScript) |
| NFR-1.3 | Fully local — no external server required |

### NFR-2: AI / Authentication
| ID | Requirement |
|----|------------|
| NFR-2.1 | Works with Claude Code subscription |
| NFR-2.2 | No separate API key required |
| NFR-2.3 | Semantic Scholar API is free and requires no authentication |

### NFR-3: Performance
| ID | Requirement |
|----|------------|
| NFR-3.1 | Dashboard initial render within 2 seconds |
| NFR-3.2 | Topic switching is instantaneous |
| NFR-3.3 | Research progress polls every 2 seconds |

### NFR-4: Data
| ID | Requirement |
|----|------------|
| NFR-4.1 | Data stored as local JSON files |
| NFR-4.2 | Git-manageable (.gitignore exclusion recommended) |
| NFR-4.3 | Easy to manually edit and backup |

## Constraints

1. **Claude CLI Authentication**: User must run `claude auth login` beforehand
2. **Concurrent Research**: Only one research job can run at a time (mutual exclusion)
3. **Semantic Scholar API**: Rate limit 100 requests/5 min (2-3 per research, well within limits)
4. **Windows**: UTF-8 strings must be passed via files, not shell arguments

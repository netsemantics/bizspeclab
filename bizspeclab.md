# PRD — SpecStudio

Status: Draft for build
Last updated: 2025-08-24
Owner(s): (TBD)
Stakeholders: Eng (Backend/Frontend), DevEx, PM/BA, QA, IT (Confluence Admins)

## 1) Summary

Specification Studio is an AI-assisted system to ingest heterogeneous context (user stories, meeting transcripts, legacy specs, emails, spreadsheets, BPMN, “other” text) and generate/edit/publish software specification artifacts—primarily Requirements and Functional Specs (FS), plus ConOps, and PRDs.

The app uses a Hybrid canonical representation: free-form narrative in Markdown plus embedded structured blocks (requirements, tables, diagrams) stored as JSON and rendered in place. It includes:

* Gap analysis + targeted interviews to collect missing context before/after generation
* Confluence Server/DC publishing with Storage Format + PAT auth
* Diagram pipeline via Kroki, defaulting to SVG attachments (per-diagram PNG override; optional macro mode later)
* Config in SQLite with a simple admin UI (no runtime dependence on Confluence for config)
* Traceability & knowledge graph scaffold to relate directives → processes → specs → code → tests → training
* Tier-1 invalidation: any upstream context change marks documents DIRTY and prompts regeneration
* Search at scale: BM25 + Vector hybrid, with faceting

## 2) Goals & Non-Goals

### Goals

* Ingest multiple file types and normalize to Markdown/structured blocks
* Generate starter FS/PRD/ConOps, then refine via micro-interviews and “enhance section” actions
* Robust editing: narrative editor + grid editors for tabular sections; optional Facebook Lexical one-editor UX later
* Publish to Confluence Server/DC reliably (PAT auth), idempotently, and with high fidelity
* Configurable blueprints, interview rules, import mappings, trace policies per team (in DB)
* Provide Tier-1 DIRTY flagging and safe regeneration (diffs in Phase 2)
* Scale to 1,000+ projects with fast search/filter and RAG retrieval
* Diagram handling that is AI-readable (Mermaid/PlantUML text) and Confluence-friendly (Kroki-rendered images)

### Non-Goals (MVP)

* Audio ingest/transcription (not supported; text transcripts only)
* Perfect classification of all exotic formats (we’ll have “other_text” fallback + plugin handlers)
* Deep Facebook Lexical custom nodes on day one (supported in Phase 2)
* Graph database deployment (start with SQLite KG tables; consider Neo4j later)

## 3) Users & Roles

* Spec Authors (BAs/Engineers): upload context, answer interviews, edit documents, publish.
* Team Leads: manage team config, approve publish with warnings, bulk imports.
* Confluence Admins: provide PATs, space defaults, optional macro enablement.
* QA: consumes FS to derive tests; later integrates with test generation.
* DevEx/Tooling: integrates generated code stubs & links to code objects.
* RBAC (MVP): org_admin, team_admin, editor, viewer (row-level enforcement per team).

## 4) Key Product Decisions

### 4.1 Canonical Document Model — Hybrid (Recommended)

Variant A (Recommended):
The Markdown document contains frontmatter + narrative + block-ref placeholders.
Structured blocks (e.g., requirements_v1, fs_table_v1, diagram_v1) are stored in DB and rendered inline where referenced.
Pros: clean diffs, safe editing via grids/forms, small Markdown, easy traceability.
Variant B (Export-only): Inline fenced JSON blocks for portability (single-file export).

Example (Markdown)

```
---
doc_type: functional_spec
title: "Order Splitter – MVP"
version: "0.3"
blocks:
  - id: "reqs-main"
    type: "requirements_v1"
  - id: "fs-steps-1"
    type: "fs_table_v1"
  - id: "diag-ship-split"
    type: "diagram_v1"
---

# 1. Overview
...

# 3. Requirements

```block-ref id=reqs-main```

# 4. Functional Steps

```block-ref id=fs-steps-1```

# 6. Diagram

```block-ref id=diag-ship-split```
```

### 4.2 Editing UX

MVP (Split editors): Markdown editor (narrative) + React-Tabulator grids for structured blocks; live preview interleaves both.
Phase 2: Single Facebook Lexical editor with custom nodes for StructuredBlockNode, opening side panel editors for blocks.

### 4.3 Confluence Publishing (Server/DC)

Auth: PAT via Authorization: Bearer <token>.
Body: Confluence Storage Format (XHTML).
MVP path: expand Markdown (render blocks → HTML tables/images), then md2cf or direct REST create/update.
Attachments API for diagram images; “only update if changed” via content hash.

### 4.4 Diagram Handling (Kroki)

Structured block: diagram_v1 with fields {engine, source, render.format, publish.mode}.
Default: Render via Kroki → SVG attachment; per-diagram override to PNG.
Future option: macro mode (inline Mermaid/PlantUML) when macros become available (toggle by capability detection).

### 4.5 Config Storage

In SQLite, not Confluence.
Tables for blueprints, interview rules, artifact classifiers, import mappings, publishing defaults, traceability policies, search facets, analysis policy.
Admin UI (MUI) with org defaults (team_id=NULL) + team overrides.

### 4.6 Invalidation (Dirty/Outdated)

Tier-1 (MVP): Any artifact/interview/config event in a project marks its documents DIRTY with reasons; publish is gated unless user overrides.
Phase 2: Dependency-aware invalidation & section-level diffs.

### 4.7 Project Hierarchy

1:1 Project ↔ FS today, with optional parent_project_id for higher-level ConOps/Program inheritance (context merge, child overrides).

### 4.8 Knowledge Graph (MVP in SQLite)

SQLite property graph tables (kg_nodes, kg_edges) with stable URNs.
Nodes: Project, Document, Block, Requirement, Artifact, Directive, CodeObject, Test, KBA, Actor, System, Diagram, ConfluencePage.
Typed edges: DERIVES_FROM, IMPLEMENTS, VERIFIES, TRACES_TO, PUBLISHES_AS, ALIGNS_WITH, BELONGS_TO, DUPLICATES.
Event-driven upserts during ingest, generation, publish, code/test linkage.

### 4.9 Mass Upload — FS Header as First-Class Input

Excel/CSV “FS Header” creates projects + stub documents (actors/requirements seeds).
Bulk API supports dry-run + idempotency via row fingerprint; uses import mappings from config.

### 4.10 Search at Scale

Hybrid retrieval: BM25 (SQLite tsvector) + pgvector semantic search.
Faceting on Type, Status, Team, Module, System, Coverage, Analysis Grade, Dirty, Confluence-linked, Updated-At, Directive alignment.

### 4.11 FS Analysis Integration

Analyzer plugin interface producing {score, grade, metrics, issues, suggestions}.
Policies (min grade, warn/block) from config; surface in toolbar and publish dialog.

## 5) Functional Requirements (FR)

### Ingest

* FR-1.1: Multi-file drop/upload; track per-file status (Uploaded → Converted → Classified → Enriched → Indexed).
* FR-1.2: Supported inputs: DOCX, PDF, MD/TXT, CSV/XLSX, EML/MSG, HTML, PNG/JPG/SVG, BPMN XML, “other text”.
* FR-1.3: Classification to types (FS Header, user_story, meeting_transcript, email_thread, legacy_fs, requirement_list, prd, conops, process_doc, bpmn, csv_table, image_diagram, image_photo, other_text), with editable override.
* FR-1.4: Normalization to Markdown with frontmatter; enrichment extracts actors/systems/decisions/requirement candidates.
* FR-1.5: Chunk + index artifacts (BM25 + vector).

### Document Generation & Editing

* FR-2.1: Select output type (FS, PRD, ConOps) → blueprint determines required sections/blocks. FS Types (FRICE Types) have individual blueprints.
* FR-2.2: Coverage evaluation returns score/gaps; if below threshold → micro-interviews.
* FR-2.3: Generate starter doc: narrative sections + structured blocks.
* FR-2.4: Edit narrative (Markdown editor); edit structured blocks in Tabulator grids.
* FR-2.5: Generate/Insert/preview diagram_v1 blocks (Mermaid/PlantUML/BPMN via Kroki).

### Invalidation & Regeneration

* FR-3.1: Any artifact/interview/config change marks documents DIRTY; banner shows reasons.
* FR-3.2: Regenerate whole doc (MVP) → clears dirty flag; Phase 2: section-level diffs/patches.

### Publishing (Confluence DC)

* FR-4.1: Expand Markdown; render blocks (tables/images); attach diagrams; create/update page with PAT.
* FR-4.2: Gate publish if DIRTY or (optional) if Analysis Grade below policy; override with checkbox.
* FR-4.3: Idempotency: skip version bump if unchanged; store pageId, version, and last_published_at.

### Configuration

* FR-5.1: Admin UI to manage team overrides and org defaults across config tables.
* FR-5.2: Effective config API (merged) with ETag, caching, and audit trail.

### Mass Upload

* FR-6.1: Bulk import FS Headers (XLSX/CSV) with dry-run → commit; create Projects + stub docs + artifacts.
* FR-6.2: Idempotent upsert by fingerprint; report conflicts.

### Search & Navigation

* FR-7.1: Global search with hybrid scoring; filter by facets; pagination; save views.
* FR-7.2: Quick links: “My team’s DIRTY docs”, “Ready to publish”, “Low coverage”.

### Knowledge Graph

* FR-8.1: Persist nodes/edges on ingest/generate/publish/code-link/test-link.
* FR-8.2: API for traversals: directive → requirements → code/tests.

### FS Analysis

* FR-9.1: Run analyzer on save/regenerate (debounced); store runs; badge grade; link to issues.

## 6) Non-Functional Requirements (NFR)

* Security: PAT secrets in vault; signed URLs for storage; role-based endpoints; sanitize HTML; SVG sanitization for safety.
* Performance: ≥1k projects; search < 500ms p95; ingest batch throughput 50 files/min baseline.
* Reliability: Publish retries; attachment upload integrity; idempotent endpoints.
* Observability: Structured logs; tracing across ingest/generate/publish; metrics on coverage/analysis trends.
* Accessibility: Keyboard nav, labels/alt text, color contrast; export alt text for diagrams.

## 7) System Architecture (High Level)

### Frontend (React + MUI):

Editor (Markdown + grids), Diagram editor, Ingest dropzone, Search, Config admin, Publish dialogs, Dirty banner.

### Backend (FastAPI):

REST & workers (RQ/Celery). Services: ingest, classify, convert, enrich, chunk/index, coverage, interview generation, generation, publish, diagrams (Kroki client), config, search, KG writer, analysis adapter.

### Storage:

SQLite (app tables + pgvector), Object storage for originals & exports, Redis (queues/cache).

### External:

Confluence Server/DC (PAT), Kroki container (internal).

## 8) Data Model (Primary Tables — abridged)

### -- Projects & Documents

`projects(id uuid pk, name, key, parent_project_id uuid null, team_id uuid, ...)`

`documents(id uuid pk, project_id uuid fk, doc_type text, title text, body_markdown text, status text, is_dirty bool, dirty_reasons jsonb, last_generated_at timestamptz, last_published_at timestamptz, generation_hash text, context_hash text, analysis_grade text, analysis_score numeric)`

`document_sections(id uuid pk, document_id uuid fk, kind text, ordinal int, body_markdown text null, block_id text null, locked bool default false)`

### -- Structured blocks

`blocks(id text pk, project_id uuid fk, type text, payload_json jsonb, updated_at timestamptz)`
`diagram_renders(diagram_id text, hash text, format text, bytes bytea, created_at timestamptz)`

### -- Artifacts

`artifacts(id uuid pk, project_id uuid fk, original_name text, mime_type text, bytes_sha256 text, size_bytes bigint, storage_path text, normalized_markdown text, meta_json jsonb, classification text, classification_conf numeric, status text, detected_format text, image_type text, alt_text text, created_at, updated_at)`
`artifact_chunks(id uuid pk, artifact_id uuid fk, ordinal int, content text, embedding vector(1536))`

### -- Interviews & AI runs

`interviews(id uuid pk, project_id uuid, purpose text, status text)`
`interview_qas(id uuid pk, interview_id uuid, question text, answer text, scope_tags text[])`
`ai_runs(id uuid pk, project_id uuid, prompt_meta jsonb, inputs jsonb, outputs jsonb, cost_meta jsonb)`

### -- Requirements (optional denorm)

`requirements(id uuid pk, document_id uuid fk, key text, text text, priority text, status text, links_json jsonb)`

### -- Trace linking (lightweight)

`trace_links(id uuid pk, from_kind text, from_id text, to_kind text, to_id text, link_type text)`

### -- Coverage & Analysis

`coverage_runs(id uuid pk, document_id uuid fk, score numeric, gaps jsonb, created_at)`
`analysis_runs(id uuid pk, analyzer_id text, document_id uuid fk, started_at, finished_at, score numeric, grade text, metrics jsonb, issues jsonb, status text)`

### -- Knowledge Graph (MVP)

`kg_nodes(id text pk, label text, props jsonb)`
`kg_edges(id bigserial pk, src text fk, dst text fk, type text, props jsonb)`

### -- Configuration (team overrides + org defaults)

`config_blueprints, config_interview_rules, config_artifact_classifiers, config_import_mappings, config_publishing_defaults, config_traceability_policies, config_search_facets, config_analysis_policy, config_changes (audit).`

## 9) Core APIs (MVP, abridged)

### Documents:

* `GET /documents/{id}`
* `GET /documents/{id}/status`
* `PUT /documents/{id}`
* `POST /documents/{id}/regenerate`
* `POST /documents/{id}/acknowledge-dirty`

### Blocks:

* `GET /blocks/{block_id}`
* `PATCH /blocks/{block_id}`

### Ingest:

* `POST /artifacts/upload`
* `GET /artifacts/{id}`

### Events:

* `POST /events/artifact` (create/update/delete)
* `POST /events/interview`

### Coverage & Interviews:

* `POST /coverage/{document_id}/evaluate`
* `POST /interviews`

### Diagrams:

* `POST /diagrams/render` ({engine, source, format} → {hash, bytes})

### Publish (Confluence):

* `POST /publish/{document_id}` ({allowPublishWhenDirty, spaceKey, parentId, ...})

### Config:

* `GET /config/effective?team=ENG` (ETag)
* `CRUD per config table`
* `optional draft→publish`

### Bulk Import:

* `POST /bulk/fs-headers/import` (dry-run)
* `POST /bulk/fs-headers/commit`

### Search:

* `GET /search?q=&filters=&limit=` (hybrid)
* `entity-specific list endpoints`

## 10) Key Workflows

### 10.1 Ingest

User drops files → artifacts created.
Convert → Classify → Enrich → Index → mark related docs DIRTY (Tier-1).
Optional mapping wizard for CSV/XLSX to requirements block.

### 10.2 Generate FS

User requests FS → blueprint instantiated.
Coverage run: if below “ready”, generate interview.
After answers, generate starter doc (sections + blocks) → edit.

### 10.3 Regenerate

When DIRTY, user clicks Review & Regenerate (MVP: whole doc).
Phase 2: diffs/patches per section/block; locked sections preserved.

### 10.4 Publish

Expand Markdown; render block HTML tables and diagram images; attach assets; POST/PUT page with PAT.
Gate on dirty/analysis policy unless overridden; record pageId, version.

### 10.5 Config Update

Admin edits team config in UI → validate → save → invalidate cache → mark team’s docs DIRTY (reason: config_changed).

### 10.6 Diagrams

Insert/edit diagram block → preview via Kroki → on save, cache render, mark doc DIRTY.

## 11) UI Overview (MUI)

* Project Home: artifacts list, coverage, analysis grade, publish status, DIRTY banner.
* Document Editor: left nav (sections), narrative editor, inline grids for blocks, diagram editor, live preview.
* Publish Dialog: Confluence target (space/parent/title), options (minor edit, only-if-changed), analysis/dirty warnings.
* Ingest Page: dropzone cards with pipeline status, preview drawer.
* Search: hybrid results + facets; saved filters.
* Config Admin: tabs for each config table; effective config drawer; validation errors.
* Theme: Material UI with light theme, rounded corners, primary #2E5AAC, secondary #00A3BF.

## 12) Security / Compliance

* PAT stored in secret manager; rotated regularly.
* Input sanitization (Markdown/HTML), SVG sanitization, attachment size/type limits.
* Audit in config_changes + publish logs.
* PII/secret scan optional on ingest; tag confidentiality.

## 13) Performance & Scalability

* Async workers for ingest/analysis/publish.
* Caching: config (ETag), diagram renders (hash), search facets.
* Indexes: documents(project_id,is_dirty), timestamps for sorting, pgvector on chunks.
* Idempotency: publish content hash, bulk import fingerprints.

## 14) Risks & Mitigations

* Confluence rendering quirks: Test Storage Format tables/attachments; keep md2cf & direct REST adapters.
* Table editing fragility: Users never hand-edit table HTML; blocks render tables deterministically.
* Over-invalidation: Tier-1 may flag too often; Tier-2 planned soon (dependency list + similarity).
* Diagram macro availability: Default to attachments; enable macro mode when verified.
* PDF/table extraction quality: Provide review UI; allow CSV remap/import to structured blocks.

## 15) Open Questions

* Default vector store entirely in SQLite (pgvector) or external (Pinecone/Weaviate) for >1M chunks?
* Granularity of locked sections by default (e.g., title/metadata)?
* Which analyzer(s) constitute fs_quality_v1 metrics (clarity, duplication, ambiguity, NFR coverage)?
* Code/test integrations: initial repos/tooling to target for IMPLEMENTS/VERIFIES links?

## 16) Milestones (suggested)

* M1 (MVP Core): Hybrid editor (split), ingest pipeline, blocks (requirements/steps/diagram), Tier-1 dirty, coverage/interview (basic), Confluence publish (attachments), config in DB + admin UI, search (BM25+vector), bulk FS Header import.
* M2 (Polish): Section-level regeneration with diffs, Lexical consolidated editor, KG visualizations, FS analysis integration, dependency-aware invalidation, macro publishing option, CSV mapping wizards, advanced faceting & saved searches.

## 17) Schemas & Payloads (Appendix)

### A) Block Schemas

#### requirements_v1

```json
{
  "columns": [
    {"key":"id","name":"ID","type":"text","readOnly":true},
    {"key":"text","name":"Requirement","type":"multiline"},
    {"key":"priority","name":"Priority","type":"enum","options":["MUST","SHOULD","COULD"]},
    {"key":"status","name":"Status","type":"enum","options":["Proposed","Approved","Deferred"]},
    {"key":"links","name":"Trace Links","type":"array"}
  ],
  "rows": [
    {"id":"REQ-001","text":"Split order by warehouse…","priority":"MUST","status":"Proposed","links":["UC-01"]}
  ],
  "renderHints": {"showRowIds": true}
}
```

#### fs_table_v1

```json
{
  "columns": [
    {"key":"step","name":"Step","type":"text"},
    {"key":"pre","name":"Preconditions","type":"multiline"},
    {"key":"action","name":"Action","type":"multiline"},
    {"key":"expected","name":"Expected Result","type":"multiline"},
    {"key":"notes","name":"Notes","type":"multiline"}
  ],
  "rows": [
    {"step":"1","pre":"Order with 2 warehouses","action":"Click 'Split'","expected":"Two child orders created","notes":""}
  ]
}
```

#### diagram_v1

```json
{
  "engine": "mermaid",
  "title": "Order split flow",
  "alt": "Flow of order split by warehouse",
  "source": "flowchart TD; A-->B",
  "render": { "format": "svg" },
  "publish": { "mode": "attachment", "macroEngine": "mermaid" }
}
```

### B) Publish Body (Storage Format snippet for attachment)

```xml
<ac:image ac:alt="Flow of order split by warehouse">
  <ri:attachment ri:filename="diag-ship-split.8f2a.svg"/>
</ac:image>
```

### C) Dirty Event (Tier-1)

```json
{
  "project_id": "P-42",
  "event_type": "artifact_updated",
  "entity_id": "A-20250824-0032",
  "at": "2025-08-24T13:05:00Z"
}
```

### D) Analyzer Result

```json
{
  "score": 0.78,
  "grade": "B",
  "metrics": {"nfr_coverage":0.6,"duplication":0.1,"ambiguous_terms":0.05},
  "issues": [{"sectionId":"requirements","severity":"warn","message":"Add non-functional constraints"}]
}

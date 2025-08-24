# PRD Addendum A — Editing UX (MVP: Split Editors)

## 1) Scope & Decision
**Decision:** For the MVP, we will ship **Model 1 (split editors)**:

*   **Narrative** sections are edited with a **Markdown editor** (or Lexical with Markdown import/export).
*   **Structured blocks** (e.g., `requirements_v1`, `fs_table_v1`, `diagram_v1`) are edited with purpose-built UIs (e.g., **Tabulator** grids, Diagram editor).
*   The **document view interleaves** these editors in the order they appear in Markdown, replacing `block-ref` placeholders with inline block editors or read-only renderers depending on mode.

**Rationale:** This is fastest to implement, lowest risk, and preserves robustness for tabular data without requiring a complex one-editor experience.

## 2) Page Layout (React + MUI)
**Component composition**
```
<DocumentPage>
  <HeaderBar>
    title • status chips (DIRTY/Published/Analysis) • actions (Regenerate/Publish)
  </HeaderBar>
  <DocShell>
    <LeftNav sections/> // anchors to each narrative + block section
    <MainPane>
      <DirtyBanner/>
      <SectionRenderer docAst sectionsMeta> // For each node in AST:
        - Narrative: <MarkdownEditor/> + <PreviewToggle/>
        - BlockRef(type=requirements_v1): <RequirementsGrid/>
        - BlockRef(type=fs_table_v1): <StepsGrid/>
        - BlockRef(type=diagram_v1): <DiagramEditor/>
      </SectionRenderer>
    </MainPane>
    <RightPanel>
      context drawer (artifacts, interview prompts, diff/validation)
    </RightPanel>
  </DocShell>
</DocumentPage>
```

**UI affordances**

*   Inline editor chrome for each block (Edit / View / Fullscreen; “+ Add row”; column chooser).
*   Section toolbars (per narrative): “Enhance”, “Summarize”, “Insert block-ref…”.
*   Autosave with debounce (1.5–2.0s) and optimistic UI; unsaved indicator dot on section headers.
*   A11y: focus outlines, ARIA labels, keyboard navigation in grids, escape to cancel edits.

## 3) Editor Behaviors
### 3.1 Narrative Editor

**Data:** `documents.body_markdown` (string).

**Operations:**

*   `PUT /documents/{id}` with `{ body_markdown, if_match: etag }`.
*   On save success: update ETag / updated_at; mark document DIRTY (reason: manual_edit), then recompute coverage (debounced).
*   **Preview:** `markdown-it` with `html: true` (sanitized). Unknown HTML removed; custom `block-ref` nodes are never typed by users (inserted via action).

### 3.2 Block Editors

**RequirementsGrid (`requirements_v1`):**

*   **Data:** `GET /blocks/{block_id}` → `{ payload: { columns[], rows[] } }`.
*   **Save:** `PATCH /blocks/{block_id}` with changed rows/columns (partial).
*   **Editing:** inline cells, validation (required, enums, unique id), bulk paste, row reordering.
*   **Diff hints (Phase 2):** color-coded changes vs last generation.

**StepsGrid (`fs_table_v1`):** similar pattern; supports multiline cells and row templates.

**DiagramEditor (`diagram_v1`):**

*   **Fields:** `{ engine, source, render.format, publish.mode }`.
*   **Preview:** `POST /diagrams/render` → SVG/PNG; cached by hash.
*   **Save:** `PATCH /blocks/{block_id}`; mark DIRTY.

**Common behaviors**

*   Optimistic updates with rollback on error.
*   ETag/If-Match for concurrency (backend returns 409 on stale If-Match).
*   On save: emit event → mark DIRTY (Tier-1) → schedule coverage recompute.

## 4) Rendering Pipeline (Client)

*   Parse Markdown → AST (`remark`/`markdown-it`).
*   Replace code nodes with `lang block-ref`:
*   Render editor components in Edit mode.
*   Render HTML (table/image) in View/Preview/Export mode (client or server render).
*   For narrative nodes: show Markdown editor + preview toggle.

## 5) Error & Edge Cases

*   **Missing block referenced by `block-ref`:** show inline error card (“Block not found”) with action to create placeholder block from schema.
*   **Validation failure in grids:** prevent save; annotate offending cells.
*   **Concurrent edits:** return 409 with latest ETag; show “This section changed elsewhere” banner; offer “Reload/Force Save” (merge is Phase 2).
*   **Large blocks:** virtualized rows, lazy-load beyond viewport.

## 6) Acceptance Criteria

*   Editing narrative updates `body_markdown`, persists within 250ms after debounce, and sets DIRTY.
*   Editing any block cell updates server successfully, re-renders inline, and sets DIRTY.
*   Switching between Edit/View does not lose unsaved changes.
*   Coverage re-evaluates within 2s of the last save (debounced) and updates score/gap chips.
*   Publish is gated when DIRTY unless override is explicitly checked.

## 7) Minimal API Contract (MVP)

### Narrative

*   `PUT /documents/{id}` → `200 { etag, updated_at }`

### Blocks

*   `GET /blocks/{block_id}` → `200 { id, type, payload }`
*   `PATCH /blocks/{block_id}` → `200 { updated_at }`

### Diagrams

*   `POST /diagrams/render` → `200 { hash, format, bytes(base64) }`

### Dirty

*   Evented via server on successful saves; visible at `GET /documents/{id}/status`.

## 8) Telemetry

`editor.save.ms` (by section/block), `grid.validation.fail.count`, `diagram.render.ms`, `dirty.flag.count`, `coverage.recompute.ms`.

Frontend breadcrumbs for crash diagnostics in editors.

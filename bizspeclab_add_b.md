# PRD Addendum B — AI Flow (Gap Analysis & Micro-Interviews)

## 1) Overview

We will implement a deterministic “Do we have enough context?” engine that:

*   Reads a Blueprint for the target doc type.
*   Computes a Coverage Score with a detailed gap list.
*   If below thresholds, generates targeted micro-interviews to close the gaps.
*   Merges answers directly into structured blocks (and optionally narrative), then recomputes coverage.

## 2) Data Structures

### 2.1 Blueprint (per doc_type)

```json
{
  "doc_type": "functional_spec",
  "sections": [
    {"id":"overview", "kind":"narrative", "required": true, "minChars": 600},
    {"id":"actors", "kind":"table", "required": true, "minRows": 3, "columns":["name","role","systems"]},
    {"id":"requirements", "kind":"requirements_v1", "required": true, "minRows": 12,
     "mustCover": ["happy_path","edge_cases","non_functional","error_states"]},
    {"id":"functional_steps", "kind":"fs_table_v1", "required": true, "minRows": 8},
    {"id":"data_fields", "kind":"table", "required": false, "minRows": 10},
    {"id":"open_questions", "kind":"narrative", "required": false}
  ],
  "traceability": {
    "req_to_step": {"minCoverage": 0.8},
    "req_to_artifact": {"minCoverage": 0.7}
  },
  "qualityChecks": [
    {"check":"has_actors_referenced_in_steps"},
    {"check":"has_negative_paths"},
    {"check":"latency_SLO_if_SLA_present"}
  ],
  "weights": { "sections": 0.6, "traceability": 0.3, "qualityChecks": 0.1 },
  "thresholds": { "ready": 0.75, "interview": 0.45 }
}
```

### 2.2 Coverage Result

```json
{
  "score": 0.68,
  "components": {
    "sections": 0.70, "traceability": 0.55, "quality": 0.80
  },
  "gaps": [
    {"key":"actors.missing_count", "need":2, "detail":["Carrier","Billing"]},
    {"key":"requirements.non_functional.missing", "need":1, "detail":["latency","observability"]},
    {"key":"trace.req_to_step.below_min", "value":0.48, "min":0.70}
  ],
  "recommendation": "interview"  // 'ready' | 'interview' | 'insufficient'
}
```

### 2.3 Interview

```json
{
  "id":"INT-123",
  "document_id":"DOC-1",
  "purpose":"Close blueprint gaps for functional_spec",
  "status":"open",
  "questions":[
    {
      "id":"Q1",
      "scope": {"block":"actors"},
      "text":"Who are the missing actors interacting with the system? We saw 'Warehouse' and 'Billing' references—please confirm and add 'Carrier' if applicable.",
      "type":"list"
    },
    {
      "id":"Q2",
      "scope": {"block":"requirements","columns":["priority","status"]},
      "text":"For requirements REQ-003, REQ-007, set 'priority' (MUST/SHOULD/COULD) and 'status' (Proposed/Approved/Deferred).",
      "type":"table_edit",
      "targets":["REQ-003","REQ-007"]
    }
  ]
}
```

## 3) Coverage Computation (Algorithm)

Inputs: document, blocks, artifacts, blueprint.

### Section coverage

*   For each `sections[i]`:
    *   If `kind == 'narrative'`: compute `chars = len(markdown_text_without_whitespace)`; check `minChars`.
    *   If `kind == 'table' | 'requirements_v1' | 'fs_table_v1'`: check block existence + `rows.length >= minRows`.
    *   For `mustCover` tags (requirements): scan `rows[].links/tags/category` or infer via classifier; count coverage.
*   Produce `section_score = (# satisfied weights) / (# required)` or a normalized scalar per section.

### Entity graph linkage

*   Extract actors/systems/dataentities from artifacts + doc.
*   Verify references appear across sections (e.g., actors mentioned in steps).
*   Reward cross-references, penalize missing ones.

### Traceability

*   Build evidence matrix:
    *   Requirement -> (derived_from) -> Artifact (match by semantic similarity or explicit links).
    *   Requirement -> (covered_by) -> Functional Step (match by keyword/similarity).
*   Compute coverage ratios; compare to `traceability.minCoverage` thresholds.

### Quality checks

*   Apply each check as a boolean or scalar (e.g., has negative paths present).
*   Aggregate to a normalized `quality_score`.

### Compose score

`score = 0.6 * sections_score + 0.3 * traceability_score + 0.1 * quality_score`

Determine recommendation:

*   `score >= thresholds.ready` → `ready`
*   `thresholds.interview ≤ score < ready` → `interview`
*   else → `insufficient`

### Gap list

*   Emit machine-actionable gaps with key, detail, need/value/min, and a suggested interview rule id.

## 4) Interview Generation (Deterministic, Targeted)

Rule source: `config_interview_rules` for the team/org.

Process:

*   For each gap, select the highest priority matching rule.
*   Expand the `question_template` with concrete missing items (actors, requirements IDs, metrics).
*   Choose UI control:
    *   `list` (additions), `enum` (priority/status), `table_edit` (row-wise edits), `branching` (multi-select → follow-ups).
*   Create Interview with `questions[]` (scoped to blocks/columns/row IDs where possible).
*   Persist answers:
    *   For table edits, apply patches directly to block JSON.
    *   For narrative additions, append a short paragraph under the target section (tag with `<!-- ai:interview QID -->` comment).
*   Recompute coverage immediately and update banner/score.

### Examples of templates

*   **Missing actors:**
    “We saw Warehouse & Billing, but Carrier may be involved. List all external systems/actors that initiate or receive events.”
*   **Missing non-functional requirements:**
    “Add performance (95th percentile latency), security (authn/authz, data handling), and observability (metrics/tracing) constraints relevant to the order split.”
*   **Low traceability req_to_step:**
    “Map each of REQ-010..REQ-014 to at least one step (step number or title). Add new steps if needed.”

## 5) API Contracts

### Coverage

`POST /coverage/{document_id}/evaluate`

*   Req: `{ detail: true }`
*   Res: `{ score, components, gaps[], recommendation }`

### Interview creation

`POST /interviews`

*   Req: `{ document_id, gaps[] }`
*   Res: `{ id, questions[] }`

### Answer submission

`POST /interviews/{id}/answers`

*   Req: `{ answers: [ { question_id, value|patch } ] }`
*   Side-effect: merges into blocks/narrative; returns updated coverage
*   Res: `{ merged:true, coverage:{ score, gaps, recommendation } }`

## 6) Merging Strategy

### Requirements block

Patch columns directly:

```json
{ "op":"update_rows", "rows":[{"id":"REQ-003","priority":"MUST","status":"Proposed"}] }
```

### Actors table

Add rows:

```json
{ "op":"add_rows", "rows":[{"name":"Carrier","role":"External API","systems":"UPS,FedEx"}] }
```

### Narrative

Append paragraph with attribution:

```html
<!-- ai:interview Q2 -->
**Non-Functional Constraints.** The service must complete splits within 250ms p95; audit logs PII-safe; expose metrics: split_latency, split_failures.
```

### Post-merge

Recompute coverage; if `score >= ready`, lift the interview to completed; else loop with new gaps.

## 7) State Machine (Interview Lifecycle)

```
   [no_interview]
        |
        v         (score<thresholds.ready)
    [pending] <-------------------------------.
      |   \                                    \
      |    \ answers merged                     \ recompute
      |     v                                   \
      |   [in_progress] ----> [completed]  -----'  (score>=ready)
      |                 (exit if user cancels)
      v
   [cancelled]
```

## 8) Guardrails & Quality

*   **Determinism first:** rules select templates; LLM used to rephrase for clarity and propose defaults, not to invent scope.
*   **Logging:** store gaps → questions → answers → patches for audit.
*   **Safety:** do not auto-publish based on interviews; always require user review before publish.

## 9) Acceptance Criteria

*   Coverage evaluation produces stable scores for the same inputs.
*   Given a blueprint with `minRows` unmet, the engine produces at least one actionable interview question per unmet section.
*   Submitting answers updates the correct block rows/columns and improves coverage when logically complete.
*   The loop continues until `score >= ready` or the user aborts.
*   All changes set the document DIRTY; regeneration clears it after content refresh (MVP: whole document).

## 10) Pseudocode (Server)

```python
def evaluate_coverage(doc_id: str) -> CoverageResult:
    bp = config.get_blueprint(doc_type="functional_spec", team=doc.team_id)
    doc, blocks, artifacts = load_material(doc_id)

    sec_score, sec_gaps = score_sections(bp.sections, doc, blocks)
    trace_score, trace_gaps = score_trace(bp.traceability, blocks, artifacts)
    qual_score, qual_gaps = run_quality_checks(bp.qualityChecks, doc, blocks)

    score = (bp.weights.sections * sec_score +
             bp.weights.traceability * trace_score +
             bp.weights.qualityChecks * qual_score)

    gaps = sec_gaps + trace_gaps + qual_gaps
    if score >= bp.thresholds.ready: rec = "ready"
    elif score >= bp.thresholds.interview: rec = "interview"
    else: rec = "insufficient"

    return CoverageResult(score, {"sections":sec_score,"traceability":trace_score,"quality":qual_score}, gaps, rec)


def generate_interview(doc_id: str, gaps: list[Gap]) -> Interview:
    rules = config.get_interview_rules(doc_type="functional_spec", team=doc.team_id)
    questions = []
    for g in prioritize(gaps):
        rule = select_rule(rules, g)
        if not rule: continue
        text = fill_template(rule.question_template, g.detail)
        scope = infer_scope_from_gap(g)
        questions.append(Question(id=ulid(), scope=scope, text=text, type=pick_control(scope, g)))
    return Interview(id=ulid(), document_id=doc_id, status="open", questions=questions)


def merge_answers(interview_id: str, answers: list[Answer]) -> CoverageResult:
    for a in answers:
        if a.scope.block == "requirements":
            apply_requirements_patch(a)
        elif a.scope.block == "actors":
            add_actor_rows(a)
        elif a.scope.block == "overview":
            append_narrative(a)
        # ... other scopes
    mark_dirty(document_id_from(interview_id), reason={"type":"interview_answered"})
    return evaluate_coverage(document_id_from(interview_id))
```

## 11) Telemetry

*   `coverage.evaluate.ms`, `coverage.score.value`, `coverage.gaps.count`
*   `interview.generated.count`, `interview.answer.merge.ms`, `interview.loops.count`
*   Uplift metric: `coverage.delta.after_interview`

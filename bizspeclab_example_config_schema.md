```sql

-- Teams (tenancy + scoping)
CREATE TABLE teams (
  id uuid PRIMARY KEY,
  key text UNIQUE NOT NULL,        -- e.g., 'ENG'
  name text NOT NULL
);

-- 1) Document Blueprints
CREATE TABLE config_blueprints (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  doc_type text NOT NULL,          -- 'functional_spec'|'prd'|...
  section_id text NOT NULL,        -- stable id (e.g., 'requirements')
  kind text NOT NULL,              -- 'narrative'|'requirements_v1'|'fs_table_v1'|...
  required boolean NOT NULL DEFAULT true,
  min_rows int NOT NULL DEFAULT 0,
  min_chars int NOT NULL DEFAULT 0,
  must_cover text[] NOT NULL DEFAULT '{}',
  notes text NULL,
  UNIQUE(team_id, doc_type, section_id)
);

-- 2) Interview Rules
CREATE TABLE config_interview_rules (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  doc_type text NOT NULL,
  gap_key text NOT NULL,
  priority int NOT NULL,
  question_template text NOT NULL,     -- may contain {placeholders}
  target_block text NULL,              -- section_id or block type
  autofill_field jsonb NULL,
  UNIQUE(team_id, doc_type, gap_key, priority)
);

-- 3) Artifact Classifiers (ingest hints/overrides)
CREATE TABLE config_artifact_classifiers (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  mime_regex text NULL,
  filename_regex text NULL,
  force_type text NULL,                -- 'fs_header'|'bpmn'|'user_story'|...
  confidence_boost numeric NOT NULL DEFAULT 0.0
);

-- 4) Auto-Import Mappings (CSV/XLSX → structured blocks)
CREATE TABLE config_import_mappings (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  handler_id text NOT NULL,            -- stable id (e.g., 'reqs_csv_v1')
  source_type text NOT NULL,           -- 'csv'|'xlsx'
  target_block text NOT NULL,          -- 'requirements_v1'|'fs_table_v1'|...
  column_map jsonb NOT NULL,           -- {"id":"REQ ID","text":"Requirement",...}
  defaults jsonb NOT NULL DEFAULT '{}',
  UNIQUE(team_id, handler_id)
);

-- 5) Publishing Defaults (Confluence prefs)
CREATE TABLE config_publishing_defaults (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  key text NOT NULL,                   -- 'space_key'|'parent_page_title'|...
  value text NOT NULL,
  UNIQUE(team_id, key)
);

-- 6) Traceability Policies
CREATE TABLE config_traceability_policies (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  rule text NOT NULL,                  -- 'req_to_step'|'req_to_artifact'|'req_to_test'
  from_kind text NOT NULL,             -- 'requirements'|...
  to_kind text NOT NULL,               -- 'functional_steps'|'artifacts'|'tests'
  min_coverage numeric NOT NULL,       -- 0..1
  UNIQUE(team_id, rule)
);

-- 7) Search Facets (optional)
CREATE TABLE config_search_facets (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  facet_id text NOT NULL,
  label text NOT NULL,
  entity text NOT NULL,                -- 'project'|'document'|'artifact'|'requirement'
  field text NOT NULL,                 -- props path, e.g., 'props.module'
  type text NOT NULL,                  -- 'enum'|'range'|'boolean'
  options jsonb NULL,
  UNIQUE(team_id, facet_id)
);

-- 8) FS Analysis Policy (prep for analyzer integration)
CREATE TABLE config_analysis_policy (
  id uuid PRIMARY KEY,
  team_id uuid NULL REFERENCES teams(id) ON DELETE CASCADE,
  analyzer_id text NOT NULL,           -- 'fs_quality_v1'
  min_grade text NOT NULL,             -- 'A'|'B'|'C'...
  warn_below boolean NOT NULL DEFAULT true,
  block_publish_below boolean NOT NULL DEFAULT false,
  UNIQUE(team_id, analyzer_id)
);

-- Governance: auditing + versioning
CREATE TABLE config_changes (
  id bigserial PRIMARY KEY,
  team_id uuid NULL,
  table_name text NOT NULL,
  row_key text NOT NULL,               -- natural key (doc_type+section_id, etc.)
  actor text NOT NULL,
  change_type text NOT NULL,           -- 'insert'|'update'|'delete'|'publish'
  before jsonb,
  after jsonb,
  created_at timestamptz NOT NULL DEFAULT now()
);
```
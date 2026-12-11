# Technical Dossier

Deep documentation per subsystem, grounded in actual source. Status tags:
**implemented** (real, wired, exercised), **partial** (real code, narrow
scope / known gaps), **unverified** (real code, never run against the real
external dependency), **planned** (named but not built).

---

## 1. Resume Parsing — `ResumeParser.py`, `resume_text_utils.py` — implemented

Jupyter-converted top-to-bottom script. `extract_text_from_pdf()` (PyPDF2)
pulls raw text. `summarize_pdf()` runs the real pipeline:

1. Extract text + contact details (`resume_text_utils.extract_contact_details`:
   regex email / Indian-format phone / LinkedIn URL).
2. `embed_and_index_resume_text()` chunks (by resume section headers) and
   embeds the **entire** resume, persisting every chunk to the shared vector
   index — so later search stays complete even though scoring only reads
   top-K chunks.
3. `rank_by_relevance()` cosine-ranks those chunks against the JD embedding
   using `retrieval.top_k` / `retrieval.similarity_threshold` from
   `rag_config.get_runtime_config()`.
4. **Insufficient-evidence fallback**: if zero chunks clear the threshold,
   returns a filename-based stub (`"JD Match": "0%"`) — never calls the LLM.
5. Otherwise, each selected chunk goes through the `resume_chunk_summarization`
   prompt (`llm_utils.cached_call_with_retry` + `get_chat_llm`), then all
   chunk summaries are merged via `resume_merge_structured_extraction`
   (forces `response_format: json_object`) into one structured record: Name,
   JD Match, Missing Keywords, Top Matching Keywords, Profile Summary,
   Projects, Certifications, Resume Strength Score (0-10), Candidate Type
   (Junior/Mid-Level/Senior), Employment Gaps Detected (bool), etc.
6. `json.loads()` on the result; on `JSONDecodeError`, falls back to
   `{"Name": extract_name_from_filename(...)}` only — a real silent-data-loss
   edge case.
7. Name-fallback logic (`is_placeholder_name`) catches empty/"candidate"/`<`-
   prefixed/placeholder names (the placeholder set — `"not provided"`, `"n/a"`,
   `"unknown"`, etc. — was derived from real observed LLM outputs in
   `logs/llm_response_cache.json`, fixing a prior bug that only caught 3 cases).

Both resume-chunk text and JD text are sanitized via
`rag_config.sanitize_for_prompt()` before interpolation. After scoring, the
record is dual-written: CSV append (`Resume_Parsed_CSVs/resume_summary.csv`)
and `repositories.upsert_candidate()` into context-lake (wrapped in its own
try/except so a storage failure never blocks the CSV write), merged with
`compute_realtime_tier()`. One `observability.trace_stage()` span per
pipeline stage (document_extraction, retrieval_ranking,
output_parsing_validation, persistence), one trace_id per resume.

Needs `OPENAI_API_KEY` (or Azure OpenAI equivalent) or the script raises at
import — no local-model fallback for the scoring LLM (only embeddings have
an Ollama fallback).

**Design decision**: file-move to `ParsedReadyForQuestions/` is guarded with
try/except — a documented real bug fix, since a single file-move failure
(e.g. concurrent run) used to crash the whole batch loop.

**Limitation**: `function_app.py`'s blob trigger reprocesses the *entire*
input folder per trigger event, not just the triggering file — concurrent
uploads can duplicate CSV rows (documented, unfixed).

### Document verification (separate, parallel subsystem) — partial/unverified
`document_intelligence_client.py` → real Azure AI Document Intelligence SDK
if endpoint+key configured, else `local_document_intelligence.py` (PyPDF2 +
regex label:value parser, OCR fallback via pytesseract/pdf2image if text
layer absent). **The Azure path is explicitly documented as untested — no
resource ever provisioned**; validated only via SDK signature inspection.
`document_verification.py` (pure, dependency-free): `fields_match()`,
`cross_check_document()`, `confidence_flags()` — explicitly a consistency/
confidence proxy, **not** a forgery detector. Not called from the main
resume-ingest pipeline; backs a separate, conceptually-wired-but-not-traced
"candidate self-service document verification" feature.

---

## 2. Resume Scoring — `resume_scoring.py`, `ResumeMEtrics.py`, `ai_evaluation.py` — implemented (narrow slice for ai_evaluation)

`resume_scoring.py` is a set of pure functions consuming `config/scoring_config.json`:

- `skill_score`: `+1.0` per matched keyword, `-0.5` per missing keyword.
- `project_score`: `5 × count(high-relevance projects)`.
- `certificate_score`: `len(certificates)`.
- `experience_score`: tiered by years vs. thresholds `[3,7]` → scores `[1,2.5,4]`.
- `semantic_match_score`: best-chunk cosine similarity (via
  `vector_store.cosine_scores`) scaled ×10, clamped ≥0; `None` if no JD
  vector / resume not indexed → falls back to `jd_match_score`.
- `candidate_type_score`, `culture_score`, `effort_score`: lookup tables.
- `penalty_score`: `-5` if employment gaps detected, `-0.5` × red flags,
  `-0.1` × potential concerns.
- `classify_candidate`: 3-tier recommendation (Fast-Track / To Be Considered
  / Rejected) by rank-index cutoff.

**Weighted formula** (`config/scoring_config.json`, sums to 1.00): JD Match
0.135, Semantic Match 0.10, Experience 0.09, Candidate Type 0.09, Project
0.18, Skill 0.18, Certificate 0.045, Contribute 0.045, Soft Skill 0.045,
Industry Penalty 0.018, Cultural Fit 0.027, Effort 0.027, Penalty 0.018.
(Comment: weights were rescaled ×0.9 when Semantic Match was added at 0.10,
to keep the sum at 1.00.)

**Documented risk**: every `ast.literal_eval` of an LLM-produced field (e.g.
Projects, Top Matching Keywords) is wrapped in a bare
`except Exception: return 0` — a malformed LLM field silently zeroes a
sub-score with no visible error.

`ResumeMEtrics.py` is the **batch, relative-rank** scorer: needs the whole
candidate pool to normalize (pool-wide min/max), used for the
historical/CSV ranking pipeline — distinct from `realtime_tiering.py`'s
single-candidate absolute-threshold tiering used in the live blob-triggered
path. These two were deliberately never unified (re-ranking the whole pool
per submission was judged too large a blast radius).

`ai_evaluation.py` (F-21, explicitly a minimal slice):
`validate_structured_extraction()` is a deterministic rule-based validator
against the exact contract `rag_config.DEFAULT_MERGE_EXTRACTION_TEMPLATE`
defines (numeric ranges, enum membership, regex-shaped percentage strings) —
targets exactly the silent-failure risk above. `run_structured_output_gate()`
runs it against real Cosmos candidate records. `build_match_quality_judge_prompt()`
is a second LLM-as-judge check reusing `rag_evaluation.parse_judge_response`
directly (not duplicated) to score whether stated JD Match % is consistent
with the extracted profile. Dashboards, scheduled runs, multi-model
regression, fairness evaluation are explicitly deferred.

---

## 3. context-lake (storage) — implemented, architecturally inverted

**Local disk is primary and authoritative; Cosmos/Blob are best-effort async
backups.** This replaced an earlier Cosmos-primary design after an Azure
outage blocked login and the whole candidate pipeline.

- `client.py`: `COSMOS_CONTAINERS` registry (~25 containers: candidates,
  interview_transcripts, scoring_history, audit_log, pipeline_config,
  bulk_decisions, users, roles, pages, page_access_policies, ai_trace_spans,
  rag_configurations/history/prompt_versions, comms_configurations,
  tokenomics_config, model_routing_config, candidate_feedback, jds/
  jd_audit_log, observability_snapshots, ...). `get_container()` always
  returns a `local_json_store.ReplicatedContainer` — nothing talks to the
  raw Cosmos SDK object directly, by design.
- `local_json_store.ReplicatedContainer`: every read/write hits
  `data/local_store/<container>.json` (atomic write via `.tmp` + `replace()`),
  synchronous. Writes mirror to Cosmos on a daemon thread, 10s timeout,
  fire-and-forget (`_backup_write_async`) — any Cosmos failure is swallowed.
  First-ever access to an empty local file triggers one best-effort,
  time-boxed Cosmos pull-down (`_ensure_seeded`) so pre-existing Cosmos data
  isn't lost on migration.
- `_run_query()`: a hand-rolled interpreter for the exact Cosmos-SQL subset
  `repositories.py` issues (`WHERE c.field = @param`, `ARRAY_CONTAINS`,
  `ORDER BY`, `TOP n`, `OFFSET/LIMIT`). Projections are ignored (full doc
  always returned — callers already tolerate this).
- `local_blob_store.py`: same local-primary pattern for file blobs
  (`data/local_blobs/<container>/<path>`), mimicking `azure-storage-blob`'s
  SDK surface just enough for this repo's call sites.
- `candidate_id.py`: `candidate_id_for(resume_name)` = deterministic
  `uuid.uuid5` — guarantees the same filename always maps to the same
  document id regardless of which code path writes it first.
- `repositories.py` (~1660 lines): CRUD over every container. Patterns:
  delete-if-absent = no-op success (supports erasure semantics);
  `find_bulk_decisions_referencing_candidate` is read-only by design (a
  bulk-decision's candidate list is shared across many real candidates — an
  honestly-documented erasure limitation); draft→activate→history lifecycle
  repeated across rag_configurations/tokenomics_config/comms_configurations/
  interview_bot_configurations; `sync_pages()`/`ensure_default_roles()`
  reconcile code-defined catalogs into Cosmos with deny-by-default for new pages.
- `migrate_from_csv.py`: one-time backfill from CSVs/InterviewData JSONs;
  guesses `"<FolderName>_resume.pdf"` for interview-folder matching, with an
  admitted failure mode for double-underscore filenames. Has `--dry-run`.
- `bootstrap_iam.py`: seeds roles/pages/integration-instances/RAG prompts/
  comms templates, optionally demo personas, and the first real Admin
  account (password via `getpass`). **No default admin account exists**
  until this is run.

---

## 4. semantic-library (RAG retrieval) — implemented (local path); unverified (Azure path)

- `chunking.py`: `chunk_resume_text()` splits on ~25 known resume section
  headers (regex, longest-first, own-line match), prefixing each chunk with
  its header, stripping contact-noise lines, sub-chunking oversized sections.
  Falls back to naive `chunk_text()` (split on `". "`) if no headers found.
  Measured quality improvement: cosine similarity 0.39-0.49 → 0.55-0.60.
- `embeddings.py`: `embed_texts()` batches (100) via whichever provider
  `llm_utils.resolve_llm_provider()` picks (`text-embedding-3-small`,
  1536-dim). Wrapped in `observability.trace_stage("embedding_generation")`,
  records token usage + `model_pricing.estimate_embedding_cost()` (closing a
  real gap — langchain's `get_openai_callback()` doesn't cover embeddings).
- `vector_store.py`: `cosine_scores()` shared helper. `LocalVectorStore`
  (JSON file + in-memory numpy array, `argsort` top-k) — explicitly scoped
  as fine for hundreds of resumes, not a replacement for Azure AI Search at
  scale. `AzureAISearchVectorStore` implements the same interface against
  real Azure AI Search SDK calls — **marked not-yet-tested, no resource
  provisioned**; `ResumeParser.py` always uses `LocalVectorStore` in practice.
- `index_resume.py`: `embed_and_index_resume_text()` is ResumeParser.py's
  real per-resume incremental indexing call. `rank_by_relevance()` cosine-
  scores, drops below threshold, takes top_k, then **re-sorts back into
  original chunk order** (so summarization reads top-to-bottom, not by
  relevance rank).
- `build_index.py` / `search.py`: standalone CLIs for offline full-rebuild
  and ad-hoc search; `best_matching_resumes()` collapses to best-chunk-per-
  resume, explicitly called "a simple proxy pending real re-ranking."
- `index_schema.json`: target Azure AI Search index definitions (HNSW,
  cosine, 1536-dim) for the unused `AzureAISearchVectorStore` backend.

---

## 5. RAG Configuration / Evaluation — `rag_config.py`, `rag_evaluation.py`, `rag_preview.py` — implemented (minimal slice)

`rag_config.py`: admin-configurable layer over what used to be hardcoded
params. `DEFAULT_CONFIG`: `chunking.max_chars=1500`, `retrieval.top_k=5`,
`similarity_threshold=0.0`, generation models default `gpt-4o-mini`
(replacing a retired `gpt-3.5-turbo` default — matches the git history's
"Fix resume parsing: replace deprecated gpt-3.5-turbo default model" commit).
`VALID_RANGES` bounds every numeric knob. `sanitize_for_prompt()` is the
repo-wide prompt-injection defense (breakout-delimiter neutralization +
inline-flagged injection phrasing + best-effort observability event).
`chunking_changed()` flags the one setting (`max_chars`) that invalidates
existing embeddings, requiring explicit admin acknowledgement (no automatic
reindex). All reads fail-soft to defaults on any Cosmos error.

`rag_evaluation.py` (F-19, minimal slice): 4 hand-curated golden questions
with provenance verified by grep against the real committed index. Honestly
documents a real finding: `_NO_MATCH_SCORE_CEILING = 0.35` is exceeded by a
genuine non-match (0.483) while a genuine match scores below it (0.337) —
**the threshold was not tuned to hide this overlap**. Groundedness judge
(`parse_judge_response`, raises `GroundednessJudgeError` on malformed
output) is reused directly by `ai_evaluation.py`.

`rag_preview.py`: admin "try it live" backend. `get_source_status()`
distinguishes 4 states (configured/connected/indexed/retrievable).
`run_retrieval_preview()` runs a real embedding + real `LocalVectorStore.search()`.
`run_generation_preview()` makes genuine LLM calls, capped at 3 chunks to
bound admin-console cost/latency, returns citations per chunk.

---

## 6. Azure Integrations — `azure_integrations.py`, `az_cli.py`, `azure_readiness.py` — implemented, honestly scoped

`azure_integrations.py`: `ADAPTER_TYPES` registry (cosmos_db, blob_storage,
document_intelligence, azure_speech, key_vault, application_insights), each
with config schema + capabilities. **Real live health checks only for
cosmos_db/blob_storage** (cheap idempotent calls); Document
Intelligence/Speech get config-presence checks only — explicitly refuses to
spend billable quota just to populate a status page. Resource lifecycle
write/delete is explicitly not implemented anywhere (`resource_operations: []`).
`_categorize_error()` normalizes SDK exceptions into a shared vocabulary.

`az_cli.py`: shells real `az` CLI calls (`subprocess.run`, PATHEXT-aware).
Fails closed everywhere (no binary / timeout / parse error → "not
available," never raises). Never automates `az login`.

`azure_readiness.py`: composes the above into a 9-state readiness
vocabulary (NOT_INTEGRATED → READY/DEGRADED/UNKNOWN); invents no new
verification, purely classifies existing evidence.

`azure-functions/function_app.py`: blob-triggered function wired to
`api_blueprint.py`. **Module docstring states "NOT YET DEPLOYED OR TESTED"**
— reviewed against docs only.

`docs/AZURE_REAL_SERVICES_AUDIT.md` is the highest-trust Azure doc: a real,
self-correcting audit against a live-provisioned environment, documenting
real bugs found and fixed (misplaced route decorator crashing the Functions
host; `/admin/*` colliding with Azure's reserved host routes → renamed to
`/manage/*` across 74+73 call sites in backend and `apiClient.js`; Cosmos
composite-index gap).

---

## 7. LLM Infrastructure — `llm_utils.py`, `llm_cache.py`, `model_routing.py`, `model_pricing.py`, `tokenomics.py`, `realtime_tiering.py` — implemented

- `llm_utils.resolve_llm_provider()`: single source of truth — Ollama (if
  `OLLAMA_MODEL` set) > OpenAI (if `OPENAI_API_KEY` set) > Azure OpenAI (if
  endpoint+key+deployment all set) > none. `call_with_retry()` exponential
  backoff wraps `observability.record_llm_call()`.
- `llm_cache.py`: exact-match-only (no semantic similarity) local JSON cache
  (`logs/llm_response_cache.json`), SHA-256 key over (label, model, prompt,
  temperature, max_tokens, prompt_version). Applied only to
  `{resume_chunk_summarization, resume_merge_structured_extraction}` —
  deliberately excludes chatbots/judges. TTL 30 days, max 500 entries,
  oldest-first eviction. **Not distributed** — single-process file, flagged
  as a scale limitation.
- `model_routing.py`: a model **selection** mechanism, not a cost/latency-
  comparing routing engine — one provider path active at a time.
  `interview_bot_answer_scoring` label is registered but confirmed dead
  (interview_bot.py has no live call site).
- `model_pricing.py`: hand-maintained embedding pricing table; never guesses
  a price for an unlisted model. Chat-call cost comes from
  `langchain_community.callbacks.get_openai_callback()` (tagged
  `cost_source="langchain_openai_callback"` vs. `"documented_estimate"`).
- `tokenomics.py`: `compute_monthly_usage()` aggregates
  `logs/llm_observability.jsonl` scoped to the current UTC month; tracks
  unknown-cost/cache-hit counts explicitly (never folds unknown into $0).
- `realtime_tiering.py`: absolute-threshold tiering (cutoffs 7.0/4.5) for
  the live single-candidate blob path — deliberately different algorithm
  from `ResumeMEtrics.py`'s pool-relative batch ranking.

---

## 8. Observability — `observability.py`, `observability_snapshots.py` — implemented

`record_llm_call()` / `trace_stage()` use an OpenTelemetry-*shaped* schema
(trace_id/span_id/parent_span_id/correlation_id) without depending on the
real OTel SDK (justified: no running server process makes the SDK
unnecessarily heavy). Always writes local JSONL
(`logs/llm_observability.jsonl`, `logs/ai_traces.jsonl`) as a guaranteed
path; best-effort dual-writes to Cosmos (`ai_trace_spans` container) and
Application Insights, both wrapped so failures never break the LLM call
being observed. A real bug-and-fix is recorded in-code:
`configure_azure_monitor()` attached its logging handler to the root logger
but never raised the module loggers' effective level above the Python
default (WARNING), silently dropping INFO-level trace logs even after
"successful" SDK init — fixed by explicit `setLevel(logging.INFO)`.

---

## 9. Security & Compliance

### Auth — `auth.py` — implemented, fail-closed
bcrypt password hashing (fail-closed on malformed hash). JWT (PyJWT, HS256,
8h expiry) via `create_token`/`verify_token`; secret from
`secrets_loader.get_secret("JWT_SECRET")`, raises if unset. Deliberately
does **not** embed role_keys as a JWT claim — roles are re-read live every
request. `PERMISSIONS`/`DEFAULT_ROLES`: 12 code-defined roles (admin,
recruiter, interviewer, candidate, hiring_manager, recruitment_ops_manager,
hr_director, recruitment_administrator, ai_configuration_administrator,
azure_cloud_administrator, ai_operations_mlops, security_compliance_auditor).
`PAGES`/`effective_pages()`: code-defined route registry (app has no client
router), deny-by-default for new pages. **Enforcement point is real**:
`require_permission()` in `azure-functions/api_blueprint.py` calls
`verify_token()`/`effective_permissions()` on every protected endpoint.
Module docstring states that before this existed, nothing server-side
authenticated anyone — the frontend just had a role dropdown. Genuinely
fixed a real vulnerability.

### Fairness guard — `fairness_guard.py` — implemented, explicitly narrow
Static structural guard only — matches protected-category **field names**
(race, gender, age/DOB, religion, disability, marital/pregnancy, caste,
veteran status) via regex, never free-text values. Module docstring is
emphatic it must never be called bias mitigation or fairness certification.
Scoped to `resume_scoring.py` only; does not address 5 known proxy-bias
findings tracked separately (`docs/fde-process/05-bias-fairness-audit.md`).

### Chat guardrails — `chat_guardrails.py` — implemented
Backend-enforced authorization reusing the existing staff `candidates.read`
permission (the app has no authenticated candidate persona at all —
documented). Fixed 10-field allowlist; sanitizes every field and the user's
own question via `sanitize_for_prompt()` before interpolation (defends
against prompt injection via candidate-controlled resume text).

### Candidate erasure — `candidate_erasure.py` — implemented
Cosmos-scoped-only erasure across 4 containers; explicitly retains
`audit_log` (immutable trail, documented exception); surfaces
`OUT_OF_SCOPE_STORES` (Blob PDFs, semantic index, legacy CSVs, JSONL logs)
in every API response rather than silently omitting them. Mandatory
post-deletion re-query verification — never trusts the delete call's own
success report. Admin-only, requires `{"confirm": true}`.

### Secrets — `secrets_loader.py`, `secrets_registry.py` — implemented
Key Vault first (if `AZURE_KEY_VAULT_URL` set) else `.env`/env var.
Key Vault lookups run on a daemon thread with a 10s timeout so a hung
lookup can't block login/every request. `set_env_secret()` writes plaintext
to local `.env` — explicitly dev-only, Key Vault is the production path.

---

## 10. Interview / Voicebot (3 unwired implementations) — partial

- **`generate_questions.py`**: the grounded path (`build_grounded_questions_prompt`,
  reading already-extracted structured Cosmos profile, not raw PDF text) is
  the only one actually wired into the live API
  (`POST manage/interview-questions/generate`).
- **`interview_bot.py`**: standalone CLI, `input()`-based, builds its LLM
  client at import time — no live HTTP call site anywhere. Registered in
  `model_routing.py` but confirmed dead.
- **`voicebot/`** (Streamlit): `voice_bot.py` + `azure_speech_utils.py`
  (real Azure Speech SDK wrapper) + `video_recorder.py`. Azure Speech path
  explicitly **"UNTESTED AGAINST THE REAL AZURE SPEECH SERVICE"** — no
  resource provisioned, verified via `inspect.signature()` only. Known gap:
  `listen(save_path=...)` can't persist raw audio (SDK limitation), warns
  instead of silently dropping.
- **`slot_bot.py`**: Selenium-driven Jitsi meeting joiner + local
  Whisper (STT) + edge-tts (TTS) — a third, fully independent voice
  interview implementation, fragile by construction (hardcoded XPaths,
  UI-scraping), no tests, no API wiring.

None of the three talk to the live Azure Functions API or the React
frontend.

---

## 11. JD Lifecycle — `jd_manager.py` (legacy), `jd_management.py` (new) — implemented

`jd_manager.py`: original read-only scanner over `jd_folder/*.txt`.
`jd_management.py`: Cosmos-backed CRUD with enforced lifecycle
`draft → pending_approval → approved → published → archived` (+
`rejected → draft`), never trusting frontend-sent transitions
(`_TRANSITIONS` dict). `publish_jd()` is the **only bridge** between the two
modules — writes `jd_folder/{jd_id}.txt` so the legacy scanner/scoring
pipeline picks it up; draft/pending/rejected/archived JDs never touch that
folder. `archive_jd()` deletes the .txt file (stops future scoring
consideration, doesn't retroactively change past scores). Documented gap:
the UI doesn't yet enforce `jd_id`-scoped scoring targeting — scoring still
matches against "most-recently-modified JD" regardless of `jd_id`; also,
`GET /api/jds` 403s for the `candidate` role.

---

## 12. Communications — `comms_config.py`, `email_adapter.py`, `whatsapp_client.py` — implemented (email, WhatsApp); absent (SMS)

`comms_config.py`: `CHANNELS` registry — email supported, whatsapp
supported-but-can't-test-send (Meta template/24h-window rules), **SMS
absent (zero code)**. `email_adapter.py` unifies credential resolution for
two previously-independent raw-SMTP scripts, preferring `secrets_loader`
over legacy plaintext JSON. `whatsapp_client.py`: real Meta WhatsApp
Business Cloud API via `requests` (explicit deviation from an originally
planned Azure Logic Apps path, since Logic Apps couldn't be validated in
this environment) — genuinely wired into candidate-decision notifications.
Real E2E finding: the communications stage was blocked in a live run
because Name/Phone extraction left `Phone` empty, so WhatsApp send never
triggered.

---

## 13. Frontend — `frontend/src/` — implemented, matches backend 1:1

`App.jsx`: no client router (CDN-only build, no bundler). Nav items are
filtered by backend-issued page access (`GET /auth/me` returns a `pages`
array) — explicitly a navigation convenience, not a security boundary;
every data call independently re-checks permissions server-side.
`apiClient.js` (~600 lines): real HTTP client against
`azure-functions/api_blueprint.py`, Bearer-token auth, function `?code=`
param (skipped for anonymous-reachable paths like `/health`,
`/applications`). `mockApiClient.js` mirrors the same function signatures
for a mock mode — switching real/mock is a one-line config change. 23
components cover dashboard/pipeline/review-queue/JD-management/user-
management/RAG-config/comms-config/Azure observability & readiness/secrets
management/persona catalogue/page-access management.

---

## 14. CI/CD & Infra — partial

`.github/workflows/ci.yml`: installs root + `azure-functions/requirements.txt`
+ `requirements-test.txt`, syntax-checks (`compileall`), runs
`pytest --cov`. **Real pre-existing bug the workflow's own comment
documents**: CI previously only installed `requirements-test.txt`, so
`conftest.py`'s `import azure.functions as func` failed before any test
collected — meaning the suite had never actually run green in CI until
fixed. `infra/main.bicep`/`phase2.bicep` are sizeable (445/67 lines,
implying a real multi-resource template: Cosmos, Storage, Function App, Key
Vault, App Insights) but, given `function_app.py`'s "not yet deployed"
disclaimer, their relationship to actual deployed state should be verified
directly before claiming production parity.

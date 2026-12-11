# Knowledge Index — Project Knowledge Graph

Navigation hub for `knowledge_graph/`. Built for interview preparation on the
"Document-Driven AI Solutions For Talent Optimization" (CDPI) codebase.

## Files in this folder

| File | What it's for |
|---|---|
| `project_graph.json` | Machine-readable graph: nodes (components, requirements, decisions, limitations) + typed relationships. Use for programmatic queries or to jog memory on a specific component's status/importance/related interview topics. |
| `architecture.md` | Mermaid diagrams: system architecture + 2 end-to-end flows (resume upload→score→store, voicebot interview). Use to explain "how does data move through this system" in an interview. |
| `technical_dossier.md` | Deep dive per subsystem (resume parsing, scoring, context-lake, semantic-library/RAG, Azure integrations, voicebot/interview_bot, auth, frontend) with source file references and real algorithm details. |
| `technology_decisions.md` | Per-technology rationale: what/where/why/alternatives/trade-offs/operational implications, documented-vs-inferred. |
| `implementation_map.md` | File → class/function → responsibility table, organized by subsystem. Quick "where does X live" lookup. |
| `interview_bank.md` | Interview questions by component × 5 difficulty levels, grounded in real code, with follow-ups. |

## How this was built

Three parallel research passes read the actual source (not just docs): resume
parsing/scoring/context-lake/semantic-library/RAG; auth/Azure/LLM-infra/secrets/
observability/fairness; voicebot/interview-bot/JD-management/comms/frontend/
docs-ground-truth (`docs/fde/IMPLEMENTATION_STATUS.md`,
`docs/fde/DECISIONS_AND_BLOCKERS.md`, `docs/E2E_CANDIDATE_LIFECYCLE_REPORT.md`,
`docs/AZURE_REAL_SERVICES_AUDIT.md`). Each module's own docstrings were treated
as the highest-trust source for "implemented vs. planned" claims — this
repo's convention is unusually explicit about scope, limitations, and
untested paths, written directly into the code.

## Top 10 things to know before the interview

1. **Local-disk-primary, Azure-backup architecture.** `context-lake/` writes
   to local JSON files (`data/local_store/*.json`) synchronously and
   authoritatively; Cosmos DB/Blob Storage are fire-and-forget backups on a
   10s-timeout daemon thread. This was a deliberate architectural flip after
   an Azure outage blocked the whole app. The app runs fully without Azure.
2. **Every untrusted string hits `rag_config.sanitize_for_prompt()`** before
   LLM interpolation — resume text, JD text, chat questions, interview
   answers. It neutralizes `"""` breakout and flags injection phrasing inline
   (not silent stripping) plus logs a best-effort observability event. This
   is the one truly cross-cutting security control, applied consistently
   across resume parsing, chat guardrails, interview scoring, RAG eval.
3. **Scoring is a hand-tuned weighted sum**, not a learned model:
   `resume_scoring.py` computes ~13 sub-scores (JD match, semantic match,
   experience, skills, projects, culture fit, penalties...) combined via
   fixed weights in `config/scoring_config.json` (sums to 1.00). Every
   `ast.literal_eval` of an LLM-produced field is wrapped in a bare
   `except: return 0` — a documented silent-failure risk that `ai_evaluation.py`'s
   structured-output validator exists specifically to catch.
4. **Two parallel retrieval/ranking algorithms exist on purpose**: batch
   relative-percentile ranking (`ResumeMEtrics.py`, CSV-only, needs the whole
   pool) vs. real-time absolute-threshold tiering (`realtime_tiering.py`,
   wired into the live blob-triggered path, cutoffs 7.0/4.5). They were never
   unified — re-ranking the whole historical pool per new submission was
   judged too large a blast radius.
5. **Document Intelligence and Azure AI Search are designed but never
   exercised against real Azure resources** — both have explicit "UNTESTED"
   docstrings, no resource ever provisioned. `LocalVectorStore` (JSON +
   numpy cosine) is what's actually used in production; `AzureAISearchVectorStore`
   is a parallel, unused implementation of the same interface.
6. **Auth is real and fail-closed**: bcrypt + JWT (HS256), a code-defined
   12-role permission catalog (`auth.py`), enforced server-side on every
   request via `require_permission()` in `azure-functions/api_blueprint.py`.
   The frontend's page nav is a UX convenience only — tampering with it
   doesn't unlock any data, because every endpoint independently re-checks
   permissions.
7. **Real, self-correcting audit trail exists**: `docs/AZURE_REAL_SERVICES_AUDIT.md`
   documents actual bugs found running against live Azure (reserved
   `/admin/*` route prefix collision → renamed to `/manage/*` across 74+73
   call sites; Cosmos composite-index gap). Treat this doc as ground truth
   over the more aspirational Azure docs.
8. **Interview-bot / voicebot has 3 independent, never-unified implementations**:
   `interview_bot.py` (CLI, `input()`-based, never wired to any live
   endpoint), `voicebot/` (Streamlit + Azure Speech SDK, untested against
   real Azure Speech), and `slot_bot.py` (Selenium Jitsi-joiner + local
   Whisper/edge-tts). None of the three talk to the live Azure Functions API.
9. **RAG evaluation found and reported a real, unresolved problem**:
   genuine-match and genuine-non-match cosine similarity score ranges
   measurably overlap (match as low as 0.337 vs. non-match as high as
   0.483) — the threshold was deliberately *not* tuned to hide this finding.
   Good example of honest eval culture for a "tell me about a limitation you
   found" question.
10. **CI had a real hidden bug**: GitHub Actions only installed
    `requirements-test.txt`, so `conftest.py`'s `import azure.functions as func`
    failed before any test could collect — meaning the test suite had never
    actually run green in CI until that was fixed by also installing the
    root and `azure-functions/` requirements files.

## Quick subsystem → file map

- Resume ingestion: `ResumeParser.py`, `resume_text_utils.py`, `file_watcher.py`
- Scoring: `resume_scoring.py`, `ResumeMEtrics.py`, `ai_evaluation.py`, `config/scoring_config.json`
- RAG/semantic: `semantic-library/*`, `rag_config.py`, `rag_evaluation.py`, `rag_preview.py`
- Storage: `context-lake/*`
- Azure glue: `azure_integrations.py`, `az_cli.py`, `azure_readiness.py`, `azure_monitor_query.py`
- LLM infra: `llm_utils.py`, `llm_cache.py`, `model_routing.py`, `model_pricing.py`, `tokenomics.py`, `realtime_tiering.py`
- Security/compliance: `auth.py`, `fairness_guard.py`, `chat_guardrails.py`, `candidate_erasure.py`, `secrets_loader.py`, `secrets_registry.py`
- Interview flow: `interview_bot.py`, `generate_questions.py`, `question_watcher.py`, `slot_bot.py`, `voicebot/*`
- JD lifecycle: `jd_manager.py` (legacy scanner), `jd_management.py` (Cosmos CRUD)
- Comms: `comms_config.py`, `email_adapter.py`, `whatsapp_client.py`, `InviteSender/*`
- API: `azure-functions/api_blueprint.py`, `azure-functions/function_app.py`
- Frontend: `frontend/src/App.jsx`, `frontend/src/apiClient.js`, `frontend/src/components/*`

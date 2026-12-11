# Interview Question Bank

Grounded in real code. Each component has 5 levels: Fundamentals,
Implementation, Engineering Depth, Architecture/Scalability, Critical
Thinking/Trade-offs.

---

## 1. Resume Parsing Pipeline (`ResumeParser.py`)

**Fundamentals**
- Walk through what happens between a PDF landing in blob storage and a row
  appearing in `resume_summary.csv`.
- *Concepts*: RAG basics, PDF text extraction, structured LLM output.

**Implementation**
- How does `summarize_pdf()` decide whether to call the LLM at all? What's
  the "insufficient evidence" fallback and why does it exist?
- *Follow-up*: What happens if `json.loads()` on the merge-extraction result
  fails? Is that failure visible anywhere?
- *Concepts*: JSON-mode LLM calls, graceful degradation, silent failure modes.

**Engineering Depth**
- The code wraps context-lake writes in their own try/except separate from
  the CSV write. Why structure it that way instead of one try/except around
  the whole persistence step?
- *Follow-up*: Trace a single resume's `trace_id` through the 4
  `observability.trace_stage()` spans — what would you look for in the
  traces to diagnose "this resume got scored 0% incorrectly"?
- *Concepts*: partial-failure isolation, distributed tracing without a full
  tracing SDK.

**Architecture/Scalability**
- The blob trigger reprocesses the *entire* input folder on every trigger
  event. Why is that a race condition under concurrent uploads, and what
  would you change?
- *Concepts*: idempotency, trigger-scoped vs. folder-scoped processing,
  at-least-once delivery semantics.

**Critical Thinking/Trade-offs**
- Every `ast.literal_eval` of an LLM field is wrapped in a bare
  `except Exception: return 0`. What's the risk, and why might the team
  have accepted it instead of hard-failing? What does `ai_evaluation.py`
  do to mitigate it, and does that fully close the gap?
- *Concepts*: fail-soft vs. fail-closed design, LLM output reliability,
  compensating controls.

---

## 2. Scoring Formula (`resume_scoring.py`, `config/scoring_config.json`)

**Fundamentals**
- Is this a machine-learned scoring model or something else? What is it,
  concretely?

**Implementation**
- Name three of the ~13 sub-scores and their formulas. How is
  `semantic_match_score` different from `jd_match_score`, and when is one
  used over the other?

**Engineering Depth**
- The weights in `scoring_config.json` sum to 1.00 and were rescaled when
  `Semantic Match Score` (0.10) was added. Why does keeping the sum at 1.00
  matter here, given the formula is a simple weighted sum, not a
  probability model?

**Architecture/Scalability**
- `ResumeMEtrics.py` does pool-relative ranking; `realtime_tiering.py` does
  absolute-threshold tiering for single candidates. Why can't the
  pool-relative algorithm run in the real-time single-candidate path, and
  what would it take to unify them?
- *Concepts*: online vs. batch inference, normalization requiring a
  reference population.

**Critical Thinking/Trade-offs**
- If you had to defend this scoring formula to a fairness/compliance
  reviewer, what would you point to as evidence of rigor, and what would
  you flag as a known gap? (Reference `fairness_guard.py`'s explicit scope
  limits and the undecided fairness-measurement item in
  `docs/fde/DECISIONS_AND_BLOCKERS.md`.)

---

## 3. context-lake Storage Architecture

**Fundamentals**
- Is Cosmos DB the primary database in this app? Justify your answer from
  the code.

**Implementation**
- Describe `ReplicatedContainer`'s write path: what happens to the local
  file, and what happens to the Cosmos write, in what order and with what
  failure handling?

**Engineering Depth**
- `_ensure_seeded()` does a one-time, time-boxed pull from Cosmos on first
  access to an empty local container. What race condition could this create
  if two processes start up simultaneously against the same empty local
  store, and how would you detect it happened?

**Architecture/Scalability**
- This design assumes a single-process, single-disk deployment. What
  breaks if you scale to multiple Function App instances behind a load
  balancer, each with its own local disk?
- *Concepts*: local-first architecture limits, distributed consistency,
  the CAP-theorem trade-off being made here (favoring availability over a
  single consistent source of truth).

**Critical Thinking/Trade-offs**
- The team flipped from Cosmos-primary to local-primary after a real
  outage. What did they gain, what did they give up, and would you have
  made the same call for a production system with multiple users writing
  concurrently?

---

## 4. Semantic Library / RAG Retrieval

**Fundamentals**
- What's the difference between `chunk_text()` and `chunk_resume_text()`,
  and why does the resume-aware one exist?

**Implementation**
- Walk through `rank_by_relevance()`: how does it filter, rank, and then
  re-order results, and why re-order at the end instead of just returning
  rank order?

**Engineering Depth**
- The section-header chunking fix measurably improved cosine similarity
  from ~0.39-0.49 to ~0.55-0.60. How would you have measured that
  improvement, and what's the risk of over-fitting a chunking strategy to
  one eval set?

**Architecture/Scalability**
- `LocalVectorStore` is explicitly described as fine for "hundreds of
  resumes." What concretely breaks past that, and walk through what would
  change (and NOT change) if you swapped in `AzureAISearchVectorStore`
  today.

**Critical Thinking/Trade-offs**
- `rag_evaluation.py` found that genuine-match and genuine-non-match
  similarity scores overlap (0.337 match vs. 0.483 non-match), and the team
  explicitly chose not to move the threshold to hide this. What would you
  have done, and what does that choice say about the team's eval culture?

---

## 5. Prompt-Injection Defense (`rag_config.sanitize_for_prompt`)

**Fundamentals**
- What is prompt injection, and give a concrete example of how a malicious
  resume could attempt it against this system.

**Implementation**
- `sanitize_for_prompt()` doesn't silently strip flagged phrases — it wraps
  them inline as `[POTENTIAL INSTRUCTION -- TREATED AS DATA: ...]`. Why is
  that a better design than silent removal?

**Engineering Depth**
- Name every call site across the repo that applies this sanitizer before
  an LLM call. Is there any call site you'd worry was missed?

**Architecture/Scalability**
- This is a regex/heuristic-based defense, not a trained classifier. What
  are its blind spots, and how would you evaluate its false-negative rate
  at scale?

**Critical Thinking/Trade-offs**
- `chat_guardrails.py` sanitizes both the candidate record fields AND the
  user's own question before building the chat prompt. Why sanitize the
  staff user's own question — what threat model does that address?

---

## 6. Auth & RBAC (`auth.py`)

**Fundamentals**
- What was the security posture of this app *before* `auth.py` existed, per
  its own module docstring, and why does that matter?

**Implementation**
- Why does the JWT deliberately NOT embed role_keys as a claim? What's the
  trade-off against the alternative (embedding roles in the token)?

**Engineering Depth**
- Trace a request through `require_permission()` in `api_blueprint.py`:
  what are the exact failure modes (missing token, expired token, valid
  token but insufficient permission) and what HTTP status/behavior results
  from each?

**Architecture/Scalability**
- The frontend's page-access filtering in `App.jsx` is explicitly a UX
  convenience, not a security boundary. Prove that claim — what would
  happen if someone bypassed the frontend entirely and hit an endpoint
  directly with a candidate-role token?

**Critical Thinking/Trade-offs**
- 12 roles is a lot of granularity for what's likely a small team. What are
  the pros and cons of this level of RBAC granularity versus, say, 3-4
  broader roles?

---

## 7. LLM Infrastructure (routing, caching, cost tracking)

**Fundamentals**
- What does `model_routing.py` actually do — is it comparing providers for
  cost/latency at request time, or something simpler?

**Implementation**
- `llm_cache.py` caches only two labels. Why those two specifically, and
  why not chatbots or judges?

**Engineering Depth**
- The cache key is a SHA-256 hash over (label, model, prompt_text,
  temperature, max_tokens, prompt_version). What happens to cache
  correctness if `prompt_version` weren't included, given `rag_config.py`
  lets admins edit prompts live?

**Architecture/Scalability**
- The cache is a single JSON file, explicitly flagged as not distributed.
  What would break if this ran on multiple Function App instances
  concurrently writing to the same file, and how would you redesign it for
  multi-instance deployment?

**Critical Thinking/Trade-offs**
- `model_pricing.py` refuses to guess a price for an unlisted model rather
  than estimating one. Is that the right default, and what's the
  operational cost of that choice (e.g., when a new model is adopted)?

---

## 8. Azure Integration Honesty / Readiness Model

**Fundamentals**
- What are the 9 states in `azure_readiness.py`'s readiness vocabulary, and
  why is there no single boolean "is Azure connected"?

**Implementation**
- Why do Document Intelligence and Azure Speech only get a config-presence
  check instead of a real live health check like Cosmos/Blob do?

**Engineering Depth**
- Describe the real bug documented in `docs/AZURE_REAL_SERVICES_AUDIT.md`
  around the `/admin/*` route prefix. Why did Azure reject it, and what did
  fixing it actually involve across the codebase?

**Architecture/Scalability**
- `az_cli.py` shells out to the real `az` binary rather than using an SDK.
  What are the operational implications of that choice in a deployed
  Function App environment (where `az` CLI may not be installed)?

**Critical Thinking/Trade-offs**
- Several Azure services (Document Intelligence, Azure AI Search, Azure
  Speech) have real integration code that's never been run against a live
  resource. How would you prioritize which to validate first, and what
  would your validation plan look like given budget constraints
  (`docs/fde/DECISIONS_AND_BLOCKERS.md` flags budget as an open blocker)?

---

## 9. Observability (`observability.py`)

**Fundamentals**
- Why does this module use an OpenTelemetry-*shaped* schema without
  depending on the real OTel SDK?

**Implementation**
- Describe the triple-write pattern for a trace span: where does it always
  go, and where does it best-effort go?

**Engineering Depth**
- There's a real documented bug in this file: `configure_azure_monitor()`
  attached a logging handler but never raised the logger's effective
  level. Explain exactly why that caused traces to silently vanish even
  after "successful" SDK initialization, and how you'd have debugged it
  without the comment already telling you the answer.

**Architecture/Scalability**
- If this moved to a real multi-instance production deployment, what's
  missing from the current JSONL-file-based approach, and what would you
  add first?

**Critical Thinking/Trade-offs**
- Is writing traces best-effort to Cosmos/App Insights but synchronously to
  local JSONL the right prioritization? What could you miss diagnosing a
  production incident if the local disk itself were the thing that failed?

---

## 10. Interview Bot / Voicebot Fragmentation

**Fundamentals**
- Name the three separate interview-bot implementations in this repo and
  state, for each, whether it's wired into the live API.

**Implementation**
- Why does `generate_questions.py`'s grounded path read from the Cosmos
  structured profile instead of re-extracting from the raw PDF?

**Engineering Depth**
- `interview_bot.py` builds its LLM client at module-import time. Explain
  concretely why that makes it unsuitable for direct import into a live API
  handler without refactoring.

**Architecture/Scalability**
- `slot_bot.py` automates Jitsi via Selenium with hardcoded XPaths. What
  happens the next time Jitsi changes its UI, and how would you build this
  feature to be resilient to that instead?

**Critical Thinking/Trade-offs**
- Given three independent, unwired interview-bot prototypes already exist,
  how would you decide which one (if any) to invest in productionizing,
  versus building a fourth, better-integrated one from scratch?

---

## 11. JD Lifecycle & the draft/publish bridge

**Fundamentals**
- What are the five lifecycle states for a JD, and what's the one
  irreversible-looking transition (`rejected → draft`) that's actually a
  correction loop?

**Implementation**
- `publish_jd()` is described as "the only bridge" between
  `jd_management.py` and `jd_manager.py`. What exactly does it write, and
  why does nothing else cross that boundary?

**Engineering Depth**
- `_TRANSITIONS` enforces valid state changes server-side, "never trusting
  frontend-sent transitions." Give an example attack/bug this prevents.

**Architecture/Scalability**
- The scoring pipeline matches against "most-recently-modified JD"
  regardless of `jd_id` — a documented real bug. Trace how this could
  silently misscore every candidate if two JDs are open for different
  roles simultaneously.

**Critical Thinking/Trade-offs**
- `archive_jd()` deletes the `.txt` file to stop future scoring but doesn't
  touch historical scores. Is that the right behavior, or should archiving
  trigger a re-score/invalidation of past results?

---

## 12. Candidate Erasure / Compliance (`candidate_erasure.py`)

**Fundamentals**
- What does `OUT_OF_SCOPE_STORES` represent, and why does the API response
  surface it instead of just silently claiming full erasure?

**Implementation**
- Why is `audit_log` explicitly excluded from erasure, and is that a
  defensible compliance posture?

**Engineering Depth**
- `erase_candidate()` does a mandatory post-deletion re-query to verify
  success rather than trusting the delete call's return value. What failure
  mode does that protect against?

**Architecture/Scalability**
- Erasure only covers 4 Cosmos containers. Blob PDFs and the semantic
  vector index are explicitly out of scope. If you had to close that gap,
  what would re-indexing/re-embedding after erasure require, and is it even
  possible to "un-embed" a resume from `LocalVectorStore`?

**Critical Thinking/Trade-offs**
- `find_bulk_decisions_referencing_candidate` is read-only by design because
  a bulk-decision record's candidate list is shared across multiple real
  candidates. Is "don't auto-redact shared records" the right trade-off
  between completeness and safety for a GDPR-style erasure feature?

---

## 13. Frontend / API Client Design

**Fundamentals**
- Why does `frontend/` have no client-side router?

**Implementation**
- How does `apiClient.js` decide when to attach the function `?code=` param
  versus skip it?

**Engineering Depth**
- `mockApiClient.js` mirrors the real client's function signatures exactly.
  What does that design buy the team, concretely, when switching modes?

**Architecture/Scalability**
- With no bundler, how does this scale as the component count grows past
  23? What would you reach for first — a router, a bundler, or something else?

**Critical Thinking/Trade-offs**
- Backend-issued page access drives frontend nav, but every data call is
  independently re-checked server-side. Is that redundancy worth the
  consistency guarantee, or wasted effort given the frontend nav already
  filters what's shown?

---

## 14. CI/CD Reliability

**Fundamentals**
- What was wrong with the CI pipeline before the fix documented in
  `ci.yml`'s own comment?

**Implementation**
- Why did `conftest.py`'s `import azure.functions as func` fail silently in
  a way that meant tests "never actually ran" rather than just erroring
  visibly?

**Engineering Depth**
- What specific requirements files does the fixed CI install, and why does
  order/completeness of that list matter for a monorepo with multiple
  `requirements.txt` files (root, `context-lake/`, `semantic-library/`,
  `azure-functions/`, `voicebot/`)?

**Architecture/Scalability**
- How would you catch a "CI runs but silently skips real test coverage"
  bug like this proactively, before it ships?

**Critical Thinking/Trade-offs**
- Given `infra/main.bicep` exists but `function_app.py` says it's never
  been deployed, what would you check first to determine whether the
  infra-as-code and the actual deployed state have diverged?

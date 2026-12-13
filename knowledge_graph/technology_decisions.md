# Technology Decisions

For each technology: what/where/why (documented vs. inferred)/alternatives/
trade-offs/operational implications/what changes if replaced.

## OpenAI API / Azure OpenAI (gpt-4o-mini, text-embedding-3-small)
- **What**: LLM calls for chunk summarization, structured extraction,
  interview questions, judge scoring; embeddings for semantic search.
- **Where**: `llm_utils.py`, `ResumeParser.py`, `generate_questions.py`,
  `semantic-library/embeddings.py`, `rag_preview.py`.
- **Why**: *Documented* — gpt-3.5-turbo was retired by OpenAI (404s as of
  2026-11-06), migrated to gpt-4o-mini (git commit "Fix resume parsing:
  replace deprecated gpt-3.5-turbo default model"). *Inferred* — likely
  chosen initially for low cost/fast iteration during prototyping.
- **Alternatives**: Anthropic Claude, local models via Ollama (already
  partially supported for embeddings/chat as a fallback provider),
  open-source embedding models (sentence-transformers).
- **Pros**: mature SDK, JSON mode for structured extraction, wide ecosystem
  (LangChain integration).
- **Cons**: vendor pricing/availability risk (already bit the team once with
  the gpt-3.5-turbo retirement); no on-prem/data-residency option without
  Azure OpenAI.
- **Operational implications**: cost tracked per-call via
  `model_pricing.py`/`tokenomics.py`; retries via `call_with_retry()`;
  caching for two deterministic labels only.
- **If replaced**: `llm_utils.resolve_llm_provider()` already abstracts
  provider selection (Ollama/OpenAI/Azure OpenAI) — swapping providers is a
  config change, not a rewrite, as long as the new provider's client
  implements the same `get_chat_llm()`/embedding-client contract.

## LangChain (`langchain`, `langchain-openai`, `langchain-community`)
- **What**: LLM client abstraction, retry/cost callbacks.
- **Where**: `llm_utils.get_chat_llm()`, `get_openai_callback()` for token/cost tracking.
- **Why documented**: not explicitly documented; inferred as a pragmatic
  choice for unifying OpenAI/Azure OpenAI client code and getting free
  token/cost accounting via `get_openai_callback()`.
- **Alternatives**: raw `openai` SDK directly (simpler, fewer dependencies,
  no callback-based cost tracking out of the box).
- **Pros**: provider-agnostic client surface, built-in cost callback.
- **Cons**: extra dependency/version-churn surface; callback doesn't cover
  embeddings (the repo had to build its own `model_pricing.estimate_embedding_cost`
  to compensate — a real gap this choice created).
- **Operational implications**: upgrades can break prompt/response shape
  assumptions; team already worked around one gap (embeddings cost).
- **If replaced**: moderate effort — `llm_utils.py` is the single
  integration point, so replacing LangChain means rewriting that one module's
  internals, not every call site.

## PyPDF2
- **What**: PDF text extraction for resumes and JDs.
- **Where**: `ResumeParser.py`, `generate_questions.py`,
  `local_document_intelligence.py`, `jd_management.py`.
- **Why inferred**: simplest/most common Python PDF text library,
  zero-cost, no external service dependency.
- **Alternatives**: `pdfplumber` (better layout/table handling),
  `pymupdf`/`fitz` (faster, more robust), Azure Document Intelligence
  (already present as a separate, unverified path for structured docs).
- **Pros**: lightweight, no license cost, no network dependency.
- **Cons**: weak on scanned/image-only PDFs (explicitly why
  `local_document_intelligence.py` falls back to OCR), weak layout
  awareness (motivated the resume-section-header chunking fix in
  `chunking.py` to recover structure lost in flat text extraction).
- **Operational implications**: extraction quality directly gates
  everything downstream — a bad extraction silently degrades scoring via
  the same chain of `ast.literal_eval`/bare-except fallbacks documented
  elsewhere.
- **If replaced**: localized — swap inside `extract_text_from_pdf()`-style
  functions; downstream chunking/scoring contracts are text-based and
  shouldn't need to change.

## numpy (vector math) + hand-rolled `LocalVectorStore`
- **What**: cosine similarity + local JSON-backed vector index.
- **Where**: `semantic-library/vector_store.py`.
- **Why documented**: explicit in code comments — "fine for hundreds of
  resumes, not meant to replace Azure AI Search at real scale."
- **Alternatives**: FAISS, Azure AI Search (already built as
  `AzureAISearchVectorStore`, same interface, untested), pgvector, Pinecone.
- **Pros**: zero infra, zero cost, zero external dependency — matches the
  "local-primary" architecture philosophy used in context-lake.
- **Cons**: O(n) brute-force cosine search held entirely in memory; no
  persistence guarantees beyond a flat JSON file; doesn't scale past
  low-thousands of chunks.
- **Operational implications**: works today because the candidate pool is
  small (~100s); will need to migrate to `AzureAISearchVectorStore` or
  similar before scaling up, and that migration path already exists in code
  (same `VectorStore` ABC) but has never been exercised against a live
  Azure AI Search resource.
- **If replaced**: low-risk by design — the `VectorStore` abstract interface
  (`add`/`search`/`save`/`load`/`find_by_metadata`) already has a second
  implementation ready; the risk is entirely in validating it against real
  Azure AI Search, not in interface design.

## Azure Cosmos DB (`azure-cosmos`)
- **What**: intended system-of-record for ~25 document containers.
- **Where**: `context-lake/client.py`, `repositories.py`.
- **Why documented**: originally Cosmos-primary; flipped to
  backup-of-local-disk after a real outage blocked login and the whole
  pipeline (explicit in-code comment/history).
- **Alternatives**: PostgreSQL + JSONB, MongoDB, plain SQLite for a project
  at this scale.
- **Pros**: schema-flexible JSON documents fit the evolving record shapes;
  managed service, built-in partitioning.
- **Cons**: cost and connectivity risk for a project of this scale;
  partition-key design mistakes are expensive to fix later (the
  AZURE_REAL_SERVICES_AUDIT.md documents a real composite-index gap found
  in production use).
- **Operational implications**: Cosmos failures never block a request
  because of the local-primary design — this is the single most important
  operational property of the storage layer.
- **If replaced**: the `local_json_store.ReplicatedContainer` abstraction
  means replacing Cosmos only requires changing the backup-write target,
  not the primary read/write path used by all application code.

## Azure Blob Storage
- **What**: resume PDF storage, blob-triggered ingestion.
- **Where**: `context-lake/blob_store.py`, `local_blob_store.py`,
  `azure-functions/function_app.py` (blob trigger).
- **Why documented**: Azure Functions' native blob-trigger model is the
  intended serverless ingestion mechanism; local disk is the backup-flipped
  primary for the same resiliency reason as Cosmos.
- **Alternatives**: AWS S3 + Lambda, local filesystem + cron/watcher (the
  pre-existing `file_watcher.py` approach, still present and runnable).
- **Cons**: the blob trigger path is explicitly undeployed/untested
  (`function_app.py` docstring); has a documented race condition
  (reprocesses the whole folder per trigger, risking duplicate rows).
- **If replaced**: the local-primary design already means the app works
  without it; swapping cloud object storage is contained to
  `local_blob_store.py`'s backup-write target.

## Azure AI Document Intelligence / Azure AI Search / Azure Speech
- **What**: three managed AI services with real SDK integration code but
  **no provisioned resource ever exercised against them**.
- **Why they exist despite being unverified**: designed proactively to have
  a clean swap-in path (consistent with the repo's "local-first, cloud as
  upgrade path" philosophy), but never prioritized for provisioning/budget.
- **Trade-off being accepted today**: local fallbacks (regex field parser +
  OCR for Document Intelligence; `LocalVectorStore` for Search; none for
  Speech — voicebot's real value proposition is literally blocked on this)
  are weaker than the managed services would be, but cost nothing and need
  no cloud dependency.
- **Operational implications if adopted**: real cost (billable Document
  Intelligence calls, Azure AI Search tier pricing, Speech per-minute
  pricing) and a validation pass that hasn't happened yet — these are not
  drop-in "flip a flag" integrations despite being coded; they need live
  testing before being trusted in production.

## bcrypt + PyJWT
- **What**: password hashing and session tokens.
- **Where**: `auth.py`.
- **Why inferred**: industry-standard choices for a from-scratch auth layer;
  no framework (Flask-Login/Django auth) is used, consistent with this being
  a hand-rolled Azure Functions API rather than a full web framework app.
- **Alternatives**: Azure AD B2C / Entra ID for identity (would remove the
  need for hand-rolled password storage entirely), `passlib` for hashing abstraction.
- **Pros**: well-vetted libraries, no framework lock-in, full control over
  the permission model (12 fine-grained roles aligned to real job
  personas).
- **Cons**: hand-rolled auth is a bigger attack surface to get right than
  delegating to a managed identity provider; secret management for
  `JWT_SECRET` becomes the team's own responsibility (mitigated by
  `secrets_loader.py`'s Key Vault-first design).
- **If replaced**: migrating to Entra ID/Azure AD B2C would remove `auth.py`'s
  password/token code but keep the `PERMISSIONS`/`PAGES`/role catalog as the
  app-level authorization model layered on top of the new identity assertion.

## watchdog (file-system events)
- **What**: `InputResume_Folder`/`ParsedReadyForQuestions` folder watching.
- **Where**: `file_watcher.py`, `question_watcher.py`.
- **Why inferred**: simplest cross-platform Python file-watching library for
  a local-dev automation chain that predates the cloud blob trigger.
- **Alternatives**: polling (simpler, higher latency), inotify directly
  (Linux-only), cloud-native triggers (the blob trigger is exactly this).
- **Trade-off**: these local watchers are the *legacy* path, kept alive
  alongside the newer cloud blob-trigger path rather than removed — real
  technical debt/duplication, acceptable because both still work
  independently.

## Selenium + Jitsi (`slot_bot.py`)
- **What**: automates joining and running voice interviews over Jitsi Meet.
- **Why inferred**: avoids needing a Jitsi/video-conferencing API
  integration or paid meeting-platform API by UI-scraping a free public
  Jitsi instance.
- **Cons**: fragile by construction — hardcoded XPaths break on any Jitsi UI
  change; no tests; a textbook example of UI-automation brittleness.
- **If replaced**: a real meeting-platform API (Zoom/Teams/Google Meet SDK)
  would remove the XPath fragility entirely but add API cost/auth
  complexity; Whisper (local STT) and edge-tts (free TTS) could stay as-is
  since they're decoupled from the meeting-joining mechanism.

## Streamlit (`voicebot/app.py`)
- **What**: UI shell for the voicebot prototype (video + session state).
- **Why inferred**: fastest way to get a working UI with WebRTC video
  (`streamlit_webrtc`) without building a custom React component — a
  prototyping choice, consistent with this subsystem never being wired into
  the main React frontend.
- **Trade-off**: can't be embedded in the main app without a rewrite;
  acceptable for a standalone prototype but represents real integration debt
  if this path is ever promoted to production.

## Meta WhatsApp Business Cloud API (direct `requests`, not Azure Logic Apps)
- **What**: WhatsApp notification sending.
- **Why documented**: explicit deviation from an originally-planned Azure
  Logic Apps integration — Logic Apps couldn't be validated in this
  environment, so a direct REST client was built instead.
- **Trade-off**: more code to maintain (manual HTTP client vs. a managed
  connector) but fully verified/working today vs. an unverified managed
  alternative.

## pytest + GitHub Actions CI
- **What**: test framework and CI pipeline.
- **Where**: `tests/`, `.github/workflows/ci.yml`, `.coveragerc`.
- **Why inferred**: standard Python testing stack; CI does install +
  syntax-check + full pytest run with coverage.
- **Notable real issue fixed**: CI used to install only
  `requirements-test.txt`, missing the root/azure-functions requirements
  needed for `conftest.py`'s `import azure.functions as func` — meaning the
  suite silently never ran successfully in CI until that was fixed. A good
  concrete example of "CI that looks green but wasn't actually running
  tests" for interview discussion.

## No client-side router / CDN-only React build
- **What**: `frontend/` uses no bundler (Webpack/Vite) and no React Router
  — `App.jsx` is a single-page tab-switcher gated by backend-issued page
  access.
- **Why inferred**: simplicity for a small internal tool; avoids build
  tooling entirely (served likely via CDN script tags per `frontend/README.md`).
- **Trade-off**: simpler deployment (no build step) but loses
  code-splitting, TypeScript, and the ecosystem benefits of a bundler;
  acceptable at this app's current size (~23 components).

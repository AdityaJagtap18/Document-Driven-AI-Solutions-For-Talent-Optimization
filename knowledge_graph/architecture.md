# Architecture

## System component diagram

```mermaid
flowchart TB
    subgraph Ingestion["Resume Ingestion (2 parallel paths)"]
        Gmail["file_watcher.py\nGmail IMAP poll + folder watch"]
        BlobTrigger["azure-functions/function_app.py\nresume_blob_trigger (Blob trigger)"]
    end

    subgraph Parsing["Parsing & Scoring Core"]
        RP["ResumeParser.py\nextract -> chunk/embed -> retrieve\n-> summarize -> merge -> validate"]
        RTU["resume_text_utils.py\nname/contact/placeholder heuristics"]
        RS["resume_scoring.py\nweighted sub-scores"]
        RM["ResumeMEtrics.py\nbatch relative-rank tiering"]
        RTT["realtime_tiering.py\nabsolute-threshold tiering"]
        AIEval["ai_evaluation.py\nstructured-output gate + LLM judge"]
    end

    subgraph RAG["Semantic Library / RAG"]
        Chunk["semantic-library/chunking.py"]
        Embed["semantic-library/embeddings.py"]
        VStore["semantic-library/vector_store.py\nLocalVectorStore (prod) /\nAzureAISearchVectorStore (untested)"]
        RagCfg["rag_config.py\nadmin-tunable chunk/retrieval/prompt config\n+ sanitize_for_prompt()"]
        RagEval["rag_evaluation.py\ngolden-question retrieval eval"]
        RagPrev["rag_preview.py\nlive admin preview"]
    end

    subgraph Storage["context-lake (local-primary, Azure-backup)"]
        LocalJSON["local_json_store.py\ndata/local_store/*.json\n(authoritative)"]
        LocalBlob["local_blob_store.py\ndata/local_blobs/*\n(authoritative)"]
        Cosmos[("Azure Cosmos DB\n(best-effort async backup)")]
        Blob[("Azure Blob Storage\n(best-effort async backup)")]
        Repos["repositories.py\nCRUD over ~25 containers"]
    end

    subgraph LLMInfra["LLM Infrastructure"]
        LLMUtils["llm_utils.py\nprovider resolution:\nOllama > OpenAI > Azure OpenAI"]
        Cache["llm_cache.py\nexact-match JSON cache"]
        Routing["model_routing.py\nmodel selection per label"]
        Pricing["model_pricing.py / tokenomics.py\ncost estimate + monthly budget"]
        Obs["observability.py\nJSONL + Cosmos + App Insights"]
    end

    subgraph Security["Security & Compliance"]
        Auth["auth.py\nbcrypt + JWT + 12-role RBAC"]
        Fairness["fairness_guard.py\nstatic protected-field scan"]
        ChatGuard["chat_guardrails.py\ncandidate-chat authz + sanitization"]
        Erasure["candidate_erasure.py\nGDPR-style delete + verify"]
        Secrets["secrets_loader.py / secrets_registry.py\nKey Vault first, .env fallback"]
    end

    subgraph API["API Layer"]
        Blueprint["azure-functions/api_blueprint.py\nrequire_permission() on every route\n~74 /manage/* admin routes"]
    end

    subgraph Frontend["React Frontend (CDN build, no router)"]
        AppJSX["App.jsx: page-access-gated nav"]
        ApiClient["apiClient.js: real HTTP client\n(mockApiClient.js: parallel mock)"]
        Components["23 components: Pipeline, ReviewQueue,\nJDManagement, AIObservabilityCenter, ..."]
    end

    subgraph Interview["Interview / Voicebot (3 unwired implementations)"]
        GenQ["generate_questions.py\n(grounded path IS wired to API)"]
        IBot["interview_bot.py\nCLI, input()-based, standalone"]
        VBot["voicebot/*\nStreamlit + Azure Speech, untested"]
        SBot["slot_bot.py\nSelenium + Jitsi + local Whisper"]
    end

    subgraph Comms["Communications"]
        CommsCfg["comms_config.py"]
        EmailAd["email_adapter.py\nunified SMTP credential resolution"]
        WA["whatsapp_client.py\nreal Meta Cloud API"]
    end

    Gmail --> RP
    BlobTrigger --> RP
    RP --> RTU
    RP --> Chunk --> Embed --> VStore
    RP --> RagCfg
    VStore --> RS
    RS --> RM
    RP --> RTT
    RS --> AIEval
    RP --> Repos
    RTT --> Repos
    Repos --> LocalJSON
    Repos --> LocalBlob
    LocalJSON -. async best-effort .-> Cosmos
    LocalBlob -. async best-effort .-> Blob
    RP --> LLMUtils
    LLMUtils --> Cache
    LLMUtils --> Routing
    LLMUtils --> Obs
    RagEval --> RagPrev --> VStore
    Blueprint --> Auth
    Blueprint --> Repos
    Blueprint --> ChatGuard
    Blueprint --> Erasure
    Blueprint --> WA
    Auth --> Secrets
    ApiClient --> Blueprint
    AppJSX --> ApiClient
    Components --> ApiClient
    GenQ --> Blueprint
    RP --> Fairness
```

## End-to-end flow: resume upload → parsing → scoring → storage

```mermaid
sequenceDiagram
    participant Candidate
    participant Blob as Azure Blob (raw-resumes/)
    participant Fn as function_app.py (blob trigger)
    participant RP as ResumeParser.py
    participant Sem as semantic-library (chunk+embed+index)
    participant LLM as OpenAI/Azure OpenAI (via llm_utils)
    participant Sanitize as rag_config.sanitize_for_prompt()
    participant Score as resume_scoring.py
    participant Tier as realtime_tiering.py
    participant Lake as context-lake (local JSON, authoritative)
    participant CosmosBackup as Cosmos DB (async backup)
    participant CSV as Resume_Parsed_CSVs/resume_summary.csv

    Candidate->>Blob: upload resume PDF (via POST /api/applications)
    Blob->>Fn: blob-triggered event (raw-resumes/{name})
    Fn->>RP: subprocess.run("python ResumeParser.py")
    RP->>RP: extract_text_from_pdf() (PyPDF2)
    RP->>Sem: embed_and_index_resume_text() (section chunk + embed, persist ALL chunks)
    RP->>Sem: rank_by_relevance() (cosine sim vs JD vector, top_k + threshold)
    alt zero chunks pass threshold
        RP->>CSV: write filename-based stub, "JD Match": "0%" (no LLM call)
    else chunks pass
        RP->>Sanitize: sanitize chunk text + JD text
        RP->>LLM: resume_chunk_summarization prompt (per chunk, cached if deterministic label)
        RP->>LLM: resume_merge_structured_extraction prompt (merge all summaries, json_object mode)
        LLM-->>RP: structured JSON (Name, JD Match, Skills, Resume Strength Score, ...)
        RP->>RP: json.loads(); on failure fall back to filename-derived Name only
    end
    RP->>Score: compute sub-scores (skill/project/experience/semantic/culture/penalty...)
    Score->>Tier: compute_realtime_tier() (JD Match + Resume Strength, 50/50, cutoffs 7.0/4.5)
    RP->>Lake: repositories.upsert_candidate() (wrapped in try/except, never blocks CSV write)
    Lake->>Lake: write data/local_store/candidates.json (synchronous, authoritative)
    Lake-)CosmosBackup: fire-and-forget async write, 10s timeout, swallowed on failure
    RP->>CSV: append row (Name, JD Match, scores, tier, ...)
    RP->>RP: observability.trace_stage() per stage (document_extraction, retrieval_ranking, output_parsing_validation, persistence)
```

Note: a **separate, legacy, local-only** ingestion path exists in parallel —
`file_watcher.py` watches `InputResume_Folder/` and polls Gmail via IMAP,
invoking the same `ResumeParser.py` via `subprocess`. It predates the blob
trigger and is still runnable, but the real deployed/E2E-verified path is
the Azure Blob trigger shown above.

## End-to-end flow: voicebot / interview flow

```mermaid
sequenceDiagram
    participant Recruiter
    participant API as api_blueprint.py (POST /manage/interview-questions/generate)
    participant GenQ as generate_questions.py
    participant Cosmos as Cosmos (candidate profile by candidate_id+jd_id)
    participant Sanitize as rag_config.sanitize_for_prompt()
    participant LLM as LLM (model_routing-resolved model)

    Recruiter->>API: trigger question generation for candidate+JD
    API->>GenQ: generate_grounded_questions(candidate_id, jd_id)
    GenQ->>Cosmos: read already-extracted structured profile (not raw PDF text)
    GenQ->>Sanitize: sanitize resume context + JD text
    GenQ->>LLM: build_grounded_questions_prompt()
    LLM-->>GenQ: raw question text
    GenQ->>GenQ: parse_and_validate_questions() (cap 15, strip markdown artifacts)
    GenQ-->>API: validated question list
    API-->>Recruiter: questions shown in StageTimelineModal.jsx
```

```mermaid
sequenceDiagram
    participant Candidate
    participant SlotBot as slot_bot.py (Selenium)
    participant Jitsi as meet.jit.si (UI-scraped)
    participant Whisper as local Whisper (STT)
    participant TTS as edge-tts (TTS)
    participant VBotApp as voicebot/app.py (Streamlit, SEPARATE implementation)
    participant AzSpeech as Azure Speech SDK (untested against real resource)
    participant LLM as OpenAI (gpt-3.5-turbo, hardcoded)

    Note over SlotBot,VBotApp: Two independent, never-unified voice-interview paths.
    SlotBot->>Jitsi: join scheduled meeting by XPath click (mic on, camera off)
    SlotBot->>Whisper: transcribe candidate audio locally
    SlotBot->>LLM: score answer / ask next question
    SlotBot->>TTS: speak question via edge-tts

    VBotApp->>AzSpeech: speak() / listen() (Cognitive Services Speech SDK)
    VBotApp->>LLM: ask_openai() warm-up interviewer prompt
    Note right of AzSpeech: Signatures verified via inspect.signature();<br/>never called against a real provisioned<br/>Azure Speech resource.
```

## Prose summary

The platform is best understood as three loosely-coupled subsystems glued by
a local-first data layer:

1. **Ingestion & scoring pipeline** (`ResumeParser.py` and friends) — the
   only subsystem that is fully end-to-end verified against real Azure
   resources (per `docs/E2E_CANDIDATE_LIFECYCLE_REPORT.md`, a live run with
   real Blob Storage, real Azure OpenAI GPT-4o, real Cosmos DB). It runs
   retrieval-augmented summarization (chunk → embed → rank by JD similarity
   → LLM-summarize → LLM-merge into a structured JSON contract), then scores
   the structured result with a deterministic weighted formula.
2. **Storage** (`context-lake/`) deliberately inverts the "cloud is primary"
   assumption: local JSON/blob files are authoritative and synchronous;
   Cosmos/Blob writes are best-effort async backups with a hard timeout.
   This means an Azure outage degrades durability of the *backup copy* only,
   never blocks the live request.
3. **Everything downstream of the core pipeline** (interview bots, voicebot,
   Document Intelligence, Azure AI Search) exists as real, individually
   tested code, but is either not wired into the live HTTP API (interview_bot.py,
   slot_bot.py, voicebot/) or never exercised against a real provisioned
   Azure resource (Document Intelligence, Azure AI Search, Azure Speech).
   This is explicitly documented in-code rather than hidden, and is a strong
   source of "what would you do differently / what's the biggest gap"
   interview answers.

# Implementation Map

File → key classes/functions → responsibility, organized by subsystem.

## Resume Ingestion & Parsing

| File | Key symbols | Responsibility |
|---|---|---|
| `ResumeParser.py` | `extract_text_from_pdf`, `summarize_pdf` | PyPDF2 extraction; full chunk→embed→retrieve→summarize→merge→validate→persist pipeline |
| `resume_text_utils.py` | `extract_name_from_filename`, `is_placeholder_name`, `extract_contact_details` | Pure heuristics: filename-derived names, placeholder-name detection, regex contact extraction |
| `file_watcher.py` | `ResumeWatcher`, `fetch_attachments_from_gmail`, `poll_gmail_periodically` | Legacy local automation: watches `InputResume_Folder/`, polls Gmail IMAP, invokes `ResumeParser.py` via subprocess |
| `document_intelligence_client.py` | `analyze_document` | Azure Document Intelligence SDK call (unverified) with local fallback |
| `local_document_intelligence.py` | `analyze_document_locally` | Regex label:value field parser + OCR fallback (pytesseract/pdf2image) |
| `document_verification.py` | `fields_match`, `cross_check_document`, `confidence_flags`, `verification_summary` | Pure consistency-check logic for document verification feature |

## Scoring

| File | Key symbols | Responsibility |
|---|---|---|
| `resume_scoring.py` | `skill_score`, `project_score`, `certificate_score`, `experience_score`, `semantic_match_score`, `candidate_type_score`, `culture_score`, `effort_score`, `penalty_score`, `classify_candidate` | Pure sub-score functions feeding the weighted formula |
| `config/scoring_config.json` | weight table, thresholds, lookup tables | Externalized scoring formula configuration |
| `ResumeMEtrics.py` | (batch ranking script) | Pool-relative percentile ranking over the full CSV; historical/batch path |
| `realtime_tiering.py` | `compute_realtime_tier` | Absolute-threshold tiering (cutoffs 7.0/4.5) for the live single-candidate path |
| `ai_evaluation.py` | `validate_structured_extraction`, `run_structured_output_gate`, `build_match_quality_judge_prompt` | Deterministic + LLM-judge quality gates on structured extraction |

## Storage — `context-lake/`

| File | Key symbols | Responsibility |
|---|---|---|
| `client.py` | `COSMOS_CONTAINERS`, `get_container`, `BLOB_CONTAINERS` | Container registry; always returns local-replicated wrapper |
| `local_json_store.py` | `ReplicatedContainer`, `_run_query`, `_ensure_seeded`, `_backup_write_async` | Authoritative local JSON store + async Cosmos backup + hand-rolled query interpreter |
| `local_blob_store.py` | `ReplicatedBlobContainer`, `LocalBlobContainer` | Authoritative local blob store + async Azure Blob backup |
| `blob_store.py` | `upload_resume_blob`, `upload_resume_bytes`, `download_resume_blob`, `blob_exists` | Public blob API surface |
| `candidate_id.py` | `candidate_id_for` | Deterministic UUID5 candidate ID generation |
| `repositories.py` | `upsert_candidate`, `delete_candidate`, `find_bulk_decisions_referencing_candidate`, `sync_pages`, `ensure_default_roles`, append/draft/activate helpers per container | CRUD + lifecycle logic across ~25 containers |
| `migrate_from_csv.py` | backfill functions, `--dry-run` | One-time CSV/JSON → Cosmos/local-store migration |
| `bootstrap_iam.py` | role/page/instance seeding, admin account creation | First-run setup script |
| `schema/*.json` | — | JSON Schema docs for candidate/interview/jd documents |

## Semantic Library / RAG

| File | Key symbols | Responsibility |
|---|---|---|
| `semantic-library/chunking.py` | `chunk_text`, `chunk_resume_text`, `SECTION_HEADER_RE` | Section-aware resume chunking |
| `semantic-library/embeddings.py` | `embed_text`, `embed_texts` | Batched embedding calls with cost/trace instrumentation |
| `semantic-library/vector_store.py` | `cosine_scores`, `VectorStore`, `LocalVectorStore`, `AzureAISearchVectorStore` | Vector similarity search abstraction + two implementations |
| `semantic-library/index_resume.py` | `embed_and_index_resume_text`, `rank_by_relevance` | Incremental per-resume indexing + relevance ranking used by ResumeParser.py |
| `semantic-library/build_index.py` | CLI | Offline full-corpus index rebuild |
| `semantic-library/search.py` | `search_resumes_for_jd`, `best_matching_resumes` | Standalone ad-hoc search CLI |
| `rag_config.py` | `DEFAULT_CONFIG`, `VALID_RANGES`, `sanitize_for_prompt`, `chunking_changed`, `get_runtime_config`, `get_active_prompt_template` | Admin-tunable RAG config + repo-wide prompt-injection sanitizer |
| `rag_evaluation.py` | `GOLDEN_QUESTIONS`, `run_retrieval_evaluation`, `build_groundedness_judge_prompt`, `parse_judge_response` | Golden-question retrieval eval + groundedness judge |
| `rag_preview.py` | `get_source_status`, `run_retrieval_preview`, `run_generation_preview` | Admin "try it live" preview backend |

## Azure Integration Layer

| File | Key symbols | Responsibility |
|---|---|---|
| `azure_integrations.py` | `ADAPTER_TYPES`, `_categorize_error` | Per-service adapter registry + health checks |
| `az_cli.py` | `check_az_installed`, `get_account_status`, `list_resource_group_resources`, `get_cost_summary`, `list_subscriptions` | Shells real `az` CLI calls |
| `azure_readiness.py` | `compute_readiness`, `readiness_for_instance`, `recommend_next_action` | 9-state readiness classification |
| `azure_monitor_query.py` | (Log Analytics query functions) | Queries `AZURE_LOG_ANALYTICS_WORKSPACE_ID` workspace |
| `azure-functions/function_app.py` | `resume_blob_trigger`, `_apply_realtime_tier` | Blob-triggered ingestion entrypoint (undeployed) |
| `azure-functions/api_blueprint.py` | `require_permission`, `login_endpoint`, `demo_login`, ~74 `/manage/*` routes | HTTP API surface + auth enforcement choke point |

## LLM Infrastructure

| File | Key symbols | Responsibility |
|---|---|---|
| `llm_utils.py` | `resolve_llm_provider`, `get_chat_llm`, `get_embedding_client_and_model`, `call_with_retry`, `cached_call_with_retry`, `run_azure_openai_test_request` | Provider resolution, retry, cache bridge |
| `llm_cache.py` | `get`, `set`, `clear`, `stats`, `CACHEABLE_LABELS` | Exact-match local LLM response cache |
| `model_routing.py` | `ROUTABLE_LABELS`, `DEFAULT_MODELS`, `resolve_model`, `validate_routing_config`, `get_runtime_routing_config` | Admin-configurable model selection per label |
| `model_pricing.py` | `EMBEDDING_PRICING_PER_1K_TOKENS`, `estimate_embedding_cost` | Embedding cost estimation |
| `tokenomics.py` | `compute_monthly_usage`, `check_budget_status` | Monthly LLM spend aggregation + budget alerts |
| `observability.py` | `record_llm_call`, `record_ai_trace`, `trace_stage`, `configure_azure_monitor` | Triple-write tracing (JSONL + Cosmos + App Insights) |
| `observability_snapshots.py` | (periodic snapshot aggregation) | Feeds AI Observability Center dashboard |

## Security & Compliance

| File | Key symbols | Responsibility |
|---|---|---|
| `auth.py` | `hash_password`, `verify_password`, `create_token`, `verify_token`, `PERMISSIONS`, `DEFAULT_ROLES`, `effective_permissions`, `PAGES`, `effective_pages` | Password hashing, JWT, RBAC catalog |
| `fairness_guard.py` | `PROTECTED_ATTRIBUTE_PATTERN`, `find_protected_attribute_fields`, `extract_json_like_keys`, `extract_row_subscript_fields` | Static protected-field scan of scoring code |
| `chat_guardrails.py` | `resolve_chat_context`, `_sanitize_context`, `build_chat_prompt`, `ChatNotFoundError` | Candidate-chat authorization + sanitization |
| `candidate_erasure.py` | `ERASE_CONTAINERS`, `RETAINED_CONTAINERS`, `OUT_OF_SCOPE_STORES`, `locate_candidate_data`, `erase_candidate` | GDPR-style erasure with verification |
| `candidate_feedback.py` | `FEEDBACK_CATEGORIES`, `TERMINAL_RANKING_TIERS`, `is_eligible_for_feedback_request`, `validate_feedback_submission`, `summarize_feedback` | Post-decision candidate feedback slice |
| `secrets_loader.py` | `get_secret`, `get_secret_with_source`, `get_keyvault_status`, `set_env_secret` | Key Vault-first secret resolution |
| `secrets_registry.py` | `SECRET_DEFINITIONS`, `list_secret_status`, `update_secret_value` | Catalog of all real secret keys used in the repo |

## Interview / Voicebot

| File | Key symbols | Responsibility |
|---|---|---|
| `generate_questions.py` | `build_grounded_questions_prompt`, `build_resume_context`, `parse_and_validate_questions`, `generate_questions_for_resume` | Live-wired grounded question generation + legacy standalone path |
| `question_watcher.py` | Observer on `ParsedReadyForQuestions/` | Triggers legacy question generation |
| `interview_bot.py` | `build_scoring_prompt`, `run_interview_for_candidate`, `get_latest_candidate_folder` | Standalone CLI interview bot (unwired) |
| `slot_bot.py` | Selenium Jitsi join + Whisper/edge-tts loop | Automated meeting-joining voice interviewer (unwired) |
| `voicebot/app.py` | Streamlit UI, `run_voice_interview` thread | Prototype interview UI with video |
| `voicebot/voice_bot.py` | `ask_openai`, `run_voice_interview` | Warm-up interview question/answer loop |
| `voicebot/azure_speech_utils.py` | `speak`, `listen` | Azure Speech SDK wrapper (untested against real resource) |
| `voicebot/video_recorder.py` | `VideoRecorder` | WebRTC frame buffering + video export |

## JD Lifecycle

| File | Key symbols | Responsibility |
|---|---|---|
| `jd_manager.py` | `list_jds`, `embed_jds`, `score_candidate_against_jds` | Legacy read-only JD folder scanner |
| `jd_management.py` | `create_jd`, `update_jd`, `submit_jd`, `approve_jd`, `reject_jd`, `publish_jd`, `archive_jd`, `_TRANSITIONS`, `generate_jd_with_ai` | Cosmos-backed JD CRUD with enforced lifecycle |

## Communications

| File | Key symbols | Responsibility |
|---|---|---|
| `comms_config.py` | `CHANNELS`, `DEFAULT_COMMS_CONFIG`, `validate_comms_config`, `get_comms_runtime_config` | Communications channel configuration |
| `email_adapter.py` | `resolve_smtp_config`, `test_connectivity`, `send_email` | Unified SMTP credential resolution |
| `whatsapp_client.py` | `check_connection`, `send_whatsapp_text`, `send_whatsapp_template` | Real Meta WhatsApp Cloud API client |
| `InviteSender/send_interview_invites.py` | Jitsi link generation, ICS invite, SMTP send | Legacy invite-sending script |
| `InviteSender/scheduler.py` | polling loop | Orchestrates imap_download + send_interview_invites |

## Frontend

| File | Key symbols | Responsibility |
|---|---|---|
| `frontend/src/App.jsx` | `navItemsFor`, session/`GET /auth/me` revalidation | Top-level shell, page-access-gated nav |
| `frontend/src/apiClient.js` | `cdpiRequest`, `cdpiRequestText` | Real HTTP client to the Azure Functions API |
| `frontend/src/components/*.jsx` | 23 components (Pipeline, ReviewQueue, JDManagement, RagConfiguration, AIObservabilityCenter, AzureServiceHub, SecretsManagement, PersonaCatalogue, PageAccessManagement, StageTimelineModal, ...) | Feature-area UI panels |

## Personas & Reporting

| File | Key symbols | Responsibility |
|---|---|---|
| `persona_catalogue.py` | `REPORTS`, `validate_persona_catalogue` | Documentation layer over roles/pages; status-tagged report catalog |

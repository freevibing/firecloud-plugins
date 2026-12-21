---
name: "cloudflare-platform-ai-agents"
description: "Choose generated-App AI inference, document retrieval, runtime Think agents or bounded compute, then load the supported service contract."
---

# Choose the AI capability

Use this when the requested feature could be a model call, retrieval or an
assistant. If the capability is already clear, go directly to its owning
skill. Generated Apps use Firecloud's managed bindings; raw Workers AI,
AI Gateway, provider credentials and raw Vectorize attachments are not App
integration contracts.

| User needs                                                          | Start with                                                                                                                                                     |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live voice, shared view or spoken interaction with an App           | `cloudflare-platform-ai-service`, resource `references/live.md`.                                                                                               |
| Generate, summarize, rewrite or understand content                  | `cloudflare-platform-ai-service` (`ai_service` / `AI_PROXY`), then only its task-specific reference for text, vision, documents, images, video or audio.       |
| Search a document collection or answer questions with sources       | `cloudflare-platform-knowledge-index` (`knowledge_index`) for ingestion, indexing jobs, search and grounded chat.                                              |
| A deliberate custom vector pipeline with its own filters or ranking | `cloudflare-platform-semantic-service` for embeddings/reranking, and `cloudflare-platform-data-storage` resource `references/retrieval.md` for `vector_index`. |
| A conversational assistant with persistent sessions, tools or MCP   | `cloudflare-platform-runtime-agents` (`think_agent`); it owns the agent loop and the choice of lightweight client or full `useAgentChat`.                      |
| An App that creates private child Apps for its users                | The runtime-agent skill and `cloudflare-mini-app-creator-starter`; use the Platform MCP child-App tools and real previews.                                     |
| A bounded script or transformation                                  | `cloudflare-platform-compute-tasks` (`sandbox_task`). Use its supported task contract; do not run shell/container jobs inside the App Worker.                  |
| Durable multi-step orchestration or retryable background messages   | `cloudflare-platform-service-bindings` for a Firecloud Flow, or `cloudflare-platform-data-storage` resource `references/queues.md` for a Queue.                |

An App exposing its own operations as MCP tools needs neither an AI model nor
an agent SDK. Read `apps-and-websites` resource `references/app-integration.md`
for that feature.

## Apply the chosen contract

Before calling a managed binding, load `cloudflare-platform-managed-services`
for who pays and response handling, and `cloudflare-platform-managed-service-auth`
for signed actor forwarding. Browser code calls same-origin App routes; the
server calls the binding. Let the paid use determine whether sign-in is needed.

Keep model discovery, request/response examples, job polling and result access
in the selected service's contract. Do not copy a generic inference example
into a modality with a different lifecycle. Source documents, vector IDs and
generated results need explicit storage, permissions and deletion rules;
managed Knowledge Index avoids assembling a custom retrieval pipeline when
the product simply needs a searchable document collection.

Use the runtime-agent contract for stateful agent designs and client hooks.
Do not invent a memory framework, model/tool loop or browser chat protocol
because a feature mentions AI. Verify the user-visible result, failure states
and persistence required by the selected contract.

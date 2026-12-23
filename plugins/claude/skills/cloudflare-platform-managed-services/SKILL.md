---
name: "cloudflare-platform-managed-services"
description: "Router and shared contract for generated-app managed service bindings."
---

# Managed Services for Generated Apps

Use this router when a generated app needs a platform-managed service. Load
only the focused service skill selected below; this file owns the rules shared
by every service.

Managed bindings keep provider credentials, routing, quotas, observability,
and billing policy behind Firecloud. Generated apps receive a narrow contract,
not raw provider bindings, secrets, direct provider URLs, containers, or shell
access.

## Shared contract

Prefer structured methods on declared bindings. New Apps have type declarations
in `src/firecloud-services.d.ts`. See `cloudflare-platform-service-bindings` for
earlier Apps, error handling and HTTP exceptions. Pass the original Request as
the caller. The method supplies the signed actor fields and binding config.
For mail use `send` with signed headers, for connectors use `call`, for browser
text use `markdown`, and for compute use `run`. Follow each service's own
argument order. Keep HTTP for streams, files, upgrades and forwarding.

- Check `cloudflare-platform-bindings` for current preview/publish
  availability, then declare only the binding the app uses and type it in
  `Env`.
- Use the platform browser module for Live. Keep other managed-service calls in generated-app Worker routes. Browser code calls
  the app's same-origin route.
- Load `cloudflare-platform-managed-service-auth` before any authenticated,
  mutating, user-owned, or spendy call. Forward only the signed actor headers
  received on the incoming request.

- Give each paid use its own binding (`ai_service`, `browser_service`,
  `flow_binding`, `semantic_service`, `sandbox_task` or `think_agent`) with a short
  `description` written for the builder, such as "Answers visitors' questions
  on the homepage". Two features that cost credits for different reasons get
  two bindings. A Flow's AI steps count toward its `flow_binding`.
- Every use starts with people paying with their own credits. If the person
  asked for no sign-in or for something free, switch that use to the builder
  with `set_who_pays` and say so in one line. If a use serves visitors and
  they have not said, suggest that in one plain sentence. `get_who_pays`
  reads who pays for each. A harness building the App through the Platform
  MCP has both under the same names; each takes the App's `appHandle`.
- Do not decide who pays in the App's code: the builder changes it in App
  settings without a rebuild. Call the service with the request's actor
  headers, signed in or not, and before the first happy-path test show what
  it answers: the App's sign-in on `401` with code `runtime_actor_required`,
  the plain `error` on `402` with code `use_paused` (back on `resumesAt`) or
  `daily_share_used`.

- Load `ai-credits-widget` before implementing a spendy path. Build balance,
  top-up, and `402 insufficient_runtime_credits` recovery before the first
  happy-path test.

- Preserve upstream status codes, structured error bodies, operation IDs, and
  trace IDs when proxying responses.
- Prefer the narrow service that owns the operation. Compute Tasks are a
  bounded long-tail escape hatch, not a provider-policy bypass.

## Load one focused contract

| Need                                                                      | Binding                            | Load                                                                                                     |
| ------------------------------------------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Live voice, selective sharing and App actions                             | `ai_service` with `live: true`     | `cloudflare-platform-ai-service`, resource `references/live.md`                                          |
| Text, PDF reading, document conversion, image, video, or music generation | `ai_service` / `AI_PROXY`          | `cloudflare-platform-ai-service`                                                                         |
| Embeddings or reranking                                                   | `semantic_service`                 | `cloudflare-platform-semantic-service`                                                                   |
| Managed document ingest, search, or grounded chat                         | `knowledge_index`                  | `cloudflare-platform-knowledge-index`                                                                    |
| Transactional email                                                       | `email_service` / `EMAIL_SERVICE`  | `cloudflare-platform-email-service`                                                                      |
| Media composition, transcription, or moderation                           | `media_service` / `MEDIA_SERVICE`  | `cloudflare-platform-media-service`; also load `cloudflare-platform-content-moderation` for user content |
| Tenant-owned image/video assets and transforms                            | `image_library` or `video_library` | `cloudflare-platform-media-libraries`                                                                    |
| Short bounded CLI or script transformation                                | `sandbox_task` / `COMPUTE`         | `cloudflare-platform-compute-tasks`                                                                      |
| Screenshots, rendered pages, PDFs, scraping, or accessibility trees       | `browser_service` / `BROWSER`      | `cloudflare-platform-browser-service`                                                                    |
| Chat-native AI assistant with tools or MCP                                | `think_agent` / `APP_AGENT`        | `cloudflare-platform-runtime-agents`                                                                     |
| A private folder for each signed-in person, shared with its assistant     | `user_files` / `USER_FILES`        | `cloudflare-platform-user-files`                                                                         |
| Personal or app-owned Word, PDF, spreadsheet, and scripted documents      | `documents` / `DOCUMENTS`          | `cloudflare-platform-documents`                                                                          |
| Content people change and review: drafts, approval, history               | `versioned_content` / `CONTENT`    | `cloudflare-platform-versioned-content`                                                                  |

If the feature only needs ordinary CRUD, search, uploads, realtime state, or
auth, choose D1, KV, R2, Durable Objects, or the platform auth endpoints instead
of a managed service.

## Done checklist

- The manifest and `Env` declare exactly the selected binding.
- The focused service contract was loaded before implementation.
- Browser code never calls the managed binding directly.
- Server routes enforce auth and forward only signed actor headers when needed.

- Spendy routes ship with balance/top-up and `401`/`402` handling.

- UI handles unavailable, queued, failed, and unsupported states without
  inventing successful output.

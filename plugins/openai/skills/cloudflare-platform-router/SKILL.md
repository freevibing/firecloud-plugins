---
name: "cloudflare-platform-router"
description: "Resolve App architecture choices: saved data versus realtime, source versus runtime files, jobs versus Flows, and AI calls versus agents."
---

# Choose an App architecture

Use this when more than one primitive could satisfy the feature. Start from
what must be saved, coordinated, called or run later, and inspect the App's
existing manifest and `Env`. The compact `cloudflare-platform-native` router
already identifies ordinary capabilities; do not reload every service guide.

`cloudflare-platform-bindings` owns current preview/publish availability and
manifest options. A product existing on Cloudflare does not make its raw
binding available to a Firecloud App. Do not choose unavailable infrastructure
as an implementation or imitate it locally.

## State and files

| Decision                                                           | Choose and read                                                                                                                                                                    |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Saved records shared across devices, with ordinary reads and edits | D1 and same-origin HTTP; `cloudflare-platform-data-storage`. Sharing alone does not require WebSockets.                                                                            |
| Live updates, presence, rooms, games or ordered collaboration      | One Durable Object per coordinated entity; `cloudflare-platform-realtime` and its named room starter. Persist critical state and recover after hibernation.                        |
| Strong consistency for one entity without live updates             | Durable Object storage with `fetch()` handlers; `cloudflare-platform-data-storage`, resource `references/storage-options.md`.                                                      |
| Low-write, eventually consistent configuration or cache            | KV; the same storage-options reference. Avoid it for concurrent edits that must immediately agree.                                                                                 |
| Non-secret settings that vary by environment                       | `app_config`; `cloudflare-platform-bindings`, resource `references/provider-examples.md`.                                                                                          |
| Authored files shipped with this source revision                   | Source Assets under `/app/public`, then immutable deployment assets; `assets-and-media`. No R2 binding is needed just to serve them.                                               |
| Files uploaded or generated after deployment                       | R2 or a managed image/video library; `cloudflare-platform-data-storage` for files, `cloudflare-platform-media-libraries` for media operations. Keep these out of the build bundle. |

Never make process-local memory or browser storage authoritative for shared
App data. Browser storage is suitable for disposable UI preferences.

## Work and integration

| Decision                                                              | Choose and read                                                                                                                                     |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stateless API or UI with an API                                       | Worker routes and the App scaffold; `apps-and-websites`.                                                                                            |
| Retryable asynchronous message processing                             | A Queue and its JSON-first producer facade; `cloudflare-platform-data-storage`, resource `references/queues.md`.                                    |
| Request one approved durable, multi-step process and track its result | Firecloud Flow through `flow_binding`; `cloudflare-platform-service-bindings`. Raw Workflow bindings are refused.                                   |
| The App's own long work, step by step, until it is done               | The App's own Workflow through `app_workflow`; `cloudflare-platform-bindings`, resource `references/app-workflows.md`.                              |
| Announce a committed change without choosing a receiver               | Declared App events; `apps-and-websites`, resource `references/app-integration.md`.                                                                 |
| Expose this App's operations or forward another App's MCP tool        | The same App integration reference. A real MCP server uses the manifest and needs no AI agent.                                                      |
| Inference, document search or an assistant                            | `cloudflare-platform-ai-agents` resolves the distinction and routes to the owning contract.                                                         |
| Email, media processing, bounded compute or browser actions           | `cloudflare-platform-managed-services`, then only its selected service.                                                                             |
| End-user image/video sharing                                          | `cloudflare-platform-content-moderation` and `cloudflare-moderated-user-media-starter`; offer moderation, obtain consent and disclose credit costs. |
| Private child Apps created for end users                              | `cloudflare-platform-runtime-agents` and `cloudflare-mini-app-creator-starter`; use the real Platform MCP child-App capability.                     |

For credentials or external connections, follow the gated boundary in
`cloudflare-platform-native`; never put credentials in App source. Raw database
connection strings and mTLS profiles are unavailable to generated Apps.
`cloudflare-platform-service-bindings` owns supported service access.

For exact external APIs or limits, use `apps-and-websites` resource
`references/debug-and-browse.md` to look up current documentation. External
Cloudflare documentation does not expand Firecloud's binding availability.

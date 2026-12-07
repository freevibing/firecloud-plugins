---
name: "cloudflare-platform-native"
description: "Compact capability router: match ordinary App requirements to Firecloud storage, AI, auth, realtime, media and other supported bindings."
---

# Choose the capability the App needs

This router is already loaded in an App chat. Choose from the user's intended
behavior, not from whether they know a Firecloud service name. A static page
needs only the App scaffold. Before adding a capability, activate the matching
skill below and follow its actual manifest, runtime and verification contract.
Do not load unrelated skills or invent service endpoints.

In Firecloud chat, read a skill's main instructions with `activate_skill` and
its exact catalog `name`. `read_skill_resource` reads only paths in that skill's
"Bundled resources" list. An empty resources list does not mean the skill has
no instructions. Do not search the App workspace or guess `SKILL.md` paths for
bundled system skills. In a filesystem skill installation, open its `SKILL.md`.

| User needs                                                                                                                        | Start with                                                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Save records, a shared list, structured/queryable data                                                                            | `cloudflare-platform-data-storage`: D1 and HTTP for saved/shared records; live updates are optional, not implied by sharing                                                        |
| Realtime chat, presence, multiplayer, live shared state                                                                           | `cloudflare-platform-realtime`: Durable Objects, hibernating WebSockets and its named room starter                                                                                 |
| Summarize, generate or understand text/images/audio/video; send email; scrape/render pages; search documents; run bounded compute | `cloudflare-platform-managed-services`, then only the focused service skill it names                                                                                               |
| Login, users, sessions, magic links, one-time codes or passkeys                                                                   | `cloudflare-platform-managed-service-auth`: platform auth, six-digit code UI and logout; passkeys through `sign-in-parts`; never custom token tables, auth emails or WebAuthn code |
| Other Apps, Flows or agents use this App's operations, events, inputs or skills                                                   | `apps-and-websites` resource `references/app-integration.md`; an App's own MCP server needs no Think binding or agent SDK                                                          |
| An AI assistant, MCP connections to other Apps, or Apps that create private child Apps                                            | `cloudflare-platform-runtime-agents`; use the managed Think binding for agent loops and child-App creation                                                                         |
| Images, fonts, audio/video, PDFs, WASM or other files that ship with the App; later uploads or generated media                    | `assets-and-media`: source Asset handles/raw upload sessions versus runtime storage/libraries                                                                                      |
| End users upload or share images/video                                                                                            | `cloudflare-platform-content-moderation`: offer the suitable workflow and explain its cost before adding moderation                                                                |
| 3D, WebGL or games                                                                                                                | `three-d-apps-and-games`                                                                                                                                                           |
| Unsure which primitive or manifest binding fits                                                                                   | `cloudflare-platform-router` and `cloudflare-platform-bindings`                                                                                                                    |

All capabilities use Firecloud's intent manifest. Type declared bindings in the
Worker `Env`. Browser code calls same-origin App routes; managed-service calls
run on the server and forward only the incoming signed `X-Firecloud-Actor-*`
headers. Load the service/auth contract before writing those routes. Never use
raw provider credentials, `env.AI`, raw `service`/`workflow` bindings, invented
internal URLs, or an app-local simulation of a missing platform capability.

Does someone name a product or service the App should use, read from or add to,
even one you don't recognise? Call `find_connectors` with that name first, before
any code or tables, then read `cloudflare-platform-service-bindings` resource
`references/connectors.md`. The people using the App connect their own accounts,
or the App has one of its own that everyone using it reaches.
Never guess a service's calls, and never build your own copy of a service people
already have accounts on.

Need an API key, password, token, or other credential?
Generated App code must not receive it.

Custom HTTP Connections are not available here. Explain the boundary and keep
building the parts that are supported; do not put credentials into App code.

## Availability

Manifest acceptance alone does not prove a binding works. The generated summary
below is current platform evidence; load `cloudflare-platform-bindings` for
provider-specific support and options. Never present an unavailable feature as
working.

<!-- GENERATED:resource-provider-summary:start -->

Preview-ready generated-app bindings: `app_config`, `connector`, `connection`, `app_events`, `ai_service`, `flow_binding`, `user_files`, `documents`, `versioned_content`, `email_service`, `media_service`, `image_library`, `video_library`, `sandbox_task`, `think_agent`, `browser_service`, `browser_rendering`, `worker_loader`, `d1`, `durable_object_namespace`, `kv_namespace`, `r2_bucket`, `queue`, `app_workflow`, `telemetry_dataset`, `ratelimit`, `request_guard`, `notifications`, `semantic_service`, `vector_index`, `knowledge_index`.
Preview blocks unavailable bindings: `images`.
Registered but not yet available in the generated-app manifest: Secret reference (`secret_ref`), Raw Images binding (`raw_images_unavailable`).
Refused in every App manifest: `service`, `workflow`. Firecloud adds service bindings itself, under its own binding types.

<!-- GENERATED:resource-provider-summary:end -->

For architecture details and anti-patterns, read this skill's bundled
`references/architecture.md` with `read_skill_resource`, or activate the focused
skill in the table. Before calling a nontrivial App complete, use the relevant
parts of `cloudflare-platform-review-checklist` and exercise its real behavior.

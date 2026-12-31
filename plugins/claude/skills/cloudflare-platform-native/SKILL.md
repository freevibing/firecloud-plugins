---
name: "cloudflare-platform-native"
description: "Choose a capability for saved data, sign-in, AI, live use, media, email, another product or an API key. Check who can sell, marketplace sellers, split payments, release on approval, transfers and checkout demos."
---

# Choose the capability the App needs

Find what the App must do in the list, load the skill named there, and follow it before
you write the code. Go by what the person wants to happen; they need not know a service's
name. A static page, or an API that keeps nothing, needs none of these. The name in brackets
is the binding to declare.

Read a skill with `read_skill` and its URI, such as
`skill://firecloud/platform/cloudflare-platform-data-storage/SKILL.md`; put a
resource's path, such as `references/d1-records.md`, in place of `SKILL.md`. In a
filesystem installation, open the same files in the skill's directory.

## Keep data and files

- Save records, lists or anything to search and filter, also shared between people:
  `cloudflare-platform-data-storage` (`d1`). Sharing alone needs no live updates.
- Files that ship with the App, and files uploaded or made later: `assets-and-media`.
- Pictures or videos to store, resize or play: `cloudflare-platform-media-libraries`
  (`image_library`, `video_library`).
- A private folder for each signed-in person: `cloudflare-platform-user-files` (`user_files`).
- Word, PDF and spreadsheet documents: `cloudflare-platform-documents` (`documents`).
- Content with drafts, approval and history: `cloudflare-platform-versioned-content`
  (`versioned_content`).

## People and live use

- Sales, commissions, transfers or a checkout demo: read `references/selling.md`
  before building. A connector cannot grant payment authority.
- Sign-in, users, sessions, codes or passkeys: `cloudflare-platform-managed-service-auth`;
  passkeys also need `sign-in-parts`. Never write token tables, sign-in emails or WebAuthn.
- Chat, presence, multiplayer or anything that updates live: `cloudflare-platform-realtime`
  (`durable_object_namespace`).
- Voice, video or screen calls between people: `cloudflare-platform-calls` (`calls`).
  Never write WebRTC.
- Visitors who upload or share pictures or video: `cloudflare-platform-content-moderation`.
  Offer it and say what it costs before you add it.
- 3D, WebGL or a game: `three-d-apps-and-games`.

## AI

- Write, summarize, understand or make text, pictures, video, speech or music, or talk live:
  `cloudflare-platform-ai-service` (`ai_service`).
- Search documents, or answer from them with sources: `cloudflare-platform-knowledge-index`
  (`knowledge_index`).
- Embeddings or ranking for a search of your own: `cloudflare-platform-semantic-service`
  (`semantic_service`).
- An assistant that talks, uses tools or connects to other Apps, or an App that makes private
  child Apps: `cloudflare-platform-runtime-agents` (`think_agent`).

## Do work on the server

- Send email: `cloudflare-platform-email-service` (`email_service`).
- Cut, join or transcribe media: `cloudflare-platform-media-service` (`media_service`).
- Screenshots, PDFs of pages, reading other websites: `cloudflare-platform-browser-service`
  (`browser_service`).
- A short script or file conversion: `cloudflare-platform-compute-tasks` (`sandbox_task`).
- Long work of the App's own, step by step: `cloudflare-platform-bindings`, resource
  `references/app-workflows.md` (`app_workflow`).

## Work with other Apps and services

- Let other Apps, Flows or assistants use this App: `apps-and-websites`, resource
  `references/app-integration.md`. This needs no assistant and no agent SDK.
- Start a Firecloud Flow, or call something outside Firecloud:
  `cloudflare-platform-service-bindings` (`flow_binding`, `connector`, `connection`).

Could two of these both do it? `cloudflare-platform-router` compares similar options. This
skill's `references/architecture.md` has the steps for adding any of them.

## Rules for every capability

- Declare the binding in `firecloud.json` and type it in the Worker's `Env`.
- The browser calls the App's own routes. The server calls the service and passes on only the
  signed `X-Firecloud-Actor-*` headers of the incoming request.
- If a capability costs credits, read `cloudflare-platform-managed-services` first: it says
  who pays and what to show when credits run out.
- Never use provider keys, `env.AI`, raw `service` or `workflow` bindings, or invented
  internal addresses, and never imitate a missing capability inside the App.

## When the person names a product or service

Call `find_connectors` with that name first, before any code or tables, even for a name you
do not recognise. Then read `cloudflare-platform-service-bindings`, resource
`references/connectors.md`. The people using the App connect their own accounts, or the App
has a shared login that cannot move money. A chat connection gives the App no access.
Never guess calls or build your own copy of a service people already use.

## When something needs a key or password

Does the App need an API key, password, token or other credential?
Generated App code must not receive it. Never request or paste credentials in chat.

Check `get_platform_capabilities` for a `connections` topic. If listed, follow it
and the live `cloudflare-platform-service-bindings` skill for secure setup and App
permission. Otherwise continue without credentialed HTTP calls.

## What is available now

This summary is generated from the platform. A manifest that is accepted does not prove a
binding works or that this caller can set one up. `cloudflare-platform-bindings`
has each binding's options.

<!-- GENERATED:resource-provider-summary:start -->

Preview-ready generated-app bindings: `app_config`, `connector`, `connection`, `app_events`, `ai_service`, `flow_binding`, `user_files`, `documents`, `versioned_content`, `email_service`, `media_service`, `image_library`, `video_library`, `sandbox_task`, `think_agent`, `browser_service`, `browser_rendering`, `worker_loader`, `d1`, `durable_object_namespace`, `kv_namespace`, `r2_bucket`, `queue`, `app_workflow`, `telemetry_dataset`, `ratelimit`, `request_guard`, `notifications`, `calls`, `semantic_service`, `vector_index`, `knowledge_index`.
Preview blocks unavailable bindings: `images`.
Registered but not yet available in the generated-app manifest: Secret reference (`secret_ref`), Raw Images binding (`raw_images_unavailable`).
Refused in every App manifest: `service`, `workflow`. Firecloud adds service bindings itself, under its own binding types.

<!-- GENERATED:resource-provider-summary:end -->

Before you call a larger App complete, use the parts of
`cloudflare-platform-review-checklist` that match it.

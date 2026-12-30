---
name: "cloudflare-platform-review-checklist"
description: "Review an App before completion: bindings, state, assets, service boundaries and behavioral proof; use only the sections matching its capabilities."
---

# Review the App before completion

Check the common requirements, then only the capability sections the App uses.
Reuse contracts already loaded during implementation. A failed check points to
its owning skill below; do not load unrelated services just to finish a review.

## Common requirements

- Inspect the actual manifest and `Env`: every used binding is declared, typed
  and available in preview/publish. No invented resource IDs, raw `service` or
  `workflow` bindings, or hardcoded Firecloud-internal public URLs. See
  `cloudflare-platform-bindings`.
- Keep Worker/server code separate from browser code, with small modules and
  shared protocol types. User-facing interactive UI uses `/app/src/client.tsx`
  and TSX/JSX components, with a minimal `/app/public/index.html` shell.
  No authored app JavaScript in `/app/public`, HTML-string UI in `.ts` files,
  or blocking `prompt`, `alert`, `confirm` and `beforeunload` interactions.
  Server-only shapes are for APIs, redirects, webhooks, machine endpoints or
  explicitly requested simple server-rendered/status pages. See
  `apps-and-websites` resource `references/app-structure.md`.
- Use Worker handlers, not an Express/Node server. Persist critical data;
  neither process memory nor a local filesystem is a durable shared store.

## Saved data and realtime

Use `cloudflare-platform-data-storage` for storage choices and migrations:
D1 for relational records, R2 for files, KV for eventually consistent values,
and Durable Object storage for strongly consistent entity state. Use a Queue
for asynchronous messages, Firecloud Flow for approved durable processes, and
managed retrieval contracts for semantic search.

For live coordination, check `cloudflare-platform-realtime` and its room starter:

- One Durable Object per room/session/document/entity, extending
  `DurableObject<Env>` with `this.ctx`/`this.env`, a declared `className` and
  a class re-export from the Worker entrypoint.
- `DurableObjectNamespace<ClassName>`; Worker calls use the class's methods
  with plain data, WebSocket upgrades use `fetch()` with matching
  `websocket_routes`, and there is no global in-memory WebSocket hub.
- Browser WebSockets use `wss://` only. Keep/accept the pair's server side in
  the object and return the client side in the 101 response.
- Hibernating sockets use `webSocketMessage`, `webSocketClose` and
  `webSocketError`, not server-side message event listeners. Restore durable
  state before handling events and persist committed changes.
- Matching client/server messages, initial state, remote mutations, profile
  changes, reconnect/reload and close/presence cleanup are exercised with two
  independent clients. A connected socket, element count or style assertion
  does not prove synchronization.

## Assets and files

Use `assets-and-media` to check the lifecycle:

- Authored public files are source assets under `/app/public`; the builder
  creates immutable deployment assets. Later uploads/generated media live in
  R2, Image Library, Video Library or another runtime Resource.
- Binary bytes use raw upload/attachment surfaces and opaque Asset handles,
  never chat, JSON/RPC/MCP, Durable Object state or text file-write tools.
- No private workspace, attachment, staging, object-store or signed-upload path
  is exposed as a public URL. No growing runtime media goes into build bundles.
- Inspect the platform Asset report from typecheck/preview, fix hard findings
  and preserve warnings. Do not guess limits or make warnings hard failures.

## Managed services and identity

Use `cloudflare-platform-managed-services` and only the selected service
contract. `cloudflare-platform-managed-service-auth` owns the forwarding helper
and sign-in UI.

- Calls run in server routes and forward only the incoming signed actor headers;
  Think also needs its configured `X-Firecloud-Agent-Config`. No raw `env.AI`,
  provider keys, email-provider secrets, direct provider URLs or browser MCP
  credentials. Keep public/private API contracts and server helpers separate.
- Each paid use has its own binding and builder-facing `description`. Who pays
  is platform configuration, never an App-code decision. For requested free or
  no-sign-in use, select the builder with `set_who_pays`.
- Call a paid use signed in or not. Show the App's sign-in on `401`
  `runtime_actor_required`, and the plain service `error` on `402` `use_paused`
  or `daily_share_used`. Preserve response status, structured errors and traces.
- If sign-in is needed, use the platform auth endpoints, a six-digit code
  widget after requesting a link, and visible logout. Do not create custom
  auth tokens, emails, verification routes or session cookies.

- Include balance/top-up UI and `402 insufficient_runtime_credits` recovery
  before the first happy-path test; `ai-credits-widget` owns this contract.

## Agents, MCP and child Apps

For an assistant, use `cloudflare-platform-runtime-agents`; for an App's own
operations, use `apps-and-websites` resource `references/app-integration.md`.

- Use supported client hooks and managed loops, not custom chat/MCP protocols.
  An App's own MCP server uses top-level `mcpServer` and the platform endpoint;
  do not write `/api/mcp` imitations or hand-written `POST /mcp` handlers.
- Forwarded MCP tools use `source: "mcp_connection"`, `connection`, `targetTool`
  and `requiredScopes` as appropriate. Keep signed `appIdentity` and
  `FIRECLOUD_RUNTIME_METADATA` server-side; background sibling-App calls need
  `X-Firecloud-App-Identity` when there is no user identity to forward.
- Read-only platform metadata uses the `platform` MCP connection with minimal
  scopes. Those reads do not grant creation, editing, preview or publish.
- Child-App creators use `cloudflare-mini-app-creator-starter` and the real
  Platform MCP child-App capability/tools. No AI_PROXY plus R2 fake previews,
  app-local `/preview/:id` pages or routes pretending to create Apps.

## User-content moderation

Use `cloudflare-platform-content-moderation` and
`cloudflare-moderated-user-media-starter` when end users upload or share media.

- Offer moderation, obtain the owner's choice and disclose credit costs before
  adding it. Text moderation is owner-requested, report-triggered or a high-risk
  gate, not automatic processing of every message/comment.
- Verify the uploader sees pending and rejected items and authorized reviewers
  can act. Approval alone never grants access. Check public listings, private
  downloads and revocation as different viewers, including direct file links.
- Preserve `moderation_request_id`, `moderation_reason`, `moderation_code` and
  `moderation_checked_at`, with billing and error states.

## Proof and handoff

Follow `apps-and-websites` resource `references/build-and-verify.md` and
`testing-playwright` for execution and assertions:

- Typecheck code changes, build the requested preview and inspect its smoke
  result. `out_of_credits` means the server did not run: report the need to add
  credits and preview again; do not change code to fix that outcome.
- Save Playwright tests for meaningful interactions and API behavior. Exercise
  the action, check its result and cover relevant failure and recovery states.
  Let presentation change unless required. Check trivial controls in the
  preview. Static pages need smoke and visual checks only.
- Collect failures with platform/browser tools or isolated debug sessions;
  use `apps-and-websites` resource `references/debug-and-browse.md`. Do not ask
  the user to paste diagnostics or screenshots those tools can collect. Remove
  temporary instrumentation before promoting the fix; ask only for product
  choices that cannot be inferred.
- Describe what the person can now do, provide the actual preview and report
  verification results or unproved outcomes. Explain architectural choices
  when they help the person understand a meaningful tradeoff.

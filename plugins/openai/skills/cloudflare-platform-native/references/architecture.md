# Architecture reference

Use the focused capability skill from `cloudflare-platform-native` first.
This reference preserves the architecture entry point; detailed APIs and
examples belong to those skills. For competing design choices, activate
`cloudflare-platform-router`.

## Before implementation

1. Inspect the existing manifest (`/app/firecloud.json`,
   `/app/freevibing.manifest.json` or `/app/bindings.json`), package.json,
   Worker entrypoint and `Env` types.
2. Identify what must be saved, coordinated, called or run later. Ordinary
   shared records can use D1 and HTTP; live coordination uses Durable Objects.
3. Check `cloudflare-platform-bindings` for actual availability. Declare the
   chosen resources and type them in `Env` before using them. Firecloud's intent
   manifest is not Wrangler configuration; a type declaration grants nothing.
4. Load only the capability contract needed. For cross-App MCP, events, inputs
   and skills, use `apps-and-websites` resource `references/app-integration.md`.
5. Implement and follow `apps-and-websites` resource
   `references/build-and-verify.md`; prove behavior before completion.

## Boundaries that apply across capabilities

- Keep critical state in durable storage, never authoritative global Worker
  memory. Use one Durable Object per coordinated entity; its stub calls,
  class exports, WebSocket routes and hibernation contract live in
  `cloudflare-platform-realtime`.
- Separate source/deployment assets from files created after deployment.
  `assets-and-media` owns binary transport, public paths and runtime storage.
- Use Firecloud binding types for managed services, never raw `service` or
  `workflow` bindings, internal public URLs, `env.AI` or provider credentials.
  `cloudflare-platform-service-bindings` owns that access boundary.
- Browser code calls same-origin App routes. Server code forwards only the
  incoming signed actor headers allowed by
  `cloudflare-platform-managed-service-auth`; use its helper instead of
  forwarding every header with an `x-firecloud-` prefix. That skill also owns
  sign-in, six-digit verification and logout UI.
- `cloudflare-platform-managed-services` owns who pays and `401`/`402` recovery.
  A builder-paid use can serve visitors without sign-in; let the service
  response determine the recovery UI.

For the billing balance, top-up and `insufficient_runtime_credits` contract,
load `ai-credits-widget`.

## Credentials and external connections

Generated App code must not receive API keys, passwords, tokens or other
credentials, including in manifests, logs or Flow payloads.

Custom HTTP Connections are unavailable here. Explain the boundary and
continue with the supported parts.

Never use `secret_ref`, a plaintext getter or generic credentialed fetch.
External database and mTLS profiles are paused for generated Apps until a
credential-safe broker exists; do not use a raw connection string or certificate.

Before completion, use the relevant sections of
`cloudflare-platform-review-checklist`. Its checks route to the same owners;
do not substitute a build or successful page load for proof of the feature.

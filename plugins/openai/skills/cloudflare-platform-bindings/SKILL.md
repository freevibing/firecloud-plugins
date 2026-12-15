---
name: "cloudflare-platform-bindings"
description: "Declare and type Firecloud bindings; current availability and routes to focused capability contracts, with detailed provider examples on demand."
---

# Binding-First Cloudflare Apps

Cloudflare apps should be designed around explicit bindings. In generated apps, `/app/firecloud.json` is a **Firecloud intent manifest**, not raw `wrangler.jsonc` or raw Cloudflare upload metadata.

The generated app declares what it needs:

```json
{ "type": "durable_object_namespace", "name": "ROOMS", "className": "Room" }
```

The Firecloud host is responsible for translating that intent into Cloudflare upload metadata, resource creation, and migrations when the app is published. Do not present `firecloud.json` snippets as canonical Cloudflare configuration.

## Required behavior

Before code that uses a Cloudflare resource:

1. Inspect the app manifest:
   - `/app/firecloud.json`
   - `/app/freevibing.manifest.json`
   - `/app/bindings.json`
2. Inspect existing `Env` types.
3. Add missing bindings to the manifest.
4. Type the binding in `Env`.
5. Use the binding in code.

Do not assume a binding exists.

## Deployment assets are not bindings

An authored public file under `/app/public` is a source asset. The builder turns
it into an immutable deployment asset owned by the App artifact; generated code
does not need or receive an R2/static-assets binding for it. Binary source bytes
must use the platform Asset upload/attachment lifecycle and opaque handles, not
base64 in JSON/RPC/MCP or text file-write tools.

An R2, Image Library, or Video Library binding owns **runtime assets** created or
uploaded after deployment. Use those bindings for user uploads, generated media,
attachments, and exports. Do not place growing runtime data in `/app/public` or
copy it into every deployment bundle.

## Availability, not just manifest acceptance

<!-- GENERATED:resource-provider-availability:start -->
The Resource Provider registry currently accepts:

```txt
app_config
connector
connection
app_events
ai_service
flow_binding
user_files
documents
versioned_content
email_service
media_service
image_library
video_library
sandbox_task
think_agent
browser_service
browser_rendering
worker_loader
d1
durable_object_namespace
kv_namespace
r2_bucket
queue
app_workflow
telemetry_dataset
ratelimit
request_guard
notifications
images
semantic_service
vector_index
knowledge_index
```

| Availability | Types |
| --- | --- |
| Available in preview and publish | `app_config`, `connector`, `connection`, `app_events`, `ai_service`, `flow_binding`, `user_files`, `documents`, `versioned_content`, `email_service`, `media_service`, `image_library`, `video_library`, `sandbox_task`, `think_agent`, `browser_service`, `browser_rendering`, `worker_loader`, `d1`, `durable_object_namespace`, `kv_namespace`, `r2_bucket`, `queue`, `app_workflow`, `telemetry_dataset`, `ratelimit`, `request_guard`, `notifications`, `semantic_service`, `vector_index`, `knowledge_index` |
| Parsed but blocked in preview | `images` |
| Registered but unavailable | Secret reference (`secret_ref`), Raw Images binding (`raw_images_unavailable`) |
| Refused in preview and publish; see `cloudflare-platform-service-bindings` | `service`, `workflow` |
<!-- GENERATED:resource-provider-availability:end -->

Do not call a blocked or unavailable type supported merely because it parses. Generated
apps must not depend on those types until their Resource provider implements a
safe preview and published lifecycle. If the user's requested proof requires
one, report the blocker instead of building a local substitute or publishing
just to bypass preview.

## Type the declared resource

Keep `Env` close to the Worker entry or in a small shared `env.ts`. Declare only
bindings the App uses, with stable descriptive names. D1 uses `D1Database`, KV
uses `KVNamespace`, R2 uses `R2Bucket`, and Durable Objects use
`DurableObjectNamespace<ClassName>`, and the Worker calls the class's methods on
the stub with plain data.
For managed services prefer the starter's type-only imports from
`./firecloud-services`. Read `cloudflare-platform-service-bindings` for the
calling pattern and the service skill for supported methods. Keep `fetch` for
streaming, HTTP forwarding and file bytes.

Add `@cloudflare/workers-types` to `devDependencies` and
`"types": ["@cloudflare/workers-types"]` to `tsconfig.json` when using these
runtime types. React Apps also need `@types/react` and `@types/react-dom`.

Use `/api/*` for backend routes by default. Add other server/loader/webhook
routes to `assets.run_worker_first` when needed; full-stack React Router Apps
usually need `["/*"]`.

## Load the chosen capability only

- Records or shared data: `cloudflare-platform-data-storage` includes the D1
  manifest and directs schema changes to the migration contract.
- Realtime or Durable Objects: `cloudflare-platform-realtime` covers exports,
  fetch-based stubs and explicit `websocket_routes`.
- AI, email, media, files, search, compute or browser work:
  `cloudflare-platform-managed-services` routes to the specific service.
- Scoped external HTTP or approved Flow commands:
  `cloudflare-platform-service-bindings`.
- The App's own long work, step by step: read
  `read_skill_resource({ name: "cloudflare-platform-bindings", path: "references/app-workflows.md" })`.
- MCP tools, app events, inputs and skills: read
  `read_skill_resource({ name: "apps-and-websites", path: "references/app-integration.md" })`.
- Managed assistant loops or child-App creators:
  `cloudflare-platform-runtime-agents`.

For additional binding options, Queue handler examples, request-guard challenges
or runtime metadata, read
`read_skill_resource({ name: "cloudflare-platform-bindings", path: "references/provider-examples.md" })`.
In a filesystem installation, open the same relative path inside this skill.
Do not load every provider example just to declare a resource covered above.

Keep `*_CONFIG`, credentials and the runtime metadata's `appIdentity` on the
server. Forward signed actor headers for managed calls as the service contract
requires; caller-supplied identifiers do not grant access or billing authority.
Never invent resource IDs or grant a binding by putting its name in `Env`.

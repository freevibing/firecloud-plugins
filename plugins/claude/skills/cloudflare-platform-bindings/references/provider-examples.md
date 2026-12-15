# Detailed provider bindings

Read only when the focused capability skill does not cover the manifest or runtime contract you need. Availability is maintained in this skill's main instructions.

## Manifest examples

```json
{
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*"]
  },
  "websocket_routes": [
    {
      "pattern": "/ws/rooms/:roomId",
      "binding": "ROOMS",
      "objectId": ":roomId"
    }
  ],
  "bindings": [
    {
      "type": "durable_object_namespace",
      "name": "ROOMS",
      "className": "Room"
    },
    { "type": "d1", "name": "DB", "migrations": ["migrations"] },
    { "type": "kv_namespace", "name": "KV" },
    { "type": "r2_bucket", "name": "ASSETS" },
    {
      "type": "sandbox_task",
      "name": "COMPUTE",
      "profile": "general-linux-v1",
      "network": "none",
      "grants": ["run", "read", "cancel"],
      "limits": {
        "maxDurationSeconds": 120,
        "maxInputBytes": 16777216,
        "maxOutputBytes": 33554432
      }
    },
    {
      "type": "app_config",
      "name": "CONFIG",
      "values": { "API_ORIGIN": "https://api.example.com", "REGION": "eu" }
    },
    {
      "type": "connection",
      "name": "CUSTOMER_DIRECTORY",
      "connectionProfileId": "firecloud-connection-profile-id",
      "kind": "http_service"
    },
    {
      "type": "queue",
      "name": "JOBS",
      "consumer": {
        "maxBatchSize": 10,
        "maxBatchTimeoutSeconds": 5,
        "maxRetries": 3
      }
    },
    { "type": "ai_service", "name": "AI_PROXY" },
    { "type": "semantic_service", "name": "SEMANTIC" },
    {
      "type": "vector_index",
      "name": "SEARCH",
      "dimensions": 768,
      "metric": "cosine"
    },
    {
      "type": "knowledge_index",
      "name": "KNOWLEDGE",
      "searchMode": "hybrid",
      "chunkSize": 512,
      "chunkOverlap": 10
    },
    { "type": "app_events", "name": "APP_EVENTS" },
    { "type": "telemetry_dataset", "name": "TELEMETRY" },
    {
      "type": "ratelimit",
      "name": "RATE_LIMIT",
      "limit": 20,
      "period": 60
    },
    {
      "type": "request_guard",
      "name": "REQUEST_GUARD",
      "action": "contact_form"
    },
    {
      "type": "flow_binding",
      "name": "REPORT_FLOW",
      "flowId": "firecloud-flow-id",
      "operations": ["start", "status"],
      "maxRunsPerHour": 60,
      "maxConcurrentRuns": 5
    },
    { "type": "email_service", "name": "EMAIL_SERVICE" },
    { "type": "media_service", "name": "MEDIA_SERVICE" },
    {
      "type": "image_library",
      "name": "IMAGES",
      "grants": ["create", "read", "list", "delete", "transform", "inspect"]
    },
    {
      "type": "video_library",
      "name": "VIDEOS",
      "grants": [
        "create",
        "read",
        "list",
        "delete",
        "transform",
        "inspect",
        "direct_upload"
      ],
      "requireSignedPlayback": true
    },
    {
      "type": "browser_service",
      "name": "BROWSER",
      "actions": ["markdown", "screenshot", "links"],
      "maxBrowserMs": 30000,
      "maxOutputBytes": 524288
    },
    {
      "type": "think_agent",
      "name": "APP_AGENT",
      "agentName": "app-assistant",
      "models": ["openai/gpt-5.4-nano", "openai/gpt-5.4-mini"],
      "mcpConnections": ["workspace-docs"],
      "mcpServers": [
        {
          "name": "workspace-docs",
          "url": "https://docs.example.com/mcp"
        }
      ]
    }
  ]
}
```

Generated App code is untrusted and must never receive reusable credentials.
`secret_ref`, `env.NAME.get()`, raw Hyperdrive connection strings, and generic
credentialed fetch are unavailable. Select an org-owned `http_service`
Connection profile and call one of its named operations. Firecloud's trusted
broker owns the origin, method, credential injection, input schema, redirect
policy, response size, and returned fields. Never invent a Connection profile
id or place credential values in `firecloud.json`.

Naming a Connection never lets the App use it. Whoever made the Connection, or a
workspace admin, allows this App on the App's page. Until then publishing is
refused with a sentence saying who can allow it; pass that sentence on as it is
and don't work around it.

Each operation's `access` says who a call acts for, and the broker checks it
before any credential is read. `signed_in`, the default, needs a signed-in
person using the App, and `owner` needs the App's owner. Pass the current request
so the host's signature for that person travels with the call:

```ts
const customer = await env.CUSTOMER_DIRECTORY.call(
  "getCustomer",
  { path: { customerId } },
  request,
);
```

Without that person the call is refused. `signed_in` does not choose whose record
a person may ask for; the App still checks that. Use `access: "app"` only for an
operation that public pages or scheduled work may reach with no person behind
them, because then the App itself decides who gets the result.

Cloudflare Secrets Store is reserved for Firecloud's low-cardinality platform
roots. Tenant credentials are managed through Firecloud Connections, but their
values never cross into generated browser or Worker code.

Preview and publish refuse raw `service` and `workflow` bindings, because either
would pick a Worker or Workflow by name in Firecloud's own account; Firecloud
adds service bindings itself, under its own binding types (see
`cloudflare-platform-service-bindings`). Raw `images` is absent from the
working example because it cannot pass preview today. Use `image_library`,
`video_library`, and `browser_service` for tenant-safe media and browser work. Queue, telemetry, Rate Limit, and Request Guard are first-class. Rate
Limit is fast abuse control, not exact quota or billing. Request Guard exposes
only a frozen verification facade plus its public site key and action;
Firecloud keeps the signed capability and provider secret behind the wrapper.
Generated code must never call Siteverify directly or receive
`TURNSTILE_SECRET_KEY`. Queue is
first-class: Firecloud gives it a version-isolated preview,
provisions/reuses it on publish, and dispatches a declared consumer to the
generated Worker's `queue` handler.

Use `flow_binding` only for a command whose acceptance, progress, cancellation,
or result matters to the caller. Emit an `app_events` fact for zero-to-many
reactions instead. A Flow capability binding never grants Flow discovery: its
`flowId` is resolved to the explicit draft during preview and to that Flow's
immutable callable capability during publication. Shared templates carry the
unbound declaration, not the destination owner's grant. Each `flow_binding` is
a paid use: see who pays in `cloudflare-platform-managed-services`.

For public forms, apply Rate Limit before Request Guard and perform the protected
mutation only after both decisions pass. Use a stable signed-in user, tenant, or
resource key for Rate Limit; do not default to IP addresses. The Request Guard
config is safe to pass back to its managed service but must not be parsed as
authority or replaced by browser input:

```ts
interface Env {
  RATE_LIMIT: RateLimit;
  REQUEST_GUARD: {
    createChallenge(input: { origin: string }): Promise<{
      challengeUrl: string;
      expiresAt: string;
      mode: "hosted_exact" | "runtime_verified";
      sessionId: string;
    }>;
    verify(input: { proof: string }): Promise<{
      code: string;
      success: boolean;
    }>;
  };
  REQUEST_GUARD_CONFIG: string;
  TELEMETRY: AnalyticsEngineDataset;
}

const admission = await env.RATE_LIMIT.limit({
  key: `${userId}:contact-form`,
});
if (!admission.success)
  return new Response("Too many requests", { status: 429 });

const verdict = await env.REQUEST_GUARD.verify({ proof: requestGuardProof });
if (!verdict.success)
  return new Response("Challenge required", { status: 403 });

env.TELEMETRY.writeDataPoint({
  blobs: ["contact_form", "accepted"],
  doubles: [1],
  indexes: [tenantBucket],
});
```

Create a challenge in a same-origin App server route. Derive the origin from
the incoming request URL; never accept an origin supplied in a JSON body:

```ts
export async function createChallenge(request: Request, env: Env) {
  const challenge = await env.REQUEST_GUARD.createChallenge({
    origin: new URL(request.url).origin,
  });
  return Response.json(challenge, {
    headers: { "Cache-Control": "no-store" },
    status: 201,
  });
}
```

Open the returned Firecloud challenge URL from a direct user gesture. Accept a
proof only from that exact challenge origin, popup, and session. Send the
short-lived proof immediately to the protected same-origin route:

```ts
async function getRequestGuardProof() {
  const popup = window.open(
    "about:blank",
    "firecloud-request-guard",
    "popup,width=460,height=620",
  );
  if (!popup) throw new Error("Allow the confirmation window to continue.");

  const response = await fetch("/api/request-guard/challenge", {
    method: "POST",
    credentials: "same-origin",
  });
  if (!response.ok) {
    popup.close();
    throw new Error("The confirmation check is unavailable.");
  }
  const challenge = await response.json();
  const challengeOrigin = new URL(challenge.challengeUrl).origin;
  popup.location.replace(challenge.challengeUrl);

  return new Promise<string>((resolve, reject) => {
    const finish = (error: Error | null, proof?: string) => {
      window.clearTimeout(timeout);
      window.removeEventListener("message", onMessage);
      popup.close();
      if (error) reject(error);
      else resolve(proof!);
    };
    const onMessage = (event: MessageEvent) => {
      if (
        event.origin !== challengeOrigin ||
        event.source !== popup ||
        event.data?.type !== "firecloud.request-guard.proof" ||
        event.data?.sessionId !== challenge.sessionId ||
        typeof event.data?.proof !== "string"
      )
        return;
      finish(null, event.data.proof);
    };
    const timeout = window.setTimeout(
      () => finish(new Error("The confirmation check expired.")),
      300_000,
    );
    window.addEventListener("message", onMessage);
  });
}
```

`REQUEST_GUARD_CONFIG` remains public compatibility metadata. Do not render its
site key directly for new integrations: `hosted_exact` deliberately runs the
widget on Firecloud's trusted challenge origin so customer domains need no
provider allowlist entry. Generated Apps do not choose or override the mode.
Firecloud retains the signed capability, provider secret, exact-origin registry
check, and single-use proof state.

Start from an App server route with the incoming request and a stable key.
Reuse the same key on retries. Use `"app"` only for work the App starts on its own.

```ts
interface Env {
  REPORT_FLOW: import("./firecloud-services").Flow;
}

const result = await env.REPORT_FLOW.start(
  { idempotencyKey: operationId, input: { documentId } },
  request,
);
```

A start answers `401` with code `runtime_actor_required` when people pay for
the Flow and nobody is signed in: show the App's sign-in. When the builder pays,
it answers `402` with code `use_paused` or `daily_share_used` once their monthly
limit or the person's share for the day is used: show its plain `error`. Work
the App starts on its own, with no request behind it, sends no actor headers:
it starts only when the builder pays for that Flow, and counts as one person. A
Flow with a `think_step` needs a signed-in person.

The start response is asynchronous. Read status and the declared output with
`await env.REPORT_FLOW.status(runId, request)`. Use
`await env.REPORT_FLOW.cancel(runId, request)` only when the manifest grant
includes `cancel`. Never decode or expose `*_CONFIG` to browser code. The token
names one revocable, quota-bounded capability and contains no Flow graph,
provider credential, or arbitrary Flow authority.

## Runtime identity and operation correlation

Firecloud injects the same informational runtime metadata binding in preview
and published Workers. Do not declare or override this reserved binding:

```ts
type FirecloudRuntimeMetadata = {
  appId: string;
  appIdentity: string | null;
  deploymentKind: "preview" | "published";
  platformEnvironment: "local" | "dev" | "staging" | "production";
  runtimeAppId: string;
  version: string;
  workerVersion: {
    id: string;
    tag: string;
    timestamp: string;
  } | null;
};

interface Env {
  FIRECLOUD_RUNTIME_METADATA: FirecloudRuntimeMetadata;
}

export default {
  async fetch(_request: Request, env: Env) {
    const { appId, deploymentKind, version, workerVersion } =
      env.FIRECLOUD_RUNTIME_METADATA;
    return Response.json({ appId, deploymentKind, version, workerVersion });
  },
} satisfies ExportedHandler<Env>;
```

The descriptive fields help an owner or support agent identify which App version
handled a request. They carry no authority: never use `appId`, `runtimeAppId`,
`version`, or `deploymentKind` to authorize a user, select another tenant, or
construct a capability token.

`appIdentity` is different, and it is the one field that is a credential. It is
a Firecloud-signed statement of which App this is and which organisation owns
it, used when the App calls a sibling App's MCP server with nobody signed in.
Treat it exactly like a `*_CONFIG` token: keep it in server code, send it only
in the `X-Firecloud-App-Identity` request header, and never return, log, or
embed it anywhere a browser can read it. Do not send the whole metadata object
to browser code; pick the descriptive fields you actually need, as above. It is
`null` when the platform has no signing secret configured, which is why calling
code must handle the missing case rather than assume it.

Managed-service responses may include `X-Firecloud-Operation-Id`,
`X-Firecloud-Trace-Id`, and `X-Firecloud-Parent-Operation-Id`. Preserve or log
these identifiers when the App needs support/debug visibility, but do not accept
caller-supplied values as trusted authorization, billing, or quota context.
Firecloud creates the trusted context at the managed boundary. A stable
idempotency key returns the original operation and trace rather than creating a
second unit of work.

Firecloud Queue producers are JSON-first in both preview and publish. Calling
`env.JOBS.send(value)` or omitting `contentType` in `sendBatch` uses `json` so
the same message crosses the Firecloud consumer boundary in both environments.
Use explicit `text` or `bytes` content types where needed. Treat raw V8-only
structured-clone payloads as outside the portable generated-app contract.

```ts
export interface Env {
  JOBS: Queue<{ jobId: string }>;
}

export default {
  async fetch(_request: Request, env: Env) {
    await env.JOBS.send({ jobId: crypto.randomUUID() });
    return Response.json({ queued: true }, { status: 202 });
  },

  async queue(batch: MessageBatch<{ jobId: string }>) {
    for (const message of batch.messages) {
      await processJob(message.body);
      message.ack();
    }
  },
} satisfies ExportedHandler<Env>;
```

Queue consumers are at-least-once. Make handlers idempotent, acknowledge only
completed work, and call `retry()` (optionally with `delaySeconds`) for work that
should be attempted again. Configure an optional `deadLetterBinding` declared
as another Queue binding when exhausted jobs must remain inspectable/replayable.

Use `/api/*` for backend/fetch endpoints by default. If the app uses different
server routes, webhooks, RPC endpoints, or a full-stack framework with loaders,
add those routes to `assets.run_worker_first`; React Router-style full-stack apps
usually need `["/*"]` so document and loader/data requests reach the Worker.

Call a Durable Object from the Worker by calling the class's own methods on its
stub, as in `stub.recordStage(stage)`. Pass and return plain data: strings,
numbers, booleans, `null`, arrays, plain objects, `Date`, `Map`, `Set` and
`ArrayBuffer`. Use the stub's `fetch` when you forward an HTTP request as it is,
above all a WebSocket upgrade.

For WebSockets backed by Durable Objects, also declare `websocket_routes`. The
preview runtime cannot pass a WebSocket object through the top-level Worker
Loader RPC boundary, so it uses these explicit routes to forward upgrade
requests directly to the intended Durable Object while keeping published Workers
for Platforms behavior flexible. Do not assume `/ws`; choose the path the app
actually uses. Supported route patterns use literal segments, `:params`, and a
final `*` wildcard. `objectId` can reference params with `:roomId` or `{roomId}`
and wildcards with `$1`:

```json
{
  "websocket_routes": [
    {
      "pattern": "/live/:documentId",
      "binding": "ROOMS",
      "objectId": ":documentId"
    },
    { "pattern": "/socket/*", "binding": "ROOMS", "objectId": "$1" }
  ]
}
```

Use the exact field names supported by the Firecloud manifest planner. In this repository, Durable Object class names use `className` in the app manifest and must become `class_name` in Cloudflare Worker metadata during host-side planning. Write manifest file references relative to the app root. Every D1 binding must include `migrations`. For D1, prefer `"migrations": ["migrations"]`; folder references expand to all contained `.sql` files in alphabetical order, so use numeric prefixes like `0001_schema.sql`. Explicit files such as `"migrations/0001_comments.sql"` also work. Common variants like `"./migrations"`, `"/migrations"`, `"./migrations/0001_comments.sql"`, and `"/migrations/0001_comments.sql"` are accepted, but the root-relative form without a prefix is preferred.

For Durable Objects, `className` is mandatory in this platform manifest because the preview/publish runtime uses it to export and attach the generated Durable Object class. The generated class should normally be written as `export class Room extends DurableObject<Env>` and exported from the Worker bundle. The host generates/maintains Cloudflare DO migrations; the app should not attempt to hand-write migration history in `firecloud.json` unless the platform explicitly adds that capability.

Type the binding with the class, `DurableObjectNamespace<Room>`, so calls on the stub typecheck. The same calls work in preview, in the published App and on the owner's own server:

```ts
// Worker route
const stub = env.ROOMS.getByName(roomId);
const result = await stub.recordStage(stage);

// Durable Object class
export class Room extends DurableObject<Env> {
  async recordStage(stage: string) {
    await this.ctx.storage.put("stage", stage);
    return { stage, savedAt: new Date() };
  }
}
```

The object's event handlers (`alarm`, `webSocketMessage`, `webSocketClose`, `webSocketError`) are not methods to call on a stub. Give the first call to a new Durable Object instance a generous timeout: the facet cold-loads the app worker before your class runs, which can take several seconds after a deploy.

For top-level `mcpServer.tools`, supported `source` values are `route`, `platform`, `generated_code`, and `mcp_connection`. Use `route` with an absolute `handler` path for tools implemented by this app. Use `mcp_connection` for zero-AI passthrough to a platform registry MCP connection; declare `connection`, optional `targetTool`, optional `requiredScopes`, and do not implement a handler route or raw `fetch()` to another app's `/mcp`.

Top-level app surface contract fields are also supported:

- `appEvents`: typed events this app emits, which a Firecloud Flow can trigger on.
- `appInputs`: typed commands this app can receive from the rest of Firecloud. Use `adapterKind: "app_mcp_tool"` with `adapterConfig.toolName` when the input is backed by an app MCP tool.
- `appSkills`: inline guides or source-scoped imports into the App's locked skill catalogue. Configure package/approved-registry sources in `skillSources`, then select independently with `think_agent.skills` and `mcpServer.skills`. Read `apps-and-websites` resource `references/app-integration.md` for the package scaffold and defaults.

Events, inputs and legacy inline skills are indexed on preview/publish for their
existing Flow/Agent grant interfaces. Imported private skill packages stay in the
artifact catalogue and are exposed only to their selected consumers.

## Env typing pattern

```ts
export interface Env {
  ROOMS: DurableObjectNamespace;
  DB: D1Database;
  KV: KVNamespace;
  ASSETS: R2Bucket;
  CONFIG: string;
  CUSTOMER_DIRECTORY: {
    call(
      operation: string,
      input?: unknown,
    ): Promise<{
      status: number;
      data: Record<string, unknown>;
    }>;
  };
  JOBS: Queue<{ jobId: string }>;
  APP_EVENTS: import("./firecloud-services").AppEvents;
  APP_EVENTS_CONFIG: string;
  REPORT_FLOW: import("./firecloud-services").Flow;
  REPORT_FLOW_CONFIG: string;
  AI_PROXY: import("./firecloud-services").ManagedAI;
  SEMANTIC: import("./firecloud-services").Semantic;
  SEARCH: Vectorize;
  KNOWLEDGE: import("./firecloud-services").Knowledge;
  KNOWLEDGE_CONFIG: string;
  EMAIL_SERVICE: Fetcher;
  MEDIA_SERVICE: import("./firecloud-services").MediaService;
  APP_AGENT: import("./firecloud-services").Assistant;
  APP_AGENT_CONFIG: string;
  API: Fetcher;
}
```

Keep `Env` close to the Worker entry point or shared from a small `env.ts` file.
When using Worker runtime/binding types, add `@cloudflare/workers-types` to
`devDependencies` and include it in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["@cloudflare/workers-types"]
  }
}
```

For React/TSX apps, also add companion type packages such as `@types/react` and
`@types/react-dom` whenever `react` and `react-dom` are dependencies.

## Naming

Prefer stable, generic names:

```txt
DB       relational database
KV       key/value namespace
ROOMS    Durable Object namespace for room/session objects
ASSETS   R2 bucket for runtime blobs/files (not authored deployment assets)
AI_PROXY platform-managed AI service
QUEUE    Queue producer/consumer binding
EMAIL_SERVICE platform-managed transactional email service
MEDIA_SERVICE platform-managed media composition service
APP_AGENT platform-managed runtime Think agent with declared tools/MCP connections
```

Avoid names tied to a prototype detail that may change.

## Anti-patterns

- Declaring a raw `service` or `workflow` binding. Preview and publish refuse both; use Firecloud's binding types (`cloudflare-platform-service-bindings`).
- Accessing `env.SOMETHING` without declaring it in the manifest.
- Declaring a `durable_object_namespace` without `className`.
- Adding a binding to the manifest but not typing it in `Env`.
- Encoding resource IDs directly in code.
- Sending binary/base64 payloads through chat, JSON, RPC, MCP, Durable Object
  state, or text file-write tools instead of using an opaque Asset handle and
  raw upload session.
- Exposing private workspace, attachment, staging, object-store, or signed-upload
  paths as public asset URLs.
- Treating runtime/user media as `/app/public` source or rebuilding the App to
  persist each upload.
- Giving generated apps raw `env.AI`; use `{ "type": "ai_service", "name": "AI_PROXY" }` and call `env.AI_PROXY.text(input, request)` for completed text.
- Reimplementing model/tool/MCP loops inside generated app code when `{ "type": "think_agent", "name": "APP_AGENT" }` can provide a platform-managed runtime agent binding.
- Using browser storage or process memory for data that must survive redeploys/restarts.

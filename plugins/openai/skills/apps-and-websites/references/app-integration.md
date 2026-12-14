# App integration: operations, events, inputs and skills

Load this reference when the App exposes stable operations through MCP, events or inputs, connects to another App, or shares domain guidance between assistants and external clients. A database alone does not require an AI assistant.

## Choose the integration

For binding availability, use `cloudflare-platform-bindings`. Add only the
capability the App needs:

- AI, email, media, files, search, compute or browser work:
  `cloudflare-platform-managed-services`, then its focused service skill.
- Managed AI assistants, tools/MCP connections or private child-App creators:
  `cloudflare-platform-runtime-agents`. Use its declared peer versions and
  signed runtime actor/config contract; an App MCP server alone needs no Think
  binding or client agent SDK.
- An approved Flow command with a needed result: a quota-bounded `flow_binding`
  through `cloudflare-platform-service-bindings`. Events are past-tense facts
  for zero-to-many reactions; do not simulate request/reply with correlated
  events or attach a raw `workflow`.

Managed services run from Worker routes with the incoming signed actor headers.
Keep credentials and `*_CONFIG` server-side, and handle billing as the selected
service skill requires. The generated App must not request raw `env.AI`.

## Expose App operations through MCP

If the app should be callable by another app through MCP, do not create a custom `/api/mcp` JSON API and do not hand-write a `POST /mcp` JSON-RPC switch. Declare a top-level `mcpServer` with `enabled: true`, `path: "/mcp"`, `"access": { "mode": "owner_private" }`, and tools. The `access` value must be an object; never write `"access": "public"` or any other string shorthand. Use `owner_private` for same-owner app-to-app, orchestrator, builder-agent, and Flow use. Only when the owner explicitly asks for public external MCP access, use `"access": { "mode": "public_oauth", "allowExternalOAuth": true }`; Firecloud supplies discovery, OAuth, PKCE, tokens, and exact resource validation, so generated app code must not implement an OAuth route or token store. For app-owned behavior use route-backed `tools[].handler` entries and implement only the handler routes as normal Worker `POST` routes that receive `{ tool, arguments, caller, target }`. The platform supplies the real MCP `server/discover`, `tools/list`, and `tools/call` protocol at `/mcp` for preview and published apps.

A route-backed tool names an absolute App path as its `handler`:

```json
{
  "mcpServer": {
    "enabled": true,
    "path": "/mcp",
    "access": { "mode": "owner_private" },
    "tools": [
      {
        "name": "add_item",
        "description": "Add an item to the list.",
        "handler": "/_firecloud/mcp-tools/add-item",
        "inputSchema": {
          "type": "object",
          "properties": { "name": { "type": "string" } },
          "required": ["name"]
        }
      }
    ]
  }
}
```

Firecloud calls that route server-side with `POST` and the envelope. Before trusting it, require `X-Firecloud-Mcp-Invocation: 1` and answer 403 without it: Firecloud strips reserved `X-Firecloud-Mcp-*` headers from ordinary App requests and sets this one only after MCP authorization, so a JSON body or a signed-in browser session proves nothing. Take ownership and provenance from the verified `caller`, never from an author or maker named in `arguments`; an `app_identity` caller is an App with no human maker. Validate the arguments, keep secrets out of the result, and return plain JSON, which Firecloud wraps as MCP text content.

```ts
if (request.headers.get("X-Firecloud-Mcp-Invocation") !== "1")
  return new Response("Use the MCP endpoint", { status: 403 });
```

## Declare events, inputs and App skills

For stateful or actionable apps, make composability the default unless the user asks for an isolated/static app. In `/app/firecloud.json`, expose:

- `mcpServer.tools` for stable app operations an agent or another app may call.
- `appEvents` for important mutations the app emits, such as `entry.created`, `order.paid`, or `file.uploaded`.
- `appInputs` for commands the rest of Firecloud can deliver, usually backed by an app MCP tool through `adapterKind: "app_mcp_tool"`.
- `appSkills` to import reusable domain packages; select their audiences as described below. Existing inline entries remain supported.

Example:

```json
{
  "appEvents": [
    {
      "name": "guestbook.entry.created",
      "label": "Entry created",
      "payloadSchema": {
        "type": "object",
        "properties": {
          "entryId": { "type": "string" },
          "message": { "type": "string" },
          "createdAt": { "type": "string" }
        },
        "required": ["entryId", "message", "createdAt"]
      },
      "subjectPath": "$.entryId",
      "correlationPath": "$.entryId"
    }
  ],
  "appInputs": [
    {
      "name": "create_reply",
      "label": "Create reply",
      "adapterKind": "app_mcp_tool",
      "adapterConfig": { "toolName": "create_entry" },
      "inputSchema": {
        "type": "object",
        "properties": { "message": { "type": "string" } },
        "required": ["message"]
      }
    }
  ],
  "appSkills": [
    {
      "name": "guestbook.reply-etiquette",
      "label": "Guestbook reply etiquette",
      "instructions": "Read recent entries before replying. Keep replies warm, concise, and clearly marked as the host's response.",
      "recommendedTools": ["list_entries", "create_entry"]
    }
  ]
}
```

## Share domain skills between consumers

When assistants or MCP clients need the same domain rules, write those rules once
as Agent Skills packages outside `public/`. Keep private role/system instructions
and interface-specific invocation instructions separate. A useful starting shape is:

```text
/app/.agents/skills/guestbook-basics/SKILL.md
/app/.agents/skills/guestbook-basics/references/entry-format.md
/app/.agents/skills/reply-etiquette/SKILL.md
```

For example, `guestbook-basics/SKILL.md` contains:

```md
---
name: guestbook-basics
description: Read guestbook entries and interpret their identities and reply state.
---

Read recent entries before choosing a target. Identify an entry by its stable ID;
display names are not unique. Check the committed reply state before replying.
See references/entry-format.md for the entry fields.
```

Put supporting references/assets in that package, with the actual domain examples.
A `references/` directory is supporting material, not another set of skills.
Package names must match their containing directory. Do not copy these bodies
into `firecloud.json`, private briefs or a second external manual.

Hosted App source packages use UTF-8 files, such as Markdown, JSON and SVG;
private binary or lossy-decoded source files are refused. Approved registry
bundles retain their binary resources. Own-server builds also preserve local
resource bytes. Keep all these resources outside `public/`.

Merge source imports and consumer selections into the App's existing manifest,
preserving its tools and other bindings:

```json
{
  "skillSources": [{ "id": "app", "type": "app", "root": ".agents/skills" }],
  "appSkills": [{ "source": "app", "all": true }],
  "bindings": [
    {
      "type": "think_agent",
      "name": "READER",
      "agentName": "guestbook-reader",
      "skills": [{ "source": "app", "names": ["guestbook-basics"] }]
    },
    {
      "type": "think_agent",
      "name": "WRITER",
      "agentName": "guestbook-writer",
      "skills": [{ "source": "app", "all": true }]
    }
  ],
  "mcpServer": {
    "enabled": true,
    "path": "/mcp",
    "access": { "mode": "owner_private" },
    "skills": [{ "source": "app", "names": ["guestbook-basics"] }]
  }
}
```

Source roots are relative to the manifest, so `.agents/skills` beside
`/app/firecloud.json` means `/app/.agents/skills`. An App-level import adds packages
to the build catalogue; each agent's `skills` and `mcpServer.skills` select from
that catalogue independently. Internal skills work with external MCP disabled
and with `appTools: []`. Granting an agent a package does not expose it externally.
Omitted selections retain legacy inline guides only; `[]` selects none. Select
new packages explicitly. Duplicate exposed names and missing references fail
instead of silently hiding one source behind another.

Imports and consumer selections use one of `names`, `paths`, `set` or `all` with
an explicit `source`. `names` are exact source keys; `paths` selects package
folders/globs, such as `["modelling", "export/**"]`. A configured registry source
uses `type: "registry"` and can narrow by `provider`. Import only approved,
authorized entries or named sets from that source; do not invent keys or search
unrelated private registries. Set membership expands at build time. A consumer
cannot name a set that was not imported into the catalogue.

When the builder offers `discover_skills`, use `target: "app"` with the requested
capability to show the customer eligible package keys, versions and files. Keep
their private packages. Copy each chosen package's `pins` entry into its registry
source, e.g. `{"id":"library","type":"registry","pins":{"guide":"<returned SHA-256>"}}`.
Select its exact key in `appSkills` and only the requested consumers. On updates
compare file hashes, explain the changed files and preserve old pins unless the
customer chooses the new version. Never infer App access from a Chat release.

Every consumer gets one merged discovery/read surface for its selected sources.
Load metadata first and read relevant bodies/resources when needed. Do not add
per-source search tools, an App help endpoint or a manual-reading domain action.
Keep each interface's actual tool names/envelopes in its invocation instructions:
browser `clientTools` do not automatically become external MCP actions.

Builds lock exact membership, bodies, resources and provenance. Exports use the
same permitted packages; unsupported or unknown redistribution permission is an
explicit export refusal. Installed readers use packaged content rather than
fetching a changing hosted registry. Neither `allowed-tools` metadata nor bundled
scripts grants execution, tool, network or data permissions.

Verify consumers with different subsets, body/resource reads and direct refusals
for private skills. Also check internal access with MCP disabled and locked
content after export/restart. Use `cloudflare-platform-runtime-agents` for the
assistant's SDK and signed actor contract.

## Emit committed events from the server

After a server route successfully commits a mutation, emit declared app events through the app events service binding from server code only. Browser code must call your app route; it must not call the platform event service directly. Add the binding to the manifest:

```json
{
  "bindings": [{ "type": "app_events", "name": "APP_EVENTS" }]
}
```

```ts
type AppEventBody = {
  eventName: string;
  externalEventId: string;
  payload: Record<string, unknown>;
  subject?: string;
  correlationKey?: string;
};

interface Env {
  APP_EVENTS: Fetcher;
  APP_EVENTS_CONFIG: string;
}

async function emitAppEvent(env: Env, body: AppEventBody) {
  const response = await env.APP_EVENTS.fetch(
    "https://app-events.firecloud.internal/v1/events/emit",
    {
      method: "POST",
      headers: {
        "content-type": "application/json",
        "X-Firecloud-App-Events-Config": env.APP_EVENTS_CONFIG,
      },
      body: JSON.stringify(body),
    },
  );
  if (!response.ok) {
    console.warn("Firecloud app event emission failed", await response.text());
  }
  return response;
}
```

## Call another App

If an exposed MCP tool only forwards to another MCP server, do **not** write generated app code that calls `fetch("https://other-app.../mcp")`. Use a platform passthrough tool instead:

```json
{
  "name": "search_remote_notes",
  "source": "mcp_connection",
  "connection": "notes-backend",
  "targetTool": "search_notes",
  "requiredScopes": ["notes:read"],
  "inputSchema": {
    "type": "object",
    "properties": { "query": { "type": "string" } },
    "required": ["query"]
  }
}
```

The passthrough `connection` must exist in the platform MCP connection registry. The platform forwards the call without AI, signs/verifies each Firecloud hop, enforces scopes/grants, and avoids raw WfP-to-WfP public HTTPS.

A plain `fetch()` from a published app to another published app's public URL (`https://<name>.firecloud.app/...`) works for ordinary unauthenticated reads such as a JSON card or a status route; the platform routes it internally and caps a chain of app-to-app calls at 4 hops (a deeper chain gets a 403 with reason `app_hop_limit`). Preview hosts and other platform hosts are not reachable that way and get a 403 with reason `same_zone_unroutable`. Anything that needs identity, scopes, or grants goes through MCP passthrough tools, not `fetch()`.

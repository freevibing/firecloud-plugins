# App integration: operations, events, inputs and skills

Read this when another App, a Flow or an assistant should use this App, when this App
should use another, or when several assistants need the same written guidance. A database
alone does not call for an AI assistant.

## Choose the integration

For binding availability, use `cloudflare-platform-bindings`. Add only the
capability the App needs:

- AI, email, media, files, search, compute or browser work:
  the service's own skill, which `cloudflare-platform-native` names, with the
  shared rules in `cloudflare-platform-managed-services`.
- Managed AI assistants, tools/MCP connections or private child-App creators:
  `cloudflare-platform-runtime-agents`. An App MCP server alone needs no Think
  binding or client agent SDK.
- An approved Flow command with a needed result: a quota-bounded `flow_binding`
  through `cloudflare-platform-service-bindings`. Events are past-tense facts
  for zero-to-many reactions; do not simulate request/reply with correlated
  events or attach a raw `workflow`.

Managed services run from Worker routes with the incoming signed actor headers.
Keep credentials and `*_CONFIG` server-side, and handle billing as the selected
service skill requires. The generated App must not request raw `env.AI`.

## Expose App operations through MCP

To let another App, a Flow or an assistant call this App, declare `mcpServer` in
`firecloud.json` and write one `POST` route for each tool. Firecloud supplies the MCP
protocol itself (`server/discover`, `tools/list`, `tools/call`) at `/mcp`, in preview and
when published. So write no `/api/mcp` API and no JSON-RPC handler of your own.

- `enabled` is `true` and `path` is `"/mcp"`.
- `access` is an object, never a string such as `"public"`:
  - `{ "mode": "owner_private" }` serves the owner's own Apps, Flows, orchestrator and
    builder agents. Use it by default.
  - `{ "mode": "public_oauth", "allowExternalOAuth": true }` opens the App to outside MCP
    clients. Use it only when the owner asks for that. Firecloud supplies discovery, OAuth,
    PKCE, tokens and exact resource validation, so write no OAuth route or token store.
    A person who signs in also chooses which of their own connected services the client may
    use through the App: pass the route's request to the service's binding.
- `tools` lists the operations. Each `handler` is a normal Worker `POST` route that
  receives `{ tool, arguments, caller, target }`. Add `requiredScopes` to a tool when an
  outside client should need more than general access to call it.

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

Firecloud calls that route from its own servers with this body:

```json
{
  "tool": "add_item",
  "arguments": { "name": "Milk" },
  "caller": { "actorType": "app_user", "actorId": "..." },
  "target": { "runtimeAppId": "published:my-app", "agentName": "..." }
}
```

In the route:

- **Check the call first.** Require the header `X-Firecloud-Mcp-Invocation: 1` and answer 403
  without it. Firecloud removes reserved `X-Firecloud-Mcp-*` headers from ordinary requests
  and sets this one only after MCP authorization. A JSON body or a signed-in browser
  session proves nothing.
- **Take the owner from `caller.actorId`**, which is verified, never from an author or maker
  named in `arguments`. An `actorType` of `runtime_app`, or `app` on an own server, is an App
  with no human maker. `caller.credential` is `app_identity` when an App vouched for itself.
- **Check access to the thing asked for**, not only to the tool. When something is reused,
  keep the App it came from and its original creator.
- **Validate the arguments**, and keep secrets out of the result.
- **Return plain JSON.** Firecloud wraps it as MCP text content. An MCP result such as
  `{ "content": [{ "type": "text", "text": "..." }] }` works too.
- **To call a managed service**, forward the signed actor headers. The caller's cookies and
  bearer tokens never reach the route, and its scopes stay as narrow as they were.

```ts
if (request.headers.get("X-Firecloud-Mcp-Invocation") !== "1")
  return new Response("Use the MCP endpoint", { status: 403 });
```

## Check the MCP server

When the preview is ready, call it yourself from an App test. Do not use a browser `GET`, and
do not ask the person to run it:

```ts
await fetch("https://YOUR-APP.example/mcp", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
    "MCP-Protocol-Version": "2026-07-28",
    "Mcp-Method": "server/discover",
  },
  body: JSON.stringify({
    jsonrpc: "2.0",
    id: 1,
    method: "server/discover",
    params: {
      _meta: {
        "io.modelcontextprotocol/protocolVersion": "2026-07-28",
        "io.modelcontextprotocol/clientInfo": {
          name: "smoke-test",
          version: "1",
        },
        "io.modelcontextprotocol/clientCapabilities": {},
      },
    },
  }),
}).then((r) => r.text());
```

1. Send `server/discover`, then `tools/list`, then one `tools/call`. Change `Mcp-Method` each
   time, and add `Mcp-Name` with the tool's name for the call.
2. If the answer is the App's own page or `Not found`, Firecloud is not handling the address.
   Check `mcpServer.enabled`, `mcpServer.path` and the address you called. Do not write a second
   MCP server in the App.

This request only tests the connection. App code that calls MCP uses the official client, as
the skill `cloudflare-platform-runtime-agents` shows in `references/calling-other-apps.md`.

## Declare events, inputs and App skills

When an App keeps data or does things, let the rest of Firecloud use it, unless the person
asks for an isolated or static App. Declare in `/app/firecloud.json`:

- `mcpServer.tools`: stable operations an assistant or another App may call.
- `appEvents`: important changes the App announces, such as `entry.created`, `order.paid`
  or `file.uploaded`.
- `appInputs`: commands the rest of Firecloud can deliver, usually carried out by one of the
  App's own MCP tools through `adapterKind: "app_mcp_tool"`.
- `appSkills`: written guidance about the App's subject. The next section says how to choose
  who reads it. Existing inline entries keep working, on own servers from runtime 1.90.0.

Optional fields help the reader: `description` on an event, `sideEffectSummary` on an input
("Creates a guestbook entry.") and `exampleTaskPrompts` on a skill.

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

At the App's MCP address Firecloud supplies the tools `search_skills`, `list_skills` and
`read_skill`, and MCP resources; the address needs no `?skills=1`. If the App already has a tool
with one of those names, Firecloud's gets the prefix `firecloud_`.

Write a short introduction and focused guides: examples, units, how to name the thing meant,
what must be true first, and how to see that it worked. Recommend only actions that reader has.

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

Emit a declared event after a server route has saved the change. Emit it from server code
only: the browser calls the App's route, never the event service. It works from public routes
too, with nobody signed in. Add the binding:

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
  APP_EVENTS: import("./firecloud-services").AppEvents;
}

async function emitAppEvent(env: Env, body: AppEventBody) {
  return env.APP_EVENTS.emit(body);
}
```

To record that a signed-in person caused an event, a route can instead post it to
`/_firecloud/events/emit` with that person's signed headers. For the App's own changes, use
`app_events`.

## Call another App

This section is about calls without an assistant. For an assistant's connections, a tool App's
tools and calls with nobody signed in, read `references/calling-other-apps.md` of the skill
`cloudflare-platform-runtime-agents`.

When one of this App's MCP tools only forwards to another MCP server, declare it as a
passthrough tool. Do not call the other App's `/mcp` address with `fetch()`:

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

`connection` must exist in Firecloud's registry of MCP connections. Firecloud forwards the
call without AI, signs and verifies each step, and enforces scopes and grants.

A plain `fetch()` to another published App's public address, `https://<name>.firecloud.app/...`,
is for ordinary reads that need no sign-in, such as a JSON card or a status route.

- Anything that needs identity, scopes or grants goes through a passthrough tool.
- **403 with reason `app_hop_limit`**: Apps called each other in a chain longer than 4 steps.
- **403 with reason `same_zone_unroutable`**: a preview address or another Firecloud address,
  which cannot be reached this way.

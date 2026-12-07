---
name: "cloudflare-mini-app-creator-starter"
description: "Build a parent app whose users create private child apps through runtime agents and Platform MCP."
---

# Mini App Creator Starter

Use this starter when the platform user asks for an app that lets its own end users create private mini-apps, child app previews, client portals, intake forms, landing pages, generated dashboards, workflow apps, or similar app-created apps.

## Product intent mapping

Plain-English requests that should trigger this starter:

- "an app where users can create mini apps"
- "a portal that creates client portals"
- "an app creator app"
- "users describe a tiny app and get a private preview"
- "generate landing pages/intake forms/dashboards from inside the app"

Do not require the user to say MCP, scopes, `think_agent`, Platform MCP, or child app drafts.

## Correct architecture

```txt
parent app React UI
→ useAgent / useAgentChat
→ think_agent binding with child_app_creator capability
→ Platform MCP child-app tools
→ Firecloud child draft files + real private child preview URL
```

The generated parent app should be thin. Firecloud owns child draft storage, file persistence, preview artifact deployment, build validation, and smoke testing.

## Manifest shape

Use a runtime agent. Prefer the capability shortcut:

```json
{
  "assets": { "run_worker_first": ["/_firecloud/agents/*"] },
  "bindings": [
    {
      "type": "think_agent",
      "name": "APP_AGENT",
      "agentName": "mini-app-creator",
      "capabilities": ["child_app_creator"],
      "instructions": "Help end users create private child app previews. Use the Platform MCP child-app tools to create drafts, write files, validate builds, build private previews, run smoke tests, and return preview links. Do not publish anything publicly, store secrets, or grant access."
    }
  ]
}
```

The `child_app_creator` capability expands to the Platform MCP connection and child-app scopes. If manually declaring scopes, use least privilege:

```json
"mcpConnections": ["platform"],
"mcpConnectionScopes": {
  "platform": [
    "platform:child_apps:create_draft",
    "platform:child_apps:list",
    "platform:child_apps:read",
    "platform:child_apps:write_files",
    "platform:child_apps:preview",
    "platform:child_apps:run_tests",
    "platform:child_apps:publish"
  ]
}
```

Leave out `platform:child_apps:publish` when the parent app should only ever make private previews.

## Runtime agent workflow

The assistant should follow this tool sequence when the end user asks for a mini app:

1. `platform_create_child_app_draft`
2. `platform_write_child_app_file` for all child app files
3. `platform_run_child_app_typecheck`
4. fix files if validation fails
5. `platform_preview_child_app`
6. `platform_run_child_app_smoke_test`
7. return the real child preview URL from `platform_get_child_app_preview_url` or the preview output
8. only when the end user asks for the app to go public: `platform_publish_child_app` (pass `preview.version` as `expectedArtifactId` and a fresh `idempotencyKey`), then follow the operation with `platform_get_child_app_publication_status` until it reports the public URL

To start from an existing app instead of a blank draft, pass `fromPublishedAppId` (a published app id from the parent's own catalogue or the Library) to `platform_create_child_app_draft`; the draft is seeded with that app's files and Assets before step 2. Templates that need Secrets or Connection choices are refused and nothing is created.

A published child app lives at `https://<parent>-<slug>.<hosted app domain>` under the parent app's name; republishing the same draft replaces the previous version. `platform_get_child_app_draft` reports `published` (URL, version, date) once a child app is public.

## UI expectations

Parent app UI should include:

- clear title and explanation;
- chat input powered by `useAgent`/`useAgentChat`;
- assistant progress messages;
- preview links returned by the agent;
- note that previews are private and not publicly published, and that publishing happens only when the end user asks for it.

Do not build a custom REST `/api/chat` or `/api/create-app` flow for the core app-creation loop.

## Anti-patterns

Do not implement mini-app creation by:

- calling `AI_PROXY` directly from a custom route to generate code;
- storing generated app files in parent-app R2/KV as the primary preview system;
- serving fake previews from `/preview/:id` inside the parent app;
- writing app-owned MCP tools that pretend to build Firecloud apps;
- asking end users for MCP/server/scope/manifest details;
- publishing public apps automatically, or without the end user asking.

A local HTML preview can be an optional mock or design aid, but it is not the requested Firecloud child app preview.

## Completion criteria

Before saying the app is done:

- parent UI uses `useAgent`/`useAgentChat`;
- manifest includes `think_agent` with `capabilities: ["child_app_creator"]` or explicit equivalent Platform MCP scopes;
- worker proxies same-origin `/_firecloud/agents/*` to the runtime agent binding with signed runtime actor headers and `X-Firecloud-Agent-Config`;
- no app-local fake preview pipeline replaces Platform MCP;
- preview links shown to end users are real child app preview URLs returned by Platform MCP.

---
name: "cloudflare-platform-data-storage"
description: "Persist App data: D1 records and shared lists over HTTP; choose KV, R2 or Durable Object storage when their data model fits."
---

# Save App data

For records, forms, lists and data shared across devices, start with D1 and
same-origin Worker HTTP routes. Reading the same saved data on another device
does not require WebSockets. Add realtime only for live updates, presence or
coordination the user needs. Browser localStorage is for disposable preferences,
not authoritative App data.

## Choose one path

| Need                                                   | Path                                                                                                                                                                                                  |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Save, list, edit or remove structured records          | D1. Read this skill's `references/d1-records.md` for the Firecloud manifest, SQL migration and complete HTTP handlers.                                                                                |
| Live shared state, rooms, chat, presence, multiplayer  | Activate `cloudflare-platform-realtime`; it routes to a complete hibernating room starter with durable history.                                                                                       |
| Strong consistency for one entity without live updates | Durable Object storage through a `fetch()` handler; no WebSocket is needed. Read this skill's `references/storage-options.md`, then activate `cloudflare-platform-bindings` for the binding contract. |
| Low-write, eventually consistent config or cache       | KV; read `references/storage-options.md`. Avoid it for shared editable records that must immediately agree.                                                                                           |
| Runtime uploads, generated files or exports            | R2; read `references/runtime-files.md`. Authored files shipped with the App instead use `assets-and-media`.                                                                                           |
| Queued work                                            | Read `references/queues.md`.                                                                                                                                                                          |
| Durable workflows                                      | Activate `cloudflare-platform-service-bindings` for Firecloud Flow.                                                                                                                                   |
| Vector search or document retrieval                    | Read `references/retrieval.md`.                                                                                                                                                                       |

In Firecloud chat, use the exact resource name and path:

```javascript
read_skill_resource({
  name: "cloudflare-platform-data-storage",
  path: "references/d1-records.md",
});
```

A resource belongs to this skill; it is not a workspace file. In a filesystem
skill installation, open that relative path inside the skill's directory.

## Binding and verification

Declare only the chosen resource in `/app/firecloud.json`'s `bindings` array,
and type it in the Worker's `Env`. Firecloud provisions it for preview and
publication; this is not a Wrangler config. The D1 reference has the complete
minimal shape. For other bindings or options, activate
`cloudflare-platform-bindings` instead of guessing provider configuration.

Persist successful mutations before acknowledging them. Every client must read
the same server-side records; a per-browser random key creates separate lists.
For multiple collections, put the collection identity in the shared URL or
server-authorized session. Public link access is not authenticated private access.

Verify a mutation, reload and a second independent browser context against the
same collection, then verify edits and deletion also persist. A preview build
alone does not establish persistence. Use `run_app_tests` for isolated checks;
load `testing-playwright` if its tool contract is not sufficient. For existing
schema changes, read this skill's `references/storage-and-migrations.md`.

# D1 records over HTTP

Use this for a small shared collection. Adapt field names and UI to the request;
no realtime connection is necessary. Initialize the normal App scaffold, then
merge this binding into `/app/firecloud.json`, preserving its other fields:

```json
{
  "bindings": [{ "type": "d1", "name": "DB", "migrations": ["migrations"] }]
}
```

The scaffold already routes `/api/*` to the Worker. Firecloud provisions D1 and
applies pending SQL files during preview/publication; do not create databases,
use provider credentials, execute migrations in a request or add Wrangler config.
Paths in the manifest are relative to `/app`, not the agent workspace root.
Preserve the starter's `src/global.d.ts` CSS and Window declarations; keep `Env`
in the Worker entry or its existing `env.ts`. The initialized scaffold already
supplies Worker types and compiler settings, so inspect before changing them.

## Schema

`/app/migrations/0001_records.sql`:

```sql
CREATE TABLE records (
  id TEXT PRIMARY KEY,
  label TEXT NOT NULL,
  done INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL
);
```

For this initial empty schema, the reverse file
`/app/migrations/0001_records.down.sql` is `DROP TABLE records;`. It is never
applied forward. It only restores the initial empty baseline; once users have
written data, dropping that table would lose it. For changes to existing data,
read this skill's `references/storage-and-migrations.md` and keep applied
files immutable. Add a new numbered migration instead.

Prove the schema change in `execute` with these two host calls. Set `upSql` to
the CREATE above and `downSql` to the DROP, then return the result:

```javascript
await tools.prepare_migration_test({ baseSchemaSql: "", sampleDataSql: "" });
return await tools.run_migration_test({ upSql, downSql });
```

Require a passing result. An external Platform MCP client calls
`prepare_app_migration_test` and `run_app_migration_test` with the same SQL inputs
plus `agentName`. These calls use a throwaway database, not the App's records.
A migration file may contain
any SQL the database accepts, including renames, drops, triggers and `CHECK`;
a file that fails stops the build with the database's own error.

## Worker API

`/app/src/server.ts`:

```ts
export interface Env {
  DB: D1Database;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const path = new URL(request.url).pathname;
    const id = path.match(/^\/api\/records\/([^/]+)$/)?.[1];
    const collection = path === "/api/records";
    if (!collection && !id) return new Response("Not found", { status: 404 });

    if (collection && request.method === "GET") {
      const rows = await env.DB.prepare(
        "SELECT id, label, done FROM records ORDER BY created_at, id",
      ).all();
      return Response.json(rows.results, {
        headers: { "Cache-Control": "no-store" },
      });
    }

    if (id && request.method === "DELETE") {
      const result = await env.DB.prepare("DELETE FROM records WHERE id = ?")
        .bind(id)
        .run();
      return new Response(null, { status: result.meta.changes ? 204 : 404 });
    }

    if (
      (collection && request.method === "POST") ||
      (id && request.method === "PATCH")
    ) {
      let body: unknown;
      try {
        body = await request.json();
      } catch {
        return Response.json({ error: "Invalid JSON" }, { status: 400 });
      }
      if (!body || typeof body !== "object" || Array.isArray(body)) {
        return Response.json({ error: "Expected an object" }, { status: 400 });
      }
      if (collection) {
        const label =
          "label" in body && typeof body.label === "string"
            ? body.label.trim()
            : "";
        if (!label || label.length > 200) {
          return Response.json(
            { error: "Enter 1–200 characters" },
            { status: 400 },
          );
        }
        const record = { id: crypto.randomUUID(), label, done: 0 };
        await env.DB.prepare(
          "INSERT INTO records (id, label, done, created_at) VALUES (?, ?, ?, ?)",
        )
          .bind(record.id, record.label, record.done, Date.now())
          .run();
        return Response.json(record, { status: 201 });
      }
      if (!("done" in body) || typeof body.done !== "boolean") {
        return Response.json(
          { error: "Expected done to be boolean" },
          { status: 400 },
        );
      }
      const result = await env.DB.prepare(
        "UPDATE records SET done = ? WHERE id = ?",
      )
        .bind(Number(body.done), id)
        .run();
      return new Response(null, { status: result.meta.changes ? 204 : 404 });
    }
    return new Response("Method not allowed", { status: 405 });
  },
};
```

Browser code uses `fetch("/api/records")` on load/reload and after successful
mutations. Send JSON with `Content-Type: application/json`; check `response.ok`
before showing success. Render the same returned record IDs in every client,
convert SQLite's `done` number to a boolean for checkboxes, and keep pending/error
state visible. The binding stays on the server.

This example is one public collection for everyone with the App link. If the
product needs distinct lists, store a list ID with each record and include it in
every query. If records are private, use platform auth and enforce ownership on
all operations; a URL parameter alone is not authorization.

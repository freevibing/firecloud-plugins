# Server-only Python Apps

Read this only for an explicitly server-only Python API, webhook, redirect,
feed or machine endpoint. A browser UI uses the React/Worker App structure in
`references/app-structure.md`; do not initialize that scaffold for Python.

## Project and runtime boundary

```txt
/app/pyproject.toml        # Python project metadata and dependencies
/app/index.py              # WorkerEntrypoint subclass named Default
```

Do not put `package.json`, a browser client entry, `public/` assets, Firecloud
bindings, App contracts, or an MCP server beside a Python generated App. Python
and JavaScript manifests are mutually exclusive.
Use a `wrangler.toml`, `wrangler.json`, or `wrangler.jsonc` `main` field only
when the Python entrypoint is not `/app/index.py`.

## Entrypoint and dependencies

Use Python only for server-only Workers: APIs, webhooks, redirects, feeds, and
machine endpoints. The entrypoint must expose a `Default` class derived from
`WorkerEntrypoint`:

```toml
# /app/pyproject.toml
[project]
name = "example-worker"
version = "0.1.0"
dependencies = ["certifi"]
```

```python
# /app/index.py
from workers import Response, WorkerEntrypoint

class Default(WorkerEntrypoint):
    async def fetch(self, request):
        return Response("ready")
```

Import third-party Python packages after declaring bare registry package names
in `[project].dependencies`; version constraints, extras, URLs, VCS sources,
and local paths are not supported yet. The platform selects a
Worker-compatible Pyodide or PyPI wheel, verifies its advertised SHA-256,
applies download, archive, graph, concurrency, and timeout limits, and carries
package text and binary data through preview and publication. Do not add a
manual install step or vendor wheel contents into the workspace. Prove each
dependency's behavior in the real preview before publication.

For preview results, evidence and publishing the exact verified artifact, read
`references/build-and-verify.md`. TypeScript diagnostics do not prove Python
behavior; exercise the actual server routes and dependency operations.

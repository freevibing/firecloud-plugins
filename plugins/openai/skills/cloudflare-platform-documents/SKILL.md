---
name: "cloudflare-platform-documents"
description: "Standalone document processing binding for personal and app-owned Word, PDF, spreadsheet, and scripted documents."
---

# Documents

Use the `documents` binding to inspect, view, and generate Word (`.docx`), PDF,
Excel (`.xlsx`), CSV, PowerPoint, ZIP packs, and scripted documents from both
app code and your runtime assistant.

Every operation runs in one of two Firecloud-enforced scopes:

- `scope: "personal"` — requires a verified signed-in person in the current app
  deployment. Reads that person's private files (from `user_files`) and any
  app-owned template explicitly authorized with `sharedTemplate=true`, and saves
  all generated results to that person's `USER_FILES` under `/Documents/<jobId>/...`.
  Another person or deployment cannot access the job or its files. Sharing a
  private result is always an explicit app workflow.
- `scope: "app"` — uses only app-owned inputs and destinations for the current
  deployment (`/v1/documents/files`). Works from scheduled jobs, queues, and
  Durable Object alarms under verified app authority as well as authenticated
  app routes. Selecting `scope: "app"` can never access any person's private
  data; cross-scope attempts fail with `403 document_cross_scope_denied`.

Both hosted Firecloud and own-server runtimes implement this same contract. On
an own server, rendering and optional script jobs run locally on that server
and never fall back to the cloud.

## Binding

```json
{ "type": "documents", "name": "DOCUMENTS" }
```

If your app also uses personal files (`scope: "personal"`), declare `user_files`
so your app routes can upload private inputs and stream personal downloads:

```json
[
  { "type": "documents", "name": "DOCUMENTS" },
  { "type": "user_files", "name": "USER_FILES" }
]
```

```ts
export interface Env {
  DOCUMENTS: Fetcher;
  USER_FILES?: Fetcher;
}
```

## One API

All document processing uses `POST /v1/documents` with JSON `{ scope, action, ... }`,
and app-owned templates, inputs, and generated outputs use streaming binary
endpoints at `/v1/documents/files?path=<encoded-path>`:

```txt
POST   /v1/documents
PUT    /v1/documents/files?path=<encoded-path>[&sharedTemplate=true]
GET    /v1/documents/files?path=<encoded-path>
HEAD   /v1/documents/files?path=<encoded-path>
DELETE /v1/documents/files?path=<encoded-path>
```

### Operations on `POST /v1/documents`

- `{ scope, action: "inspect", path, sourceScope? }` — returns `{ ok: true, inspection }`:
  bounded text, template fields, PDF form field types/choices and positions
  (`page`, `rect`, `near`, `tooltip`), `removedContent`, `needsOcr` for scanned
  PDFs, DOCX `blocks: { ref, text }[]`, `sha256`, `pageTexts`, and
  `fieldOccurrences`. Supported inputs: DOCX, PDF, UTF-8 text, Markdown, CSV,
  JSON.
- `{ scope, action: "view", path, sourceScope?, page: 1, fields?: [...] }` — returns
  `{ ok: true, view }` with source `sha256`, page count, dimensions, and a
  bounded PNG. Optional PDF field names outline their widgets without changing
  the original.
- `{ scope, action: "generate", request: { idempotencyKey, documents, pack?, destinationScope? } }` —
  returns `{ ok: true, job }`. Use a stable `idempotencyKey` per logical
  request; conflicting reuse fails with `409 document_request_conflict`.
  Supported item `kind`s:
  - `document`: structured content (`{ title?, header?, footer?, blocks }`) to `docx` and/or `pdf`.
  - `docx_template`: fill a DOCX template (`sourcePath`, optional `sourceScope`, `fields`, `formats`).
  - `pdf_form`: fill a PDF AcroForm (`sourcePath`, optional `sourceScope`, `fields`, `formats: ["pdf"]`).
  - `docx_prepare`: turn a completed DOCX or blank Word form into a `{{ field }}` template (`sourcePath`, `replacements` and/or `blanks`).
  - `pdf_prepare`: add real form fields to a flat PDF (`sourcePath`, `areas`).
  - `docx_reword`: change fixed wording in a DOCX while preserving `{{ field }}` markers (`sourcePath`, `changes`).
  - `convert_pdf`: convert a DOCX to PDF (`sourcePath`, `formats: ["pdf"]`).
  - `table`: write `sheets` or a CSV `sourcePath` to `xlsx` and/or `csv`.
  - `script`: run bounded Python (`source`, `inputs: { name, sourcePath, sourceScope? }[]`, `outputs: string[]`) with `openpyxl`, `XlsxWriter`, `python-pptx`, `python-docx`, `docxtpl`, `pypdf`, `Pillow`, and LibreOffice (`soffice`), and no network.
  - Set `pack: true` to also produce a ZIP archive of the outputs.
- `{ scope, action: "get" | "retry" | "cancel" | "delete", jobId }` — inspect or
  manage a job inside that scope.
- `{ scope, action: "list" }` — list jobs in that scope.

### Runtime assistant tools

When your app also declares a `think_agent`, the assistant receives the same
operations as typed tools (`documents_inspect`, `documents_view`,
`documents_generate`, `documents_job`, `documents_list`) directly and in Code
Mode. Person chat turns run in `scope: "personal"` (and can read app-owned
templates explicitly authorized with `sharedTemplate=true` via
`sourceScope: "app"`). App-owned assistant turns (`actorKind: "app"`) run in
`scope: "app"` only.

## Example 1: Private form (`scope: "personal"`)

Upload a shared template once with `sharedTemplate=true`, let a signed-in
person fill it privately into their own `USER_FILES`, and stream the completed
Word document back to that person only:

```ts
function forwardActorHeaders(request: Request, extra?: Record<string, string>) {
  const headers = new Headers(extra);
  for (const name of [
    "x-firecloud-actor-context",
    "x-firecloud-actor-signature",
    "x-firecloud-actor-handle",
  ]) {
    const value = request.headers.get(name);
    if (value) headers.set(name, value);
  }
  return headers;
}

// 1. Admin route uploads an explicitly authorized shared template:
async function uploadSharedTemplate(
  request: Request,
  env: Env,
  docx: ReadableStream,
) {
  return env.DOCUMENTS.fetch(
    "https://documents.internal/v1/documents/files?path=" +
      encodeURIComponent("/templates/intake-form.docx") +
      "&sharedTemplate=true",
    {
      method: "PUT",
      headers: forwardActorHeaders(request, {
        "content-type":
          "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
      }),
      body: docx,
    },
  );
}

// 2. Signed-in person fills the form privately; result lands in their USER_FILES:
async function submitPrivateForm(
  request: Request,
  env: Env,
  fields: Record<string, string>,
  submissionId: string,
) {
  const res = await env.DOCUMENTS.fetch(
    "https://documents.internal/v1/documents",
    {
      method: "POST",
      headers: forwardActorHeaders(request, {
        "content-type": "application/json",
      }),
      body: JSON.stringify({
        scope: "personal",
        action: "generate",
        request: {
          idempotencyKey: `intake-${submissionId}`,
          documents: [
            {
              kind: "docx_template",
              name: "Completed-Intake",
              formats: ["docx", "pdf"],
              sourceScope: "app",
              sourcePath: "/templates/intake-form.docx",
              fields,
            },
          ],
        },
      }),
    },
  );
  return res.json(); // { ok: true, job }
}

// 3. Once job.status === "ready", stream the person's private download from USER_FILES:
async function downloadPersonalOutput(
  request: Request,
  env: Env,
  outputPath: string,
) {
  const file = await env.USER_FILES!.fetch(
    "https://user-files.internal/v1/user-files/content?path=" +
      encodeURIComponent(outputPath),
    { method: "GET", headers: forwardActorHeaders(request) },
  );
  if (!file.ok) return file;
  return new Response(file.body, {
    headers: {
      "content-type":
        file.headers.get("content-type") ?? "application/octet-stream",
      "content-disposition": 'attachment; filename="Completed-Intake.docx"',
      "x-content-type-options": "nosniff",
      "cache-control": "no-store",
    },
  });
}
```

## Example 2: App-owned scheduled report (`scope: "app"`)

A cron trigger (`scheduled`) runs with verified app authority — no person
headers needed — writes app-owned inputs, generates an app-owned report, and an
authorized app route retrieves the finished file from `/v1/documents/files`:

```ts
export default {
  async scheduled(controller: ScheduledController, env: Env) {
    const weekKey = new Date(controller.scheduledTime)
      .toISOString()
      .slice(0, 10);

    // 1. Store app-owned CSV data (not marked sharedTemplate, so personal jobs cannot read it):
    await env.DOCUMENTS.fetch(
      "https://documents.internal/v1/documents/files?path=" +
        encodeURIComponent(`/inputs/weekly-${weekKey}.csv`),
      {
        method: "PUT",
        headers: { "content-type": "text/csv" },
        body: "Team,Completed\nPlatform,42\nDesign,19\n",
      },
    );

    // 2. Start an app-owned document job under verified app authority:
    await env.DOCUMENTS.fetch("https://documents.internal/v1/documents", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({
        scope: "app",
        action: "generate",
        request: {
          idempotencyKey: `weekly-report-${weekKey}`,
          documents: [
            {
              kind: "document",
              name: `Weekly-Summary-${weekKey}`,
              formats: ["docx", "pdf"],
              document: {
                title: `Weekly Summary (${weekKey})`,
                blocks: [
                  { type: "heading", level: 1, text: "Highlights" },
                  {
                    type: "paragraph",
                    text: "Generated automatically on schedule.",
                  },
                ],
              },
            },
            {
              kind: "table",
              name: `Weekly-Metrics-${weekKey}`,
              formats: ["xlsx"],
              sourcePath: `/inputs/weekly-${weekKey}.csv`,
            },
          ],
        },
      }),
    });
  },
};

// 3. Retrieve a completed app-owned report after checking your app's own authorization:
async function downloadAppReport(
  request: Request,
  env: Env,
  outputPath: string,
) {
  const file = await env.DOCUMENTS.fetch(
    "https://documents.internal/v1/documents/files?path=" +
      encodeURIComponent(outputPath),
    { method: "GET", headers: forwardActorHeaders(request) },
  );
  if (!file.ok) return file;
  return new Response(file.body, {
    headers: {
      "content-type":
        file.headers.get("content-type") ?? "application/octet-stream",
      "content-disposition": 'attachment; filename="Weekly-Summary.docx"',
      "x-content-type-options": "nosniff",
      "cache-control": "no-store",
    },
  });
}
```

## Rules

- Always pass `scope: "personal"` or `scope: "app"` explicitly so intent is clear.
- Never try to read personal files from `scope: "app"`, or non-shared app files
  from `scope: "personal"`; Firecloud refuses cross-scope access with
  `403 document_cross_scope_denied`.
- Only set `sharedTemplate=true` on templates intentionally shared with signed-in
  users of the deployment.
- Sharing a personal result with other users is an explicit app workflow: read
  it with the owning person's consent and publish a copy into your app's own
  storage (D1/R2) under your app's access checks.
- Serve downloads with `Content-Disposition`, `X-Content-Type-Options: nosniff`,
  and `Cache-Control: no-store`.

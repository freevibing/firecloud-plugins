---
name: "cloudflare-platform-user-files"
description: "Per-person file storage shared between a generated app and its assistant."
---

# Per-Person Files

Use this when each signed-in person needs files of their own: uploads they keep,
documents an assistant builds for them, work in progress across visits.

It is not app-wide storage — D1, KV and R2 already are that — and it is not a
place two people can meet. There is one store per person per app, and no call
can reach another person's.

Files that belong to the App rather than one person, which its assistant edits
for everyone, go in an App workspace instead: see "A workspace the App owns" in
`cloudflare-platform-runtime-agents`.

The app's assistant writes into the same store through its own file tools, so a
document the assistant builds is a document these routes can list and hand over.
That is the point of the binding: without it, anything the assistant made would
stay trapped inside the chat.

## Binding

```json
{ "type": "user_files", "name": "USER_FILES" }
```

To raise or lower per-file and per-person storage limits (within the host's
allowance), declare optional byte caps on the binding:

```json
{
  "type": "user_files",
  "name": "USER_FILES",
  "maxFileBytes": 33554432,
  "quotaBytes": 268435456
}
```

```ts
export interface Env {
  USER_FILES: Fetcher;
}
```

## Contract

### Streaming binary uploads and downloads

Stream raw binary files directly through the content endpoint so neither your
app nor Firecloud buffers the whole file in memory:

```txt
PUT  /v1/user-files/content?path=<encoded-path>
GET  /v1/user-files/content?path=<encoded-path>
HEAD /v1/user-files/content?path=<encoded-path>
```

- `PUT` accepts the raw binary stream as the request body and `Content-Type`
  for its MIME type (defaults to `application/octet-stream`). It replies with
  `200` and `{ ok: true, value: entry }`, or an error JSON reply (`413`
  `file_too_large`, `507` `quota_exceeded`, `400` `bad_request`). Over-limit or
  aborted uploads write nothing and leave any previous version intact.
- `GET` streams the stored bytes back with `Content-Type`, `Content-Length`,
  `Cache-Control: no-store`, and `X-Content-Type-Options: nosniff` (or `404`
  `{ ok: false, code: "not_found", error }` when missing). `HEAD` returns the
  same headers with no body.

Upload and download pattern:

```ts
async function uploadMyFile(request: Request, env: Env, path: string) {
  const url = `https://user-files.internal/v1/user-files/content?path=${encodeURIComponent(path)}`;
  const response = await env.USER_FILES.fetch(url, {
    method: "PUT",
    headers: managedServiceHeaders(request, {
      "Content-Type":
        request.headers.get("Content-Type") || "application/octet-stream",
      ...(request.headers.get("Content-Length")
        ? { "Content-Length": request.headers.get("Content-Length")! }
        : {}),
    }),
    body: request.body,
  });
  const result = await response.json();
  if (!result.ok) throw new Error(result.error);
  return result.value;
}

async function downloadMyFile(request: Request, env: Env, path: string) {
  const url = `https://user-files.internal/v1/user-files/content?path=${encodeURIComponent(path)}`;
  const response = await env.USER_FILES.fetch(url, {
    method: "GET",
    headers: managedServiceHeaders(request),
  });
  if (!response.ok) return response;
  const headers = new Headers(response.headers);
  headers.set(
    "Content-Disposition",
    `attachment; filename="${path.split("/").pop() || "file"}"`,
  );
  return new Response(response.body, { status: 200, headers });
}
```

### Metadata and small text operations

Endpoint:

```txt
POST /v1/user-files
```

The body is one JSON operation. `op` says which:

| `op`             | Fields                         | Answers with                              |
| ---------------- | ------------------------------ | ----------------------------------------- |
| `readFile`       | `path`                         | the text, or `null`                       |
| `writeFile`      | `path`, `content`, `mimeType?` | `null`                                    |
| `appendFile`     | `path`, `content`, `mimeType?` | `null`                                    |
| `exists`         | `path`                         | `true` / `false`                          |
| `stat` / `lstat` | `path`                         | one entry, or `null`                      |
| `mkdir`          | `path`, `recursive?`           | `null`                                    |
| `readDir`        | `dir`, `limit?`, `offset?`     | entries                                   |
| `glob`           | `pattern`                      | entries                                   |
| `rm`             | `path`, `recursive?`, `force?` | `null`                                    |
| `cp`             | `from`, `to`, `recursive?`     | `null`                                    |
| `mv`             | `from`, `to`                   | `null`                                    |
| `usage`          | —                              | `{ bytesUsed, quotaBytes, maxFileBytes }` |
| `purge`          | —                              | `null` — every file of theirs, gone       |

Every JSON reply has the same shape:

```ts
{ ok: true; value: unknown } | { ok: false; error: string; code: string }
```

`code` is one of `quota_exceeded` (507), `file_too_large` (413), `not_found`
(404), `bad_request` (400), `unknown_operation` (400), `store_failed` (500) —
the status matches, so logs and retry rules read the same story as the body. A
refused or aborted write writes nothing, so a full store never leaves a
half-written file or loses a previous version.

The legacy base64 operations `readFileBytes` and `writeFileBytes` were removed.
Use `GET` and `PUT /v1/user-files/content?path=...` for all binary transfers.

Pattern:

```ts
async function listMyFiles(request: Request, env: Env) {
  const response = await env.USER_FILES.fetch(
    "https://user-files.internal/v1/user-files",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({ op: "readDir", dir: "/" }),
    },
  );
  const result = await response.json();
  if (!result.ok) throw new Error(result.error);
  return result.value;
}
```

Load `cloudflare-platform-managed-service-auth` for `managedServiceHeaders`.

## Customer servers

The same binding, streaming content routes and configurable limits run locally
from runtime 1.76.0. The server verifies the current local person before every
operation and validates declared `maxFileBytes` / `quotaBytes` against the
server operator's limits at install and update. Files stay inside that installed
App's state, including its backup, restore and package update (**Download
backup** includes private files; **Download data** contains only app-owned
data). The App and its assistant share that person's store when the binding is
declared; no hosted credential or publisher storage is used.

For Apps without custom roles, a native `reader` can list and download their
files; mutations and document generation require `writer`. This is checked at
the file operation itself, even if App code invokes it from an HTTP GET route.

Keep at least one `user_files` binding in an update so existing private files
remain reachable. A backup restored into a new App associates files with the
same local account names; only the server operator can grant those accounts
access. The separate hosted-customer delivery profile is not supported yet.

## Whose files these are

Taken from the signed actor headers forwarded from the incoming request, never
from the body. There is no field for naming a person, and adding one to the body
changes nothing. So an app acts for whoever is signed into it and for nobody
else, and asking differently cannot reach another person's files.

Without those headers the call is a `401`. A route that serves files must
therefore be a route a person is signed in to.

## Limits

- Defaults when omitted: 16 MiB per file (`maxFileBytes`) and 64 MiB per person
  per app (`quotaBytes`).
- Optional overrides on the `user_files` binding in `firecloud.json` are
  validated at publish (hosted ceiling: 100 MiB per file, 1 GiB per person) or
  install/update on an own-server runtime (against the server operator's
  configured limits). `maxFileBytes` cannot exceed `quotaBytes`.
- Both limits are enforced against actual bytes, including concurrent uploads.
  Writes past `maxFileBytes` fail with `413 file_too_large`; writes past
  `quotaBytes` fail with `507 quota_exceeded`.
- Call `usage` (`{ bytesUsed, quotaBytes, maxFileBytes }`) to read the
  effective limits and remaining room before starting a large upload.
- 1,000 entries per listing. Page `readDir` with `offset` for more.

## Private attachments and generated documents

Keep conversation attachments in this store and save their paths, names and
media types with the conversation. Send references to the agent, never base64
in message history. Check conversation ownership in the App before listing or
changing its attachment references. Sharing a conversation does not share files.

Document inspection, page views, and Word/PDF/spreadsheet/script generation use
the standalone `documents` binding (`{ "type": "documents", "name": "DOCUMENTS" }`),
not `USER_FILES`: load `cloudflare-platform-documents`. Personal document jobs
still read private inputs from and save completed results to this person's
`USER_FILES` under `/Documents/<jobId>/...`, which your app streams back via
`GET /v1/user-files/content?path=...`.

## Rules

- Call it from Worker routes only. Browser code calls the app's own route.
- Forward the incoming request's signed actor headers on every call.
- Treat a person's files as theirs: show them what they have, let them delete
  it, and do not copy it anywhere they did not ask for.
- Do not use it for data the app owns rather than the person — app-wide
  settings, shared catalogues, anything two people both read. That is D1, KV or
  R2.
- Do not use it to hide data from the person. The app's assistant can read the
  same store, and so can they.

---
name: "cloudflare-platform-knowledge-index"
description: "Generated-app Knowledge Index contract for ingest, search, document reading, grounded chat, and multi-Resource queries."
---

# Knowledge Index Service

Use this for managed document ingestion, indexing, retrieval, or grounded chat. Load `cloudflare-platform-managed-service-auth`; use its `managedServiceHeaders` helper for raw fetch calls.

## Binding

```json
{
  "type": "knowledge_index",
  "name": "KNOWLEDGE",
  "searchMode": "hybrid",
  "grants": ["ingest", "query", "chat", "delete", "inspect"]
}
```

```ts
import type { Knowledge } from "./firecloud-services";

export interface Env {
  KNOWLEDGE: Knowledge;
  // Only needed by the raw fetch examples below.
  KNOWLEDGE_CONFIG: string;
  KNOWLEDGE_RESOURCE_ID: string;
}
```

## Contract

`knowledge_index` exposes a managed document contract:

```txt
POST   /v1/knowledge/ingest       { name, content, metadata? }
GET    /v1/knowledge/items        list documents, a page at a time
GET    /v1/knowledge/items/:id    observe/wait for indexing
POST   /v1/knowledge/read         read one version of the submitted text
DELETE /v1/knowledge/items/:id    delete one document
POST   /v1/knowledge/query        { query | messages, metadataEquals?, ai_search_options? }
POST   /v1/knowledge/chat         { messages, metadataEquals?, model?, ai_search_options? }
POST   /v1/knowledge/jobs         start a source indexing job
GET    /v1/knowledge/jobs/:id     inspect a job
GET    /v1/knowledge/stats        instance/indexing health
```

On Firecloud's cloud every question is paid by the App's workspace, whoever
asks it: a search costs $0.00075 for each index searched, and grounded chat adds
the tokens its model uses. Firecloud holds the most a question may cost before
searching. With an empty balance nothing is searched and the call answers `402`
with a `code` and an `error`; show that message. Adding and reading documents is
not charged.

A search answers `{ chunks }`. Each chunk has its `text`, its `score` and
`item: { key, name }`: the key and name of the document it comes from.

An item, from ingest, `GET /v1/knowledge/items/:id` or the list, is
`{ id, name, status, chunks_count, … }`. `name` is the name given at ingest, as
plain text of at most 255 characters (a longer one is refused with `400`); it is
`null` for a document added before names were kept. `status` is `queued`,
`running`, `completed` or `error`. Show the name to people and keep the `id`
to read or delete the document: the library already remembers which documents
it holds, so an App needs no table of its own for them.

`GET /v1/knowledge/items?limit=50&cursor=…` lists the library's documents. It
needs the `inspect` grant. `limit` is 1 to 100 (50 when left out). The answer is
`{ items, cursor }`; pass `cursor` back to read the next page, until it is
`null`. Deleting a document removes it, and its name, from the list. A document
that is being replaced or deleted, or that the index is slow to report on, is
listed with its last known `status`, and `stats` counts it the same way. Read
one item for its state right now; that read answers `503` with
`knowledge_item_mutation_in_progress` while the document is changing.

Ingestion is asynchronous and normally returns `202`; poll the returned item id
before relying on it in search. Forward signed runtime actor headers on
request-driven calls (required for `/v1/knowledge/chat`). For background work
with no person present (a Durable Object alarm, queue consumer or cron),
`/v1/knowledge/ingest`, `/v1/knowledge/query`, item reads/deletes, jobs and
stats work with no actor headers at all — running as the App — or with an
`X-Firecloud-Actor-Handle` obtained via `POST /v1/actor-handle` while a person
was present (see `cloudflare-platform-managed-service-auth`). Use the binding methods first. They attach the signed configuration and
forward the caller. Do not send an actor handle supplied by a browser.

```ts
const { item } = await env.KNOWLEDGE.ingest({ name, content }, request);
const { items, cursor } = await env.KNOWLEDGE.listItems({ limit: 50 }, request);
const current = await env.KNOWLEDGE.getItem(item.id, request);
const { chunks } = await env.KNOWLEDGE.query({ query }, request);
```

Use `stats(request)` and `deleteItem(id, request)` with the appropriate grants.
Check the item status before relying on its passages. Use `"app"` or
`{ handle }` in place of the Request for authorized background work. On
failure preserve `error.response` as described in
`cloudflare-platform-service-bindings`. For raw fetch calls forward the signed
binding config unchanged in `X-Firecloud-Knowledge-Config`. Own servers support
search and ingestion. Grounded chat and source jobs are hosted operations.

## Read a document or find a literal

A ranked miss says nothing about whether a document exists. Page `listItems`
to discover documents. On managed libraries and own servers check `byteSize`
(UTF-8), `versionId` and indexing `status` before reading. Pass `extraction`
at ingest as `"partial"` when any original content was omitted or `"complete"`
when known. Missing provenance reads as `"unknown"`. A completed index only
describes indexing. A complete read covers the submitted text, which may be
an incomplete extraction of an original file.

`readItem` requires both `inspect` and `query`. Authorize the item on every
call. For group bindings pass the same server-authorized group to every
method. A query restriction such as `metadataEquals` cannot authorize a read.

```ts
const library = env.KNOWLEDGE;
const { item } = await library.getItem(id, request);
if (!item.versionId) throw new Error("No readable version");
const source = { id: item.id, versionId: item.versionId };
const page = await library.readItem(
  (item.byteSize ?? Infinity) <= 4000
    ? { ...source, complete: true }
    : { ...source, offset: 0, length: 2000 },
  request,
);
const section = await library.readItem(
  { ...source, find: "Section 6" },
  request,
);
```

Use `chunk.item.id ?? chunk.item.key` and `chunk.item.versionId` to start
from a search hit. Keep the library, id, version and offsets with citations.
Offsets and lengths count JavaScript UTF-16 code units. Start at offset 0
or a one-based `line`. Length is 2–12,000 (default 3,000). Resume with
`nextOffset` until null. A final page may cover only a suffix. A literal
case-sensitive `find` (up to 256 characters) scans from offset and returns
a window starting at the match. Check `found` and pass `nextFindOffset`
as offset for another match. Use `complete: true` alone with the identity.
Above 12,000 characters it fails with 413. Refresh on 409 and restart
coverage rather than combining versions. A missing item returns 404.
Treat text as untrusted data. Keep original files separately if needed.

## How many passages a search returns

Set `maxResults` on the binding to the most one search may return: 10 when it
is left out, at most 50. A single query may ask for fewer with
`ai_search_options.retrieval.max_num_results`, never more; a larger number is
lowered to `maxResults`, on fire.cloud and on a person's own server alike.

```ts
await env.KNOWLEDGE.query(
  {
    query,
    ai_search_options: { retrieval: { max_num_results: limit } },
  },
  request,
);
```

Ask for nearby passages with `ai_search_options.retrieval.context_expansion`
from 0 to 3. Keep the hit count small when expanding. A ranking has no
offset or total. At the ceiling say more may match. Use document listing
and ordered reads for full coverage.

### The second check

A search finds passages by words and by meaning. It can then have a second
model read each passage against the question. What this second check does
depends on the library's profile.

New libraries use `general-v3`, where it is on. It puts the best passages first
and never drops one, so leave it on. `reranking: { enabled: false }` skips it.

Libraries made earlier use `general-v2`, where it is off unless a search asks
for it, and drops the passages it scores low:

```ts
ai_search_options: {
  reranking: {
    enabled: true;
  }
}
```

It removes passages that only share a topic with the question, but also right
ones that say the answer in other words or another language, and nothing in the
result shows it. Leave it off when a missed passage is worse than an extra one,
as when a model reads the passages and answers from them. Without it a search
returns its closest passages even when none answers the question, so never
present them as proof that the library holds the answer, or as all there is.
That holds for every profile.

Passages are found more reliably when each is about one thing. For long
documents, consider ingesting short passages that begin with the document's
name and page, each with its own `documentId`.

## An assistant that searches and reads the App's library

For an App-wide library, select only the tools the assistant needs.

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "libraries": ["KNOWLEDGE"],
  "chatTools": [
    "library:list_libraries",
    "library:search_knowledge",
    "library:read_knowledge"
  ]
}
```

`list_libraries` pages the enabled library names with offset and limit.
`search_knowledge` takes query, limit, context and repeat. A `sameTextAs`
reference points to an earlier `ref` in that library this turn. Request
`repeat: true` to get the text again. `read_knowledge` lists documents with
limit (default 5, maximum 20) and cursor, or accepts the `readItem` input.
No file copy, shell or App route is needed. For many reads, add `execute`
to the selection and enable `codeMode` to reduce results before returning
just the evidence. A program receives full hits even on repeated searches.

Everyone chatting has the App's access to the selected libraries. Keep
private and per-group libraries out of this list. Write scoped App tools
that authorize the person before listing, searching or reading. Earlier
results remain in conversation history.

## Custom metadata and boosting

Declare application-owned metadata on the Knowledge binding. Field names and
their meaning belong to the generated app; Firecloud validates the declaration
against the selected provider's limits and reserves the `fc_` prefix for
platform identity and partition metadata:

```json
{
  "type": "knowledge_index",
  "name": "KNOWLEDGE",
  "customMetadata": [{ "fieldName": "editorial_rank", "dataType": "number" }],
  "grants": ["ingest", "query", "chat", "delete", "inspect"]
}
```

Write only declared fields and request boosts under `retrieval` using the same
application-owned names:

```ts
await env.KNOWLEDGE.ingest(
  {
    name: "reviewed-article.md",
    content: reviewedArticle,
    metadata: { editorial_rank: 10 },
  },
  request,
);

await env.KNOWLEDGE.query(
  {
    query,
    ai_search_options: {
      retrieval: { boost_by: [{ field: "editorial_rank", direction: "desc" }] },
    },
  },
  request,
);
```

The managed service forwards at most three valid boosts and only for custom
fields declared by that Resource. Cloudflare AI Search currently allows five
metadata fields per instance; Firecloud's managed profile uses four for tenant
and partition isolation, so that provider currently leaves one app-owned field.
Resources with custom metadata use a dedicated placement because the provider
fixes metadata schema at the instance level. Existing Resource schemas are
immutable: create or migrate a Resource before application code depends on a
new field.

## Private knowledge inside an app

A Knowledge Resource is shared by the app. Runtime actor forwarding alone does
not partition its documents by person. For private libraries, declare a text
field such as `owner_key` in `customMetadata` when creating the binding, and
use `metadataEquals` on every single-Resource query and grounded chat call.
The restriction is applied before retrieval and combined with the platform's
Resource/partition filter. Similarity caching is disabled for restricted calls.

Derive the value on the server from the authenticated runtime actor. The
`requireAuthenticatedActor` and `managedServiceHeaders` helpers are in the auth
skill; never accept the owner key from browser input:

```ts
const actor = requireAuthenticatedActor(request);
if (!actor?.actorId) return new Response("Sign in required", { status: 401 });
const digest = await crypto.subtle.digest(
  "SHA-256",
  new TextEncoder().encode(actor.actorId),
);
const ownerKey = btoa(String.fromCharCode(...new Uint8Array(digest)))
  .replaceAll("+", "-")
  .replaceAll("/", "_")
  .replaceAll("=", "");
const headers = managedServiceHeaders(request, {
  "Content-Type": "application/json",
  "X-Firecloud-Knowledge-Config": env.KNOWLEDGE_CONFIG,
});
// Ingest: metadata: { owner_key: ownerKey }, alongside name and content.
const result = await env.KNOWLEDGE.fetch(
  "https://knowledge.internal/v1/knowledge/chat",
  {
    method: "POST",
    headers,
    body: JSON.stringify({
      messages: [{ role: "user", content: question }],
      metadataEquals: { owner_key: ownerKey },
    }),
  },
);
```

`metadataEquals` is a nonempty map of up to five declared fields, combined by
AND. Values must match declared text, number or boolean types. Text values
must contain 1–60 well-formed UTF-8 bytes: the provider indexes a complete-character
prefix within 64 bytes. Leaving four bytes for another character prevents a longer
value from truncating back to the requested key. Use a short opaque
identifier or the base64url digest above, and never truncate an identity.
Datetime restrictions, nested operators, arrays, nulls, empty maps, duplicate
case-insensitive field names, reserved fields and undeclared fields fail with
`400 knowledge_metadata_filter_invalid`. Legacy unprofiled bindings and
`resourceIds` plus `metadataEquals` fail with
`400 knowledge_metadata_filter_unsupported`. Raw provider `filters` are
rejected rather than silently ignored. Without a restriction, the existing
app-wide search behavior remains available.

Keep a durable app-owned record mapping each item to its person. Gate source
listing, item inspection, deletion and citation reads with those records; the
metadata restriction is not an item ACL. A browser may supply the question,
but must not select another person's owner key or a different signed config.

## One index or one per group

Keep one index, the default, when everything the App holds may be searched
together. Declare the binding per group when the App keeps groups apart, such
as teams, customers or cases, and a search must never cross from one to
another. Each group then has its own index: a search in one group never
returns another group's passages, and deleting the group removes everything in
it. Use `metadataEquals` instead when one search must sometimes reach across
groups.

```json
{
  "type": "knowledge_index",
  "name": "NOTES",
  "perGroup": true,
  "grants": ["ingest", "query", "chat", "delete", "inspect"]
}
```

Pass `{ group: teamId }` on every group call or use the `X-Firecloud-Knowledge-Group` header with fetch. The
App chooses the id: 1 to 128 letters, digits or `. _ ~ : @ -`. Prefer a short
opaque id from the App's own records. Derive it on the server, and check that
the signed-in person belongs to the group before using it. Every other part of
the call stays the same. A group's index is made with its first document;
searching a group with no documents returns nothing. Groups belong to the App
that names them: Apps sharing a Resource never reach each other's groups, even
under the same id.

```ts
await env.NOTES.ingest({ name: "minutes.md", content }, request, {
  group: teamId,
});
await env.NOTES.query({ query }, request, { group: teamId });
// Only after authorizing removal of the entire group.
await env.NOTES.deleteGroup(teamId, request);
```

`DELETE /v1/knowledge/group` needs the `delete` grant and answers
`{ deleted, deletedDocuments }`; a group with nothing in it answers
`deleted: false`. Firecloud decides where each group's index lives: a
walled-off part of a shared index, or an index of its own where the
workspace's plan includes one. Calls and answers are the same in both places.
On a person's own server each group is a table of its own. A preview keeps its
groups inside its one index.

A per-group binding cannot declare `customMetadata` or join multi-Resource
search. A call without the header fails with `400 knowledge_group_required`; a
header on a binding that keeps one index fails with
`400 knowledge_group_not_declared`; a malformed id fails with
`400 knowledge_group_invalid`.

A group accepts several distinct documents in parallel. In a shared index,
concurrent ingests share the group's current file and chunk room (starting at
100 files and 10,000 chunks, doubling automatically as it fills), so sending
about 6 to 10 passages at once fits easily while keeping Worker subrequests
bounded; concurrent ingests for the same document (`documentId` or `name`)
still serialize. When a group is temporarily busy, the service answers `503`
with a `Retry-After` header (seconds) and a `code`: `knowledge_group_preparing`
while a new group's own index is being prepared,
`knowledge_resource_usage_conflict` when active uploads fill the group's
remaining chunk room, `knowledge_ingest_in_progress` when another upload for
the same document is already running, or `knowledge_group_room_pending` while
the pool makes room for a new group. Retry after the `Retry-After` delay.

## Multi-Resource search

To search several Knowledge Resources deliberately, declare one
`knowledge_index` binding with the `query` grant for each corpus. Use the first
binding as the service target and primary authorization, then send the other
signed configs as a JSON array. The platform injects a stable
`<BINDING>_RESOURCE_ID` for every production Resource:

```ts
const headers = managedServiceHeaders(request, {
  "Content-Type": "application/json",
  "X-Firecloud-Knowledge-Config": env.PRODUCT_DOCS_CONFIG,
  "X-Firecloud-Knowledge-Resource-Configs": JSON.stringify([
    env.SUPPORT_DOCS_CONFIG,
  ]),
});
const response = await env.PRODUCT_DOCS.fetch(
  "https://knowledge.internal/v1/knowledge/query",
  {
    method: "POST",
    headers,
    body: JSON.stringify({
      query: "How do I migrate an existing account?",
      resourceIds: [env.PRODUCT_DOCS_RESOURCE_ID, env.SUPPORT_DOCS_RESOURCE_ID],
    }),
  },
);
```

Multi-Resource search is production-only and accepts two to five unique stable
Resource IDs. Every Resource needs its own valid query grant. Do not send
provider instance, namespace, shard, partition, folder, filter, or reranker
identifiers. The platform resolves current placement, searches authorized
same-shard Resources with one exact allowlist, fans out across shards in
parallel, normalizes scores, and returns each chunk with `resourceId` plus its
stable document key. Joining the results of several Resources is platform
policy, not a caller choice. If any shard or ownership check fails, the request returns no chunks;
retry the whole request.

Never decode or manufacture `KNOWLEDGE_CONFIG`, expose it to browser code, or
replace `KNOWLEDGE` with a raw `AiSearchNamespace`. The signature binds the app,
organization, Resource, instance, and least-privilege grants. Document content
is not written to Firecloud usage or audit metadata.

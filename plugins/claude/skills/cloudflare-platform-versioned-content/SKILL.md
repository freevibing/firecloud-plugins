---
name: "cloudflare-platform-versioned-content"
description: "Git repositories an App creates as it runs: drafts, review, accepted history and comparisons, each change naming the verified person."
---

# Versioned Content

Use the `versioned_content` binding when an App keeps content that people
change over time and want to review: pages, notes, documents, settings files.
Each repository is real Git with one protected `main`. Changes go to drafts; a
draft becomes part of `main` only when someone opens it for review, approves it
and accepts it.

Firecloud decides who is calling. A commit or a decision always names the
person Firecloud verified, or the App itself, never a name your code sends.
Before every change Firecloud reads again whether that person still uses the
App, so a background job started by someone who has since lost access is
refused.

Each environment of an App has its own repositories: the preview never sees
the published App's, and the reverse. Repositories stay when the App is
rebuilt, disabled or deleted.

## Binding

```json
{ "type": "versioned_content", "name": "CONTENT" }
```

```ts
export interface Env {
  CONTENT: Fetcher;
}
```

## Who is calling

- **A signed-in person**: forward the Firecloud actor headers of the incoming
  request unchanged. The change is theirs.
- **A background job for a person** (a queue, an alarm, a run that outlives the
  request): while the person's headers are present, ask for a handle with
  `POST /v1/actor-handle` on `CONTENT`, keep it, and send it later as
  `X-Firecloud-Actor-Handle`. A handle lasts as long as the work it was asked
  for, until the App releases it; `cloudflare-platform-auth` shows the pattern. The change still names that person, and it is refused if
  they no longer use the App.

- **The App itself**: send no actor headers. The change names the App.

Visitors who are not signed in are refused.

## One API

```txt
GET  /v1/versioned-content/repositories[?cursor=&limit=]
POST /v1/versioned-content/repositories/<name>/<operation>
```

A repository name is letters, digits, dots, dashes and underscores, up to 100
characters. An App can have as many repositories as it needs, for example one
per space or per project.

Every answer is JSON: `{ ok: true, ... }`, or
`{ ok: false, failure, message, recoverable }`. Show `message` to people; branch
on `failure`.

Wherever an operation takes a commit (`at`, `source`, `base`, `head`), pass
`"main"`, `"draft:<id>"` or a 40-character commit id.

| Operation    | Body                                                         | Answer                                            |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------- |
| `create`     | `{ message?, files?: [{ path, text } \| { path, base64 }] }` | `{ commit }`, the first commit on `main`          |
| `save`       | `{ draft, message, changes, expectedHead? }`                 | `{ draftId, commit }`                             |
| `restore`    | `{ draft, message, source, paths?, expectedHead? }`          | `{ draftId, commit }`                             |
| `propose`    | `{ draft }`                                                  | `{ candidate }` with its `candidateId`            |
| `decide`     | `{ candidate, decision: "approved" \| "rejected", note? }`   | `{ event, candidate }`                            |
| `accept`     | `{ candidate }`                                              | `{ commit }`, the one commit added to main        |
| `tree`       | `{ at, path?, cursor?, limit? }`                             | `{ page: { entries, nextCursor? } }`              |
| `file`       | `{ at, path }`                                               | `{ file: { text } }` or `{ file: { base64 } }`    |
| `history`    | `{ draft?, cursor?, limit? }`                                | `{ page: { commits, nextCursor? } }`              |
| `compare`    | `{ base, head, detail? }`                                    | `{ comparison }`, paths and line changes          |
| `events`     | `{ candidate }`                                              | `{ events }`, the review record                   |
| `candidates` | `{}`                                                         | `{ candidates }` open for review                  |
| `drafts`     | `{}`                                                         | `{ drafts }`                                      |
| `operations` | `{ state?: "pending" \| "completed" \| "failed", limit? }`   | `{ operations }`, the latest writes, newest first |

A `save` change is one of `{ path, text }`, `{ path, base64 }`,
`{ path, delete: true }` or `{ path, copyFrom: { commit, path } }`. One save
holds up to 16 MiB in all.

Writes (`create`, `save`, `restore`, `accept`) take an optional `operationId`.
Send the same one again after a network error: the repository answers with the
first attempt's result instead of doing the work twice.

## The review flow

```ts
const call = (op: string, body: object) =>
  env.CONTENT.fetch(
    `https://content/v1/versioned-content/repositories/space-${spaceId}/${op}`,
    {
      method: "POST",
      headers: { ...actorHeaders(request), "content-type": "application/json" },
      body: JSON.stringify(body),
    },
  ).then((r) => r.json());

await call("save", {
  draft: "intake-42",
  message: "Take in the March report",
  changes: [{ path: "pages/march.md", text: markdown }],
});
const { candidate } = await call("propose", { draft: "intake-42" });
await call("decide", {
  candidate: candidate.candidateId,
  decision: "approved",
});
const accepted = await call("accept", { candidate: candidate.candidateId });
```

What to expect:

- `accept` needs an approval of the exact version under review. If the draft
  changed after it was sent for review, `accept` answers `candidate-moved`;
  send the newer draft for review. If `main` changed, it answers `base-moved`;
  start the draft again from the current `main`.
- Two acceptances at once leave one winner. The other answers `base-moved` or
  `concurrent-acceptance`; read `main` again and offer the person a fresh
  review.
- The accepted commit's author is whoever sent the draft for review; its
  trailers name who approved and who accepted it.
- The first `save` to a draft creates it. Every later `save` or `restore` to
  that draft passes `expectedHead`, the draft's commit it builds on (the
  `commit` the last save answered). A save from an older copy answers
  `stale-head`, so two editors never silently overwrite each other.
- `provider-unavailable` is recoverable: retry with the same `operationId`.
- To find out what went wrong, read `operations`: each write with its state,
  who asked and, when it failed, why. A write left `pending` is finished with
  `reconcile` and its `operationId`.

There is no raw Git access, no public sharing and no membership of its own:
the App's own people are the people who can use its repositories.

## Through the Platform MCP

The workspace's owner or an admin, connected from outside the App, reaches the
same repositories with four tools. Name the App and which version of it:
`environment` is `"preview"` or `"published"`, and each has its own
repositories. `request` is the operation's body from the table above, so every
operation works the same way; a change names you.

| Tool                    | What it does                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| `list_app_repositories` | each repository's name, environment, size and dates, the save limits and the workspace's storage |
| `read_app_repository`   | `tree`, `file`, `history`, `compare`, `events`, `candidates`, `drafts` or `operations`           |
| `change_app_repository` | `create`, `save`, `restore`, `propose`, `decide`, `accept` or `reconcile`                        |
| `delete_app_repository` | deletes one repository for good, with its history and reviews; `confirmation` is its name again  |

```json
{
  "agentName": "space-notes",
  "environment": "preview",
  "repository": "space-1",
  "operation": "save",
  "request": {
    "draft": "intake-1",
    "message": "Take in the notes",
    "changes": [{ "path": "pages/notes.md", "text": "# Notes\n" }]
  }
}
```

Then `change_app_repository` with `propose` and `{ "draft": "intake-1" }`;
`decide` with `{ "candidate": "<candidateId>", "decision": "approved" }`, the
`candidateId` from `propose`'s answer; and `accept` with
`{ "candidate": "<candidateId>" }`. `read_app_repository` with `compare` and
`{ "base": "<main before>", "head": "main" }` shows what changed.

Repositories count toward the workspace's storage. Deleting the App leaves
them, and `list_app_repositories` still lists them; only
`delete_app_repository` removes one.

## Customer servers

The same binding and API run on a customer's own server from runtime 1.95.0.
The server verifies the signed-in local person on every call, so a change names
them, and a handle is refused once they lose access to the App. A `reader` can
read repositories but not change them. Each repository has one writer at a
time, so two acceptances at once still leave one winner.

Repositories live in the installed App's own storage on that server: they stay
through restarts, package updates and backup restore, and removing the App
keeps them unless the operator deletes its data on purpose. Keep the
`versioned_content` binding in every update; a package without it is refused so
the repositories stay reachable.

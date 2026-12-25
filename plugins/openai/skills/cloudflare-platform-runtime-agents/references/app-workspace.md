# Keep files that belong to the App, and let AI change them

Read this when an App has a set of files of its own, such as the pages of a shared library, and AI should
read or change them. A `user_files` folder belongs to one person. A workspace belongs to the App and its
organization, so everyone works on the same files.

It also shows `thinkStep`: one AI task with an answer in a schema. It works without a workspace too.

## Steps

1. Choose a key for the workspace, such as `space/12`: letters, digits and `. _ : / -`, up to 200
   characters. The same key always opens the same files, and no other App or organization reaches them.
   Declare nothing; the `think_agent` binding already reaches it.
2. Put the files in from the App's code.
3. Run a step on the workspace. What it writes waits as a proposal.
4. Check the proposal, then accept or discard all of it.

**Keep groups apart.** When a workspace holds one group's files, use one key per group. Before every call
and every step, check on the server that the person belongs to the group, and build the key from that
check, never from what the browser sent. Every step that names a workspace can read all of it.

## Read and write files from the App

```ts
async function workspace(
  request: Request,
  env: Env,
  body: Record<string, unknown>,
) {
  const response = await env.APP_AGENT.fetch(
    "https://runtime-agent.internal/v1/app-workspace",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({ workspace: "space/12", ...body }),
    },
  );
  const result = await response.json();
  if (!result.ok) throw new Error(result.error);
  return result.value;
}

await workspace(request, env, {
  op: "writeFile",
  path: "/incoming/law.md",
  content: text,
});
```

| Operation                                     | Fields                                     |
| --------------------------------------------- | ------------------------------------------ |
| `readFile`, `readFileBytes`, `exists`, `stat` | `path`                                     |
| `writeFile`, `writeFileBytes`                 | `path`, `content` or `base64`, `mimeType?` |
| `rm`                                          | `path`, `recursive?`                       |
| `glob`                                        | `pattern`, `**` when unset                 |
| `usage`, `purge`                              |                                            |
| `changes`, `accept`, `discard`                | The proposal: see below                    |

The answer is `{ ok, value }` or `{ ok: false, error, code }`, as with `user_files`.

## Run one AI step on the files

```ts
const step = await env.APP_AGENT.thinkStep(
  {
    prompt: "Update the pages in /pages from the new law in /incoming.",
    outputSchema: {
      type: "object",
      properties: { summary: { type: "string" } },
      required: ["summary"],
    },
    workspace: "space/12",
  },
  request,
);
// step.output: the answer in your schema.
// step.workspace: { key, revision, changes: [{ path, kind, size }] }
```

- `workspace: "space/12"` lets the step change files. `{ "key": "space/12", "write": false }` lets
  it only
  read.
- The step has `workspace_list`, `workspace_read` (in parts, by line), `workspace_search` and,
  when it may
  write, `workspace_write`, `workspace_edit` and `workspace_delete`. It sees its own edits; the
  App's code
  does not, until it accepts them.
- With a workspace the step has no connected services, so the files cannot leave through them. Send
  `"connections": true` in the same object when the task needs them and the files may go there.

The answer in `step.output` always fits `outputSchema`: every `required` field, each type and each `enum`
value. A field outside `required` may be missing.

- An answer that does not fit is asked for once more, with what was wrong.
  `step.report.answerCorrected` is
  then `true`. An answer that fits costs no extra call.
- If the second does not fit either, the step fails with 500 `think_step_failed` and `failure.code`
  `runtime_ai_answer_unfit` (`retryable: true`, `nextAction: "retry"`). `problems` names each field, such as
  `{ field: "decisions[0].way", problem: "is missing; …" }`, and `error` says it in one sentence. Run the
  step again or show what is missing. There is no partial answer.
- Own servers check answers this way from the runtime release after 1.107.0.

## Check the proposal

```ts
const { revision, changes } = await workspace(request, env, {
  op: "changes",
});
// changes: [{ path, kind: "added" | "changed" | "removed", size, content? }]
if (looksRight(changes)) {
  await workspace(request, env, { op: "accept", revision });
} else {
  await workspace(request, env, { op: "discard" });
}
```

- `changes` has each file's new text. Send `content: false` for the list alone. Writing what a
  file already
  holds is not a change.
- `accept` needs the `revision` you checked. **409 `changes_moved`**: the proposal changed since, and
  nothing was kept. Read `changes` again.
- A proposal stays until you accept or discard it. A failed step leaves what it wrote and the next one
  builds on it, so discard first when you want a clean start.
- Steps on one workspace share one proposal. Run them one at a time, for example one queue message per
  workspace.
- It belongs to the person whose step started it, `proposedBy` in `changes`. **409
  `proposal_pending`**: a
  writing step for someone else must wait until that step has ended and its changes are accepted or
  discarded.

## Work with nobody signed in

A queue, a timer or a webhook calls the same binding without a person's headers and runs as the App. Its
proposals show `proposedBy: "app:<runtimeAppId>"`. Check who may change the files when the work is
queued,
and put the key in the message:

```ts
// In the queue consumer: no person, so no managedServiceHeaders.
async function jobWorkspace(env: Env, key: string, body: object) {
  const response = await env.APP_AGENT.fetch(
    "https://runtime-agent.internal/v1/app-workspace",
    {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ workspace: key, ...body }),
    },
  );
  const result = await response.json();
  if (!result.ok) throw new Error(result.error);
  return result.value;
}

await jobWorkspace(env, message.body.key, {
  op: "writeFile",
  path: "/incoming/law.md",
  content: message.body.text,
});
// Then POST /v1/think-step with the same headers plus
// "X-Firecloud-Agent-Config": env.APP_AGENT_CONFIG, and
// workspace: message.body.key; then changes, accept or discard as above.
```

To keep a person behind queued work, send the handle `X-Firecloud-Actor-Handle` on these calls, as
`cloudflare-platform-managed-service-auth` describes.

## Limits and errors

- 64 MB per workspace, the proposal included; 16 MB per file; 1,000 files per listing.

| Status     | Codes                                                         |
| ---------- | ------------------------------------------------------------- |
| 400        | `edit_not_applied`, `bad_request`                             |
| 404        | `not_found`                                                   |
| 409        | `changes_moved`, `proposal_pending`                           |
| 413, 507   | `file_too_large`, `quota_exceeded`                            |
| 500 or 503 | `store_failed`                                                |
| 401        | `authCode`: `runtime_actor_required`, `runtime_actor_expired` |
| 403        | `authCode`: `runtime_actor_not_allowed`                       |

- Someone who is not signed in is refused, unless the App sends `"visitors": true` in the call's
  body or in
  the step's `workspace` object. Do that only for files meant for the public.
- An own server has the same limits and codes. There, someone who is not signed in never reaches the
  assistant, so `visitors` lets nobody in, and `connections` changes nothing.

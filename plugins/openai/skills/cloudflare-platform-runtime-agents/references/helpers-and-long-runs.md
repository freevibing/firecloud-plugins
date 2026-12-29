# Hand work to helpers, and run AI work for as long as it needs

Read this when reading or checking would fill the assistant's conversation, or when work must go on
after the person leaves.

| The work                                                         | Use                                        |
| ---------------------------------------------------------------- | ------------------------------------------ |
| One part of a reply, such as reading fifty passages              | A helper                                   |
| One request with a time limit and an answer in a schema          | `thinkStep`: `references/app-workspace.md` |
| Would otherwise be cut into many steps, such as a whole document | A run                                      |

## Hand a task to a helper

A helper is another AI with its own instructions, model and thinking. It works in a conversation of
its own and hands back only its answer.

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "helpers": [
    {
      "name": "reader",
      "description": "Reads one passage and lists what it claims.",
      "instructionsFile": "agent/reader.md",
      "reasoning": "none",
      "tools": ["library_read_page"],
      "maxSteps": 10,
      "creditLimit": 25,
      "output": {
        "type": "object",
        "properties": {
          "claims": { "type": "array", "items": { "type": "string" } }
        },
        "required": ["claims"]
      }
    }
  ],
  "maxConcurrentHelpers": 3
}
```

- **One tool each.** The assistant calls a helper as a tool by its `name`, with
  `{ "task": "..." }`. If the binding has `chatTools`, list it there as `helper:NAME`, or the assistant never gets it. The task holds everything the helper needs: the helper sees
  nothing of the assistant's conversation.
- **Its answer.** With `output`, a JSON Schema of `type: "object"`, the helper
  answers in that form and the assistant reads that object. Without it, the
  assistant reads the helper's last words. A helper that reaches its `maxSteps` or
  its time limit before it finishes hands back a failure saying so, with what it
  had by then in `answerSoFar`.
- **Its tools.** Only the assistant's tools listed in `tools`, and never one that
  asks the person first or that the browser answers. None when unset.
- **Its settings.** `model` defaults to the assistant's, `reasoning` to `none` and
  `maxSteps` to 20. `instructions` or `instructionsFile` work as they do for the
  assistant and don't count toward the 5,120 bytes; each helper's other settings
  do. At most eight helpers.
- **Who pays.** Whoever the assistant charges, under the same turn and within the
  same limit. `creditLimit` caps one call to this helper.
- **At once.** Up to `maxConcurrentHelpers` (1–8, 3 when unset) work at the same
  time for one reply; further calls wait their turn.
- **Restarts.** A helper still working when the server restarts finishes its task;
  one that had finished isn't asked or charged again.
- **In an AI step.** A `/v1/think-step` that allows tool calls offers the same
  helpers; each call counts as one of its tool calls. They are charged under the
  step's operation and within its spending limit, `report.helpers` lists what each
  call spent, and `trace.toolCalls` shows each call and its answer.
- **Your own servers.** Helpers need runtime 1.94.0 or later. No credits are
  counted there, so `creditLimit` does nothing; `maxSteps` is what bounds a helper.

## Start a run

A run keeps going after the request that started it, after the person closes the App, and across a
server restart or a Firecloud deploy. The App starts it, reads how it is going, can stop it, and
reads its result.

```ts
const { run, created } = await env.APP_AGENT.startRun(
  {
    runId: "doc-41",
    prompt: "Write the new document into the wiki.",
    instructions: "You keep your notes in /runs/doc-41/outline.md.",
    model: "openai/gpt-5.4-mini",
    reasoning: "low",
    helpers: [
      {
        name: "reader",
        description: "Reads one piece of the document and says what it says.",
        instructions: "Read the lines you are given ...",
        model: "openai/gpt-5.4-nano",
        reasoning: "none",
        tools: ["workspace_read"],
      },
    ],
    maxConcurrentHelpers: 4,
    appTools: ["write_page", "propose_change", "mark_read", "finish"],
    finishTool: "finish",
    workspace: { key: "space/12", write: true },
    everyTurn: ["/runs/doc-41/outline.md"],
    spendingLimit: 5000,
  },
  request,
);
```

- **`runId`** is the App's name for the run: letters, digits and `. _ : -`, up
  to 200 characters. Starting again with the same id gives the same run, never
  a second one; the answer says `created: false`.
- **`prompt`** is the task. **`instructions`** are added to the binding's.
- **`model`** is one of the binding's models; leave it out for the binding's
  own. **`reasoning`** as for the binding.
- **`helpers`** and **`maxConcurrentHelpers`** as above, with `instructions` written out; they
  replace the binding's helpers for this run. A helper's `tools` may name the run's workspace tools:
  `["workspace_read", "workspace_list", "workspace_search"]` gives a reader the files and nothing
  else.
- **`appTools`** narrows the App's own tools (its `mcpServer`) for this run.
  They are called as the person who started the run. When one refuses, the run
  reads the refusal and its reason, and carries on from there: this is how the
  App keeps its rules during a run. Tools that ask the person first, or that
  the browser answers, are left out: nobody is there to answer.
- **`finishTool`** names the one of those tools that completes the run. Name it
  whenever a tool of yours ends the work: a model sometimes stops to report
  before the work is done. The run is complete when your App accepts a call to
  it; have the tool refuse, with the reason, while something is left. A model
  that stops earlier is sent back to work, up to three times in a row; then
  the run ends as `failed` with the code `not_completed`. Without `finishTool`
  a run is finished as soon as the model answers without calling a tool. On an
  own server this needs a runtime later than 1.133.0; an earlier one ignores it.
- **`workspace`** as for a step: `"space/12"` or `{ key: "space/12" }` lets the
  run change files, `{ key, write: false }` only lets it read them. What the run
  writes waits as a proposal, as a step's does, and the run holds the proposal
  until it ends. The App's own writes go through at any time. With a workspace
  the run leaves out the binding's connected services, so the files can't leave
  through them, unless you send `connections: true`; the App's own tools named
  in `appTools` stay.
- **`everyTurn`**: up to 8 workspace files the model reads fresh before every
  turn, as the run last left them. Keep the run's memory there, such as an
  outline it updates as it goes: the run's conversation is trimmed when it
  grows long, the files are not.
- **`spendingLimit`**: credits for the whole run, helpers included. The run
  stops when it is reached and says so. Up to 100,000; 2,000 when unset.
- **`maxSteps`**: model turns for the whole run, up to 2,000; 200 when unset.
  On an own server, where no credits are counted, this is what ends a run
  that never finishes.

## Know who a run belongs to and who pays

Both are taken once, from the request that starts the run:

- It belongs to the person signed in, or to the person of an `X-Firecloud-Actor-Handle`, and is
  charged to them after they leave.
- When the call carries no person, it belongs to the App and is charged to the builder. Set who pays
  for this binding to the builder first (`set_who_pays`, or App settings). While the people who use
  the App pay for it, such a run fails at its first turn and says so.

## Read or stop a run

Any call of the same App may do both by the run's id, with or without a person:

```ts
const { run } = await env.APP_AGENT.getRun("doc-41", "app");
await env.APP_AGENT.stopRun("doc-41", "app");
```

```jsonc
{
  "run": {
    "id": "doc-41",
    "state": "working", // "finished", "stopped", "failed" or "limit"
    "startedAt": "2026-12-02T10:00:00.000Z",
    "endedAt": null,
    "steps": 12, // model turns so far
    "toolCalls": 30,
    "credits": 840, // spent so far, helpers included; null on an own server
    "helpers": [{ "helper": "reader", "toolCallId": "c1", "credits": 12 }],
    "result": null, // when it has ended: { "text": "what the run said last" }
    "error": null, // when failed or at the limit: { "code", "message" }
  },
  "created": true, // on start only
}
```

- `limit`: the spending limit was reached, or the run used its last step with
  something left; `result.text` holds what the run said last.
- `failed` with `error.code: "not_completed"`: the model stopped before the App
  accepted a call to the run's `finishTool`. What the run did so far stands,
  and `result.text` says why it stopped. Show that, and go on from the saved
  work with a new run rather than from the start.
- `steps` and `toolCalls` count the whole run, also after its conversation was
  summarized.
- Stopping stops the run's helpers too, and nothing more is charged.
- An unknown id answers 404.
- On an own server runs work the same way (runtime 1.94.0 or later), without
  credits: `credits` is null and `spendingLimit` is ignored.

## Read what a run did

`getRunHistory` returns the run's conversation in pages, in the format of chat history: its task,
the model's words and reasoning, and every tool call with its input and output. It works while the
run is working and after it ended, also for messages from before a summary, and never changes the
run.

```ts
const page = await env.APP_AGENT.getRunHistory("doc-41", "app");
// { messages, compactions, before }
if (page.before) {
  const earlier = await env.APP_AGENT.getRunHistory("doc-41", "app", {
    before: page.before,
  });
}
```

- **Check who may see it.** Any call of the App can read any of its runs, so your route decides
  whether this person may. Tool inputs and outputs are in it as the run saw them.
- **Put earlier pages before the ones you have** until `before` is null. On 409 start again from
  the newest page.
- **While the run works**, read the newest page again every few seconds and replace messages by
  `id`: the last one grows. It ends with the last finished tool call; what the model is writing now
  comes with a later read.
- **What is not in it:** the instructions, Firecloud's reminders to go on, the text of summaries,
  and a helper's own conversation. A helper shows as a tool call with its task and answer.
- **`compactions`** say where the model's own copy was shortened: after each `toMessageId`.
- **How long:** the conversation stays with the run; there is no expiry. Save what the App itself
  needs in the App's own data.
- **An own server with an older runtime** (1.135.0 or earlier) has no `getRunHistory`. Check
  `typeof env.APP_AGENT.getRunHistory === "function"` and show the run's status and result without
  it. With `fetch`, `GET /v1/runs/{id}/history` answers 404 there although `GET /v1/runs/{id}`
  finds the run.

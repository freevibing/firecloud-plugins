# Set the tools, thinking, brief and limits of an assistant

Read this when an assistant should know more or do less, think harder, take a long brief, or
stop after a while. Every setting goes in the `think_agent` binding of `firecloud.json`.

## Choose the tools chat may use

For a new assistant, set `chatTools` to the complete list it needs. `[]` is conversation alone.
This one searches a `knowledge_index` called DOCS:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "instructions": "Search DOCS for factual answers and cite the document.",
  "libraries": ["DOCS"],
  "chatTools": ["library:search_docs"]
}
```

Write each entry as a source and the tool's name:

| Entry                            | Gives                                     |
| -------------------------------- | ----------------------------------------- |
| `files:read`                     | A tool for the conversation's own files   |
| `documents:documents_view`       | A tool for private documents              |
| `skills:activate_skill`          | Reading the App's written guidance        |
| `library:search_docs`            | Searching a library named in `libraries`  |
| `connector:NAME`, `mcp:NAME`     | A connected service's call, an MCP tool   |
| `browser:NAME`, `helper:NAME`    | A tool the browser answers, a helper      |
| `execute`, with `codeMode: true` | Programs that use only the selected tools |

- **Names of hosted MCP tools** can include a server prefix. On an own server the App's tools
  have their local names. An App that runs on both lists both spellings.
- **A selection only narrows.** It cannot add a binding or get past sign-in, approval or a
  model's limits.
- **`codeOnlyTools`** still hides those tools from direct calls. Helpers have their own lists.
- **Choose shell access (`bash`)** only when the assistant needs everything a shell can do.
- **Runs and AI steps** (`startRun`, `thinkStep`) have settings of their own.

Without `chatTools` the assistant gets everything it has: conversation files with `bash`,
private documents where available, the App's own MCP tools, skills and each configured
capability. Two older settings narrow only a part of that: `appTools` the App's own MCP tools
(empty means none), and a nonempty `allowedTools` the MCP tools and private documents.

## Choose how much it thinks

A chat assistant asks its model for **no thinking** unless told otherwise, so replies start
fast and thinking is not billed on every step.

- Set `"reasoning"` to `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `"on"`, or
  `"default"` for the model's own.
- To let the person choose, send it with the turn; the turn's value wins:
  `useRuntimeAgentChat({ agent, body: { model, reasoning } })`.
- Offer the levels in the model's `thinking` from `GET /v1/models`, which
  `cloudflare-platform-ai-service` describes.
- A level the model lacks becomes the nearest one it has. A model that must think gets its
  lightest level. When no thinking is asked for, a model the list does not describe yet keeps its
  own default.

## Write a long brief

Instructions can hold **200,000 characters**. A long brief can live in its own file:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "instructionsFile": "agent/instructions.md"
}
```

- The path is relative to `firecloud.json`, or starts with `/app/`. Keep the file out of
  `public/`.
- The build reads the file. Change it and build again to change the brief.
- Give `instructions` or `instructionsFile`, not both.
- Keep the conversation out of the brief: each call already carries it.

## Keep the other settings under 5,120 bytes

Models, tool lists, client tools, connections, libraries, defaults and the scopes a capability
adds share one Cloudflare text binding of **5,120 bytes**, `APP_AGENT_CONFIG`. See Cloudflare's
[limit on variables](https://developers.cloudflare.com/workers/platform/limits/#environment-variables).
The brief does not count: the settings carry only its digest, `instructionsRef`. The build and
the preview refuse settings over the limit, naming the binding, the measured bytes and the limit.

`APP_AGENT_CONFIG` travels in a request header, which carries ASCII only. The platform escapes
accents, curly quotes and dashes for you. If you change the value before forwarding it, for
example to point a tool at the current deployment, parse it, change it and escape it the same way:

```ts
const asciiJson = (value: unknown) =>
  JSON.stringify(value).replace(
    /[\u007f-\uffff]/g,
    (c) => `\\u${c.charCodeAt(0).toString(16).padStart(4, "0")}`,
  );
```

Leave `instructionsRef` as it is. To replace the brief for one request, send `instructions` in
that header; it wins over the stored text.

## Limit steps and time

| Limit                | Where                         | Unset                  | Range                            |
| -------------------- | ----------------------------- | ---------------------- | -------------------------------- |
| `maxSteps`           | The binding, or the turn body | 200 model steps a turn | 1–500                            |
| `maxSeconds`         | The turn body                 | No time limit          | 30–1800; a smaller value is 30   |
| Steps of `thinkStep` | The call                      | 200 model steps        | Up to 500                        |
| Tool calls, same     | The call                      | 100                    | Up to 1,000                      |
| Time, same           | The call                      |                        | Up to 15 minutes                 |
| Credits, same        | The call                      | 100,000                | A limit the caller sends applies |

```tsx
useRuntimeAgentChat({ agent, body: { maxSteps: 40, maxSeconds: 300 } });
```

- **Leave room.** Finding tools, making several things, waiting for jobs and checking the work
  take many steps. Set a smaller limit only for a short task. A limit is a guard, not a target:
  the assistant stops when the work is done. Credit limits and Stop still apply.
- **The server keeps the time.** It ends the turn at `maxSeconds` even when the browser is
  closed, as a person's Stop does: the partial answer stays and what it used is billed. Run no
  timer of your own.
- **There is a step to finish in.** One step before the step limit, and once the time is nearly
  up (a fifth of it, between 15 and 90 seconds), the assistant is told to finish with what it
  has. It still has its tools in that step, and none in the one after. Name the App's finishing
  tool in the instructions.
- **Waiting for a person does not count.** After a question, an approval or a browser tool, the
  rest of the reply gets its own time and steps. A turn resumed after a restart keeps its
  deadline.
- **Why it ended** is in `message.metadata.endReason`: see `references/cost-and-failures.md`.

## Show the whole conversation

The model works with a shortened history once a conversation grows long. For the full one, forward
`GET /_firecloud/agents/APP_AGENT/{instance}/history` with the same person, binding and access
checks as chat. For a background run, see "Read what a run did" in
`references/helpers-and-long-runs.md`.

With `cloudflare-platform-runtime-agent-light-client`:

1. Pass that address as `historyUrl` to `useRuntimeAgentChat`, and key the hook by person and
   instance.
2. Render `chat.messages`. If you like, mark where it was shortened, after each
   `chat.compactions[].toMessageId`.
3. Use `chat.loadingHistory`, `chat.historyError` and `chat.refreshHistory(true)` for loading,
   partial history and retry.

With a client of your own:

- Put each page of `messages` before the last one, passing the returned `before` id as an encoded
  query parameter until it is null. Start again on 409.
- Each page has `compactions` with `id`, `createdAt`, `fromMessageId` and `toMessageId`.
- Socket snapshots and `get-messages` hold what the model works with, so older turns can be
  missing. Skip ids that begin `compaction_`, and merge live updates by message id.
- Send only the new question, never the history.

## See what the model received

Each call sends the brief (or a short default), the reply language, the AI disclosure, guidance on
limits, the tool definitions and the conversation, earlier tool results included, shortened when
long. Guidance on servers, skills, programs and recovery is added when it applies. Narrowing tools
does not erase earlier answers; a new conversation starts fresh.

To inspect a call, sign in as the App's owner (an administrator on an own server), use a test
conversation of your own, and send a GET through the same proxy to
`/_firecloud/agents/APP_AGENT/{instance}/model-input`. It starts no model call.

- `lastCall` sums up the owner's latest call, or is null before there is one. Check its time.
- It says whether the tools were chosen automatically or by `chatTools`, which kinds of
  instructions were sent, the bytes of instructions and tools, how many messages, and which tools
  were direct or for programs only.
- Sizes are measured before the provider formats and counts tokens, which varies.
- It never holds the prompt, messages, thinking, schemas or arguments.

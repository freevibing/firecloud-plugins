---
name: "cloudflare-platform-runtime-agents"
description: "Runtime Think agents inside a generated App: Agents SDK hooks, useAgent/useAgentChat, the App's own MCP server and MCP-backed assistants."
---

# Runtime Agents, Think, and Agent Chat UI

Use this when a generated app needs an AI assistant, chat UX, stateful agent behavior, tool calling, or MCP-backed runtime tools.

Load `cloudflare-platform-managed-service-auth` before implementing a managed
runtime-agent proxy; its signed actor-header helper is shared by every managed
service.

## First principle

Do not invent ad-hoc chat protocols, polling loops, message stores, REST chat endpoints, or WebSocket code when the platform or Agents SDK already provides an agent/chat primitive.

Choose one of these patterns deliberately:

```txt
Generated app wants platform-managed AI with MCP/tools
├─ Server-owned tools only: use `think_agent`, `useAgent`, and Firecloud's lightweight Runtime Agent client.
└─ Browser tools or approvals: use `think_agent`, `useAgent`, and the full `useAgentChat` hook.

Generated app owns an actual app-local Cloudflare Agent / Durable Object agent
└─ Use app-local Agents SDK server classes + React hooks: `useAgent`, `useAgentChat`.

Simple one-shot text generation without tools/state/chat
└─ Use managed AI service `AI_PROXY`, not raw env.AI.
```

## Plain-English intent mapping

When the user says "connect this app to another app through MCP", identify which app you are building:

- **Provider app**: exposes its own data/actions to other apps. It must declare top-level `mcpServer` in `firecloud.json` and implement route handlers for each MCP tool. The real MCP URL is the app origin plus `mcpServer.path`, usually `/mcp`.
- **Consumer app**: talks to another app's MCP server. It must declare a `think_agent` binding with `mcpConnections` or explicit `mcpServers`, proxy `/_firecloud/agents/*`, and use `useAgent` / `useAgentChat`.
- **Both apps**: do both of the above. Do not replace either side with a custom `/api/mcp` JSON endpoint.

A custom endpoint such as `POST /api/mcp` with `{ "method": "notes.add" }` is not MCP. Real MCP clients call JSON-RPC methods such as `server/discover`, `tools/list`, and `tools/call`; if those do not work, the app is not exposing MCP.

For most stateful or actionable generated apps, do not stop at UI routes. Make the app a good Firecloud citizen by declaring the surfaces other agents and Flows need:

- `mcpServer.tools`: stable operations an agent/app can call, implemented as route-backed tool handlers.
- `appEvents`: important app mutations that can trigger Flows.
- `appInputs`: commands the rest of Firecloud can deliver to the app, usually backed by an MCP tool with `adapterKind: "app_mcp_tool"`.
- `appSkills`: reusable app-specific guidance for agents that receive access to the app.

Skip these only for static/isolated apps or when the user explicitly asks not to make the app composable.

## Pattern A — Firecloud-managed runtime Think agent binding

Use this when the app's assistant should call MCP tools or platform-managed runtime tools, but the generated app should not own model credentials, OAuth/token storage, billing, MCP discovery, or the model/tool loop.

Manifest:

```json
{
  "assets": {
    "run_worker_first": ["/_firecloud/agents/*"]
  },
  "bindings": [
    {
      "type": "think_agent",
      "name": "APP_AGENT",
      "agentName": "app-assistant",
      "models": ["openai/gpt-5.4-nano", "openai/gpt-5.4-mini"],
      "instructions": "Use tools before answering factual questions.",
      "maxToolResultChars": 96000,
      "mcpConnections": ["workspace-docs"],
      "mcpConnectionScopes": {},
      "mcpServers": [
        {
          "name": "workspace-docs",
          "url": "https://docs.example.com/mcp"
        }
      ]
    }
  ]
}
```

Env type:

```ts
export interface Env {
  APP_AGENT: import("./firecloud-services").Assistant;
  APP_AGENT_CONFIG: string;
}
```

## Choose what chat sends to the model

For a new assistant, set `chatTools` in the `think_agent` binding to the complete
list it needs. Use `"chatTools": []` for conversation alone. For search in one
authorized `knowledge_index` called DOCS, use these settings together.

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "instructions": "Search DOCS for factual answers and cite the document.",
  "libraries": ["DOCS"],
  "chatTools": ["library:search_docs"]
}
```

Omitting `chatTools` preserves automatic conversation file tools (including
`bash`), private document tools where available, the App's own MCP tools,
available skills and any configured capabilities. `appTools` only narrows
the App's MCP tools (empty means none). A nonempty `allowedTools` filters
MCP and private documents. Neither list selects the whole chat tool set.

Use a source and the tool's exposed name, for example `files:read`,
`documents:documents_view`, `skills:activate_skill`, `connector:NAME`,
`mcp:NAME`, `browser:NAME` or `helper:NAME`. Hosted MCP names can include
a server prefix. On an own server the App's tools use their local names.
For portable Apps include both spellings when needed. Select `execute`
alongside `codeMode: true` to run programs with only selected actions.
`codeOnlyTools` still hides those actions from direct calls. Helpers also
need their own tool lists. A selection can only narrow existing grants.
It cannot add a binding or bypass sign-in, approval or model limits.
Choose broad capabilities such as shell access only if the assistant needs
everything they can do. Runs and stateless AI steps have separate settings.

The runtime includes the App's instructions (or a short default), reply
language, AI disclosure and guidance on limits. It adds relevant server,
skill, program and recovery guidance when needed. Each call needs the current
instructions and tool definitions again. Follow-ups carry conversation
history including previous tool results, subject to truncation and compaction.
Narrowing tools does not erase earlier answers or results. Use a new
conversation for a fresh context. Keep results short and avoid copying the
transcript into instructions.

For the full conversation, proxy GET
`/_firecloud/agents/APP_AGENT/{instance}/history` with the same actor,
binding and access checks as chat. Pass that URL as `historyUrl` to
`useRuntimeAgentChat` from `cloudflare-platform-runtime-agent-light-client`.
Render `chat.messages`. Optionally show a marker after each
`chat.compactions[].toMessageId`. Keep the hook keyed by person and instance.
`chat.loadingHistory`, `chat.historyError` and `chat.refreshHistory(true)`
support loading, partial history and retry.

Custom clients prepend chronological `messages` pages, following the returned
`before` ID as an encoded query parameter until null. Restart on 409. Each
page includes `compactions` with id, createdAt, fromMessageId and toMessageId.
Socket snapshots and `get-messages` carry working context and can omit older
turns. Skip synthetic `compaction_` IDs, merge live updates by message ID
and submit only the new question. Never replay expanded history into a turn.

To inspect a call, sign in as the App owner (administrator on an own
server) and use your own test conversation. Send a GET through the same
authenticated assistant proxy to
`/_firecloud/agents/APP_AGENT/{instance}/model-input`. Forward the same
binding and signed actor as chat. The read starts no inference.
`lastCall` summarizes the latest owner call, or is null before one is
recorded. Check the timestamp, automatic or explicit selection, instruction
categories, system and tool JSON byte counts, context message count, direct
tools and program tools. Counts are at the AI SDK model boundary. Provider
formatting and tokenization vary. Prompt text, message content, reasoning,
schemas and tool arguments stay out of this response.

## How much the agent thinks

A chat agent asks its model for **no thinking** unless told otherwise, so replies
start fast and thinking is not billed on every step. Set `"reasoning"` on the
binding to a level (`"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`,
`"max"`, `"on"`, or `"default"` for the model's own), or send `reasoning` in the
turn body to let a person choose it, for example
`useRuntimeAgentChat({ agent, body: { model, reasoning } })`; the turn's value
wins over the binding's. Take the levels to offer from the model's `thinking`
in `GET /v1/models` (see the AI service guide). A level the model lacks becomes
the nearest one it has, and a model that must think gets its lightest level.
While the model list has not described a model yet, "no thinking" leaves that
model at its own default.

## Instructions and settings size

Instructions can be long: up to **200,000 characters**. The platform keeps the text itself. `APP_AGENT_CONFIG` carries only its digest as `instructionsRef`, and the runtime agent service reads the text back. A long brief can live in its own file instead of the manifest:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "instructionsFile": "agent/instructions.md"
}
```

- **Where the path points.** The path is relative to `firecloud.json`, or starts with `/app/`. Keep the file out of `public/`.
- **How it is read.** The file's text becomes the binding's `instructions` when the app is built. Change the file and rebuild to change the brief.
- **One source only.** Give either `instructions` or `instructionsFile`, not both.

**The 5 KB limit.** Everything else in `APP_AGENT_CONFIG` still has to fit in one Cloudflare text binding of **5,120 bytes**: models, tool lists, client tools, connections, libraries, defaults, and the scopes that capabilities such as `child_app_creator` add. See Cloudflare's [5 KB environment-variable limit](https://developers.cloudflare.com/workers/platform/limits/#environment-variables).

- **When it is checked.** Manifest validation and preview reject settings over the limit. The error names the binding, the measured bytes and the limit.
- **What counts.** Instructions do not count toward it.

**Characters are safe.** Settings travel to the agent in a request header, which carries ASCII only. The platform writes `APP_AGENT_CONFIG` with `\uXXXX` escapes, so accents, curly quotes and dashes are safe anywhere in the instructions. If you rebuild the value yourself before forwarding it, for example to point a tool at the current deployment, parse it, change what you need, and serialize it with the same escaping:

```ts
const asciiJson = (value: unknown) =>
  JSON.stringify(value).replace(
    /[\u007f-\uffff]/g,
    (c) => `\\u${c.charCodeAt(0).toString(16).padStart(4, "0")}`,
  );
```

Keep `instructionsRef` as it is. To replace the brief for a single request, send `instructions` in the header; text sent that way wins over the stored text.

## Step budget

A chat agent defaults to **200 model steps per turn**, with the final step reserved
for reporting the result. Most useful agents need at least this much room for tool
discovery, creating several artifacts, waiting for jobs and checking their work.
`maxSteps` on the `think_agent` binding may override the default (1–500); set a
smaller cap only for a deliberately short task. A ceiling is not a target: finish
as soon as the requested work is complete. Existing credit limits and cancellation
still apply. Structured `/step` calls use the same 200-step default and 500-step
ceiling. They allow 100 tool calls by default (configurable up to 1,000), up to
15 minutes, and a 100,000-credit default ceiling so a 200-step reservation with
normal 32,768-token replies can fit. Explicit caller limits still apply. These are
runaway guards; finish as soon as the requested work is complete rather than using
the whole allowance.

## Time limit, wrap-up and why a turn ended

An App may give one chat turn its own limits in the turn body: `maxSteps` (1–500)
and `maxSeconds` (30–1800; a smaller value counts as 30). Without `maxSeconds` a
turn has no time limit, as before.

```tsx
useRuntimeAgentChat({ agent, body: { maxSteps: 40, maxSeconds: 300 } });
```

- **The server keeps the time.** It ends the turn at `maxSeconds` whether or not
  the browser is still open, the way a person's Stop does: the partial answer is
  kept and the turn is billed for what it used. Do not run a timer of your own.
- **A wrap-up step that keeps its tools.** One step before the step limit, and
  once the time limit is close (a fifth of it, at least 15 and at most 90
  seconds), the assistant is told to finish with what it has. It still has its
  tools in that step, so it can call the App's own finishing tool. Only the step
  after it runs without tools. Name that finishing tool in the instructions.
- **Waiting for a person does not count.** When the reply goes on after a
  question, an approval or a browser tool, that part gets its own time and
  steps. A turn resumed after a restart keeps the deadline it had.
- **Why it ended.** The answer's `message.metadata.endReason` says why the turn
  ended; see [What a turn cost, told to the browser](#what-a-turn-cost-told-to-the-browser).

## How large a tool result may be

One tool call's answer reaches the model through a character budget. The default is
**48,000 characters**; `maxToolResultChars` on the binding raises or lowers it, between
2,000 and 200,000. The same value may be sent per request on `X-Firecloud-Agent-Config`
when it depends on something the manifest cannot know.

Size a tool's response against that number **before** shipping it. A search returning ten
passages of a few thousand characters each is already past the default, and the shortfall
does not look like a size problem when it happens:

- The result is cut at the limit and is no longer valid JSON, so anything structural near
  the end — ids, totals, the closing of the last item — is gone while the prose before it
  survives.
- An agent given prose without ids writes a fluent answer that cites nothing, and often
  calls the tool again with different wording, because from where it sits the result
  looked thin rather than truncated.

When a result is cut the agent receives a `truncated` field beside the text, carrying the
limit, the real size, and the instruction to ask for less. Never rely on it. Every App
tool that returns a list or a text **pages** it, the way every Firecloud tool does:

- A **default size** suited to the common case, never a fixed cut picked by hand.
- The answer always **says what is left**: a `page` block with `offset`, `count`, `total`,
  `remaining`, `nextOffset` and one plain `note` ("Pages 1–50 of 312; 262 left — call
  again with offset 50 for the next part").
- The **asking agent chooses** the size and the part through `offset` and `limit`
  arguments: more when it needs the whole, less to check one thing.
- The only ceiling is `maxToolResultChars`. Asking past it returns the part that fits
  and the offset of the next one: never an error, never a silent cut.
- Keep a number only where it holds back money or a real platform limit, and then as a
  setting with a default.

Copy this helper into the App (for example `src/server/paged.ts`) and use it in every
tool that returns a list or a text. It is the same one Firecloud's own tools use:

```ts
export type PageRequest = { offset?: number; limit?: number };
export type PageInfo = {
  offset: number;
  count: number;
  total: number;
  remaining: number;
  nextOffset: number | null;
  unit: "items" | "characters";
  note: string;
};

// What an item costs once it reaches the agent: the answer is pretty-printed
// into an MCP text part, then serialized again, so quotes and line breaks
// are escaped twice. Budget against that, not the compact JSON.
export function relayedSize(value: unknown) {
  const pretty = JSON.stringify(value, null, 2).replace(/\n/g, "\n    ");
  return JSON.stringify(JSON.stringify(pretty)).length;
}

// The tool-result budget: read it from the binding's maxToolResultChars.
export function pageList<T>(
  all: readonly T[],
  request: PageRequest,
  options: { defaultLimit: number; maxChars?: number; noun?: string },
): { items: T[]; page: PageInfo } {
  const total = all.length;
  const offset = Math.min(request.offset ?? 0, total);
  let items = all.slice(
    offset,
    offset + (request.limit ?? options.defaultLimit),
  );
  if (options.maxChars !== undefined) {
    let used = 1_000,
      fit = 0;
    for (const item of items) {
      used += relayedSize(item) + 8;
      if (fit > 0 && used > options.maxChars) break;
      fit += 1;
    }
    items = items.slice(0, fit);
  }
  const end = offset + items.length;
  const noun = options.noun ?? "items";
  const note =
    total === 0
      ? `No ${noun}.`
      : end < total
        ? `${noun} ${offset + 1}–${end} of ${total}; ${total - end} left — call again with offset ${end} for the next part.`
        : `${noun} ${offset + 1}–${end} of ${total}; nothing left.`;
  return {
    items,
    page: {
      offset,
      count: items.length,
      total,
      remaining: total - end,
      nextOffset: end < total ? end : null,
      unit: "items",
      note,
    },
  };
}
```

Texts page the same way, counted in characters and stopping at a line end; see
`app/lib/paged-results.shared.ts` in Firecloud for `pageText`. Give each paged tool
`offset` and `limit` input fields and tell the agent in the tool description:
"Results are paged: never conclude something is missing while `page.remaining` is above
zero." Ranked search has no total: fetch one more than asked and say "more may match; ask from
offset N" instead of promising a count (`pageRanked` in the same file). The same rule
covers anything an agent is given, not only tool results: a list put into its
instructions becomes a short count there plus a paged tool for the rest. Point the agent
at an index it can page (all page titles, all proposals) rather
than pasting the first N into its instructions.

Also return the smallest complete unit: trim long text fields for the model and keep the
full text wherever the App will need it later, such as for a citation a reader opens.

Raising `maxToolResultChars` is the right move for an app whose tools genuinely return
documents. It is not free: a tool result is re-sent with the transcript on every later
call in the same turn, so a large result is paid for more than once.

Server proxy route shape:

```ts
import { buildManagedServiceHeaders } from "./managed-service-headers";

export async function handleRuntimeAgentProxy(request: Request, env: Env) {
  const url = new URL(request.url);
  // Browser connects to same-origin /_firecloud/agents/APP_AGENT/{instance}.
  // The runtime service also accepts this path and rewrites it to its internal
  // /agents/runtime-think-agent/{scoped-instance} Durable Object route.
  const upstream = new URL(
    url.pathname + url.search,
    "https://runtime-agent.local",
  );
  const headers = buildManagedServiceHeaders(request);
  const contentType = request.headers.get("Content-Type");
  if (contentType) headers.set("Content-Type", contentType);
  headers.set("X-Firecloud-Agent-Config", env.APP_AGENT_CONFIG);

  return env.APP_AGENT.fetch(
    new Request(upstream, {
      body: request.body,
      headers,
      method: request.method,
      redirect: request.redirect,
    }),
  );
}
```

For the common managed `think_agent` case where every tool runs on the server,
load `cloudflare-platform-runtime-agent-light-client` and use its generated-App
source. Use its RuntimeConversations picker by default for signed-in people.
Keep the standalone hooks for an App-owned list or a fixed conversation.
That path needs only `agents`, React, and React DOM, and avoids shipping
the browser-side AI SDK family.

Use the full `useAgentChat` dependency set below only when the browser executes
tools, returns client tool results, or presents tool approval controls:

```json
{
  "dependencies": {
    "react": "^19.2.8",
    "react-dom": "^19.2.8",
    "agents": "0.34.1",
    "@cloudflare/ai-chat": "0.12.3",
    "@ai-sdk/react": "4.0.101",
    "ai": "7.0.98",
    "chat": "4.40.0",
    "zod": "4.6.6"
  },
  "devDependencies": {
    "@types/react": "^19.2.18",
    "@types/react-dom": "^19.2.5",
    "@cloudflare/workers-types": "^5.20260902.1",
    "typescript": "^6.0.3"
  }
}
```

Do not import `@cloudflare/ai-chat/react` with only `@cloudflare/ai-chat@latest`.
It publishes the AI SDK family as peers; missing or mixed peer versions can
produce browser errors such as an unresolved `"ai"` module or build errors such
as missing `lazyValidator` exports.

Client-side React hooks:

```tsx
import { useAgent } from "agents/react";
import { useAgentChat } from "@cloudflare/ai-chat/react";

export function AssistantChat({ authenticated }: { authenticated: boolean }) {
  if (!authenticated) return null;
  return <AssistantChatConnection />;
}

function AssistantChatConnection() {
  const agent = useAgent({
    agent: "RuntimeThinkAgent",
    name: "default",
    basePath: "_firecloud/agents/APP_AGENT/default",
  });

  const {
    messages,
    sendMessage,
    error,
    isStreaming,
    isServerStreaming,
    isRecovering,
  } = useAgentChat({ agent, throttle: 100 });
  const reconnecting = isRecovering;

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        const input = event.currentTarget.elements.namedItem(
          "message",
        ) as HTMLInputElement;
        sendMessage({ text: input.value });
        input.value = "";
      }}
    >
      {messages.map((message) => (
        <article key={message.id}>{/* render message parts */}</article>
      ))}
      {isServerStreaming ? <p>Agent is working…</p> : null}
      {reconnecting ? (
        <p role="status">The connection dropped. Reconnecting…</p>
      ) : error ? (
        <p role="alert">The assistant couldn't finish that response.</p>
      ) : null}
      <input name="message" disabled={isStreaming} />
      <button disabled={isStreaming}>Send</button>
    </form>
  );
}
```

Rules:

- `think_agent` is chat-native. Use `useAgent` with Firecloud's lightweight client for server-owned tools, or the full `useAgentChat` hook for browser tools/approvals. Do not create `/api/chat` REST wrappers.
- `throttle` is the stable `useAgentChat` option for batching streamed React updates. Use `throttle: 100` as a sensible UI default; do not use the deprecated `experimental_throttle` name.
- When the connection drops in the middle of a reply, use `isRecovering` to show reconnecting. The agent keeps working, and the hook resumes the reply on the next connection. Keep the partial reply on screen; do not resend or regenerate the message or classify it by matching English error text.
- Browser code connects only to the generated app's same-origin proxy path, never directly to the platform service binding.
- Mount the component that calls `useAgent` only after `GET /_firecloud/auth/session` confirms an authenticated generated-app user, unless the builder pays for the assistant's use (`get_who_pays`): then mount it for everyone. A signed-out socket to an assistant people pay for returns 401 and should be avoided by gating the hook, not suppressed after it connects.
- The Worker proxy must inject signed generated-app runtime actor headers and `X-Firecloud-Agent-Config`.
- MCP credentials/tokens, model credentials, tool discovery, billing, and model selection stay in the platform runtime-agent service.

- Managed AI calls made by signed account-agent/tool contexts are billed to Firecloud account credits. Generated-app calls are paid as the assistant's use says: by the person, from their runtime credit balance, or by the App's builder up to the use's monthly limit.

- Use this for MCP-backed assistants, multi-step tool use, comparison/summarization, and domain workflows.

### Platform AI tools with creator-owned results

Use Platform MCP AI execution tools for runtime-agent media generation. Generated-app users retain their signed identity: generation is paid by whoever pays for the use, and they can retrieve their own results through `AI_PROXY`. Owner/admin and builder tool calls use Firecloud account credits. Ordinary generated-app server routes can call `AI_PROXY` directly with the same signed actor headers.

Manifest pattern:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "agentName": "creative-assistant",
  "mcpConnections": ["platform"],
  "mcpConnectionScopes": {
    "platform": ["platform:ai:execute"]
  }
}
```

Agent flow:

```txt
platform_list_ai_capabilities
→ platform_list_ai_models with taskType=text-to-image, taskType=music-generation, taskType=text-to-speech, or taskType=text-to-video and runnableOnly=true
→ platform_generate_ai_image, platform_generate_ai_music, platform_generate_ai_speech, or platform_generate_ai_video with an explicit returned model id or slug
→ paste the returned managed AI result markdown exactly to render it in chat
```

`platform_generate_ai_image`, `platform_generate_ai_music`, `platform_generate_ai_speech`, and `platform_generate_ai_video` preserve the verified caller through generation and job lookups. App users may receive `insufficient_runtime_credits`, `use_paused` or `daily_share_used`; account tools may receive `insufficient_account_credits`.

Platform-issued test users retain their test role and spend through the organization test allowance. Tool arguments and `platform:ai:execute` cannot select a payer or elevate a caller. Proxy `/v1/results/:id` through an app route with the creator's signed actor headers; do not expose or borrow account authority to read a result.

For every direct media call, use the selected runnable model entry's
`invocation.inputSchema`. That schema is generated from the active adapter's
runtime type and includes its valid conditional branches, required controls,
limits, and structured-field descriptions. Put music arguments matching that
schema in `platform_generate_ai_music.input`. Do not reuse fields from a
different model, invent unavailable controls, or infer structured values from
prompt prose. The Platform MCP music tool is independent of Flow node types, so
the absence of an `ai_music` Flow node does not make direct music generation
unavailable.

In the Firecloud builder agent chat, generated image outputs render inline and generated audio/video outputs render in players. If you need to mention the media in your final message, paste the returned `markdown` exactly. Audio and video use media markdown such as `![result.mp3](/o/org/managed-ai-results/id)` and `![result.mp4](/apps/name/managed-ai-results/id)`, not raw HTML or a fenced code block. If the media should become a workspace file, use `save_managed_ai_result_to_workspace` with the returned result id or `/v1/results/...` URL.

Prefer cheap or free runnable media models unless the user asks for higher quality. If the user asked for cheap/free or did not specify quality, choose the model yourself from the returned list; do not ask which model to use. If one selected media model fails with a transient 5xx/provider error, retry a different cheap/free runnable model for the same task before giving up and report failed attempts if the final result still fails.

When the user asks to see generated media in the conversation, paste the managed result `markdown` returned by the generation/save tool exactly. Do not write raw HTML video tags, do not wrap media markdown in a code fence, and do not put workspace paths such as `/downloads/image.png` in markdown image tags; those paths identify workspace files, not public browser URLs. Use `read_image_attachment` only when the active model needs to inspect image bytes.

## Asking the person mid-turn, and gating what cannot be undone

A managed `think_agent` normally runs every tool on the platform while the person
watches. Two binding fields change that, and they are not interchangeable:

- `clientTools` — tools the **browser** answers instead of the runtime. Each is
  registered with nothing to execute, so the model's call suspends the turn: the
  call streams out, the App supplies a result, and the turn resumes carrying it.
  This is the only way to get the person's own words into the middle of a turn.
- `approvalTools` — names of server tools the person must approve **before** they
  run. The flag changes nothing about what the tool does or what it returns; it
  only decides whether the person is asked first.

Manifest:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "agentName": "coach",
  "models": ["openai/gpt-5.4-mini"],
  "instructions": "Ask before you assume. Publish only when the person says so.",
  "capabilities": ["child_app_creator"],
  "clientTools": [
    {
      "name": "ask",
      "description": "Ask the person one question and wait for their answer. Offer choices as a shortcut; a written answer is always allowed.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "question": { "type": "string" },
          "choices": { "type": "array", "items": { "type": "string" } }
        },
        "required": ["question"]
      }
    }
  ],
  "approvalTools": ["platform_publish_child_app"]
}
```

Choose by what the answer has to carry. A choice, a name, a sentence — anything
the turn then works with — is a `clientTool`, because an approval carries yes or
no and nothing else. Permission for something that cannot be taken back —
publishing, sending, spending, deleting — is an `approvalTool`.

**Do not gate ordinary writes into the App's own workspace.** Nothing is at stake
in a sandbox the person already owns, and a confirm prompt on every file write
only teaches people to click through prompts, which is exactly the habit that
makes the publish gate worth having. Offer undo instead.

Client wiring, with the full `useAgentChat` hook:

```tsx
const { messages, sendMessage, addToolOutput, addToolApprovalResponse } =
  useAgentChat({
    agent,
    throttle: 100,
    onToolCall({ toolCall }) {
      if (toolCall.toolName !== "ask") return;
      // Show the question. The turn stays suspended until addToolOutput runs,
      // so there is no deadline and no need to answer in the same tick.
      setPending({ id: toolCall.toolCallId, ...toolCall.input });
    },
  });

// when the person answers
addToolOutput({ toolCallId: pending.id, output: { answer } });

// when a message part arrives with state "approval-requested"
addToolApprovalResponse({ id: part.approval.id, approved });
```

Rules:

- Both fields are chat-only. A Flow node runs without a person, so a client tool
  there would hang forever and an approval would never arrive; the stateless Flow
  path assembles neither.
- A client tool may not take one of the tool names the managed runtime already
  hands every agent — `read`, `write`, `edit`, `list`, `find`, `grep`, `delete`,
  `bash`. Manifest validation refuses the binding and names the collision.
- Do not list one name in both arrays. A client tool is already answered by the
  person, so there is nothing left to approve.
- If a client tool's name collides with an MCP or skill tool, the working tool
  keeps the name and the client tool is dropped. Losing a question is
  recoverable; silently replacing a tool the agent depends on is not.
- `inputSchema` is a JSON Schema object handed to the model as written. Leave it
  out and the tool takes no arguments.
- Both fields count against the 5,120-byte agent-configuration budget. Keep each
  description to one sentence that says _when_ to call the tool.
- These need the full `useAgentChat` client and its dependency set. The
  lightweight Runtime Agent client cannot answer a tool call or present an
  approval; see `cloudflare-platform-runtime-agent-light-client`.
- Use `needsApproval` through `approvalTools`, not the deprecated
  `toolsRequiringConfirmation` client option.

### Client tools that go on after the person closes the page

Some client tools need the App's page but not the person: they read or change
what the page shows, or draw on a WebGL canvas and return the picture. Mark each
such tool `"headless": true`:

```json
"clientTools": [
  {
    "name": "render_snapshot",
    "description": "Render the current scene and return it as a PNG.",
    "headless": true
  }
]
```

Then, when the person closes the page while a reply waits only on marked tools,
Firecloud opens the App in a browser of its own, signed in as the same person,
and the reply runs to its end. What the App must do:

- Open the conversation named by the `firecloud_conversation` query parameter
  when it is there: the same `{instance}` the page connects to in
  `/_firecloud/agents/APP_AGENT/{instance}`. A page that opens another
  conversation answers nothing, and the reply stops after 90 seconds.
- Answer marked calls in `onToolCall` without waiting for a click: nobody is
  looking at that page. Rebuild what the tool needs, such as the scene, from the
  conversation or the App's server. That page starts fresh, without what the
  person's page held in memory.

What Firecloud does:

- That page may only answer calls to marked tools. It cannot send a message,
  approve, cancel or clear, and it reaches nothing else of the App's agent.
- A call to an unmarked tool, or an approval, waits for the person as before.
- When the person opens the page again, they see the reply so far, and their
  page takes over. Each call is answered once, by whichever page answers first.
- Browser time is charged to the person at the browser rate, about 0.4 credits a minute,
  held 10 minutes ahead. One such page lasts at most 30 minutes.
- When the reply cannot go on (no credits left, the page did not open or did not
  answer within 5 minutes, or the time ran out), the waiting calls end with the
  reason and the reply says it, so the person reads why when they come back.
- It works in a private preview and in a published App, at its own address on
  Firecloud. It does not run on a local development server.

## Searching the App's own libraries

An assistant can search the App's own libraries. Name each `knowledge_index`
binding in the assistant's binding:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "libraries": ["KNOWLEDGE"]
}
```

Each library becomes a tool named `search_<library>`, such as `search_knowledge`.
The App writes no route for it. To let the assistant list and read submitted
text too, select `library:read_knowledge` alongside `library:search_knowledge`
in `chatTools`. Include `library:list_libraries` to discover available libraries.
Reading requires `inspect` and `query`. See the bounded reads and literal
search examples in `managed-services/knowledge-index.md`.

- **What it returns.** The passages that match best, each with its document's
  name, its text and its score. The search shows in the stored conversation like
  any other tool call.
- **How many.** Up to the library's `maxResults`. The model may ask for fewer with
  the tool's `limit`.
- **As whom.** The App, with the library's own search mode. Everyone who chats
  searches the whole library. When a search must narrow by person, group or
  metadata, write that tool yourself (`managed-services/knowledge-index.md`).
- **Adding a library.** Only a build adds one. It seals the library for this App
  and puts that in `APP_AGENT_CONFIG`, so editing the settings can drop a library
  but can't add one. Each library takes about 1,100 bytes of the 5,120-byte budget.
- **What it can't name.** A library kept per group, because a conversation
  doesn't say which group it is for, and one whose `grants` leave out `query`.
  The build says so.
- **Your own servers.** It works the same way from runtime 1.109.0. A package
  that names libraries asks for that runtime.

## Using a service with the account of whoever is chatting

An assistant can use a service the person connected. Call `find_connectors` for
the service's id and calls, and name it in the binding:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "connectors": ["slack"]
}
```

Each of the service's calls becomes a tool named `<service>_<call>`, such as
`slack_post_message`.

- **Whose account.** Always the person chatting, never the App's owner. Each call
  asks Firecloud again as that person, so someone who disconnects or is removed
  stops the next one. A visitor who isn't signed in doesn't get these tools.
- **Someone who hasn't connected.** The tool answers with a link to connect their
  own account. Tell the assistant in its instructions to repeat links whole.
- **Changing something.** A call that changes something asks the person first, so
  the App's chat must show approvals (`addToolApprovalResponse`, above). A call that
  only reads runs without asking.
- **Adding a service.** Only a build adds one. It seals the service for this App and
  puts that in `APP_AGENT_CONFIG`, so editing the settings can drop a service but
  can't add one. Each service takes about 450 bytes of the 5,120-byte budget.
- **Your own servers.** It works the same way, for a service the App itself names
  as a `connector` binding or the build adds one for: the assistant calls the service
  with the account the person connected on that server.
- **A service that isn't on the list.** Name it as a `connector` binding with its
  `service`, as `references/connectors.md` shows, and list that binding's `connector`
  here. Its tools are named after that `connector`.

## Helpers: tasks handed to another AI

An assistant can hand a task to a helper: another AI with its own instructions,
model and thinking. A helper works in a conversation of its own and hands back
only its answer, so reading fifty passages or checking a draft on a cheaper model
doesn't fill the assistant's conversation.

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
  `{ "task": "..." }`. The task holds everything the helper needs: the helper sees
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

## Long runs: AI work that takes as long as it needs

An AI step (`/v1/think-step`) is one request with a time limit. A run is not:
it keeps going after the request that started it, after the person closes the
App, and across a server restart or a Firecloud deploy. Firecloud drives it to
the end; the App starts it, reads how it is going, can stop it, and reads its
result. Use a run for work that would otherwise be cut into many steps, such as
reading a whole document and writing what it says.

Start a run through the `think_agent` binding:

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
- **`helpers`** and **`maxConcurrentHelpers`** as in the binding (see Helpers),
  with `instructions` written out; they replace the binding's helpers for this
  run. A helper's `tools` may name the run's workspace tools, so
  `["workspace_read", "workspace_list", "workspace_search"]` gives a reader the
  files and nothing else.
- **`appTools`** narrows the App's own tools (its `mcpServer`) for this run.
  They are called as the person who started the run. When one refuses, the run
  reads the refusal and its reason, and carries on from there: this is how the
  App keeps its rules during a run. Tools that ask the person first, or that
  the browser answers, are left out: nobody is there to answer.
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

Who started the run and who pays are taken once, from the request that starts
it: the person signed in, or the App itself when the call carries no person, or
the person of an `X-Firecloud-Actor-Handle`. The run keeps going after that
person leaves and is charged to them. A run the App starts with no person is
charged to the builder: set who pays for this binding to the builder first
(`set_who_pays`, or App settings). While the people who use the App pay for
it, such a run fails at its first turn and says so.

Read how it is going, and its result, by its id. Stop it the same way. Any call
of the same App may do both, with or without a person:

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

- `limit`: the spending limit was reached, or the run used its last step and
  said something is left; `result.text` holds what the run said last.
- Stopping stops the run's helpers too, and nothing more is charged.
- An unknown id answers 404.
- On an own server runs work the same way (runtime 1.94.0 or later), without
  credits: `credits` is null and `spendingLimit` is ignored.

## Code Mode: several tool calls and the arithmetic between them in one turn

By default the assistant calls one tool per step and reasons about the answers in
prose, which is slow for a question that needs three lookups and a sum, and unreliable
for the sum. `codeMode: true` on the binding gives the assistant one more tool,
`execute`, that runs a short JavaScript program in a sandbox. Inside the program every
MCP tool of the binding is an async function under `tools.*`, so the lookups, the loop
and the arithmetic happen in one place and one model turn.

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "agentName": "ledger-assistant",
  "models": ["openai/gpt-5.4-mini"],
  "instructions": "Answer from the ledger. Show the numbers you used.",
  "mcpServers": [{ "name": "ledger", "url": "https://ledger.example/mcp" }],
  "codeMode": true,
  "codeOnlyTools": ["ledger_list_entries"]
}
```

With that binding, "how much did we spend on travel in March and April?" becomes one
program the assistant writes and runs:

```js
async () => {
  const months = ["2026-03", "2026-04"];
  let total = 0;
  for (const month of months) {
    const page = await tools.ledger_list_entries({ month, category: "travel" });
    for (const entry of page.result.entries) total += entry.amount;
  }
  return { months, total };
};
```

What the option does and does not change:

- **Off by default.** An app that does not set `codeMode` gets exactly what it gets today.
- **Mixed mode.** Every tool stays callable directly. `codeOnlyTools` lists the ones the
  assistant may reach only from inside a program; use it for a tool it would otherwise
  call one row at a time. Names are the ones the assistant sees, server prefix included.
- **Same tools, same rules.** A call from a program uses the same authorization,
  billing, dependency-failure guard and `approvalTools` gate as a direct call. A
  gated tool pauses the program until the person approves.
- **Reduce before returning.** Program calls return `{ server, tool, result }` with
  complete structured input up to 512,000 characters. Larger input fails explicitly;
  request fewer items or smaller fields. The smaller `maxToolResultChars` budget
  applies to direct model-visible calls, not to input a program has yet to reduce.
  An MCP `result` may hold `structuredContent` or JSON in its text `content` parts;
  unwrap that before reading fields such as `models`. Return only the fields the
  answer needs.
- **Sandboxed.** The program has no network of its own and no filesystem; `tools.*` is its
  only way out. One program may run for two minutes. Its returned value is cut past a
  fixed size, so the assistant is told to summarise inside the program.

- **Billed like everything else.** Each distinct program the assistant runs creates one
  Dynamic Worker, charged once per day to whoever pays for the conversation: the person,
  from their runtime credits, the App's builder for an assistant whose use they pay
  for, and the org's account for an owner-billed actor. Model calls are charged as
  before.

- **Chat only.** A Flow node runs on the stateless path, which has no Durable Object to
  keep a paused program in, so that path never assembles the `execute` tool.
- **Counts toward the 5,120-byte configuration budget**, like every other key.

### What a turn cost, told to the browser

Every chat turn ends with one extra chunk on the same stream the answer arrives
on, placed just before the turn's `finish` chunk and before `done`:

```json
{
  "type": "message-metadata",
  "messageMetadata": {
    "usage": {
      "model": "openai/gpt-5.5",
      "inputTokens": 1830,
      "outputTokens": 412,
      "credits": 3,
      "calls": [
        {
          "model": "openai/gpt-5.5",
          "reasoning": "low",
          "inputTokens": 820,
          "outputTokens": 96,
          "reasoningTokens": 40,
          "cachedInputTokens": 0,
          "durationMs": 2140,
          "cost": { "amount": 1, "unit": "credits" }
        },
        {
          "model": "openai/gpt-5.5",
          "reasoning": "low",
          "inputTokens": 1010,
          "outputTokens": 316,
          "reasoningTokens": 112,
          "cachedInputTokens": 768,
          "durationMs": 4380,
          "cost": { "amount": 2, "unit": "credits" }
        }
      ]
    },
    "durationMs": 7210,
    "endReason": "finished"
  }
}
```

- `inputTokens` and `outputTokens` add up every step of the turn, tool rounds
  included. `model` is the model the turn actually ran on.
- `credits` is the figure the turn's billing row records, credit ceiling
  included. Show it as it is; an app must never estimate it.
- `calls` lists each model call of the turn in order: every tool round, and a
  summary written to shorten a long conversation. Each has:
  - `model`: the route the call went to.
  - `reasoning`: the thinking level the call was sent with, after the route's
    levels were applied to what the App asked for: `"none"` to `"max"`, `"on"`,
    `"default"` when the provider's own default was left in place, or null when
    the model does not think, or no level was sent to a model whose levels are
    unknown.
  - `inputTokens`, `outputTokens`, `reasoningTokens` and `cachedInputTokens`:
    what the provider reported. Input includes cached tokens; output includes
    reasoning tokens.
  - `durationMs`: how long the call took.
  - `cost`: `{ "amount", "unit" }`. On fire.cloud the unit is `"credits"`, what
    the call was charged. On your own servers it is `"USD"`, worked out from the
    price set for the model on the server's Models screen, as its Usage screen
    works it out. `cost` is null when the model has no price, or the provider
    reported no tokens; show it as unknown, never as zero.
- `durationMs` beside `usage` is how long the whole turn took, from its start to
  the end of its answer.
- Your own servers send `calls` from runtime 1.109.0 on, and never `credits`.
- `endReason` says why the turn ended:
  - `"finished"`: the assistant stopped on its own, or paused for the person.
  - `"step_limit"`: the step limit took its tools away for the last step, and
    the assistant said in that step that something is left. Its answer says
    what it didn't get to. An answer that completes the work in that last step,
    or says neither, has `"finished"`; so has one that stops by itself in the
    wrap-up step before it.
  - `"time_limit"`: the same for the time limit, or the server ended the turn.
  - `"length"`: the output ceiling cut the reply; it is incomplete, so offer to
    continue it rather than showing it as done.
  - `"error"`: the turn failed; `metadata.failure` has its safe code and next action.
  - `"interrupted"`: the connection ended without a confirmed terminal result.
  - `"cancelled"`: the person stopped the turn; keep its partial work.

  A limit is the App's to explain, for example "Stopped after 5 minutes." with a
  way to keep going.

- The full `useAgentChat` hook and Firecloud's lightweight Runtime Agent client
  both merge it into `message.metadata` on the assistant message
  (`metadata.usage`, `metadata.endReason`). Stored messages keep the same
  metadata, so a reopened conversation shows the cost and the reason again.
- A turn that reserved nothing (no credits in play) may carry no usage line.
  Leave the cost out then; `endReason` is still there.

Failures retain `{ code, message, status, retryable, nextAction, resumesAt? }`
in `metadata.failure`. The lightweight client also exposes those fields on
`error`. Full SDK Apps read the message metadata, including after reconnect;
RPC/terminal error strings contain a safe JSON envelope that the generated
`readRuntimeAgentFailure` helper can decode. Never match prose or show raw
provider errors. `runtime_call_unaffordable` means this request does not fit,
while smaller requests may still run. It includes `reason: use_monthly_limit |
payer_balance`, `requiredCredits`, `availableCredits` and optional `resumesAt`.
Offer a smaller request for `reduce_request`, sign-in for `sign_in`, waiting for
`wait_for_reset`, or the indicated credit/model/connection action. Preserve
`use_paused`, `daily_share_used` and existing insufficiency codes. A retryable
failure does not authorize an automatic paid retry or higher spending limits.
Read failure metadata only when the terminal reason is `error` or `interrupted`.

## Pattern B — App-local Agents SDK agent + React hooks

Use this when the generated app should own a realtime/stateful agent instance directly, for example a room assistant, tutor, game master, or app-specific durable chat agent.

Server-side concepts:

- Define an Agents SDK `Agent` / `AIChatAgent` class.
- Route agent traffic through the Agents SDK router.
- Store durable state in the agent rather than module globals.
- Use tool definitions on the agent/server side, not in browser code.

### Scheduling and durable recovery

Use the stable Agent methods `schedule()`, `scheduleEvery()`,
`getScheduleById()`, `listSchedules()`, and `cancelSchedule()`. Do not construct
the experimental `Scheduler` or `Lifecycle` primitives in generated Apps.
`scheduleEvery()` is idempotent for the same callback, interval, and payload,
and cron `schedule()` calls are idempotent by default. A delayed or Date-based
schedule created from `onStart()` must pass `{ idempotent: true }` so each
Durable Object wake does not add another row:

```ts
export class ReminderAgent extends Agent<Env> {
  async onStart() {
    await this.scheduleEvery(300, "refresh");
    await this.schedule(
      3600,
      "remind",
      { kind: "hourly" },
      { idempotent: true },
    );
  }

  async refresh() {}
  async remind(_payload: { kind: string }) {}
}
```

Every `AIChatAgent` and `Think` turn already has durable recovery. Configure
`chatRecovery` as a class field when its retry/work budgets need tuning. If a
retry could repeat an external side effect or ignore a persisted cancellation,
record the idempotency/completion/cancellation state durably and return
`{ continue: false }` from `onChatRecovery()` when it is unsafe to continue.
Settled tool results remain persisted even when an unsettled remainder is not.

### App-local voice timing

Only add app-local voice when the requested product actually needs a realtime
voice session. Use the accepted peer family: `@cloudflare/voice@0.5.0`,
`agents@0.34.1`, `partysocket@1.3.0`, and React `^19.2.8`. Both
`useVoiceAgent()` and `useVoiceInput()` expose the latest terminal
`VoiceTurnMetrics` as `turnMetrics`; the vanilla client emits the same value as
the `turnmetrics` event. Treat `turnId`, `source`, and `outcome` as dimensions,
not durations. Optional timing fields overlap and are omitted when a pipeline
stage was never reached, so do not add them together or replace absence with
zero.

Client-side React hooks are the same shape: `useAgent` creates the connection and `useAgentChat` drives the chat UI. Use `isStreaming` for send-button/loading state because it covers both user-initiated and server-initiated streams. Use `isServerStreaming` only when the UI needs to distinguish background/server-triggered work.

Do not build your own WebSocket connection, reconnect logic, message protocol, or streaming state if `useAgent` + `useAgentChat` fits.

## Pattern C — Managed AI service only

Use `AI_PROXY` for simple prompt/response features that do not need tool use, agent state, scheduling, MCP, or realtime agent sessions.

```json
{ "type": "ai_service", "name": "AI_PROXY" }
```

Use `POST /v1/text` from server routes and forward runtime actor headers. Do not use raw `env.AI` in generated apps.

## Choosing between `think_agent` and app-local Agents SDK

Prefer `think_agent` when:

- the app needs an AI assistant with Firecloud-managed MCP tools;
- the platform should own OAuth/token storage, tool discovery, billing, and model/model-provider credentials;
- the app should stay thin and simple.

Prefer app-local Agents SDK when:

- the app needs app-owned Durable Object state or custom agent classes;
- the app owns the agent's lifecycle and storage model;
- tool credentials are app-owned rather than platform-owned.

These can coexist: an app-local Agent can call a platform-managed service binding for expensive/model/MCP work, but keep that composition server-side.

## Child-app creator assistants

If a platform user asks for an app that lets its end users create mini-apps, private app previews, client portals, landing pages, intake forms, generated dashboards, workflow apps, or similar child apps, use the built-in Platform MCP child-app capability.

Correct architecture:

```txt
parent app React UI
→ useAgent / useAgentChat
→ think_agent binding
→ platform MCP connection
→ platform_create_child_app_draft
→ platform_write_child_app_file
→ platform_run_child_app_typecheck
→ platform_preview_child_app
→ platform_run_child_app_smoke_test
→ assistant returns real child preview URL
→ (only when the end user asks) platform_publish_child_app
→ platform_get_child_app_publication_status → public URL
```

`platform_create_child_app_draft` accepts `fromPublishedAppId` to start a child app from a published app's source (a template from the parent's own catalogue or the Library) instead of a blank draft. Publishing puts the child app at `https://<parent>-<slug>.<hosted app domain>`, under the parent app's name; it requires the `platform:child_apps:publish` scope and the end user's explicit ask.

Manifest shortcut:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "agentName": "mini-app-creator",
  "capabilities": ["child_app_creator"],
  "instructions": "Help end users create private child app previews. Use the Platform MCP child-app tools; do not publish anything publicly."
}
```

`capabilities: ["child_app_creator"]` expands to the `platform` MCP connection and least-privilege child-app scopes, including `platform:child_apps:publish`. If writing explicit scopes instead, include only the needed `platform:child_apps:*` scopes, and leave `publish` out when the parent should only ever make private previews.

For a media-library picker, parent server code can inspect and attach the maker's
child source Assets without a model turn through `POST /v1/child-app-assets` on
the same `think_agent` binding. Forward the signed actor with
`managedServiceHeaders`; use the `list`, `create_upload`, `get_upload`,
`commit_upload` and `attach` actions. Bytes travel by raw PUT to the returned
`uploadPath`, never JSON. The `assets-and-media` skill describes the exact
fields, deployed asset scopes, recovery and creation-versus-attachment provenance.

Do **not** implement app creation by:

- using `AI_PROXY` to generate code and serving a fake preview from the parent app's own R2/KV routes;
- writing custom `/api/create-app` deployment routes;
- defining app-owned MCP tools that pretend to create/publish Firecloud apps;
- asking the end user for MCP/scopes/manifest details.

The generated parent app should stay thin: chat UI + runtime-agent proxy + clear display of progress and returned preview links. Firecloud owns child draft storage, preview artifact deployment, build validation, and smoke testing.

### The same parent app on an own server

A parent app taken to an own server keeps this assistant unchanged: the same `think_agent` binding, the same `platform_*` child-app tool names and inputs, and `approvalTools` pauses a call in chat for the person's yes as it does here. Do not write a second version of the parent for a server. What is different there:

- **An admin allows it first.** In the server's console the parent app shows "This server's tools", a switch that is off at the start; until an admin turns it on, each child-app tool answers that an admin of the server can allow it. Who can build, and how many apps each may own, is set per person or group under People (Limits), with one line for everyone else. A person who is not allowed, or who owns as many apps as they can, gets that as the tool's answer in a sentence. The server also needs the App builder add-on and a running license with the build mark; the tool's answer says which one is missing.
- **The child belongs to the person who asked.** Publishing installs the child on the same server as an ordinary app named `<parent>-<slug>`. The person who asked opens it straight away with the account they have, as its administrator, and owns it. Nobody else does until that person shares it, under "Apps you made" at the address where people sign in to the server's apps (the publish answer names it), with people and groups already on the server, or an admin gives access. An admin sees it in the console with its parent and the person who made it. A parent reaches only the children it made, for the person who made them.
- **A child holds no more than its parent.** What a child's `firecloud.json` asks for beyond the parent's own child-app scopes is removed when it is checked and built, and the check and the preview name what was removed. A child that keeps `child_app_creator` makes nothing until an admin allows that child too.
- **Not there yet.** Each of these answers one plain sentence saying so and changes nothing, so the assistant can tell the person and go on: pictures and other binary files (the child Asset tools, and `contentEncoding: "base64"` in a write; a child there is made of text files, so write SVG, CSS and code), the child's own behavioural tests (`run_child_app_tests`; use the type check, the preview and the smoke test instead), `fromPublishedAppId`, and browser `actions` in a smoke test.
- **Model-free routes.** `/v1/child-app-publications`, `/v1/child-app-operations/status`, `/v1/child-app-previews/access`, `/v1/child-app-moves` and `/v1/child-app-assets` on the binding answer `501` there with `{ "error", "code" }`, where `error` is a sentence the parent page can show. A parent page that calls one should show that sentence and let the assistant do the work in chat.
- **The server has to know this assistant.** A package whose assistant has `child_app_creator` or `approvalTools` needs Firecloud runtime 1.82.0 or later. An older server refuses the package and says to update first.

### Check publishing room before building a child

Before substantial work on a new child that the maker wants published, call `get_child_app_publication_allowance` without `draftId`. For an edit to an existing child, pass that draft's id: replacing an existing publication does not require a new slot. The tool needs the parent's deployed `platform:child_apps:publish` grant. An external owner uses `get_app_child_publication_allowance` with `appHandle` naming the parent and the normal `platform:apps:build:read` scope. Both paths read the same parent quota.

The result includes `maxActivePublishedApps`, `currentUsage`, `remaining`, `targetAlreadyPublished` and `canPublish`. A null limit or remaining value means unlimited. If `canPublish` is false, explain that the parent has no publishing room before spending on the build. Failed or unavailable reads are not permission to assume unlimited capacity.

Child publication currently uses the **parent organization's allowance**, not the maker's own quota. This check does not transfer billing or add a publication charge; model and paid-tool costs remain separate. Reads neither reserve a slot nor publish anything. Another publication can consume capacity after the read, so publication always checks the policy again.

### Let the maker play a private child preview

Use a model-free server action through the existing `think_agent` binding: `POST /v1/child-app-previews/access` with `{ draftId, expectedArtifactId }`, forwarding the current request via `managedServiceHeaders`. It requires a live maker app session and the deployed `platform:child_apps:read` grant. The result contains `previewUrl`, `artifactId`, `expiresAt` and separate `frame`/`open` handoffs: `{ url, method: "POST", fields: { ticket } }`. Submit the frame handoff as a form from the parent page targeting a named iframe; submit the open handoff to a new tab. Never put tickets in URLs or pass signed actor headers to browser code. Allow that child origin in the parent's framing/form CSP and keep game requests on the real child origin.

Each handoff is single-use and expires in two minutes. Private preview access lasts fifteen minutes and is checked against the maker session and selected deployed builds on requests. Request a fresh handoff when the preview changes or access expires. Keep an explicit Open preview action available if a browser restricts embedded cookies. Each handoff uses a fresh private host that dispatches the real child runtime, so an old service worker on a previous preview origin cannot intercept it. Private previews do not install service workers. Local preview progress is separate on each fresh host; published game storage is unchanged. This operation only opens a preview; it never publishes or starts an AI turn.

### Let the maker choose when to publish

For an editor with a Publish button, keep the deployed `platform:child_apps:publish` scope and omit `publish_child_app` from the assistant's `allowedTools`. Build completion should return a preview and wait for the maker. The app's server forwards two bounded actions through its `think_agent` binding to `POST /v1/child-app-publications`, using `managedServiceHeaders(request, { "Content-Type": "application/json" })` to forward the current signed actor on the server:

- `{ action: "preview", draftId }` reads the maker-owned draft and current `preview.artifactId`, `preview.ready` and public `publication`. It does not publish or grant access to a private preview.
- `{ action: "publish", draftId, expectedArtifactId, idempotencyKey }` publishes the exact selected preview after an explicit maker action. Save the attempt/key before sending. Reject a stale preview (409) by asking the maker to build and review the new version. Never silently select a newer artifact.

Save `operation.operationId` from the publication receipt and poll the read-only route below. A lost response retries the exact same attempt/key and recovers the same operation even if editing has continued. It does not restart a failed publication. Current maker ownership, parent grant and the publication plan remain platform-owned checks; browser-supplied actor, org, grant or arbitrary tool fields are not accepted. Neither action starts a model or music generation. Reconnecting, replaying chat and reading status must never trigger a new Publish action.

### Let the maker take a child App to their own Firecloud account

A maker can take a child App they built here to their own Firecloud account, where it becomes an App of their own: they keep building it in Firecloud's chat and publish it on their own plan. For a "Take it to your account" button, the app's server forwards two model-free actions through its `think_agent` binding to `POST /v1/child-app-moves`, with `managedServiceHeaders(request, { "Content-Type": "application/json" })`. It needs a signed-in maker and the deployed `platform:child_apps:read` grant.

- `{ action: "start", draftId }` answers `{ status: "ready", handoff: { url, method: "POST", fields: { ticket } }, expiresAt }`. Submit the handoff at once as a real top-level form from the maker's click, and allow that Firecloud origin in the app's `form-action` policy. Never fetch it or put the ticket in a URL. The ticket works once, for five minutes; asking again replaces it.
- `{ action: "status", draftId }` answers `{ status: "none" | "waiting" | "moved", movedAt? }`. It keeps answering `moved` after the child has left.

Firecloud's own page asks the maker to sign in or create an account and to agree; this app can neither agree for them nor choose the account. The account must use the email the maker uses in this app. When it finishes, the child's draft, files, assets and preview are gone from this app, and child tools no longer find it: read `status`, tell the maker it moved, and drop it from the app's lists. The app keeps no copy, so say so before the maker starts. Refusals carry `code`: `not_found` (404), `not_enabled` (403), `already_moved` (409) and `published_from_parent` (409: a child this app published must be unpublished here first).

### Read a saved child operation without a model turn

Persist the `draftId` and `operationId` returned when work starts. A generated app's server can read publication or test progress through its existing `think_agent` service binding:

```ts
const response = await env.APP_AGENT.fetch(
  "https://runtime-agent.internal/v1/child-app-operations/status",
  {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify({ kind: "publication", draftId, operationId }),
  },
);
if (!response.ok) throw new Error("Could not check this operation yet.");
const operation = await response.json();
```

Use `kind: "tests"` for a runtime builder's saved child-test operation. Forward signed actor headers from the current server request with the helper in `cloudflare-platform-managed-service-auth`; keep those headers out of the browser. This route accepts only status reads. It does not start a model turn, reserve credits or repeat work, and does not accept an agent config as permission. The parent deployment must grant `platform:child_apps:publish` or `platform:child_apps:run_tests`, respectively. Only the draft's maker under that parent can read it.

Keep pending operations pending after a bounded wait or a closed tab. On reconnect, read the same saved id. Publication is complete only at `status: "succeeded"`; check the resulting live app before displaying a working link. For tests, also inspect `result.ok`, assertions and cleanup evidence: a completed runner operation can contain failed tests. Missing results, failed status reads and interrupted operations are not success and must not automatically trigger another paid run.

An external owner diagnosing a runtime child-test operation can use direct Platform MCP `get_app_operation { appHandle: <parent>, childDraftId, operationId }`. That read checks parent ownership separately and can inspect saved results after runtime grants are removed. It neither impersonates the maker nor resumes work.

## MCP-specific guidance

- MCP tools are server-side tools. Never expose MCP credentials or OAuth tokens to the browser.
- If using `think_agent`, declare allowed MCP servers in the manifest and let the runtime-agent service expose tools to the model.
- To let a generated-app runtime agent inspect safe read-only Firecloud platform metadata, add `"platform"` to `mcpConnections` and request only the scopes it needs in `mcpConnectionScopes.platform`. Example: `"mcpConnections": ["platform"], "mcpConnectionScopes": { "platform": ["platform:apps:list", "platform:apps:read"] }`. The runtime service exposes granted tools such as `platform_list_apps`, `platform_get_app_summary`, `platform_list_app_mcp_servers`, and `platform_list_mcp_connections`. These metadata operations are read-only; they do not create, edit, publish or grant access. Separate capabilities must be explicitly configured for mutations.
- If using app-local Agents SDK, implement MCP use in the agent/server class, not in React components.
- Use the MCP connection requested by the owner and call its exact discovered tool name; connection names and tool prefixes depend on that server.

### Choosing a tool app during a runtime turn

For on-demand use of a published Firecloud tool app, opt the consumer into
`platform:mcp:runtime:discover` and `platform:mcp:runtime:call` on its `platform`
connection. If `allowedTools` is set, include
`platform_list_runtime_app_mcp_tools` and `platform_call_runtime_app_mcp_tool`.
Choose the provider's exact `published:` runtime ID from the app's registered
catalogue, inspect relevant schemas with `list_runtime_app_mcp_tools` (query and
cursor, at most 20 tools), then invoke `call_runtime_app_mcp_tool` with those
arguments. This works across output types; do not hardcode provider names or
require tool use for tasks that do not need it.

The provider owner must separately grant the exact consumer runtime its permitted
tools and required scopes. Preview and published consumers need distinct grants.
Registration, model instructions and connection scopes alone do not grant access;
runtimes cannot grant themselves permissions. Calls retain the signed-in maker,
source app and billing identity. Provider tool charges remain provider charges.
Keep returned asset/version references and provenance; do not inline media bytes.
On a timeout, inspect the provider's status or reuse its documented idempotency
key. Never automatically repeat a potentially completed mutation or publish a game
merely because an asset finished. Preview providers are not supported by this path.

### Tool-app calls from ordinary server actions

For a picker or other app action that does not need an AI turn, call
`POST /v1/app-mcp` through the app's `think_agent` service binding. Forward the
platform-injected `X-Firecloud-Actor-Context` and `X-Firecloud-Actor-Signature`
headers after the app's normal authentication/ownership/origin checks. Send
`{ action: "discover", runtimeAppId, query?, cursor?, limit? }` or
`{ action: "call", runtimeAppId, toolName, arguments? }`. The same deployed
`platform:mcp:runtime:discover` / `platform:mcp:runtime:call` opt-ins and exact
consumer/provider grants apply. Caller config cannot elevate them. No model is
invoked. Do not put actor IDs or credentials in the body.

Discovery returns permitted schemas and `nextCursor`. A call returns an MCP result
envelope; inspect `isError` and `structuredContent.result` before using it. Input
bodies are bounded to 258 KiB; use references for media. A 502 with
`app_mcp_outcome_unknown` or a disconnect can follow a successful mutation: recover
through the provider's status/idempotency contract rather than automatically
repeating work. Keep the signed-in maker and returned provenance throughout.

## Exposing this app as a real MCP server

Generated apps can declare their own inbound MCP server in `firecloud.json`. Use this for the **provider app** in an app-to-app MCP test. Do not build a fake `/api/mcp` API and call it MCP.

Firecloud supplies the real MCP JSON-RPC endpoint at `mcpServer.path` (usually `/mcp`) in both preview and published apps. Do **not** implement your own `POST /mcp` protocol switch for `server/discover`, `tools/list`, or `tools/call` inside generated app code. The app should only implement route-backed tool handlers, or declare platform MCP passthrough tools with `source: "mcp_connection"`.

The provider normally needs two pieces:

1. top-level `mcpServer` in the manifest;
2. one normal Worker route per route-backed tool handler.

For app-owned tools, default to `"access": { "mode": "owner_private" }`. The
`access` value must always be an object; never write `"access": "public"` or any
other string shorthand. Same-owner app-to-app, orchestrator, builder-agent, and
Flow calls work through owner-private platform-signed actor headers. Public
external exposure requires an explicit owner request and both manifest gates:

```json
{
  "access": {
    "mode": "public_oauth",
    "allowExternalOAuth": true
  }
}
```

Firecloud then hosts the app-origin MCP discovery document and the centralized
OAuth authorization-code + S256 PKCE flow. Do not add OAuth routes, token tables,
or bearer validation to generated app code. Add `requiredScopes` to tools when
the external grant should be narrower than general MCP access. Never set
`public_oauth` or `allowExternalOAuth` merely because an app agent guesses that
public access would be useful; the owner must have asked for external access.

If a tool only forwards to another registered MCP connection, do **not** write generated app code that `fetch()`es another app's `/mcp`. Use a platform passthrough tool instead: `source: "mcp_connection"`, `connection`, and optional `targetTool`/`requiredScopes`. The platform signs and verifies each hop and avoids wasting AI or doing raw WfP-to-WfP public HTTPS.

Manifest:

```json
{
  "mcpServer": {
    "enabled": true,
    "path": "/mcp",
    "name": "my-app",
    "description": "Tools exposed by this app.",
    "access": { "mode": "owner_private" },
    "tools": [
      {
        "name": "search_items",
        "description": "Search app-owned items.",
        "handler": "/_firecloud/mcp-tools/search-items",
        "inputSchema": {
          "type": "object",
          "properties": { "query": { "type": "string" } },
          "required": ["query"]
        }
      },
      {
        "name": "search_remote_items",
        "description": "Search through a downstream MCP connection without AI.",
        "source": "mcp_connection",
        "connection": "remote-items",
        "targetTool": "search_items",
        "requiredScopes": ["items:read"],
        "inputSchema": {
          "type": "object",
          "properties": { "query": { "type": "string" } },
          "required": ["query"]
        }
      }
    ]
  }
}
```

The handler route is called server-side with `POST` and receives:

```json
{
  "tool": "search_items",
  "arguments": { "query": "..." },
  "caller": { "actorType": "runtime_app", "actorId": "..." },
  "target": { "runtimeAppId": "published:my-app", "agentName": "..." }
}
```

Example route handler:

```ts
export async function handleSearchItems(request: Request, env: Env) {
  if (request.method !== "POST")
    return new Response("Method not allowed", { status: 405 });
  if (request.headers.get("X-Firecloud-Mcp-Invocation") !== "1")
    return new Response("Use the MCP endpoint", { status: 403 });
  const body = (await request.json().catch(() => null)) as {
    tool?: string;
    arguments?: { query?: string };
    caller?: unknown;
    target?: unknown;
  } | null;
  const query = body?.arguments?.query?.trim();
  if (!query)
    return Response.json({ error: "query is required" }, { status: 400 });

  const items = await searchItems(env, query);
  return Response.json({ items });
}
```

Guard route-backed MCP handlers with `X-Firecloud-Mcp-Invocation` before trusting
the `caller` or `target` envelope. Firecloud strips reserved `X-Firecloud-Mcp-*`
headers from ordinary App HTTP requests and creates that envelope only after MCP
authorization. A JSON body or a signed-in browser session alone does not prove
that a request passed the MCP tool's permission checks.

Use the verified caller for ownership and provenance, never an `author` or
`makerId` supplied in tool arguments. Check access to the specific asset as well
as access to the tool. Preserve the source runtime and original creator through
reuse. An `app_identity` caller represents an app without a human maker; do not
invent one. When forwarding to managed services, forward the platform-signed
actor headers; upstream cookies and bearer credentials are not passed to the
handler. Verified delegation is retained without widening its scopes.

Handler response options:

- return normal JSON; Firecloud wraps it as MCP text content;
- or return an MCP-style `{ "content": [{ "type": "text", "text": "..." }] }` object.

Keep handlers deterministic, validate inputs, and never expose secrets in tool output.

## Calling a sibling app when nobody is signed in

A tool call that happens while a person is clicking carries that person's signed
actor headers, and the platform forwards them for you. Work the app starts by
itself does not: a queue consumer, a cron alarm, a webhook, a retry, or a
`waitUntil` continuation has no inbound request to take an identity from.

For that case the app presents its own identity. `FIRECLOUD_RUNTIME_METADATA`
carries a Firecloud-signed `appIdentity` credential; send it as the
`X-Firecloud-App-Identity` header on the outbound MCP request.

Add exact `@modelcontextprotocol/client@2.3.1` to the generated App and use its
official Streamable HTTP transport. Do not recreate discovery, routing headers,
response decoding, or protocol negotiation with `fetch()`.

```ts
import {
  Client,
  StreamableHTTPClientTransport,
} from "@modelcontextprotocol/client";

interface Env {
  FIRECLOUD_RUNTIME_METADATA: { appIdentity: string | null };
}

async function callSiblingTool(
  env: Env,
  mcpUrl: string,
  name: string,
  args: Record<string, unknown>,
) {
  const appIdentity = env.FIRECLOUD_RUNTIME_METADATA.appIdentity;
  if (!appIdentity) throw new Error("This deployment has no app identity.");

  const transport = new StreamableHTTPClientTransport(new URL(mcpUrl), {
    requestInit: {
      headers: { "X-Firecloud-App-Identity": appIdentity },
    },
  });
  const client = new Client(
    { name: "generated-app", version: "1.0.0" },
    {
      supportedProtocolVersions: ["2026-07-28"],
      versionNegotiation: { mode: { pin: "2026-07-28" } },
    },
  );

  try {
    await client.connect(transport);
    return await client.callTool({ name, arguments: args });
  } finally {
    await client.close();
  }
}
```

What the credential does and does not do:

- It says only which app is calling and which organisation owns it. It grants
  nothing. The sibling app's owner must have created a grant for this app, and
  that grant's scopes, tool allowlist, and expiry all apply.
- Presenting it never rides `owner_private`. An app with no grant is refused
  even when both apps belong to the same owner, and revoking the grant refuses
  it immediately.
- The two deployment surfaces sign different names, `published:<app>` and
  `preview:<app>`, so a preview and its published App need their own grants.
- Keep it server-side. Never return it from a route, log it, or hand it to
  browser code.

A `-32001` error with `app_identity_requires_grant` means the credential was
accepted and the grant is missing: ask the target app's owner for a grant rather
than working around the refusal.

When a person _is_ signed in, keep using the ordinary forwarded actor headers,
and prefer a `source: "mcp_connection"` passthrough tool over hand-rolled
`fetch()` to another app's `/mcp`. Use this identity header only for the
user-less case it exists for.

## A workspace the App owns, edited by its assistant

Use this when the App keeps a set of files of its own, such as the pages of a
shared library, and wants its assistant to read and change them in one task. A
`user_files` folder belongs to one person; a workspace belongs to the App and
its organization, so everyone using the App works on the same files.

The App names a workspace with a key it picks, for example `space/12`: letters,
digits and `. _ : / -`, up to 200 characters. The same key always opens the
same files, and no other App or organization can reach them. Nothing has to be
declared: the `think_agent` binding already reaches it.

Keep each group's files apart. When a workspace holds one group's files, such
as one space or one team, check on the server that the person belongs to that
group before every workspace call and every step, and build the key from that
check, never from a value the browser sent. Use one key per group: files in a
workspace can be read by every step that names it.

The App's code reads and writes the files through the same binding:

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

The operations are `readFile`, `readFileBytes`, `writeFile`, `writeFileBytes`
(`path`, `content` or `base64`, `mimeType?`), `exists`, `stat`, `rm` (`path`,
`recursive?`), `glob` (`pattern`, default `**`), `usage`, `changes`, `accept`,
`discard` and `purge`. Replies have the `user_files` shape,
`{ ok, value } | { ok: false, error, code }`.

Then give the workspace to one think-step. Send `workspace` with the step:
`"space/12"` lets the assistant change files, `{ "key": "space/12", "write": false }`
lets it only read them. During such a step the assistant has no connected
services, so the files can't leave through them; send `"connections": true` in
the same object when the task needs them and the files may go there.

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

An answer becomes `step.output` only when it matches `outputSchema`: every
field the schema lists in `required`, each value's type, and `enum` values. A
field the schema leaves out of `required` may be missing. An answer that doesn't
match is asked for once more, telling the model what was wrong, and
`step.report.answerCorrected` is `true` when the corrected answer is the one you
get. If that answer doesn't match either, the step fails with 500
`think_step_failed`, `failure.code` `runtime_ai_answer_unfit` (`retryable: true`,
`nextAction: "retry"`), and `problems` naming each field, such as
`{ field: "decisions[0].way", problem: "is missing; it must be one of \"full\", \"summary\", \"library\"" }`;
`error` says the same in one sentence. Run the step again or show what is
missing; there is no partial answer to use. A matching answer costs no extra
call. Own servers check answers the same way from the runtime release after
1.107.0.

During the step the assistant gets `workspace_list`, `workspace_read` (in parts,
by line), `workspace_search` and, when it may write, `workspace_write`,
`workspace_edit` and `workspace_delete`. It reads its own edits over the App's
files. The App's code does not see them yet: they wait as a proposal.

Check the proposal, then keep or drop all of it at once:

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

`changes` includes each file's new text; send `content: false` for the list
alone. `accept` needs the `revision` the App checked. If the proposal changed
after that, it answers `409` with code `changes_moved` and keeps nothing: read
`changes` again. Writing what a file already holds is not a change.

A proposal stays until the App accepts or discards it. A step that fails leaves
what it wrote, and the next step builds on it, so discard before retrying when
you want a clean start. Steps on one workspace share one proposal: run them one
at a time, for example one queue message per workspace. The proposal belongs to
the person whose step started it, shown as `proposedBy` in `changes`, from the
moment the step starts. A step that may write, for someone else, answers `409`
with code `proposal_pending` while that step runs, and after it until the App
accepts or discards what it changed.

A queue consumer, a timer or a webhook reaches the workspace with nobody
behind it. Call the same binding without actor headers and it runs as the App
itself, both for the workspace calls and for the step; its proposal shows
`proposedBy: "app:<runtimeAppId>"`. Check who may change the group's files when
the work is queued, and put the key in the message:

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

To keep a person behind queued work instead, send the handle described in the
auth guide (`X-Firecloud-Actor-Handle`) on these calls.

Limits: 64 MB per workspace, counting the proposal; 16 MB per file; 1,000 files
per listing. Codes and statuses: `quota_exceeded` (507), `file_too_large` (413),
`not_found` (404), `changes_moved` and `proposal_pending` (409),
`edit_not_applied` and `bad_request` (400), `store_failed` (500 or 503). A
refused caller has its reason in `authCode`, as with `user_files`:
`runtime_actor_required` and `runtime_actor_expired` (401),
`runtime_actor_not_allowed` (403). Someone who has not signed in is refused,
unless the App sends `"visitors": true` in the body of the call, or in the
step's `workspace` object; do that only for workspaces meant for the public.
On an own server, workspaces work the same way, with the same limits and
codes. There, someone who has not signed in never reaches the assistant, so
`visitors` lets nobody in, and `connections` changes nothing.

## App events, inputs, and skills

Write shared domain rules/examples once as private Agent Skills packages, then
import them through `skillSources`/`appSkills` and select the appropriate subset
with each `think_agent` binding's `skills`. Use a separate `mcpServer.skills`
selection for external consumers. Read `apps-and-websites` resource
`references/app-integration.md` for the package scaffold, manifest example,
approved registry imports and compatibility rules. Keep role/system briefs and
interface-specific tool instructions separate from the shared domain bodies.

Each consumer discovers and reads one merged catalogue of its selected sources;
internal access does not require external MCP. At the ordinary App MCP URL,
Firecloud supplies `search_skills`, `list_skills`, `read_skill` and MCP resources;
no `?skills=1` is needed. Discovery, reading, pagination and authorization belong
to Firecloud. Do not build an App help endpoint or overload a domain tool with
manual reading. If an App already has a tool with a standard guide name, the
platform guide tool gets a `firecloud_` prefix and connection instructions identify
the reader to use.

Write a short introduction and focused guides with concrete examples, units, target
identities, prerequisites, and how to verify success. Recommend only actions the
external connection actually exposes. Browser tools declared on a `think_agent`
binding are for its built-in assistant; they do not become external MCP actions.
An external workflow needs its own callable `mcpServer.tools` operations. Legacy
inline App guides remain supported, including installed MCP readers from runtime
1.90.0. File/import catalogues require a runtime that supports the packaged
catalogue contract; older installations refuse unsupported packages explicitly.
Existing packages with no guides expose an empty guide inventory.

Declare app surfaces at the top level of `firecloud.json`. This compact example
shows the compatible inline form; use file imports for shared domain manuals:

```json
{
  "appEvents": [
    {
      "name": "guestbook.entry.created",
      "label": "Entry created",
      "description": "A guestbook entry was added.",
      "payloadSchema": {
        "type": "object",
        "properties": {
          "entryId": { "type": "string" },
          "authorName": { "type": "string" },
          "message": { "type": "string" },
          "createdAt": { "type": "string" }
        },
        "required": ["entryId", "message", "createdAt"]
      },
      "subjectPath": "$.entryId",
      "correlationPath": "$.entryId"
    }
  ],
  "appInputs": [
    {
      "name": "create_entry",
      "label": "Create entry",
      "adapterKind": "app_mcp_tool",
      "adapterConfig": { "toolName": "create_entry" },
      "inputSchema": {
        "type": "object",
        "properties": { "message": { "type": "string" } },
        "required": ["message"]
      },
      "sideEffectSummary": "Creates a guestbook entry."
    }
  ],
  "appSkills": [
    {
      "name": "guestbook.reply-etiquette",
      "label": "Guestbook reply etiquette",
      "instructions": "Use list_entries before replying. Create only one concise host reply for each new guestbook entry.",
      "recommendedTools": ["list_entries", "create_entry"],
      "exampleTaskPrompts": ["Check the guestbook and write your own reply."]
    }
  ]
}
```

When the app creates the thing named by an event contract, emit the event after the mutation succeeds. Prefer the platform `app_events` binding so public or anonymous app routes can emit app-owned events without forwarded user actor headers. Browser code must call your app route; it must not call the app event service directly.

```json
{
  "bindings": [{ "type": "app_events", "name": "APP_EVENTS" }]
}
```

```ts
interface Env {
  APP_EVENTS: import("./firecloud-services").AppEvents;
}

export async function emitAppEvent(
  env: Env,
  event: {
    eventName: string;
    externalEventId: string;
    payload: Record<string, unknown>;
    subject?: string;
    correlationKey?: string;
  },
) {
  return env.APP_EVENTS.emit(event);
}
```

The same-user signed-header bridge at `/_firecloud/events/emit` still exists for routes that intentionally want to attribute an event to a signed-in app user. For app-owned mutation events, use `app_events`.

### Real MCP validation probes

Once the preview is ready, validate the provider app yourself with MCP JSON-RPC, not a browser GET and not a custom `{ method, params }` API. Run this from `run_app_tests`, Browser Rendering, or a debug-session probe; do not ask the user to run it or paste results:

```ts
await fetch("https://YOUR-APP.example/mcp", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
    "MCP-Protocol-Version": "2026-07-28",
    "Mcp-Method": "server/discover",
  },
  body: JSON.stringify({
    jsonrpc: "2.0",
    id: 1,
    method: "server/discover",
    params: {
      _meta: {
        "io.modelcontextprotocol/protocolVersion": "2026-07-28",
        "io.modelcontextprotocol/clientInfo": {
          name: "smoke-test",
          version: "1",
        },
        "io.modelcontextprotocol/clientCapabilities": {},
      },
    },
  }),
}).then((r) => r.text());
```

Then test `tools/list` and one `tools/call` using the same URL, changing `Mcp-Method` to match each JSON-RPC method and adding `Mcp-Name` for the tool call. Prefer the official modular MCP v2 client in application code; this raw request is only a transport smoke test. If `/mcp` returns the app's HTML shell or `Not found`, the MCP request is not being intercepted; check `mcpServer.enabled`, `mcpServer.path`, preview/published MCP metadata, and the exact hosted URL you are testing. Fix the manifest or platform registration; do not work around it by hand-writing a second MCP server in the app.

## Anti-patterns

- Browser code directly calling remote MCP servers.
- Browser code storing MCP tokens, API keys, or OAuth refresh tokens.
- Generated apps inventing custom AI streaming protocols while Agents SDK hooks are available.
- Generated apps creating REST `/api/chat` wrappers for `think_agent`.
- Calling a custom JSON route like `/api/mcp` an MCP server.
- Hand-writing `POST /mcp` JSON-RPC protocol handling in generated apps instead of using top-level `mcpServer` plus route-backed tool handlers.
- Pointing `mcpConnections` / `mcpServers` at anything other than the real MCP path, usually `/mcp`.
- Module-level arrays/maps as chat memory.
- Calling raw `env.AI` from generated apps.
- Duplicating model/tool loop and MCP discovery logic in every app.

## Done checklist

- The app selected exactly one primary agent/chat pattern.
- If using `think_agent`, the manifest declares the binding, server routes proxy `/_firecloud/agents/*`, and the UI uses `useAgent` with the lightweight Runtime Agent client or full `useAgentChat`, according to where tools execute.
- If using app-local Agents SDK, the UI uses `useAgent` / `useAgentChat` instead of custom sockets/polling.
- Tools and MCP calls run server-side only.
- Secrets/tokens are not exposed to browser code.
- Model choices default to cheap models and platform-owned credentials stay in managed services.

### Workspace files

Managed Runtime Agents keep existing files and expose file tools including
`read`, `list`/`ls`, `find`, `grep`, `write`, `edit`, `delete` and `bash`. Paths
remain rooted at `/`; `/workspace` is an ordinary directory. Search from `/`
when looking for a file saved by an earlier conversation. A `user_files` binding
continues to use the signed-in person's shared file store.

`bash` is a JavaScript emulation of a shell over these files. It has no Python,
Node, `zip` or package manager. With a `documents` binding, documents come from
`documents_generate`: see the `cloudflare-platform-documents` skill.

Use `edit({ path, edits: [{ oldText, newText }] })` to apply several replacements
in one file. Older `old_string`/`new_string` calls remain supported. Copy the
original text exactly: a mismatch returns an error without changing the file.
Use the existing managed Code Mode/approval flow for tool execution; installing
Computer does not add a separate execution service or grant more access.

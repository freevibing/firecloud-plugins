---
name: "cloudflare-platform-runtime-agents"
description: "Put an AI assistant or chat in an App with the managed `think_agent`: its instructions, model, tools, approvals, helpers, long runs and cost. Also Apps that let people make their own Apps, and calls from one App to another App's MCP tools."
---

# Put an assistant in an App

Use this when an App needs a chat assistant, an AI that uses tools, AI work that runs on
after the person leaves, or a creator that lets people make Apps of their own. Use it too
when an App calls another App's tools.

## Choose the pattern

| The App needs                                                             | Use                                                                           |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| A chat or an assistant with tools                                         | A `think_agent` binding: the steps below                                      |
| Text, a decision or a picture from one request, without tools or chat     | `AI_PROXY`, never raw `env.AI`: `cloudflare-platform-ai-service`              |
| One AI task that reads or changes the App's files and answers in a schema | `thinkStep`: `references/app-workspace.md`                                    |
| AI work that takes as long as it needs                                    | `startRun`: `references/helpers-and-long-runs.md`                             |
| People who make Apps of their own inside this App                         | `child_app_creator`: `references/child-app-creators.md`                       |
| An agent class whose state, storage and life the App itself owns          | Agents SDK in the App: `references/app-local-agents.md`                       |
| To use another App's tools                                                | `references/calling-other-apps.md`                                            |
| To offer its own operations to other Apps, Flows or assistants            | `mcpServer`: `references/app-integration.md` of the skill `apps-and-websites` |

Prefer `think_agent`: Firecloud then holds the model, the sign-in to connected services, the
tools and the billing, and the App stays small. Choose the Agents SDK only when the App must
own the agent's class and storage, or its tools use keys the App owns. An agent of the App's
own can still call a managed binding from the server.

"Connect this App to another App" can mean either side. The App that **offers** tools declares
`mcpServer`; the App that **uses** them needs an assistant with a connection, or a server call.
Ask which one only when the request leaves it open.

## Build a managed assistant

1. **Read `cloudflare-platform-managed-service-auth`.** Its helper forwards the signed headers
   that say who is chatting. Every managed service needs it.
2. **Declare the binding** in `firecloud.json`, with only the tools it needs. An empty `chatTools`
   list is conversation alone. **When the list is there, a tool that is not in it never reaches
   the assistant**, and nothing warns you. So each time you add a capability from the settings
   below, add its tools here too:

   ```json
   {
     "assets": { "run_worker_first": ["/_firecloud/agents/*"] },
     "bindings": [
       {
         "type": "think_agent",
         "name": "APP_AGENT",
         "agentName": "app-assistant",
         "models": ["openai/gpt-5.4-nano", "openai/gpt-5.4-mini"],
         "instructions": "Help people plan their garden. Ask before you assume.",
         "chatTools": []
       }
     ]
   }
   ```

3. **Type it** in `Env`:

   ```ts
   export interface Env {
     APP_AGENT: import("./firecloud-services").Assistant;
     APP_AGENT_CONFIG: string;
   }
   ```

4. **Forward the chat** from the Worker, for every request under `/_firecloud/agents/`:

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

5. **Add the chat to the page.** The browser connects to the App's own address,
   `/_firecloud/agents/APP_AGENT/{instance}`, never to the service itself:
   - Every tool runs on the server: use `cloudflare-platform-runtime-agent-light-client`, with
     its `RuntimeConversations` picker for signed-in people. It needs only `agents`, React and
     React DOM. Its standalone hooks suit a fixed conversation or a list the App keeps itself.
   - The browser answers a tool, or the person approves one: use `useAgentChat`, as
     `references/browser-tools-and-approvals.md` shows.
6. **Show the chat only to people who can use it.** Mount the component that calls `useAgent`
   after `GET /_firecloud/auth/session` confirms a signed-in person. If the builder pays for
   the assistant (`get_who_pays`), mount it for everyone.
7. **Check it** with a real question in the preview: the reply arrives, a tool it should use is
   used, and a reload shows the same conversation.

## Settings of the binding

| Setting                               | What it does                                                        | Read                                         |
| ------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------- |
| `chatTools`                           | The exact tools chat may use, those of every setting below included | `references/settings-and-limits.md`          |
| `models`, `reasoning`                 | Which models, and how much they think (none when unset)             | `references/settings-and-limits.md`          |
| `instructions` or `instructionsFile`  | The brief, up to 200,000 characters                                 | `references/settings-and-limits.md`          |
| `maxSteps`                            | Model steps in one turn: 200 when unset, up to 500                  | `references/settings-and-limits.md`          |
| `maxToolResultChars`                  | How much of a tool's answer the model gets: 48,000                  | `references/tool-results.md`                 |
| `clientTools`, `approvalTools`        | Tools the browser answers; tools the person approves                | `references/browser-tools-and-approvals.md`  |
| `libraries`                           | Searches the App's own `knowledge_index`                            | `references/libraries-services-and-files.md` |
| `connectors`                          | Uses a service with the account of the person chatting              | `references/libraries-services-and-files.md` |
| `helpers`, `maxConcurrentHelpers`     | Hands a task to another AI                                          | `references/helpers-and-long-runs.md`        |
| `codeMode`, `codeOnlyTools`           | Runs several tool calls and a sum in one program                    | `references/code-mode.md`                    |
| `mcpConnections`, `mcpServers`        | Tools of other Apps and of Firecloud                                | `references/calling-other-apps.md`           |
| `skills`                              | Written guidance the assistant can read                             | `apps-and-websites`, App integration         |
| `capabilities: ["child_app_creator"]` | Lets people make their own Apps                                     | `references/child-app-creators.md`           |

To show people what a turn cost or why it ended, read `references/cost-and-failures.md`.

## Rules

- **Use the chat the platform has.** `useAgent` with the light client or `useAgentChat` already
  streams, stores, reconnects and resumes. Write no `/api/chat` route, socket, polling loop or
  message store.
- **Keep it on the server.** Tools, connections to other Apps, tokens, `APP_AGENT_CONFIG` and
  signed headers never reach browser code. The Worker adds the headers and the settings.
- **Keep the reply when the connection drops.** The assistant goes on working and the hook
  resumes it. Show that it is reconnecting; do not send the message again.
- **Start with a cheap model** and offer a stronger one only when the task needs it.
- **Keep no conversation in module variables.** They vanish when the Worker restarts.

Who pays:

- A call from this App is paid as the assistant's use says: by the person, from their runtime
  credit balance, or by the App's builder up to the use's monthly limit.

- A call made by a signed account agent or tool is paid with Firecloud account credits.

## If something goes wrong

- **401 when the chat opens**: nobody is signed in and people pay for this assistant. Mount the
  chat after sign-in, as step 6 says, instead of hiding the error.
- **The build says the settings are too large**: they share 5,120 bytes. Move the brief to
  `instructions` or `instructionsFile`, which do not count, and shorten descriptions.
- **The assistant says it has no such tool**: its name is missing from `chatTools`. `lastCall` in
  `model-input` lists what it got.
- **A fluent answer without sources, or the same search repeated**: the tool's answer was cut.
  Page it, as `references/tool-results.md` shows.
- **`"ai"` cannot be resolved, or `lazyValidator` is missing**: the chat packages do not match.
  Use the exact set in `references/browser-tools-and-approvals.md`.
- **Anything else in a turn**: read what the model received, with `model-input` in
  `references/settings-and-limits.md`.

## Finished when

- The App uses one pattern from the table, and the platform's own chat rather than a copy.
- A real question got a real answer in the preview, and each tool it needs was used once.
- A reload shows the same conversation, and a signed-out visitor sees a sensible page.
- No key, token, signed header or setting is in browser code.

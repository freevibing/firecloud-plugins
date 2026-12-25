---
name: "cloudflare-platform-runtime-agent-light-client"
description: "The React side of a `think_agent` chat: Firecloud's small client with streaming, stop, saved conversations and a picker for them."
---

# Show a chat with the App's assistant

Use this when an App has a `think_agent` assistant and every one of its tools runs on the
server. The client shows text, reasoning and tool results as they arrive, stops and clears a
chat, and picks a running answer up again after a reload. It needs only `agents`, React and React
DOM.

**Use another client when the browser does part of the work.** If the page runs a tool, sends a
tool result or asks the person to approve one, use the full `useAgentChat`:
`references/browser-tools-and-approvals.md` of the skill `cloudflare-platform-runtime-agents`.

## Add the chat

1. **Build the server side first**, as `cloudflare-platform-runtime-agents` describes: the
   binding, the sign-in check and the proxy under `/_firecloud/agents/*`. This client speaks to
   that proxy. It needs no chat route or message store of your own.
2. **Set the dependencies** in `package.json`. Do not add `ai`, `chat`, `zod`, `@ai-sdk/react` or
   `@cloudflare/ai-chat` for this client.

   ```json
   {
     "dependencies": {
       "agents": "0.34.1",
       "react": "^19.2.8",
       "react-dom": "^19.2.8"
     }
   }
   ```

3. **Copy the client** from `references/client-source.md`, unchanged, to
   `/app/src/lib/runtime-agent-chat.ts`.
4. **Show it** with the picker for signed-in people. `ChatView`, `user` and `labels` are your
   App's own:

   ```tsx
   import { useAgent } from "agents/react";
   import {
     RuntimeConversations,
     useRuntimeAgentChat,
     type RuntimeConversationAddress,
   } from "./lib/runtime-agent-chat";

   function Chat(address: RuntimeConversationAddress) {
     const agent = useAgent(address);
     const chat = useRuntimeAgentChat({
       agent,
       historyUrl: "/" + address.basePath + "/history",
       body: { maxOutputTokens: 4000 },
     });
     return <ChatView chat={chat} />;
   }

   // Inside the signed-in App
   <RuntimeConversations
     person={user.id}
     binding="APP_AGENT"
     chat={Chat}
     labels={labels}
   />;
   ```

5. **Check it** in the preview: ask something, reload while the answer is still arriving, and see
   it continue.

## What the hook gives you

| From `useRuntimeAgentChat`              | Use                                                   |
| --------------------------------------- | ----------------------------------------------------- |
| `messages`                              | The conversation; each message has `role` and `parts` |
| `sendMessage`, `stop`, `clearHistory`   | Send, end the running answer, empty the conversation  |
| `status`, `isStreaming`, `isRecovering` | Show that an answer is running or being picked up     |
| `error`, `connectionError`              | Say what went wrong and what the person can do        |
| `loadingHistory`, `historyError`        | Show that older messages are loading or are missing   |
| `refreshHistory(true)`                  | Load the older messages again                         |
| `compactions`                           | Where the assistant's own view was shortened          |
| `message.metadata.usage`                | `{ model, inputTokens, outputTokens, credits }`       |
| `message.metadata.endReason`            | Why the answer ended                                  |

- **Show what an answer cost** from `usage.credits`, which equals its billing entry. A message
  without `usage` reserved nothing.
- **Say when an answer stopped early.** `endReason` is `"finished"`, `"step_limit"`,
  `"time_limit"` or `"length"`, which means the output limit cut it. A step or time limit is given
  only when the assistant said that something is left.
- **Limit an answer** with `maxSteps` and `maxSeconds` in `body`. The skill
  `cloudflare-platform-runtime-agents` explains them in `references/settings-and-limits.md`, and
  failures in `references/cost-and-failures.md`.

## The picker for signed-in people

`RuntimeConversations` lists a person's chats and lets them add, rename and remove one. It needs
no routes or database of your own.

- Give `person` a stable id of the signed-in person, and take the picker off the page at sign-out.
  The id only separates people on the page: the session decides what they can open.
- Define the `chat` component outside the page's own component, so it stays the same.
- Keep the JSON `Content-Type` on POST in your proxy.
- Titles have up to 80 characters and come from the person, never from messages or a model.
- Changing to another chat leaves a running answer running. `stop` ends it.

Give it these labels in the App's language:

| Label                              | Says                                                                |
| ---------------------------------- | ------------------------------------------------------------------- |
| `chats`, `title`                   | The list, and the field for a chat's title                          |
| `original`                         | The name of the first chat, which has no title                      |
| `create`, `rename`, `cancel`       | The buttons                                                         |
| `removeFromList`, `confirmRemoval` | Removing, and that messages stay saved and a running answer goes on |
| `retry`                            | Load the list again                                                 |
| `full`                             | Remove one before adding another                                    |

## A picker of your own

`runtimeConversations("APP_AGENT")` has `list()`, `create(title)`, `rename(id, title)` and
`remove(id)`. Each gives back the current list: up to 100 entries with `id` and `title`, the
newest first.

1. Pass `open(id)` to `useAgent`, inside a component keyed by person, binding and id. Changing
   chats then starts both hooks afresh.
2. Use the same address for `historyUrl`.
3. After removing the last entry, expect an empty list.

## One conversation without a picker

Use `useRuntimeAgentChat` alone for visitors who are not signed in, for an App that keeps its own
list, and for an assistant that already has a fixed or named conversation. Pass the `name` and
`basePath` it has always had: the picker lists only the first chat and those made with it, and
does not bring in other names.

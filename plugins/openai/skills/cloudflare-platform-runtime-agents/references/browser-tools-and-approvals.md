# Ask the person, get approval, and run tools in the browser

Read this when the assistant should ask the person something in the middle of a reply, wait for a
yes before it does something, or use what the page shows. These need the full `useAgentChat`
client below. The light client cannot answer a tool call or show an approval.

## Choose between a question and an approval

| Setting         | What it is                                                  | Use it for                                                         |
| --------------- | ----------------------------------------------------------- | ------------------------------------------------------------------ |
| `clientTools`   | A tool the browser answers. The reply waits for the answer  | A choice, a name, a sentence: anything the reply then works with   |
| `approvalTools` | Names of server tools the person must allow before they run | What cannot be taken back: publishing, sending, spending, deleting |

An approval carries yes or no and nothing else. It does not change what the tool does or returns.

Do not ask for approval of ordinary writes into the App's own files. Nothing is at stake there, and
a prompt on every write teaches people to click through all of them. Offer undo instead.

## Declare them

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

- `inputSchema` is a JSON Schema object the model gets as written. Without it the tool takes no
  arguments.
- If the binding has `chatTools`, list each client tool there as `browser:NAME`, and each tool
  that needs approval under its own source. An unlisted tool never reaches the assistant.
- Say in one sentence **when** to call the tool. Both settings count toward the 5,120 bytes.
- A client tool cannot be called `read`, `write`, `edit`, `list`, `find`, `grep`, `delete` or
  `bash`, which every assistant already has. The build refuses it and names the clash.
- If its name clashes with an MCP or skill tool, that tool keeps the name and the client tool is
  dropped.
- Do not put one name in both lists: a client tool is already answered by the person.
- On an own server, `approvalTools` needs runtime 1.82.0 or later. An older one refuses the package.
- Both work in chat only. A Flow node runs with nobody there, so it gets neither.

## Install the full client

Use this exact set. `@cloudflare/ai-chat` expects the AI SDK packages beside it, and missing or
mixed versions break the build or the page:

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

## Show the chat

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

- `throttle: 100` batches the streamed updates. Do not use the older `experimental_throttle`.
- `isStreaming` covers replies started by the person and by the server; use it for the Send button.
  `isServerStreaming` is only for telling the two apart.
- `isRecovering` means the connection dropped in the middle of a reply. Say it is reconnecting and
  keep the partial reply on screen. Do not send the message again, and do not recognise the case by
  the error's English text.

## Answer a question or an approval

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

Name tools that need approval in `approvalTools`, not in the client's deprecated
`toolsRequiringConfirmation`.

## Let a browser tool finish after the page closes

Some tools need the App's page but not the person: they read what it shows, or draw on a canvas and
return the picture. Mark each one `"headless": true`:

```json
"clientTools": [
  {
    "name": "render_snapshot",
    "description": "Render the current scene and return it as a PNG.",
    "headless": true
  }
]
```

When the person closes the page while a reply waits only for marked tools, Firecloud opens the App
in a browser of its own, signed in as the same person, and the reply runs to its end.

What the App does:

- Open the conversation in the `firecloud_conversation` query parameter when it is there. It is the
  `{instance}` in `/_firecloud/agents/APP_AGENT/{instance}`. A page that opens another conversation
  answers nothing, and the reply stops after 90 seconds.
- Answer marked calls in `onToolCall` without waiting for a click. Rebuild what the tool needs, such
  as the scene, from the conversation or the App's server: that page starts fresh.

What Firecloud does:

- That page may only answer marked tools. It cannot send, approve, cancel or clear anything, and
  reaches nothing else of the assistant.
- An unmarked tool or an approval waits for the person, as before.
- When the person comes back they see the reply so far and their page takes over. Each call is
  answered once, by whichever page answers first.
- The person pays for the browser's time, about 0.4 credits a minute, held 10 minutes ahead. One such
  page lasts at most 30 minutes.
- When the reply cannot go on (no credits, the page did not open or did not answer within 5 minutes,
  or the time ran out), the waiting calls end with the reason and the reply says it.
- It works in a private preview and in a published App at its own Firecloud address, not on a local
  development server.

# Run an agent the App owns with the Agents SDK

Read this when the App must own the agent itself: a room assistant, tutor or game master with its own
class, storage and schedule. For everything else use `think_agent`, as the main page of this skill
shows.

## Steps

1. Define an `Agent` or `AIChatAgent` class from the Agents SDK on the server.
2. Route its traffic through the SDK's router.
3. Keep its state in the agent, not in module variables.
4. Define its tools on the agent, on the server. MCP calls belong there too, never in React
   components.
5. In the page, connect with `useAgent` and drive the chat with `useAgentChat`, as
   `references/browser-tools-and-approvals.md` shows. Write no socket, reconnect logic, message
   format or stream state of your own.

## Schedule work

Use `schedule()`, `scheduleEvery()`, `getScheduleById()`, `listSchedules()` and `cancelSchedule()`. Do
not construct the experimental `Scheduler` or `Lifecycle` in an App.

- `scheduleEvery()` makes one schedule for the same callback, interval and payload, and so does
  `schedule()` with a cron expression.
- A delayed or dated schedule made in `onStart()` must pass `{ idempotent: true }`, or every wake of
  the Durable Object adds another one:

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

## Survive a restart

Every `AIChatAgent` and `Think` turn already recovers. Set `chatRecovery` as a class field when its
retries or work need another budget.

When a retry could repeat something outside the App, or ignore a saved cancellation, keep the
idempotency key, completion or cancellation in the agent's storage, and return `{ continue: false }`
from `onChatRecovery()` when it is not safe to go on. Finished tool results stay saved even when the
rest does not.

## Add a voice

Only when the product needs a live voice session. Use these versions together:
`@cloudflare/voice@0.5.0`, `agents@0.34.1`, `partysocket@1.3.0` and React `^19.2.8`.

- `useVoiceAgent()` and `useVoiceInput()` give the last turn's `VoiceTurnMetrics` as `turnMetrics`. The
  plain client sends the same as the `turnmetrics` event.
- `turnId`, `source` and `outcome` describe the turn; they are not durations.
- The timings overlap, and one is missing when that stage was not reached. Do not add them up or show
  a missing one as zero.

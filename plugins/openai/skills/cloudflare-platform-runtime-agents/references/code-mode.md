# Let an assistant run several tool calls in one program

Read this when a question needs several lookups and a sum. By default the assistant calls one tool
per step and works out the numbers in prose, which is slow, and unreliable for the sum.

`codeMode: true` adds one tool, `execute`, that runs a short JavaScript program in a sandbox. Every
MCP tool of the binding is an async function under `tools.*` inside it.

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

"How much did we spend on travel in March and April?" then becomes one program the assistant writes
and runs:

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

## Rules

- **Off unless set.** An App without `codeMode` works as before.
- **Every tool can still be called directly**, except those in `codeOnlyTools`. List there a tool the
  assistant would otherwise call one row at a time. Use the names the assistant sees, server prefix
  included.
- **With `chatTools`, select `execute` too.** Programs then use only the selected tools.
- **The same rules hold inside a program**: sign-in, billing, the guard on failing services and
  `approvalTools`. A tool that needs approval pauses the program until the person answers.
- **Calls return `{ server, tool, result }`.** An MCP `result` may hold `structuredContent`, or JSON
  in its text `content` parts; unwrap it before reading its fields.
- **Return only what the answer needs.** A program can read up to 512,000 characters from one call;
  more fails with an error, so ask for fewer items or smaller fields. `maxToolResultChars` applies to
  direct calls, not inside a program. What the program returns is cut past a fixed size.
- **No network and no files.** `tools.*` is the only way out. A program may run for two minutes.
- **Chat only.** A Flow node has nowhere to keep a paused program, so it never gets `execute`.
- **The setting counts** toward the 5,120 bytes, like the others.

## Who pays

Model calls are charged as before. Each different program also starts one Dynamic Worker, charged
once a day:

- to the person, from their runtime credits;

- to the App's builder, for an assistant whose use the builder pays for;
- to the organization's account, for an owner's own calls that the account pays for.

# Return tool results an assistant can use

Read this when you write a tool that returns a list or a text, or when an assistant misses things
that are there.

One tool call's answer reaches the model through a budget: **48,000 characters** unless
`maxToolResultChars` on the binding says otherwise (2,000–200,000). When the right size depends on
something the manifest cannot know, send it for one request in `X-Firecloud-Agent-Config`.

An answer over the budget is cut and is no longer valid JSON. Ids, totals and the end of the last
item are gone while the prose before them stays. The assistant then writes a fluent answer that
cites nothing, or searches again with other words. It does get a `truncated` field with the limit,
the real size and the advice to ask for less, but do not rely on that: page the answer.

## Steps

1. Decide a default size that suits the common case.
2. Give the tool two inputs, `offset` and `limit`, so the assistant chooses the part and the size.
3. Return a `page` block with `offset`, `count`, `total`, `remaining`, `nextOffset` and one plain
   `note`: "Pages 1–50 of 312; 262 left — call again with offset 50 for the next part."
4. Say in the tool's description: "Results are paged: never conclude something is missing while
   `page.remaining` is above zero."
5. Trim long text fields for the model. Keep the full text where the App needs it later, such as
   for a citation a reader opens.
6. Measure the largest answer against the budget before you ship the tool.

## Rules

- **The budget is the only ceiling.** Asking past it returns the part that fits and the offset of
  the next one, never an error and never a silent cut.
- **Other fixed limits** only hold back money or a real platform limit, and are then a setting
  with a default.
- **Ranked search has no total.** Fetch one more than asked. If it arrives, say "more may match;
  ask from offset N" instead of a count.
- **The same goes for instructions.** Put a short count and a paged tool in the brief, or an index
  the assistant can page, rather than the first N items of a list.
- **Raise `maxToolResultChars`** when the tools truly return documents. The answer is sent again
  with every later call of the turn, so a large one is paid for more than once.

## Code for a list

Copy this into the App, for example as `src/server/paged.ts`. Firecloud's own tools page the same
way. Pass the binding's `maxToolResultChars` as `maxChars`:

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

## Code for a text

Counted in characters, stopping at the end of a line. Add it to the same file:

```ts
export function pageText(
  text: string,
  request: PageRequest,
  options: { defaultLimit: number; maxChars?: number },
): { text: string; page: PageInfo } {
  const total = text.length;
  const offset = Math.min(request.offset ?? 0, total);
  let end = Math.min(total, offset + (request.limit ?? options.defaultLimit));
  const room = (options.maxChars ?? Infinity) - 1_000;
  while (
    end > offset + 1 &&
    JSON.stringify(JSON.stringify(text.slice(offset, end))).length > room
  ) {
    end = offset + Math.ceil((end - offset) / 2);
  }
  if (end < total) {
    const lineEnd = text.lastIndexOf("\n", end - 1);
    if (lineEnd >= offset) end = lineEnd + 1;
  }
  const left = total - end;
  const range = `Characters ${offset + 1}–${end} of ${total}`;
  return {
    text: text.slice(offset, end),
    page: {
      offset,
      count: end - offset,
      total,
      remaining: left,
      nextOffset: left > 0 ? end : null,
      unit: "characters",
      note:
        total === 0
          ? "Empty."
          : left > 0
            ? `${range}; ${left} left — call again with offset ${end} for the next part.`
            : `${range}; nothing left.`,
    },
  };
}
```

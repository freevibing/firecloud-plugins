# Recipe: a live room

"Show of Hands", one question for everyone in a room. Each answer's band grows on every
phone as the votes come in.

- **Uses**: one Durable Object for each room, reached over a WebSocket at `/ws/rooms/…`.
- **The look**: a printed placard, black on yellow. The bands are the chart.
- **Worth keeping**: the room saves a vote before it tells anyone, sleeps while nobody
  speaks, and phones come back by themselves after a lost connection.
- **Not included**: proof of who votes. Each browser counts once by a secret that it made
  up, which is enough for friends and not for an election. Add sign-in for that.

## What to change first

1. `src/shared.ts`: the messages, and what the room knows.
2. `src/objects/Room.ts`: what happens on each message. Check every message there, because
   anyone can send one.
3. `src/Vote.tsx` and `src/theme.css`: what people see.

## Files

<!-- FIRECLOUD_RECIPE_LIVE_VOTE_START -->

### `/app/src/shared.ts`

Holds what the browser and the room say to each other.

```ts
/** What the browser and the room say to each other. */
export type Poll = { question: string; options: string[] };

export type FromRoom =
  { type: "votes"; poll: Poll; counts: number[] } | { type: "missing" };
export type ToRoom = { type: "vote"; voter: string; choice: number };

export const LONGEST = { question: 120, option: 40 };
export const MOST_OPTIONS = 4;

/** A poll someone sent, tidied, or null when it is not a whole one. */
export function readPoll(value: unknown): Poll | null {
  const { question, options } = (value ?? {}) as Record<string, unknown>;
  if (typeof question !== "string" || !Array.isArray(options)) return null;
  const tidy = options
    .filter((one): one is string => typeof one === "string")
    .map((one) => one.trim())
    .filter(Boolean);
  const isWhole =
    question.trim() &&
    question.length <= LONGEST.question &&
    tidy.length >= 2 &&
    tidy.length <= MOST_OPTIONS &&
    tidy.every((one) => one.length <= LONGEST.option);
  return isWhole ? { question: question.trim(), options: tidy } : null;
}
```

### `/app/src/theme.css`

Holds the Style: colours, lettering and corners, light and dark.

```css
/* Style: Placard */
:root {
  --app-background: #ffd23f;
  --app-card: #ffe07a;
  --app-foreground: #17130a;
  --app-accent: #17130a;
  --app-on-accent: #ffd23f;
  --app-font:
    "Avenir Next Condensed", "Roboto Condensed", "Arial Narrow", system-ui,
    sans-serif;
  --app-heading-font:
    "Avenir Next Condensed", "Roboto Condensed", "Arial Narrow", system-ui,
    sans-serif;
  --app-heading-weight: 900;
  --app-corner: 0px;
  --app-button-corner: 0px;
  --app-space: 16px;
  --app-shadow: none;
  /* Made from the ones above: quiet text, thin lines, the inside of fields. */
  --app-muted: color-mix(
    in srgb,
    var(--app-foreground) 70%,
    var(--app-background)
  );
  --app-line: color-mix(in srgb, var(--app-foreground) 16%, transparent);
  --app-field: color-mix(in srgb, var(--app-foreground) 5%, var(--app-card));
}
:root[data-theme="dark"] {
  --app-background: #17130a;
  --app-card: #2a2414;
  --app-foreground: #ffe9a3;
  --app-accent: #ffd23f;
  --app-on-accent: #17130a;
}
```

### `/app/src/styles.css`

Holds the App's own CSS, to give as `styles` when you create the App.

```css
/* A placard: one colour, black letters, no boxes inside boxes. */
h1 {
  margin: 0;
  font-size: clamp(2.5rem, 11vw, 6rem);
  line-height: 0.95;
  overflow-wrap: anywhere;
}
button {
  min-height: 52px;
  padding: 0 20px;
  border: 0;
  border-radius: var(--app-button-corner);
  font-size: 1.25rem;
  font-weight: 800;
  color: var(--app-on-accent);
  background: var(--app-accent);
  cursor: pointer;
}
button:disabled {
  cursor: default;
  opacity: 0.55;
}
:is(button, input, textarea, a):focus-visible {
  outline: 4px solid var(--app-foreground);
  outline-offset: -8px;
}
.ask {
  display: grid;
  align-content: center;
  gap: 12px;
  width: min(100%, 640px);
  min-height: 100dvh;
  margin: 0 auto;
  padding: var(--app-space);
}
.ask :is(input, textarea) {
  width: 100%;
  min-height: 56px;
  padding: 12px 14px;
  border: 3px solid var(--app-foreground);
  border-radius: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: inherit;
  background: var(--app-card);
  resize: none;
}
::placeholder {
  color: var(--app-muted);
  opacity: 1;
}
.ask .quiet {
  color: inherit;
  background: none;
  text-align: start;
  padding: 0;
}
[role="alert"] {
  margin: 0;
  font-weight: 700;
}
.vote {
  display: flex;
  flex-direction: column;
  height: 100dvh;
  min-height: 480px;
}
.vote header {
  padding: calc(var(--app-space) * 1.5) var(--app-space);
}
/* Each answer is a band across the screen; it grows with its votes. */
.band {
  display: flex;
  flex: 1 1 64px;
  align-items: center;
  justify-content: space-between;
  gap: var(--app-space);
  padding: 0 var(--app-space);
  border-top: 4px solid var(--app-foreground);
  font-size: clamp(1.5rem, 7vw, 3rem);
  text-align: start;
  color: var(--app-foreground);
  background: none;
  transition: flex-grow 0.45s cubic-bezier(0.2, 0.9, 0.3, 1);
}
.band span {
  min-width: 0;
  overflow-wrap: anywhere;
}
.band b {
  font-size: 1.6em;
  font-variant-numeric: tabular-nums;
}
.band[aria-pressed="true"] {
  color: var(--app-on-accent);
  background: var(--app-accent);
}
.band[aria-pressed="true"]:focus-visible {
  outline-color: var(--app-on-accent);
}
.vote footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--app-space);
  padding: 12px var(--app-space) calc(12px + env(safe-area-inset-bottom));
  border-top: 4px solid var(--app-foreground);
}
.vote footer p {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 700;
}
.note {
  padding: calc(var(--app-space) * 2) var(--app-space);
  font-size: 1.5rem;
  font-weight: 700;
}
.note a {
  color: inherit;
}
@media (prefers-reduced-motion: reduce) {
  .band {
    transition: none;
  }
}
```

### `/app/src/App.tsx`

Holds which of the two screens to show.

```tsx
import { Ask } from "./Ask";
import { Vote } from "./Vote";

/** With ?room= in the address people vote; without it someone asks. */
export default function App() {
  const room = new URLSearchParams(location.search).get("room");
  return room ? <Vote room={room} /> : <Ask />;
}
```

### `/app/src/Ask.tsx`

Holds the screen that asks a question.

```tsx
import { useState, type FormEvent } from "react";
import { LONGEST, MOST_OPTIONS } from "./shared";

export function Ask() {
  const [options, setOptions] = useState(["", ""]);
  const [problem, setProblem] = useState("");
  const [isBusy, setIsBusy] = useState(false);

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const question = new FormData(event.currentTarget).get("question");
    setIsBusy(true);
    setProblem("");
    try {
      const response = await fetch("/api/rooms", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ question, options }),
      });
      const answer = (await response.json()) as { id?: string; error?: string };
      if (answer.id) return location.assign(`/?room=${answer.id}`);
      setProblem(answer.error ?? "That did not work. Try again.");
    } catch {
      setProblem("No connection. Your question is still here; try again.");
    }
    setIsBusy(false);
  }

  return (
    <form className="ask" onSubmit={submit}>
      <h1>
        <label htmlFor="question">Ask the room</label>
      </h1>
      <textarea
        id="question"
        name="question"
        rows={3}
        required
        maxLength={LONGEST.question}
        placeholder="Where do we eat on Friday?"
      />
      {options.map((option, place) => (
        <input
          key={place}
          aria-label={`Answer ${place + 1}`}
          placeholder={
            ["The noodle place", "The park"][place] ?? "Another answer"
          }
          required={place < 2}
          maxLength={LONGEST.option}
          value={option}
          onChange={({ target }) =>
            setOptions(
              options.map((one, at) => (at === place ? target.value : one)),
            )
          }
        />
      ))}
      {options.length < MOST_OPTIONS && (
        <button
          type="button"
          className="quiet"
          onClick={() => setOptions([...options, ""])}
        >
          One more answer
        </button>
      )}
      {problem && <p role="alert">{problem}</p>}
      <button type="submit" disabled={isBusy}>
        Open the vote
      </button>
    </form>
  );
}
```

### `/app/src/Vote.tsx`

Holds the screen where the votes come in.

```tsx
import { useState } from "react";
import { useRoom } from "./useRoom";

export function Vote({ room }: { room: string }) {
  const { news, isLive, choice, vote } = useRoom(room);
  const [isCopied, setIsCopied] = useState(false);
  if (!news)
    return (
      <p className="note">{isLive ? "Opening the vote…" : "Connecting…"}</p>
    );
  if (news.type === "missing")
    return (
      <div className="note">
        <p>There is no vote at this address.</p>
        <a href="/">Ask your own question</a>
      </div>
    );

  const { poll, counts } = news;
  const all = counts.reduce((sum, count) => sum + count, 0);
  async function invite() {
    if (navigator.share)
      return navigator
        .share({ title: poll.question, url: location.href })
        .catch(() => {});
    await navigator.clipboard.writeText(location.href);
    setIsCopied(true);
  }

  return (
    <main className="vote">
      <header>
        <h1>{poll.question}</h1>
      </header>
      {poll.options.map((option, place) => (
        <button
          key={place}
          type="button"
          className="band"
          aria-pressed={choice === place}
          disabled={!isLive}
          // The answers share the screen as the room shares its votes.
          style={{ flexGrow: 1 + (all ? (counts[place]! / all) * 6 : 0) }}
          onClick={() => vote(place)}
        >
          <span>{option}</span>
          <b aria-label={`${counts[place]} votes`}>{counts[place]}</b>
        </button>
      ))}
      <footer>
        <p role="status">
          {!isLive
            ? "Connection lost. Coming back…"
            : choice === null
              ? "Tap an answer"
              : "Tap another to change your vote"}
        </p>
        <button type="button" onClick={invite}>
          {isCopied ? "Link copied" : "Invite"}
        </button>
      </footer>
    </main>
  );
}
```

### `/app/src/useRoom.ts`

Holds the live line to the room, which comes back when it breaks.

```ts
import { useEffect, useRef, useState } from "react";
import type { FromRoom, ToRoom } from "./shared";

/** This browser's own secret, so that it counts once and can change its mind. */
function voterId() {
  const kept = localStorage.getItem("voter");
  if (kept) return kept;
  const made = crypto.randomUUID();
  localStorage.setItem("voter", made);
  return made;
}

/** The room as it is now, over a line that comes back when it breaks. */
export function useRoom(room: string) {
  const [news, setNews] = useState<FromRoom | null>(null);
  const [isLive, setIsLive] = useState(false);
  const [choice, setChoice] = useState<number | null>(() => {
    const kept = localStorage.getItem(`choice-${room}`);
    return kept === null ? null : Number(kept);
  });
  const line = useRef<WebSocket | null>(null);

  useEffect(() => {
    let isOver = false;
    let tries = 0;
    let timer: ReturnType<typeof setTimeout>;
    function connect() {
      const socket = new WebSocket(`wss://${location.host}/ws/rooms/${room}`);
      line.current = socket;
      socket.onopen = () => {
        tries = 0;
        setIsLive(true);
      };
      socket.onmessage = ({ data }) => setNews(JSON.parse(data));
      socket.onclose = () => {
        setIsLive(false);
        if (isOver) return;
        // Sooner at first, then at most every ten seconds.
        timer = setTimeout(connect, Math.min(10_000, 500 * 2 ** tries++));
      };
    }
    connect();
    return () => {
      isOver = true;
      clearTimeout(timer);
      line.current?.close();
    };
  }, [room]);

  return {
    news,
    isLive,
    choice,
    vote(next: number) {
      const said: ToRoom = { type: "vote", voter: voterId(), choice: next };
      line.current?.send(JSON.stringify(said));
      localStorage.setItem(`choice-${room}`, String(next));
      setChoice(next);
    },
  };
}
```

### `/app/src/server.ts`

Holds the route that opens a room.

```ts
export { Room } from "./objects/Room";

interface Env {
  ROOMS: DurableObjectNamespace;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { pathname } = new URL(request.url);

    if (pathname === "/api/rooms" && request.method === "POST") {
      const id = crypto.randomUUID().slice(0, 8);
      const made = await env.ROOMS.getByName(id).fetch(
        new Request("https://room/", {
          method: "POST",
          body: await request.text(),
        }),
      );
      return made.ok
        ? Response.json({ id }, { status: 201 })
        : Response.json(
            { error: "Write a question and at least two answers." },
            { status: 400 },
          );
    }

    const room = pathname.match(/^\/ws\/rooms\/([\w-]{8})$/)?.[1];
    if (room && request.headers.get("Upgrade")?.toLowerCase() === "websocket")
      return env.ROOMS.getByName(room).fetch(request);

    return new Response("Not found", { status: 404 });
  },
};
```

### `/app/src/objects/Room.ts`

Holds the room: it keeps the votes and tells everyone.

```ts
import { DurableObject } from "cloudflare:workers";
import { readPoll, type FromRoom, type Poll, type ToRoom } from "../shared";

/** All votes are kept as one value, which has room for about this many. */
const MOST_VOTERS = 2_000;

/** One room: its question, who voted for what, and everyone looking at it. */
export class Room extends DurableObject {
  private poll: Poll | undefined;
  /** The choice of each voter, by a secret their browser made up. */
  private votes: Record<string, number> = {};

  constructor(ctx: DurableObjectState, env: unknown) {
    super(ctx, env as never);
    // A room that slept wakes with an empty memory: read it back first.
    void ctx.blockConcurrencyWhile(async () => {
      this.poll = await ctx.storage.get<Poll>("poll");
      this.votes =
        (await ctx.storage.get<Record<string, number>>("votes")) ?? {};
    });
  }

  async fetch(request: Request): Promise<Response> {
    if (request.headers.get("Upgrade")?.toLowerCase() === "websocket") {
      const { 0: browser, 1: here } = new WebSocketPair();
      this.ctx.acceptWebSocket(here);
      here.send(JSON.stringify(this.news()));
      return new Response(null, { status: 101, webSocket: browser });
    }
    // Only the Worker sends this, for a room it has just named.
    const poll = readPoll(await request.json().catch(() => null));
    if (!poll) return new Response("Not a poll", { status: 400 });
    if (this.poll) return new Response("Taken", { status: 409 });
    await this.ctx.storage.put("poll", poll);
    this.poll = poll;
    return new Response(null, { status: 201 });
  }

  async webSocketMessage(_from: WebSocket, message: string | ArrayBuffer) {
    let said: Partial<ToRoom>;
    try {
      said = JSON.parse(String(message)) ?? {};
    } catch {
      return;
    }
    const { type, voter, choice } = said;
    if (type !== "vote" || !Number.isInteger(choice)) return;
    if (!this.poll?.options[choice!]) return;
    if (typeof voter !== "string" || !/^[\w-]{36}$/.test(voter)) return;
    const isNew = !Object.hasOwn(this.votes, voter);
    if (isNew && Object.keys(this.votes).length >= MOST_VOTERS) return;
    this.votes[voter] = choice!;
    // Saved before anyone sees it.
    await this.ctx.storage.put("votes", this.votes);
    const news = JSON.stringify(this.news());
    for (const socket of this.ctx.getWebSockets()) socket.send(news);
  }

  private news(): FromRoom {
    if (!this.poll) return { type: "missing" };
    const counts = this.poll.options.map(() => 0);
    for (const choice of Object.values(this.votes)) counts[choice]! += 1;
    return { type: "votes", poll: this.poll, counts };
  }
}
```

### `/app/firecloud.json`

Holds the manifest with the room; copy `assets`, `websocket_routes` and `bindings` into the one your App has.

```json
{
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*", "/ws/*"]
  },
  "websocket_routes": [
    {
      "pattern": "/ws/rooms/:roomId",
      "binding": "ROOMS",
      "objectId": ":roomId"
    }
  ],
  "bindings": [
    { "type": "durable_object_namespace", "name": "ROOMS", "className": "Room" }
  ],
  "firecloudTemplate": {
    "title": "Show of Hands",
    "description": "Ask a room one question and watch the votes come in."
  }
}
```

### `/app/tests/vote.spec.ts`

Holds the browser tests, with a second person.

```ts
import { expect, test } from "@playwright/test";

test("two people see each other's votes at once", async ({
  page,
  browser,
  baseURL,
}) => {
  await page.goto("/");
  await page.getByLabel("Ask the room").fill("Tea or coffee?");
  await page.getByLabel("Answer 1").fill("Tea");
  await page.getByLabel("Answer 2").fill("Coffee");
  await page.getByRole("button", { name: "Open the vote" }).click();
  await expect(page.getByRole("heading")).toHaveText("Tea or coffee?");

  const other = await (await browser.newContext({ baseURL })).newPage();
  await other.goto(new URL(page.url()).search);
  await other.getByRole("button", { name: /Coffee/ }).click();
  await expect(page.getByRole("button", { name: /Coffee 1/ })).toBeVisible();

  // Changing one's mind moves the vote; it does not add one.
  await other.getByRole("button", { name: /Tea/ }).click();
  await expect(page.getByRole("button", { name: /Tea 1/ })).toBeVisible();
  await expect(page.getByRole("button", { name: /Coffee 0/ })).toBeVisible();

  await page.reload();
  await expect(page.getByRole("button", { name: /Tea 1/ })).toBeVisible();
});

test("an address without a vote says so", async ({ page }) => {
  await page.goto("/?room=nothing0");
  await expect(
    page.getByText("There is no vote at this address."),
  ).toBeVisible();
});

test("a question needs two answers", async ({ request }) => {
  const answer = await request.post("/api/rooms", {
    data: { question: "Really?", options: ["Yes", " "] },
  });
  expect(answer.status()).toBe(400);
});
```

<!-- FIRECLOUD_RECIPE_LIVE_VOTE_END -->

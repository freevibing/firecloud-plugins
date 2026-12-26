# Recipe: a shared list with a database

"Long Table", who brings what to a street party. Anyone with the link can add a thing,
and say that they will bring it.

- **Uses**: a database, the `d1` binding `DB`, with one table.
- **The look**: a checked tablecloth across the top, in CSS.
- **Worth keeping**: of two people who press at once, only one gets the thing, because the
  database decides in one statement. The other is told and sees the new list.
- **Not included**: sign-in. Everyone with the link can change everything, and a name is
  only what someone typed. Add sign-in before you keep anything private.

## What to change first

1. `src/shared.ts`, the table and `src/server.ts`: what one row is, and the limits.
2. `src/App.tsx`: the words, and what someone does with a row.
3. `src/theme.css` and the cloth in `src/styles.css`.

For a table that already holds data, add a new migration; never change an old one.

## Files

<!-- FIRECLOUD_RECIPE_BRING_LIST_START -->

### `/app/src/shared.ts`

Holds the limits that the browser and the server share.

```ts
/** What the browser and the server agree on. */
export type Item = { id: string; what: string; who: string | null };

export const LONGEST = { what: 60, who: 30 };
export const MOST_ITEMS = 200;
```

### `/app/src/theme.css`

Holds the Style: colours, lettering and corners, light and dark.

```css
/* Style: Tablecloth */
:root {
  --app-background: #f4f7ff;
  --app-card: #ffffff;
  --app-foreground: #142046;
  --app-accent: #2447b5;
  --app-on-accent: #ffffff;
  --app-font: system-ui, sans-serif;
  --app-heading-font:
    ui-rounded, "SF Pro Rounded", "Arial Rounded MT Bold", "Nunito", system-ui,
    sans-serif;
  --app-heading-weight: 800;
  --app-corner: 10px;
  --app-button-corner: 10px;
  --app-space: 16px;
  --app-shadow: 0 1px 3px rgb(0 0 0 / 0.14);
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
  --app-background: #0d1430;
  --app-card: #18214a;
  --app-foreground: #e8edff;
  --app-accent: #a9bcff;
  --app-on-accent: #000000;
}
```

### `/app/src/styles.css`

Holds the App's own CSS, to give as `styles` when you create the App.

```css
main {
  display: grid;
  gap: calc(var(--app-space) * 1.5);
  max-width: 620px;
  margin: 0 auto;
  padding: 0 var(--app-space)
    calc(var(--app-space) * 2 + env(safe-area-inset-bottom));
}
/* A checked tablecloth hangs over the top edge. */
header {
  --check: color-mix(in srgb, var(--app-accent) 45%, transparent);
  margin: 0 calc(var(--app-space) * -1);
  padding-top: 132px;
  background:
    linear-gradient(90deg, var(--check) 50%, transparent 50%) 0 0 / 44px 110px
      repeat-x,
    repeating-linear-gradient(var(--check) 0 22px, transparent 22px 44px) 0 0 /
      100% 110px no-repeat;
  text-align: center;
}
h1 {
  margin: 0;
  font-size: 2.75rem;
  line-height: 1;
}
header p {
  margin: 8px var(--app-space) 0;
  color: var(--app-muted);
}
h2 {
  margin: 0 0 8px;
  font-size: 1.25rem;
}
ul {
  display: grid;
  gap: 8px;
  margin: 0;
  padding: 0;
  list-style: none;
}
li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--app-space);
  min-height: 60px;
  padding: 8px 8px 8px var(--app-space);
  border-radius: var(--app-corner);
  background: var(--app-card);
  box-shadow: var(--app-shadow);
}
li span {
  min-width: 0;
  overflow-wrap: anywhere;
}
b {
  display: block;
  font-size: 0.875rem;
  color: var(--app-accent);
}
.taken li {
  background: none;
  box-shadow: inset 0 0 0 1px var(--app-line);
}
button {
  flex: none;
  min-height: 44px;
  padding: 0 16px;
  border: 0;
  border-radius: var(--app-button-corner);
  font-weight: 700;
  color: var(--app-on-accent);
  background: var(--app-accent);
  cursor: pointer;
}
.taken button,
[role="alert"] button {
  color: var(--app-foreground);
  background: var(--app-field);
}
:is(button, input):focus-visible {
  outline: 3px solid var(--app-accent);
  outline-offset: 2px;
}
input {
  width: 100%;
  min-height: 48px;
  padding: 0 14px;
  border: 1px solid var(--app-line);
  border-radius: var(--app-button-corner);
  color: inherit;
  background: var(--app-field);
}
::placeholder {
  color: var(--app-muted);
  opacity: 1;
}
.name {
  display: grid;
  gap: 6px;
  font-weight: 700;
}
form {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}
form button {
  min-height: 48px;
}
.none {
  margin: 0;
  color: var(--app-muted);
}
[role="alert"] {
  margin: 0;
  color: light-dark(#a1161b, #ffb1ab);
}
```

### `/app/src/App.tsx`

Holds the page.

```tsx
import { useRef, useState, type FormEvent } from "react";
import { LONGEST } from "./shared";
import { useItems } from "./useItems";

const NAME = "long-table-name";

export default function App() {
  const { items, problem, retry, add, take, giveBack } = useItems();
  const [name, setName] = useState(() => localStorage.getItem(NAME) ?? "");
  const [what, setWhat] = useState("");
  const nameField = useRef<HTMLInputElement>(null);
  const open = items?.filter(({ who }) => !who) ?? [];
  const taken = items?.filter(({ who }) => who) ?? [];

  async function submit(event: FormEvent) {
    event.preventDefault();
    if (await add(what)) setWhat("");
  }
  function bring(id: string) {
    if (!name.trim()) return nameField.current?.focus();
    localStorage.setItem(NAME, name.trim());
    void take(id, name);
  }

  return (
    <main>
      <header>
        <h1>Long Table</h1>
        <p>Saturday 19 June, from five, in Weaver Street</p>
      </header>
      <label className="name">
        Your name
        <input
          ref={nameField}
          value={name}
          maxLength={LONGEST.who}
          autoComplete="given-name"
          onChange={(event) => setName(event.target.value)}
        />
      </label>
      {problem && (
        <p role="alert">
          {problem} {!items && <button onClick={retry}>Try again</button>}
        </p>
      )}
      <section aria-labelledby="open">
        <h2 id="open">Still needed</h2>
        {items && !open.length && (
          <p className="none">
            {taken.length
              ? "Everything has someone."
              : "The table is empty. Write down the first thing it needs."}
          </p>
        )}
        <ul>
          {open.map(({ id, what }) => (
            <li key={id}>
              <span>{what}</span>
              <button onClick={() => bring(id)}>I'll bring it</button>
            </li>
          ))}
        </ul>
        <form onSubmit={submit}>
          <input
            aria-label="What else is needed"
            placeholder="Bread, a speaker…"
            value={what}
            maxLength={LONGEST.what}
            required
            onChange={(event) => setWhat(event.target.value)}
          />
          <button type="submit">Add</button>
        </form>
      </section>
      {taken.length > 0 && (
        <section aria-labelledby="taken">
          <h2 id="taken">On its way</h2>
          <ul className="taken">
            {taken.map(({ id, what, who }) => (
              <li key={id}>
                <span>
                  {what} <b>{who}</b>
                </span>
                <button
                  aria-label={`${what} is needed again`}
                  onClick={() => giveBack(id)}
                >
                  Undo
                </button>
              </li>
            ))}
          </ul>
        </section>
      )}
    </main>
  );
}
```

### `/app/src/useItems.ts`

Holds the list in the browser: load, change, say what went wrong.

```ts
import { useCallback, useEffect, useState } from "react";
import type { Item } from "./shared";

/** The list as the server has it, and the one way to change it. */
export function useItems() {
  const [items, setItems] = useState<Item[] | null>(null);
  const [problem, setProblem] = useState("");

  const load = useCallback(async () => {
    try {
      const response = await fetch("/api/items");
      if (!response.ok) throw new Error();
      setItems(await response.json());
      return true;
    } catch {
      setProblem("The list could not be loaded. Check your connection.");
      return false;
    }
  }, []);

  useEffect(() => {
    void load();
    // Others change the list too: look again now and then, while it is open.
    const look = () => {
      if (document.visibilityState === "visible") void load();
    };
    const timer = setInterval(look, 15_000);
    document.addEventListener("visibilitychange", look);
    return () => {
      clearInterval(timer);
      document.removeEventListener("visibilitychange", look);
    };
  }, [load]);

  /** Sends one change, then shows what the server made of it. */
  async function change(path: string, method: string, body?: object) {
    setProblem("");
    let isDone = false;
    try {
      const response = await fetch(`/api/items${path}`, {
        method,
        ...(body && {
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(body),
        }),
      });
      isDone = response.ok;
      if (!isDone) {
        const { error } = (await response.json()) as { error: string };
        setProblem(error);
      }
    } catch {
      setProblem("That was not saved. Check your connection and try again.");
    }
    await load();
    return isDone;
  }

  return {
    items,
    problem,
    retry: async () => {
      if (await load()) setProblem("");
    },
    add: (what: string) => change("", "POST", { what }),
    take: (id: string, who: string) => change(`/${id}/who`, "PUT", { who }),
    giveBack: (id: string) => change(`/${id}/who`, "DELETE"),
  };
}
```

### `/app/src/server.ts`

Holds the server routes and the database queries.

```ts
import { LONGEST, MOST_ITEMS } from "./shared";

interface Env {
  DB: D1Database;
}

const say = (error: string, status: number) =>
  Response.json({ error }, { status });

/** One field of the request as tidy text, or null when it is not usable. */
async function textFrom(request: Request, name: keyof typeof LONGEST) {
  const body: unknown = await request.json().catch(() => null);
  const value = (body as Record<string, unknown> | null)?.[name];
  if (typeof value !== "string") return null;
  const text = value.trim();
  return text && text.length <= LONGEST[name] ? text : null;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { pathname } = new URL(request.url);
    const { method } = request;

    if (pathname === "/api/items" && method === "GET") {
      const { results } = await env.DB.prepare(
        "SELECT id, what, who FROM items ORDER BY created_at, id",
      ).all();
      return Response.json(results, {
        headers: { "Cache-Control": "no-store" },
      });
    }

    if (pathname === "/api/items" && method === "POST") {
      const what = await textFrom(request, "what");
      if (!what) return say("Write what is needed, in a few words.", 400);
      const { meta } = await env.DB.prepare(
        `INSERT INTO items (id, what, created_at)
         SELECT ?, ?, ? WHERE (SELECT COUNT(*) FROM items) < ?`,
      )
        .bind(crypto.randomUUID(), what, Date.now(), MOST_ITEMS)
        .run();
      return meta.changes
        ? new Response(null, { status: 201 })
        : say("The list is full.", 409);
    }

    const id = pathname.match(/^\/api\/items\/([\w-]+)\/who$/)?.[1];
    if (id && method === "PUT") {
      const who = await textFrom(request, "who");
      if (!who) return say("Write your name first.", 400);
      // Only a free one: of two people who press at once, one gets it.
      const { meta } = await env.DB.prepare(
        "UPDATE items SET who = ? WHERE id = ? AND who IS NULL",
      )
        .bind(who, id)
        .run();
      return meta.changes
        ? new Response(null, { status: 204 })
        : say("Someone else was faster. Pick another one.", 409);
    }
    if (id && method === "DELETE") {
      await env.DB.prepare("UPDATE items SET who = NULL WHERE id = ?")
        .bind(id)
        .run();
      return new Response(null, { status: 204 });
    }

    return say("Not found", 404);
  },
};
```

### `/app/migrations/0001_items.sql`

Holds the table.

```sql
CREATE TABLE items (
  id TEXT PRIMARY KEY,
  what TEXT NOT NULL,
  who TEXT,
  created_at INTEGER NOT NULL
);
```

### `/app/migrations/0001_items.down.sql`

Holds the way back.

```sql
DROP TABLE items;
```

### `/app/firecloud.json`

Holds the manifest with the database; copy `assets` and `bindings` into the one your App has.

```json
{
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*"]
  },
  "bindings": [{ "type": "d1", "name": "DB", "migrations": ["migrations"] }],
  "firecloudTemplate": {
    "title": "Long Table",
    "description": "Who brings what to the street party, shared through one link."
  }
}
```

### `/app/tests/list.spec.ts`

Holds the browser tests, with a second person.

```ts
import { expect, test } from "@playwright/test";

test("an offer to bring something is there for everyone", async ({
  page,
  browser,
  baseURL,
}) => {
  await page.goto("/");
  await expect(page.getByText("The table is empty.")).toBeVisible();
  await page.getByLabel("What else is needed").fill("Bread");
  await page.getByRole("button", { name: "Add" }).click();
  await page.getByLabel("Your name").fill("Noor");
  await page.getByRole("button", { name: "I'll bring it" }).click();
  await expect(page.getByText("Noor")).toBeVisible();

  const other = await (await browser.newContext({ baseURL })).newPage();
  await other.goto("/");
  await expect(other.getByText("Noor")).toBeVisible();
  await other.getByRole("button", { name: "Bread is needed again" }).click();
  await expect(
    other.getByRole("button", { name: "I'll bring it" }),
  ).toBeVisible();
});

test("only one person gets it", async ({ request }) => {
  await request.post("/api/items", { data: { what: "Speaker" } });
  const items = await (await request.get("/api/items")).json();
  const { id } = items.find(
    (item: { what: string }) => item.what === "Speaker",
  );
  const answers = await Promise.all(
    ["Ada", "Ben"].map((who) =>
      request.put(`/api/items/${id}/who`, { data: { who } }),
    ),
  );
  expect(answers.map((answer) => answer.status()).sort()).toEqual([204, 409]);
});

test("refuses an empty name and an endless text", async ({ request }) => {
  const long = await request.post("/api/items", {
    data: { what: "x".repeat(61) },
  });
  expect(long.status()).toBe(400);
  const nameless = await request.put("/api/items/any/who", {
    data: { who: " " },
  });
  expect(nameless.status()).toBe(400);
});
```

<!-- FIRECLOUD_RECIPE_BRING_LIST_END -->

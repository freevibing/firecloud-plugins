# Recipe: a website for a place

"Hollow Lido", an outdoor pool. The first thing it says is whether the pool is open now,
in the pool's own time zone, because that is what a visitor came for.

- **Uses**: no server and no services.
- **The look**: the pool from above, with two lane ropes running down the page, in CSS.
- **Not included**: the words are not in the page's first HTML. For a site that has to be
  found in search, read "Public pages, search and link previews" in the
  `references/app-structure.md` of `apps-and-websites`.

## What to change first

1. `src/content.ts`: every word, time and price, and `TIME_ZONE`.
2. The first question. A restaurant's may be tonight's menu, a concert's the date.
3. `src/theme.css` and `.pool` in `src/styles.css`: the look belongs to a pool.

## Files

<!-- FIRECLOUD_RECIPE_PLACE_WEBSITE_START -->

### `/app/src/content.ts`

Holds everything the page says about the place.

```ts
/** Everything the page says about the place. Change this file first. */

/** Opening and closing time for each day, Sunday first; null is closed. */
export const HOURS: ([string, string] | null)[] = [
  ["09:00", "18:00"],
  null,
  ["06:30", "20:00"],
  ["06:30", "20:00"],
  ["06:30", "20:00"],
  ["06:30", "21:00"],
  ["09:00", "18:00"],
];
export const DAYS = [
  "Sunday",
  "Monday",
  "Tuesday",
  "Wednesday",
  "Thursday",
  "Friday",
  "Saturday",
];
/** The clock the times above are meant in, wherever the reader is. */
export const TIME_ZONE = "Europe/London";

export const PRICES = [
  { who: "Adult", price: "£6.50" },
  { who: "Under 16", price: "£3" },
  { who: "Ten swims", price: "£52" },
];

export const PLACE = {
  name: "Hollow Lido",
  line: "Fifty metres of cold water under open sky",
  address: "Mill Lane, Hollow Bridge",
  map: "https://www.openstreetmap.org/search?query=Mill%20Lane",
  phone: "01632 960 144",
};

export const BEFORE_YOU_COME = [
  {
    title: "The water is not heated",
    text: "It is 11° in May and 19° in August. Most people wear a wetsuit until June.",
  },
  {
    title: "Lanes until nine, then everyone",
    text: "Early mornings are for lengths. From nine, half the pool has no lanes.",
  },
  {
    title: "Hot showers, no lockers",
    text: "Leave valuables at the desk. Hooks and benches are along the south wall.",
  },
];
```

### `/app/src/theme.css`

Holds the Style: colours, lettering and corners, light and dark.

```css
/* Style: Open water */
:root {
  --app-background: #e4f3f6;
  --app-card: #ffffff;
  --app-foreground: #07303f;
  --app-accent: #b83216;
  --app-on-accent: #ffffff;
  --app-font: system-ui, sans-serif;
  --app-heading-font:
    "Avenir Next Condensed", "Roboto Condensed", "Arial Narrow", system-ui,
    sans-serif;
  --app-heading-weight: 800;
  --app-corner: 0px;
  --app-button-corner: 4px;
  --app-space: 18px;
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
  --app-background: #06222d;
  --app-card: #0c3140;
  --app-foreground: #e2f3f7;
  --app-accent: #ff8f70;
  --app-on-accent: #000000;
}
```

### `/app/src/styles.css`

Holds the App's own CSS, to give as `styles` when you create the App.

```css
/* Words line up with the middle column on a wide screen. */
.pool,
footer {
  padding-inline: max(
    var(--app-space),
    calc((100% - 1040px) / 2 + var(--app-space))
  );
}
/* The pool from above: water, and lane ropes that run down the page. */
.pool {
  --water: #1184a7;
  display: grid;
  align-items: end;
  min-height: 78svh;
  padding-block: calc(var(--app-space) * 1.5);
  color: #ffffff;
  background:
    repeating-linear-gradient(
        to bottom,
        #ffffff 0 14px,
        var(--app-accent) 14px 28px
      )
      calc(100% - 28px) 0 / 6px 100% no-repeat,
    repeating-linear-gradient(
        to bottom,
        #ffffff 0 14px,
        var(--app-accent) 14px 28px
      )
      calc(100% - 92px) 0 / 6px 100% no-repeat,
    linear-gradient(to bottom, var(--water), #0a566f);
}
:root[data-theme="dark"] .pool {
  --water: #0d6886;
}
.pool-words {
  max-width: calc(100% - 100px);
}
.pool h1 {
  margin: 0;
  font-size: clamp(4.25rem, 21vw, 10.5rem);
  line-height: 0.82;
}
.pool p {
  max-width: 24ch;
  margin: var(--app-space) 0 0;
  font-size: 1.25rem;
  line-height: 1.35;
}
.pool .now {
  max-width: none;
  font-weight: 700;
}
main {
  display: grid;
  gap: calc(var(--app-space) * 3);
  max-width: 1040px;
  margin: 0 auto;
  padding: calc(var(--app-space) * 3) var(--app-space);
  line-height: 1.5;
}
h2 {
  margin: 0 0 var(--app-space);
  font-size: 2.25rem;
  line-height: 1;
}
h3 {
  margin: 0;
  font-size: 1.375rem;
}
table {
  width: 100%;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
}
th,
td {
  padding: 10px 0;
  border-bottom: 1px solid var(--app-line);
  font-weight: 400;
  text-align: start;
}
td {
  text-align: end;
}
tr[aria-current] > * {
  font-weight: 700;
  border-bottom: 3px solid var(--app-accent);
}
.prices {
  display: grid;
  grid-template-columns: repeat(3, auto);
  justify-content: space-between;
  gap: var(--app-space);
  margin: 0;
}
.prices dd {
  margin: 0;
  font: 800 2.5rem / 1.1 var(--app-heading-font);
}
.before {
  display: grid;
  gap: var(--app-space);
}
.before h2 {
  margin: 0;
}
.before p {
  margin: 4px 0 0;
  max-width: 60ch;
}
footer {
  display: grid;
  gap: 4px;
  padding-block: calc(var(--app-space) * 2)
    calc(var(--app-space) * 2 + env(safe-area-inset-bottom));
  color: #ffffff;
  background: #0a566f;
}
footer p {
  margin: 0;
}
footer a {
  display: flex;
  align-items: center;
  min-height: 44px;
  color: inherit;
}
@media (min-width: 800px) {
  main {
    grid-template-columns: 1fr 1fr;
  }
  .before {
    grid-column: 1 / -1;
    grid-template-columns: repeat(3, 1fr);
  }
  .before h2 {
    grid-column: 1 / -1;
  }
}
```

### `/app/src/App.tsx`

Holds the page.

```tsx
import { BEFORE_YOU_COME, DAYS, HOURS, PLACE, PRICES } from "./content";
import { openingNow } from "./opening";

/** The week from Monday; HOURS starts on Sunday, as dates do. */
const WEEK = [1, 2, 3, 4, 5, 6, 0];

export default function App() {
  const { day: today, isOpen, words } = openingNow();
  return (
    <>
      <header className="pool">
        <div className="pool-words">
          <h1>{PLACE.name}</h1>
          <p>{PLACE.line}</p>
          <p className="now" data-open={isOpen}>
            {words}
          </p>
        </div>
      </header>
      <main>
        <section aria-labelledby="times">
          <h2 id="times">Opening times</h2>
          <table>
            <tbody>
              {WEEK.map((day) => (
                <tr key={day} aria-current={day === today ? "date" : undefined}>
                  <th scope="row">{DAYS[day]}</th>
                  <td>{HOURS[day]?.join(" to ") ?? "Closed"}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </section>
        <section aria-labelledby="prices">
          <h2 id="prices">Prices</h2>
          <dl className="prices">
            {PRICES.map(({ who, price }) => (
              <div key={who}>
                <dt>{who}</dt>
                <dd>{price}</dd>
              </div>
            ))}
          </dl>
          <p>Pay at the desk, by card or in cash. No booking.</p>
        </section>
        <section className="before" aria-labelledby="before">
          <h2 id="before">Before you come</h2>
          {BEFORE_YOU_COME.map(({ title, text }) => (
            <div key={title}>
              <h3>{title}</h3>
              <p>{text}</p>
            </div>
          ))}
        </section>
      </main>
      <footer>
        <p>{PLACE.address}</p>
        <a href={PLACE.map} target="_blank" rel="noreferrer">
          Show on a map
        </a>
        <a href={`tel:${PLACE.phone.replaceAll(" ", "")}`}>
          Call {PLACE.phone}
        </a>
      </footer>
    </>
  );
}
```

### `/app/src/opening.ts`

Holds whether the place is open now, by its own clock.

```ts
import { DAYS, HOURS, TIME_ZONE } from "./content";

/** The day of the week and the time at the place itself. */
function nowThere(now: Date) {
  const parts = new Intl.DateTimeFormat("en-GB", {
    timeZone: TIME_ZONE,
    weekday: "long",
    hour: "2-digit",
    minute: "2-digit",
    hourCycle: "h23",
  }).formatToParts(now);
  const part = (type: string) =>
    parts.find((one) => one.type === type)?.value ?? "";
  return {
    day: DAYS.indexOf(part("weekday")),
    time: `${part("hour")}:${part("minute")}`,
  };
}

/** What someone wants to know first: is it open, and until when. */
export function openingNow(now = new Date()) {
  const { day, time } = nowThere(now);
  const today = HOURS[day];
  if (today && time >= today[0] && time < today[1])
    return { day, isOpen: true, words: `Open now, until ${today[1]}` };
  if (today && time < today[0])
    return { day, isOpen: false, words: `Opens today at ${today[0]}` };
  for (let ahead = 1; ahead <= 7; ahead += 1) {
    const next = (day + ahead) % 7;
    const hours = HOURS[next];
    if (hours) {
      const when = ahead === 1 ? "tomorrow" : `on ${DAYS[next]}`;
      return {
        day,
        isOpen: false,
        words: `Closed. Opens ${when} at ${hours[0]}`,
      };
    }
  }
  return { day, isOpen: false, words: "Closed for the season" };
}
```

### `/app/firecloud.json`

Holds the manifest; the one your App was created with has all of it already.

```json
{
  "assets": { "not_found_handling": "single-page-application" },
  "firecloudTemplate": {
    "title": "Hollow Lido",
    "description": "Opening times, prices and the way to an outdoor pool."
  }
}
```

### `/app/tests/website.spec.ts`

Holds the browser tests.

```ts
import { expect, test } from "@playwright/test";

test("says whether it is open, at the place's own time", async ({ page }) => {
  // A Tuesday at 07:00 in London, which is 06:00 UTC in summer.
  await page.clock.setFixedTime(new Date("2026-07-07T06:00:00Z"));
  await page.goto("/");
  await expect(page.getByText("Open now, until 20:00")).toBeVisible();
  await expect(page.locator('[aria-current="date"]')).toContainText("Tuesday");
});

test("names the next day it opens", async ({ page }) => {
  // Sunday evening; Monday is closed.
  await page.clock.setFixedTime(new Date("2026-07-05T19:00:00Z"));
  await page.goto("/");
  await expect(
    page.getByText("Closed. Opens on Tuesday at 06:30"),
  ).toBeVisible();
});

test("visitors on a phone can find the number to call without horizontal scrolling", async ({
  page,
}) => {
  await page.setViewportSize({ width: 360, height: 740 });
  await page.goto("/");
  const call = page.getByRole("link", { name: "Call 01632 960 144" });
  await expect(call).toBeVisible();
  await expect(call).toHaveAttribute("href", "tel:01632960144");
  const spare = await page.evaluate(
    () => document.documentElement.scrollWidth - innerWidth,
  );
  expect(spare).toBeLessThanOrEqual(0);
});
```

<!-- FIRECLOUD_RECIPE_PLACE_WEBSITE_END -->

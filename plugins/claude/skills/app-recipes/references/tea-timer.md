# Recipe: a tool for one device

"Steep", a tea timer. The tea in the glass darkens until it is ready, so the drawing is
also the progress bar.

- **Uses**: no server and no services. Choices stay on the device in `localStorage`.
- **The look**: a glass of tea on a pale leaf green, with one serif for all large words.
- **Worth keeping**: it counts to a moment, not in steps, so a phone that slept still shows
  the right time. The press on Start is what allows the sound later. The screen stays on.
- **Not included**: a sound while the page is closed. That needs a notification.

## What to change first

1. `src/teas.ts`: what can be timed, chosen or measured, and the limits.
2. The glass in `src/App.tsx` and `src/styles.css`: draw the thing your App is about, and
   let it show the progress.
3. `src/theme.css`: the colours and the lettering.

## Files

<!-- FIRECLOUD_RECIPE_TEA_TIMER_START -->

### `/app/src/teas.ts`

Holds what can be timed, and what this device remembers.

```ts
/** What can be timed. Change this file first. */
export const TEAS = [
  { id: "green", name: "Green", degrees: 75, seconds: 120, color: "#b9b53a" },
  { id: "white", name: "White", degrees: 80, seconds: 240, color: "#d9b866" },
  { id: "oolong", name: "Oolong", degrees: 90, seconds: 180, color: "#c77f2a" },
  { id: "black", name: "Black", degrees: 95, seconds: 210, color: "#8c3a16" },
  { id: "mint", name: "Mint", degrees: 100, seconds: 420, color: "#8fa83c" },
];
export type Tea = (typeof TEAS)[number];

export const SHORTEST = 30;
export const LONGEST = 900;

/** 135 as "2:15". */
export function clock(seconds: number) {
  const whole = Math.max(0, Math.ceil(seconds));
  return `${Math.floor(whole / 60)}:${String(whole % 60).padStart(2, "0")}`;
}

const KEY = "steep";
type Saved = { tea: string; times: Record<string, number> };

/** The last tea and the person's own times, kept on this device. */
export function readSaved(): Saved {
  try {
    const saved = JSON.parse(localStorage.getItem(KEY) ?? "{}");
    return { tea: saved.tea ?? TEAS[0]!.id, times: saved.times ?? {} };
  } catch {
    // A browser that keeps nothing still times tea.
    return { tea: TEAS[0]!.id, times: {} };
  }
}

export function save(saved: Saved) {
  try {
    localStorage.setItem(KEY, JSON.stringify(saved));
  } catch {
    // Nothing is lost but the memory of it.
  }
}
```

### `/app/src/theme.css`

Holds the Style: colours, lettering and corners, light and dark.

```css
/* Style: Leaf */
:root {
  --app-background: #e8f0e2;
  --app-card: #f7faf4;
  --app-foreground: #1c2b1d;
  --app-accent: #2c6239;
  --app-on-accent: #ffffff;
  --app-font: system-ui, sans-serif;
  --app-heading-font: ui-serif, "Iowan Old Style", Georgia, serif;
  --app-heading-weight: 500;
  --app-corner: 28px;
  --app-button-corner: 99px;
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
  --app-background: #101a11;
  --app-card: #1a271b;
  --app-foreground: #e5efe0;
  --app-accent: #9fd0a3;
  --app-on-accent: #000000;
}
```

### `/app/src/styles.css`

Holds the App's own CSS, to give as `styles` when you create the App.

```css
main {
  display: grid;
  grid-template-rows: auto 1fr auto auto auto auto;
  justify-items: center;
  gap: var(--app-space);
  width: min(100%, 460px);
  height: 100dvh;
  min-height: 560px;
  margin: 0 auto;
  padding: calc(var(--app-space) * 1.5) var(--app-space)
    calc(var(--app-space) + env(safe-area-inset-bottom));
  text-align: center;
}
/* Room for two lines, so the glass stays put when the words change. */
h1 {
  display: grid;
  align-items: end;
  min-height: 2.2em;
  margin: 0;
  font-size: 2.25rem;
  line-height: 1.1;
}
/* The tea darkens in the glass: this is the progress bar. */
.glass {
  display: grid;
  align-items: end;
  width: min(62vw, 240px);
  height: 100%;
  max-height: 320px;
  align-self: center;
  overflow: hidden;
  border: 3px solid var(--app-foreground);
  border-top: 0;
  border-radius: 6px 6px 84px 84px;
  background: var(--app-card);
}
.tea {
  height: 82%;
  background: color-mix(
    in srgb,
    var(--tea) calc(8% + var(--share) * 92%),
    var(--app-card)
  );
  transition: background 0.3s linear;
}
.time {
  display: flex;
  align-items: center;
  gap: var(--app-space);
}
.time p {
  min-width: 4.6ch;
  margin: 0;
  font: var(--app-heading-weight) 4rem / 1 var(--app-heading-font);
  font-variant-numeric: tabular-nums;
}
.hint {
  margin: 0;
  color: var(--app-muted);
}
button {
  min-height: 48px;
  border: 0;
  border-radius: var(--app-button-corner);
  color: inherit;
  background: var(--app-field);
  cursor: pointer;
}
button:focus-visible {
  outline: 3px solid var(--app-accent);
  outline-offset: 3px;
}
button:disabled {
  cursor: default;
}
.time button {
  width: 48px;
  font-size: 1.5rem;
}
/* While the tea steeps, only what matters stays. */
.time button,
.teas {
  transition: opacity 0.2s;
}
[data-busy="true"] .time button,
[data-busy="true"] .teas {
  opacity: 0;
}
.teas {
  display: flex;
  justify-content: center;
  width: 100%;
}
.teas button {
  display: grid;
  flex: 1;
  justify-items: center;
  gap: 6px;
  min-height: 64px;
  padding: 8px 0;
  font-size: 0.875rem;
  background: none;
}
.teas span {
  width: 28px;
  height: 28px;
  border-radius: 50%;
}
.teas [aria-pressed="true"] {
  font-weight: 700;
}
.teas [aria-pressed="true"] span {
  outline: 3px solid var(--app-foreground);
  outline-offset: 3px;
}
.go {
  width: 100%;
  min-height: 56px;
  font-weight: 600;
  color: var(--app-on-accent);
  background: var(--app-accent);
}
@media (prefers-reduced-motion: reduce) {
  * {
    transition: none !important;
  }
}
```

### `/app/src/App.tsx`

Holds the one screen.

```tsx
import { useState, type CSSProperties } from "react";
import { clock, LONGEST, readSaved, save, SHORTEST, TEAS } from "./teas";
import { useSteep } from "./useSteep";

export default function App() {
  const [saved, setSaved] = useState(readSaved);
  const tea = TEAS.find(({ id }) => id === saved.tea) ?? TEAS[0]!;
  const seconds = saved.times[tea.id] ?? tea.seconds;
  const { left, share, isReady, isSteeping, start, stop } = useSteep(seconds);
  const isBusy = isSteeping || isReady;

  function keep(next: typeof saved) {
    setSaved(next);
    save(next);
  }
  function change(by: number) {
    const time = Math.min(LONGEST, Math.max(SHORTEST, seconds + by));
    keep({ ...saved, times: { ...saved.times, [tea.id]: time } });
  }

  return (
    <main
      style={{ "--tea": tea.color, "--share": share } as CSSProperties}
      data-busy={isBusy}
    >
      <h1>
        {isReady ? `Your ${tea.name.toLowerCase()} tea is ready` : tea.name}
      </h1>
      <div className="glass" aria-hidden="true">
        <div className="tea" />
      </div>
      <div className="time">
        <button
          type="button"
          aria-label="15 seconds less"
          disabled={isBusy || seconds <= SHORTEST}
          onClick={() => change(-15)}
        >
          −
        </button>
        <p role="timer">{clock(left)}</p>
        <button
          type="button"
          aria-label="15 seconds more"
          disabled={isBusy || seconds >= LONGEST}
          onClick={() => change(15)}
        >
          +
        </button>
      </div>
      <p className="hint">
        {isReady ? "Take the leaves out now." : `Water at ${tea.degrees}°`}
      </p>
      <div className="teas" role="group" aria-label="Tea">
        {TEAS.map(({ id, name, color }) => (
          <button
            key={id}
            type="button"
            aria-pressed={id === tea.id}
            disabled={isBusy}
            onClick={() => keep({ ...saved, tea: id })}
          >
            <span style={{ background: color }} />
            {name}
          </button>
        ))}
      </div>
      <button type="button" className="go" onClick={isBusy ? stop : start}>
        {isReady ? "Make another" : isSteeping ? "Stop" : "Start"}
      </button>
    </main>
  );
}
```

### `/app/src/useSteep.ts`

Holds the countdown, the sound and the screen that stays on.

```ts
import { useEffect, useRef, useState } from "react";

/** Three soft notes. The sound was allowed by the press on Start. */
function ring(sound: AudioContext) {
  for (const [place, pitch] of [523, 659, 784].entries()) {
    const at = sound.currentTime + place * 0.35;
    const tone = sound.createOscillator();
    const loud = sound.createGain();
    tone.frequency.value = pitch;
    loud.gain.setValueAtTime(0.0001, at);
    loud.gain.exponentialRampToValueAtTime(0.25, at + 0.03);
    loud.gain.exponentialRampToValueAtTime(0.0001, at + 1.4);
    tone.connect(loud).connect(sound.destination);
    tone.start(at);
    tone.stop(at + 1.5);
  }
}

/**
 * Counts to a moment, not in steps: a phone that slept in between still
 * shows the right time when it wakes.
 */
export function useSteep(seconds: number) {
  const [endsAt, setEndsAt] = useState<number | null>(null);
  const [now, setNow] = useState(0);
  const sound = useRef<AudioContext | null>(null);
  const left = endsAt === null ? seconds : Math.max(0, (endsAt - now) / 1000);
  const isReady = endsAt !== null && left === 0;
  const isSteeping = endsAt !== null && !isReady;

  useEffect(() => {
    if (!isSteeping) return;
    const timer = setInterval(() => setNow(Date.now()), 200);
    // The screen stays on while the tea steeps, where the browser allows it.
    let isOver = false;
    let lock: WakeLockSentinel | undefined;
    navigator.wakeLock?.request("screen").then(
      (given) => (isOver ? void given.release() : (lock = given)),
      () => {},
    );
    return () => {
      isOver = true;
      clearInterval(timer);
      void lock?.release();
    };
  }, [isSteeping]);

  useEffect(() => {
    if (!isReady) return;
    if (sound.current) ring(sound.current);
    navigator.vibrate?.([200, 100, 200]);
  }, [isReady]);

  return {
    left,
    isReady,
    isSteeping,
    share: 1 - left / seconds,
    start() {
      sound.current ??= new AudioContext();
      void sound.current.resume();
      setNow(Date.now());
      setEndsAt(Date.now() + seconds * 1000);
    },
    stop: () => setEndsAt(null),
  };
}
```

### `/app/firecloud.json`

Holds the manifest; the one your App was created with has all of it already.

```json
{
  "assets": { "not_found_handling": "single-page-application" },
  "firecloudTemplate": {
    "title": "Steep",
    "description": "Pick a tea and see it darken until it is ready."
  }
}
```

### `/app/tests/timer.spec.ts`

Holds the browser tests.

```ts
import { expect, test } from "@playwright/test";

test("counts down and says when the tea is ready", async ({ page }) => {
  await page.clock.install();
  await page.goto("/");
  await page.getByRole("button", { name: "Black" }).click();
  await expect(page.getByRole("timer")).toHaveText("3:30");
  await page.getByRole("button", { name: "Start" }).click();
  await page.clock.runFor(60_000);
  await expect(page.getByRole("timer")).toHaveText("2:30");
  // A phone that slept: the time jumps, the count does not fall behind.
  await page.clock.fastForward(150_000);
  await expect(page.getByRole("heading")).toHaveText("Your black tea is ready");
  await page.getByRole("button", { name: "Make another" }).click();
  await expect(page.getByRole("timer")).toHaveText("3:30");
});

test("keeps the tea and the person's own time", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("button", { name: "Oolong" }).click();
  await page.getByRole("button", { name: "15 seconds more" }).click();
  await expect(page.getByRole("timer")).toHaveText("3:15");
  await page.reload();
  await expect(page.getByRole("heading")).toHaveText("Oolong");
  await expect(page.getByRole("timer")).toHaveText("3:15");
});
```

<!-- FIRECLOUD_RECIPE_TEA_TIMER_END -->

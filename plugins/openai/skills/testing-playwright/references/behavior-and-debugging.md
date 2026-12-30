# Design meaningful checks and diagnose failures

## Investigate failures

Collect failure diagnostics with the available tools; do not ask the person to
inspect DevTools or paste logs. For active diagnosis and temporary instrumentation,
read the `apps-and-websites` resource `references/debug-and-browse.md`. It owns
the debugging loop. Use these
assertion recipes for regression checks after the fix.

## Behavioral tests only

Test what a person can do or what an API returns. For example, if people can
reach their saved items and remove one, start with a single saved item, open
the collection, remove it and check that the change persists.

```ts
await page.goto("/");
await page.getByRole("link", { name: "Saved" }).click();
const item = page.getByText("River walk", { exact: true });
await expect(item).toBeVisible();
await page.getByRole("button", { name: "Remove River walk" }).click();
await expect(item).not.toBeVisible();
await page.reload();
await expect(page.getByText("No saved items")).toBeVisible();
```

This works with the link in a sidebar or a toolbar. A count of navigation
links or a check for `position: fixed` would reject legitimate redesigns and
could still pass with a broken link. If controls must remain reachable while
scrolling, scroll and use them. Check the behavior at the widths in question.

When a redesign breaks an old test, retain the promised outcome. Update how
the test reaches it. Fix a lost capability in the App.

Prefer selectors in this order:

1. role + accessible name, but only when the exact accessible name is verified from the UI you built
2. label
3. visible text
4. test id only when the UI has no accessible semantic handle
5. CSS selectors only as a last resort

Do not invent exact button/link names in tests. If a flow label may vary (for
example "Join", "Join room", "Start", "Save", "Join the party"), use a regex
that matches the actual UI text you rendered, or add stable accessible
labels/test ids in the app and test those. A prior visible text assertion such as
`getByText(/Join the party/i)` does not prove there is a button with that
accessible name; click the actual button locator.

For optional setup flows in generated apps, avoid mandatory clicks on controls
that may not exist. Prefer a guarded setup helper with a short timeout, then test
the core behavior:

```ts
const nameInput = page
  .getByPlaceholder(/name|nickname/i)
  .or(page.getByLabel(/name|nickname/i))
  .first();
if (await nameInput.count()) await nameInput.fill("TestGuest");

const joinOrSave = page
  .getByRole("button", { name: /join|start|enter|save/i })
  .first();
if (await joinOrSave.count()) await joinOrSave.click();
```

Do not use this guarded pattern to hide a required broken flow; use it only when
the app legitimately supports both immediate-use and explicit-join variants.

## What to test

Choose the critical tasks and failure cases the App promises. Keep independent
scenarios separate so a failure identifies which task broke.

Choose the smallest set of flows that proves the app works:

- Static/marketing site: page loads, key headings/CTAs are visible, primary links work.
- Form app: valid submit succeeds, invalid input shows a helpful error.
- API-backed app: UI action reaches the real Worker/API route and displays returned state.
- Auth/session app: signed-in/signed-out states and session continuity.
- Persistent app: create/read/update/delete or the relevant persistence flow survives reload.
- Realtime app: two pages or browser contexts observe the same externally visible update.
- File/blob app: upload/download or generated asset visibility.
- Background job app: enqueue action shows queued/completed observable status.
- Games/interactive canvases/boards: perform the core interaction, then verify externally visible state changed.

Do not test every component. Test the user's critical paths and happy paths for the features the app promises. If the UI says users can join, paint, clear, share, save, filter, search, drag, upload, chat, or collaborate, at least one behavioral test should perform that action and assert the result.

For realtime tests, do not assert only that an element has a `style` attribute or that a count is non-negative. Assert the externally visible value changed to the exact expected state. Examples: the remote page's cell computed background changed to the color page A selected; the remote chat log contains the exact message page A sent; the guest list contains Alice and Bob exactly once after refresh settles.

## AI and nondeterministic output tests

AI-generated text, images, music, video prompts, summaries, recommendations, and media job IDs are nondeterministic. Do not write tests that expect exact AI wording, exact lyric lines, exact prompt phrases, exact ordering of creative details, or detailed provider output.

Good AI assertions verify the contract and user-visible success state:

- the generation request completes without crashing
- the UI leaves loading state and shows a success/completed/queued result
- required result regions are present and non-empty
- returned JSON has the expected shape/status/job ID fields
- unsupported platform features are handled gracefully with a clear message
- persisted generated items can be opened, listed, or downloaded when the app promises that

Prefer robust checks such as non-empty text and schema/status assertions:

```ts
await page.getByRole("button", { name: /generate/i }).click();
await expect(page.getByText(/complete|queued|generated|finished/i)).toBeVisible(
  { timeout: 120000 },
);
await expect(
  page.getByLabel(/result|lyrics|summary|prompt/i).first(),
).toContainText(/\S/);
```

Bad AI assertions are brittle and should not be used:

```ts
await expect(page.getByLabel("lyrics")).toContainText(
  "love song for a satellite",
);
await expect(responseJson).toEqual({
  text: "The exact model output I imagined",
});
```

It is acceptable to assert deterministic app-owned labels, titles, statuses, validation errors, and static UI copy. It is not acceptable to assert specific model-created creative content unless the app itself deterministically post-processes that exact value.

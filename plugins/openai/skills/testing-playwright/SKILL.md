---
name: "testing-playwright"
description: "Verify App actions and results. Save behavioral tests for meaningful interactions and server behavior. Use preview checks for static pages and trivial controls."
---

# Verify what the person can do

Exercise the promised action and assert its observable result. Cover relevant
boundaries and recovery. Loading a page or finding a heading alone cannot prove
an interaction.

**Would another design that works equally well pass?** For navigation, use the
control and verify the destination works at the relevant widths. Avoid assertions
about DOM structure, CSS, link counts, placement or the absence of an old layout
unless the brief or an accessibility requirement makes that property essential.
For a visual requirement, check the visible result directly.

Checking requested interactions is part of building the App: do it before
finishing, without asking whether the person wants testing. Reuse passing checks
for unchanged source. Report an actual tool or access limitation if blocked.

## Choose the behavioral route

- **Page with no interactions:** `preview_app` already runs generic browser smoke.
  Review its screenshots; do not add a duplicate heading-only suite. Buttons, forms and changing local state are interactive even without a
  backend.
- **Trivial presentation controls**, such as a theme or details toggle: after `preview_app`,
  run the actual flow with actions and assertions: see "Quick preview actions".
  This uses the current preview with no rebuild or test file. A passing sequence
  that covers the requested behavior is sufficient; no duplicate saved suite.
- **Meaningful App behavior:** save focused Playwright tests under `/app/tests`
  and run them with `run_app_tests` and `root: "/app"`. This includes browser-only
  filtering, search, calculators and forms, as well as persistence, authentication,
  APIs, AI and realtime. Reusable tests let later edits prove those flows still
  work. Cover the promised outcomes and relevant boundaries, including reloads
  or a second browser when needed. Use the existing suite when it covers the change.

## Saved behavioral tests

Read `references/isolated-tests.md` for the supported file shape, fixtures and
test auth. Add `@playwright/test` to the App's `devDependencies` for portability.
The suite uses fresh data and leaves the person's preview alone. Save the tests
before running them, then finish the final preview after all edits.

Design new suites around independent journeys. Give each its own data and
check what it reads and changes. Browser contexts start fresh, but cases share
the database, identity and module state. Even separate edits can change a
shared total. Group independent cases as below. Keep related steps in one
case and leave shared setup, ordered captures and uncertain cases sequential.
When every case in a file is independent, use
`test.describe.configure({ mode: "parallel" })` before the first case.

Use real labels and expected values from the App.

```ts
// /app/tests/records.spec.ts
import { expect, test } from "@playwright/test";

test.describe.parallel(() => {
  test("a saved title survives reload", async ({ page }) => {
    await page.goto("/records/first");
    await page.getByLabel("Title").fill("Example");
    await page.getByRole("button", { name: "Save" }).click();
    await expect(page.getByRole("status")).toHaveText("Saved");
    await page.reload();
    await expect(page.getByLabel("Title")).toHaveValue("Example");
  });

  test("an archived record stays read only", async ({ page }) => {
    await page.goto("/records/archived");
    await expect(page.getByText("Archived")).toBeVisible();
    await expect(page.getByLabel("Title")).toBeDisabled();
  });
});
```

## Inline checks during development

For a quick experiment or diagnosis, pass a JavaScript test body in `code`,
without imports or `test(...)`. Before finishing meaningful App behavior, keep
its regression coverage in saved test files and run that suite; an inline pass
alone does not leave tests for the next edit.
`page` starts at `/` in the isolated App; `expect`, `context`, `browser`,
`baseURL` and `request` are also provided. Perform the requested action, await
its observable result and assert it remains after `page.reload()` when saved
data is promised. Use real labels and expected values from the App:

```js
await page.getByLabel("Title").fill("Example");
await page.getByRole("button", { name: "Save" }).click();
await expect(page.getByRole("status")).toHaveText("Saved");
await page.reload();
await expect(page.getByLabel("Title")).toHaveValue("Example");
```

This checks current source with fresh data and cleanup, without writing files
or changing the user's preview. Omit `pattern` when supplying `code`.
For navigation use `/path` or `baseURL`, never the shared preview address.

## Open a signed-in preview in your own browser

When a preview asks for sign-in, call `create_app_preview_test_session` with the
App's `appHandle` and a `person`, and open the returned `redeemUrl` in your
browser within two minutes. Never ask the person for an emailed code, read a
mailbox, or use their own account for a check a test person can do.

- **Two customers:** sign in as `customer_a` and `customer_b` in two separate
  browser profiles. Save something as one and check that the other cannot see it
  or open its address. Each stays the same person in this App next time.
- **Cost:** a test person spends nothing unless you set `maxCredits`. Set it only
  with the person's agreement, and keep it small.
- **Connections** act on real outside accounts, so they stay closed unless you set
  `allowConnections`. Ask first. Flows stay closed.
- **Admin pages** stay closed: test people are customers. Check that they are
  refused there, and say plainly that the admin's own view was not checked.
- **Finished:** call `end_app_preview_test_session`. Otherwise it ends by itself.

## Quick preview actions

Call `run_app_smoke_test({ appHandle, actions })` after `preview_app`. It checks the
current preview.

Use the actual labels and selectors from the UI. These `actions` test a local
details toggle:

```json
[
  { "kind": "click", "selector": "role=button[name='Show details']" },
  { "kind": "expectVisible", "selector": "#details" },
  { "kind": "expectText", "selector": "#details", "text": "More information" }
]
```

Each action is an object with `kind` and the required fields below:

| `kind`                             | Required fields besides `kind`          |
| ---------------------------------- | --------------------------------------- |
| `click`                            | `selector`                              |
| `fill`                             | `selector`, `value` (use `""` to clear) |
| `press`                            | `selector`, `key`                       |
| `waitForSelector`, `expectVisible` | `selector`                              |
| `expectText`                       | `selector`, `text`                      |

The three waiting/assertion actions also accept `timeoutMs`. `expectText`
waits for a literal substring (five seconds by default). For exact values, use an
exact-text selector with `expectVisible`, or the isolated runner's assertions.
A click without an
outcome assertion is not verification. Test reversal, reset and boundary behavior
when promised, not just the first state change.

For an intentionally disabled control, assert its disabled state with
`expectVisible` and a selector such as `button:has-text('Submit'):disabled`.
Do not click it: Playwright waits for it to become enabled, then times out.

Inspect the result; repair failed behavior and rerun the affected checks. Reuse
passing checks while their relevant inputs are unchanged. Do not rebuild solely to
repeat a successful check.

## Evidence and finish

Keep both themes usable on phone and desktop. The generic smoke run switches
`window.__firecloudSetTheme` and returns screenshots when available; it does not
prove phone layout. Inspect relevant visual evidence. If image reading is
unavailable, continue with the other checks and say visual review was unavailable.
Never claim that a screenshot path or a generic smoke pass means you saw the UI.

Report the usable result, the behavior actually checked, and material limitations
briefly in the conversation, including which saved suite ran when required. If a
check could not run, distinguish that from a pass. Diagnose failures using platform
tools instead of asking the person to collect DevTools logs. For selectors and AI/realtime assertion design, read
`references/behavior-and-debugging.md`. For active failure investigation, read
`apps-and-websites` resource `references/debug-and-browse.md`; it owns the debug loop.

Load only the needed reference.

Read `skill://firecloud/platform/testing-playwright/references/…` with `read_skill`. In a
filesystem installation, open that path inside this skill's directory.

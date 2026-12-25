# Verify and publish an App

Read this to understand type and Asset results, to choose how to prove a behavior, or
to publish the exact preview you verified. "Check that it works" in the main page is
the short form of the sequence here.

## The tools

Every call takes the App's `appHandle`. For `run_app_typecheck`, `preview_app` and
`run_app_tests`, prefer `async: true`: it also needs a new `idempotencyKey` and
`workspaceFingerprint` from `get_app_workspace_state` as
`expectedWorkspaceFingerprint`, and returns an operation to read with
`get_app_operation`. After a disconnect repeat the same key and inputs; a new key
starts new work and may spend credits again.

## Type checking and Asset results

After a coherent change to TypeScript, TSX, JavaScript, JSX, or `package.json`,
`preview_app` type-checks the workspace while it builds and returns the check as
`typecheck` beside `smokeTest`; its `ok` needs both to pass.

For a check without a preview, for example between the steps of a large change,
call `run_app_typecheck`. It installs `package.json` dependencies and gives the
same diagnostics.

Every completed typecheck result includes `assetReport` and `assetSummary` for
the generated-App Asset policy. Inspect them even when TypeScript succeeds: fix
error-severity findings, preserve warning details, and do not turn a warning-only
bundle finding into a failure.

Asset uploads, ownership, public paths, storage and lifecycle procedures belong
to `assets-and-media`. Load it before asset-heavy work. A checker infrastructure
error (`typecheck.error`) leaves the check unverified. Hard Asset findings block
preview readiness; warning-only findings do not. A preview may still be built
with type errors, so the visible preview alone is not a successful check.

## Choose the behavioral check

- Static page: automatic preview smoke plus visual review; no duplicate
  heading-only suite.
- Trivial presentation controls: actions and outcome assertions against the current
  preview, as "Quick preview actions" in `testing-playwright` shows.
- Meaningful behavior, including browser-only filtering, calculations and forms,
  or saved data, APIs, auth, AI or realtime: save focused tests under `/app/tests`
  and run the suite with isolated `run_app_tests`, including reload/second-browser
  behavior where promised. Inline checks are useful during development, but keep
  the regression coverage in files before finishing. No prior
  preview is required; passing tests do not update the user's preview.

Load `testing-playwright` for runner syntax, fixtures and assertion design.
For active failure diagnosis, use `references/debug-and-browse.md`.

## Verification sequence and evidence

1. Derive concrete acceptance criteria from the requested behavior. Complete
   related edits before each build; larger features may use working checkpoints.
   Keep substantial UI, data and logic in focused modules, and write an accurate
   `firecloudTemplate` title and description before the final preview.
2. Run the relevant isolated behavior checks. Finish saved test-file edits before
   the final preview: the publication guard compares the whole workspace,
   including tests. Inline checks do not change that fingerprint.
3. Call `preview_app`. It builds a versioned
   artifact, type-checks and runs generic Browser Rendering / Playwright smoke,
   returning `typecheck`, `smokeTest`, `assetReport`/`assetSummary`. The checker
   also enforces browser policies such as no `ws://` or native blocking dialogs.
   Inspect diagnostics and report severity, repair failures and preview again.
4. After a visible change, read `phoneLightScreenshotPath` as an image. Read
   `phoneDarkScreenshotPath` and the computer ones too for a new App, for a
   request about looks, or when the smoke test reports findings. A screenshot
   path is not visual review. Fix a
   phone layout that scrolls sideways, crowds or clips. If image reading is
   unavailable, say so and continue other checks.
5. Check trivial presentation controls on this preview if isolated tests did not already
   prove them. A preview that loads is not yet a working App: call its own API
   routes too. A 500 answer leaves out the cause on purpose; the runtime logs have
   the exception. Call the route before reading them, because empty logs are not
   evidence that it ran.
6. Repair failed behavior and rerun affected checks. Reuse passing checks while
   their relevant inputs remain unchanged. Finish with the usable preview and
   briefly state behavior checked, screenshot review and any unverified outcome.

The workspace remains the source of truth; built assets and Worker code belong
to the separate preview artifact. A preview is not public publication.

## Publish an exact verified preview

Publish only after the owner authorizes it.

1. Read the verified preview's exact `version` with `get_app_preview_url`.
2. Call `publish_app` with that value as `expectedArtifactId` and a stable
   `idempotencyKey`. A preview that changed since is rejected: verify it again.
3. Poll `get_app_publication_status` with the operation ID it returned.
4. Report success only when the operation has succeeded and its published result is the
   artifact you verified.

- **After a disconnect**: repeat the same key and arguments, or find the operation again
  with `list_app_publications`. Use a new key for different content or settings.
- **Permissions**: publishing needs the `platform:apps:publish` grant and follows the
  App's publication policy. The two reads need `platform:apps:read`.
- **Without the grant**: name the missing permission. Do not go through an embedded agent
  or a hidden publication route instead.


# Verify and publish an App

Read this for type diagnostics, preview/evidence interpretation, the verification
sequence, or publishing an exact verified preview. For editing/Code Mode helpers
read `references/editing.md`; for npm/build timeouts read `references/dependencies.md`;
for on-demand browser modules and workers read `references/browser-builds.md`.

## Tool surfaces

In an App chat, `check_typescript` and `preview_app` are direct tools, also
available as `tools.*` inside `execute`. External Platform MCP uses
`run_app_typecheck` and `preview_app` with `agentName`; read their live schemas
for workspace-fingerprint and async-operation arguments. Do not apply the App
chat's job polling syntax below to external MCP operations.

## Type checking and Asset results

After a coherent change to TypeScript, TSX, JavaScript, JSX, or `package.json`,
`preview_app` type-checks the workspace while it builds and returns the check as
`typecheck` beside `smokeTest`; its `ok` needs both to pass. For a check without
a preview, for example between the steps of a large change, call the direct
tool:

```txt
check_typescript({ root: "/app" })
```

By default the check runs in a dependency-aware sandbox/container, installs
`package.json` dependencies, and reuses warm package caches across projects. This
is the preferred path because it is usually fast and gives real dependency-aware
diagnostics. It supports npm, pnpm, Bun, Deno, and currently yarn
workspaces/projects. For slower dependency installs, start it asynchronously and
poll the job:

```txt
check_typescript({ root: "/app", async: true })
check_typescript({ jobId: "returned-job-id" })
```

If the workspace changes while an async job is running, the job is marked stale;
start a new check. Avoid `installDependencies: false` and `mode: "fast"` during
normal work; they skip dependency-aware diagnostics and should be last-resort
fallbacks only after repeated sandbox timeout/failure.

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
  preview with `run_preview_smoke_test`.
- Meaningful behavior, including browser-only filtering, calculations and forms,
  or saved data, APIs, auth, AI or realtime: save focused tests under `/app/tests`
  and run the suite with isolated `run_app_tests`, including reload/second-browser
  behavior where promised. Inline checks are useful during development, but keep
  the regression coverage in files before finishing. No prior
  preview is required; passing tests do not update the user's preview.

Load `testing-playwright` for runner syntax, fixtures and assertion design.
For active failure diagnosis, use `references/debug-and-browse.md` and the
isolated debug session before promoting a fix to the real workspace.

## Verification sequence and evidence

1. Derive concrete acceptance criteria from the requested behavior. Complete
   related edits before each build; larger features may use working checkpoints.
   Keep substantial UI, data and logic in focused modules, and write an accurate
   `firecloudTemplate` title and description before the final preview.
2. Run the relevant isolated behavior checks. Finish saved test-file edits before
   the final preview: the publication guard compares the whole workspace,
   including tests. Inline checks do not change that fingerprint.
3. Call `preview_app` (App chat: `{ path: "/app" }`). It builds a versioned
   artifact, type-checks and runs generic Browser Rendering / Playwright smoke,
   returning `typecheck`, `smokeTest`, `assetReport`/`assetSummary`. The checker
   also enforces browser policies such as no `ws://` or native blocking dialogs.
   Inspect diagnostics and report severity, repair failures and preview again.
4. Read returned screenshots as images for visible changes: the phone ones
   (`phoneLightScreenshotPath`, `phoneDarkScreenshotPath`) first, then the
   computer ones, in both themes. A screenshot path is not visual review. Fix a
   phone layout that scrolls sideways, crowds or clips. If image reading is
   unavailable, say so and continue other checks.
5. Check trivial presentation controls on this preview if isolated tests did not already
   prove them. Exercise the actual server route before consulting runtime logs;
   empty logs are not evidence that the route ran.
6. Repair failed behavior and rerun affected checks. Reuse passing checks while
   their relevant inputs remain unchanged. Finish with the usable preview and
   briefly state behavior checked, screenshot review and any unverified outcome.

The workspace remains the source of truth; built assets and Worker code belong
to the separate preview artifact. A preview is not public publication.

## Publish an exact verified preview through Platform MCP

After the owner authorizes public publication, use `get_app_preview_url` to read the verified preview's exact `version`, then call `publish_app` with that value as `expectedArtifactId` and a stable `idempotencyKey`. A changed preview is rejected. Reuse the same key and arguments after a disconnect; use a new key for different content or settings. Poll `get_app_publication_status` using the returned operation ID, or recover the handle with `list_app_publications`. Both read operations require `platform:apps:read`; publication requires the separate `platform:apps:publish` grant and the existing publication policy. Do not report success until the operation succeeds and its published result matches the verified artifact. If the grant is unavailable, report that specific missing permission instead of using an embedded agent or hidden UI publication route.

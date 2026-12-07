# On-demand browser modules and web workers

Read this to lazy-load a library such as a PDF reader, process a large CSV off
the UI thread, or supply a library's browser worker. Ordinary imports need only
`references/dependencies.md`; separate browser entries are opt-in.

## Declare source entries

For a library loaded on demand or a browser worker, keep its entry under `src/`
and declare it in `firecloud.json`:

```json
{
  "build": {
    "browserEntries": ["src/lazy/reader.ts", "src/jobs/parse.worker.ts"]
  }
}
```

The usual `src/client.tsx` remains the main client. Each additional entry bundles
its imports and becomes a separate deployment asset: `src/lazy/reader.ts` becomes
`/lazy/reader.js`, and `src/jobs/parse.worker.ts` becomes `/jobs/parse.worker.js`.
Declare library dependencies in `package.json`; do not copy executable bundles
into `public/`. At most 16 additional `.ts`, `.tsx`, `.js` or `.jsx` entries are
allowed. Paths must exist under `src/`, cannot traverse directories, and cannot
share an output path or replace a public asset. The server entry and `/_firecloud/`
asset paths are reserved.

## Load the built output

From the main client, construct URLs for these **built assets**, preserving the
preview version when it is present:

```ts
const clientUrl = new URL(import.meta.url);
const moduleUrl = new URL("./lazy/reader.js", clientUrl);
const workerUrl = new URL("./jobs/parse.worker.js", clientUrl);
for (const url of [moduleUrl, workerUrl]) url.search = clientUrl.search;
const reader = await import(moduleUrl.href);
const worker = new Worker(workerUrl, { type: "module" });
// Use reader and worker. Call worker.terminate() when work completes,
// is cancelled, or its component unmounts.
```

These entries are compiled separately; ordinary imports do not create automatic
split chunks. Do not rely on shared module-singleton state between entry bundles.
Lazy modules run in the page; workers have a separate global scope and communicate
through messages. A worker entry must use browser-worker APIs, without
DOM-dependent code or CSS imports.

## Library workers and bundler boundaries

If a library accepts a worker URL or a `Worker` instance, create a source entry
that imports its documented browser-worker module, declare that entry in
`build.browserEntries`, and supply the built URL or module worker as above.
Read the library's documentation for the option and supported entrypoint; the
App's `references/debug-and-browse.md` covers external documentation lookup.
Declare the package in `package.json` as usual. Keep DOM-dependent library UI in
the main thread or lazy module, separate from worker code.

A string URL is usable only when it points to an actual built deployment asset
and keeps the preview revision. The builder does not discover or compile a
library's hard-coded worker filename, `new URL("./worker.ts", import.meta.url)`,
or Vite `?worker` / `?url` imports into worker assets automatically. Do not copy
executable library bundles into `public/` or use CDN workers. Choose a compatible
entrypoint/version if the library cannot accept the built worker URL.

Preview and exercise the lazy import or worker message/result flow; a page-load
smoke pass may never load it. For the verification sequence and Asset report,
read `references/build-and-verify.md`; `testing-playwright` owns assertions.

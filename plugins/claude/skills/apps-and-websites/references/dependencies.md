# npm dependencies, bundling and TypeScript

Read this to add/import a package, diagnose dependency or build failures, or
configure TypeScript. Layout, entrypoints, routing and browser conventions live
in `references/app-structure.md`; server-only Python uses `references/python.md`.
Feature switches and metadata live in `references/app-settings.md`.

## Install and import npm packages

Any third-party library — React Three Fiber, Three.js, charts, state managers,
anything — is used by adding it to `/app/package.json` `dependencies` and
importing it normally. The preview build installs dependencies straight from the
npm registry and bundles them into `/client.js` (and the server bundle)
automatically. There is no separate install step for you to run. Generated
bundles and deployment assets are evaluated by the versioned platform Asset
policy, so inspect the returned Asset report instead of assuming or guessing a
limit. A bundle-size warning remains a warning and does not by itself make an
otherwise ready artifact fail. Do NOT load libraries any other way:

- NEVER add a CDN `<script src="https://...">`, an import map, or an
  `esm.sh`/`unpkg`/`jsdelivr` URL. CDN/runtime script loading is not how this
  platform works; a missing same-origin script path also returns the SPA
  `index.html`, which the browser parses as JS and reports as
  `Unexpected token '<'` — that is a wrong-approach signal, not a network block.
- NEVER fetch a library's code by hand or "bundle the library into the Worker
  yourself". A tool that reads web pages returns tidied text and corrupts JS; it
  is for documentation, not code. The build already bundles npm packages for you.

For an on-demand module (for example a PDF library), browser background work
(such as CSV parsing), or a library worker, use `references/browser-builds.md`.
It owns separate entry declarations, output paths and revision-aware URLs.
Ordinary imports do not create automatic split chunks.

## Resolve bundling friction

- The bundler resolves ESM. If an export does not resolve, check the package's
  documented named entrypoints and use a compatible version. For library docs
  and runtime investigation, read `references/debug-and-browse.md`.
- Prefer pure-JS packages. Node built-ins such as `fs`, `path` and
  `child_process`, SSR-only globals in browser code, and binary tarball files
  (`.wasm`, `.node`, skipped by the installer) are not supported by this path.
- A library that spawns workers needs a configurable URL/worker pointing to a
  declared browser entry's built output. Hard-coded source paths and bundler
  plugins that generate worker URLs are not automatically supported; follow
  `references/browser-builds.md` rather than rejecting every worker library.
- Isolate a failing library component behind an error boundary and inspect its
  runtime error before changing libraries. Prefer core-library addons when a
  helper package adds an unnecessarily large dependency tree.

For 3D/WebGL, activate `three-d-apps-and-games`: it owns the tested dependency
versions, named imports and alternatives to heavy helper packages.

## Build time for large dependency trees

The first build of an App downloads and unpacks its whole dependency tree
before bundling, and a build has a fixed time allowance. The default (600
seconds for the whole build, 180 seconds for each compile pass) fits ordinary
trees. An App whose tree is unusually large — a full 3D stack with helper
libraries and post-processing, a big UI kit plus charts, anything that pulls
in tens of packages — can ask for more in `/app/firecloud.json`:

```json
{
  "build": { "timeoutSeconds": 1200 }
}
```

`timeoutSeconds` bounds the whole build (default 600, minimum 60, maximum
1800); the compile passes stretch in proportion. A value outside that range is
clamped and the build reports a warning naming the value it used; a value that
is not a number is ignored the same way. Ask for more only when a build
actually failed with a `timed out` message during dependency install or
compile — a longer allowance does not make a build faster, and a tree too large
for the compiler's memory fails in the same way at any allowance. In that case
trim the tree (drop the helper package and import from the core library) rather
than raising the allowance again.

## TypeScript dependencies and Worker types

For TypeScript/TSX apps, keep `package.json` and `tsconfig.json` complete. When
using React, include the companion type packages:

```json
{
  "dependencies": {
    "react": "^19.2.8",
    "react-dom": "^19.2.8"
  },
  "devDependencies": {
    "@types/react": "^19.2.18",
    "@types/react-dom": "^19.2.5",
    "@cloudflare/workers-types": "^5.20260902.1",
    "typescript": "^6.0.3"
  }
}
```

When server code uses Cloudflare bindings or Worker runtime types such as
`D1Database`, `KVNamespace`, `R2Bucket`, `DurableObjectNamespace`, `Fetcher`,
`ExecutionContext`, or `ExportedHandler`, include Cloudflare Worker types in
`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "lib": ["ES2024", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["@cloudflare/workers-types"]
  },
  "include": ["src/**/*", "worker-configuration.d.ts"]
}
```

Add other `@types/*` packages when a runtime dependency needs DefinitelyTyped
declarations. Do not rely on the checker to hide missing type dependencies; fix
`package.json` and `tsconfig.json` so the downloaded app is portable.

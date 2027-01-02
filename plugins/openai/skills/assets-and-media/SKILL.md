---
name: "assets-and-media"
description: "Source, deployment, and runtime asset lifecycle guidance for generated Firecloud apps."
---

# Assets and Media

Use this skill before asset-heavy generated-app work: images, fonts, audio,
video, PDFs, WASM, large public files, managed-AI media results, or user uploads.

Asset lifecycle contract: `generated-app-assets-v1`.

Binary source assets travel by opaque handle or raw upload session, never as
base64 or byte arrays in chat, JSON, RPC, MCP, or file-write tools.
Treat the platform Asset report as authoritative for limits and readiness; do
not guess thresholds or turn warnings into failures.

## Classify the file first

- A **source asset** is an authored text or binary file in an App source
  revision. Public source assets normally live under `/app/public`.
- A **deployment asset** is immutable builder output, including `/app/public`
  files, generated `client.js`, CSS, fonts, and images. It belongs to one App
  artifact and is served by the platform's static-asset pipeline.
- A **runtime asset** is created or uploaded after the build. It belongs in a
  runtime Resource such as R2, Image Library, or Video Library and is not copied
  into an App artifact automatically.
- A **hosted file** is a large file the App fetches over a link while it runs,
  such as a machine-learning model, a dataset, or a sound bank. It is stored for
  the App but is not part of its source and does not ship with a deployment, so
  the deployment asset limits do not apply to it.

The source, deployment, and runtime lifecycles have different ownership. Do not
put user uploads or growing media collections into `/app/public`, and do not add
an R2 binding merely to serve authored deployment assets.

## Public paths and source placement

Put authored images, fonts, robots.txt and optional linked CSS under
`/app/public`; the App's icon and logo are set as `app-icons` says,
and the platform makes the favicon and install icons from it. For a wide cover, follow the App settings reference in `apps-and-websites`. Reference public
files by URL path, such as `/images/photo.jpg`.
Keep heavy bytes out of Worker/browser source, JSON and data URLs. Authored
media belongs in these files, served separately from executable modules on
Firecloud and included as files when the App is installed on celld. Prefer
these portable paths over absolute Firecloud, R2 or CDN URLs for shipped media;
an externally hosted file is a separate runtime dependency, not a portable asset.
Never expose `/downloads/...`, workspace upload paths or private attachment
paths as public URLs. Attach/copy a file through the source Asset lifecycle
when the person intends it to become public.

Keep authored JavaScript under `/app/src/**` and let the builder bundle it;
`public/index.html` is a small shell loading `/client.js`, with no inline App
logic. Separate browser modules/workers use the `apps-and-websites` resource
`references/browser-builds.md`; do not copy executable bundles into `public/`.

A workspace-download tool is valid for a binary source asset only when its live
contract transfers bytes server-side without returning them in chat/tool JSON.
Target `/app/public/...` and let the source Asset lifecycle register the file;
otherwise use an Asset upload/attachment tool.

## Source asset workflow

1. Choose a public path such as `/app/public/images/hero.webp`. Do not expose a
   private workspace, attachment, staging, object-store, or managed-result path.
2. Write small text files with the normal UTF-8 file tools.
3. For binary files, discover the source Asset tools exposed by the current
   creator surface. Create a short-lived upload session, PUT the raw bytes to
   its signed URL outside MCP/RPC JSON, commit the upload to an opaque handle,
   then attach that handle to the intended source path.
4. When the bytes already exist as an authorized workspace attachment or
   managed-AI result, use the server-side attach/copy tool instead of downloading
   and relaying the bytes.
5. Build the preview and inspect the returned `assetReport`/`assetSummary`; the
   type check's report comes with it. Do not stop after `ok: true`: an
   otherwise-ready artifact can still carry actionable warning details in the
   report.

`attach_app_managed_ai_asset` copies a generated result to a `desiredPath` such as
`public/images/hero.webp`. `preview_app` type-checks first; `run_app_typecheck`
checks without a preview.

## Keep pictures light

A generated or uploaded picture usually has several times the pixels and bytes its
place on the screen needs, and a plain `src` sends all of them, on a phone too.

- Size a picture to about twice the width it is shown at: some 800 pixels for a
  card, 1600 to 2000 for a full-width picture, 512 or 1024 for a game texture.
- Use WebP or JPEG for photos and painted pictures. PNG is for flat graphics, and
  for transparency when WebP will not do.
- Saving a generated picture under `/app/public` sizes it for you: at most 1600
  pixels on its longest side, in the format its file name ends in.
- End the path of a photo or painted picture in `.webp`. `maxSidePx` sets another
  size, and `originalSize` keeps a picture people download or zoom into.
- When large originals are the point, as in a photo archive, keep them and show a
  smaller copy in lists.

A published App also sends smaller copies of its own PNG, JPEG and WebP files: add
`?fc-width=<pixels>` to the address. Let the browser choose for any picture shown
wider than about 300 pixels:

```html
<img
  src="/images/hero.webp?fc-width=800"
  srcset="
    /images/hero.webp?fc-width=400   400w,
    /images/hero.webp?fc-width=800   800w,
    /images/hero.webp?fc-width=1200 1200w,
    /images/hero.webp?fc-width=1600 1600w
  "
  sizes="(min-width: 800px) 50vw, 100vw"
  alt="The garden in June"
/>
```

- Widths are 400, 800, 1200 and 1600; others round up, and above 1600 you get the
  original. Leave the original out of `srcset`, or sharp screens download it.
- Set `sizes` to the width the picture really has in the layout.
- Previews, Apps on their own servers and pictures your code answers with ignore
  `fc-width` and send the whole file, so keep the stored file sensible too.

Resize and compress pictures before you upload them. For pictures already under
`/app/public`, `shrink_app_images` does it without the bytes passing through you.
With `format: "webp"` files are renamed, so replace each `previousPath` in the
App's code.

## Child Apps

An App's own assistant that builds child Apps has tools of its own for this. It
checks with `run_child_app_typecheck`, then `preview_child_app`, and brings in a
file with:

```txt
create_child_app_asset_upload
  -> raw HTTP PUT to uploadUrl
  -> get_child_app_asset_upload (when status inspection is needed)
  -> commit_child_app_asset_upload
  -> attach_child_app_asset
  -> list_child_app_source_assets
```

It uses `attach_child_app_managed_ai_asset` or
`attach_child_app_workspace_asset` when those are the byte source. Text file
tools reject binary/base64 content intentionally. If the current surface does
not expose an upload or attachment route, report that capability boundary; do
not invent a base64 workaround.

An Asset handle is private, opaque, and scoped. It is not a public URL, a storage
key, or permission to attach the bytes to another organization, App, or draft.

### Parent-server attachment picker (no model turn)

A parent app can use its existing `think_agent` service binding to call
`POST /v1/child-app-assets`, forwarding the current request with
`managedServiceHeaders(request, { "Content-Type": "application/json" })`.
Each JSON action includes an explicit `draftId`:

- `list`: returns `sourceAssets` attached to the maker's draft.
- `create_upload`: also send `desiredPath` under `public/`, `contentType`,
  `byteSize`, and optionally a lowercase `sha256`. Save the returned
  `upload.uploadId` before sending bytes.
- Raw `PUT` through the same binding to `upload.uploadPath`, forwarding the
  current actor with `managedServiceHeaders` and the declared Content-Type.
  Send the bytes or stream as the body. Do not put bytes in JSON or change the
  returned draft/upload identifiers.
- `get_upload` / `commit_upload`: send `uploadId`; commit returns a
  `sourceAsset.handle`. A repeated commit recovers the same handle.
- `attach`: send `handleId` and its original `desiredPath`.

The exact deployed parent must grant the corresponding
`platform:child_apps:assets:read`, `create_upload`, `commit`, or `attach` scope
(the `child_app_creator` capability includes them). The raw upload requires
`create_upload` too. A handle cannot cross makers, parent runtimes or drafts.
After a lost response, inspect the saved upload ID and recover its commit;
never regenerate paid media. These actions do not preview, publish or run AI.

Both this `list` action and Platform MCP `list_child_app_source_assets` return
`attachment` (recorded actor, parent runtime and draft) separately from
`managedAi` (authorized result ID, original actor/runtime, model and creation
time) when that origin is retained. `managedAi: null` means no verified origin
is available; do not invent one or treat the attaching maker as the creator.
Keep this private metadata server-side; a public library should publish only
its intended attribution. External Platform MCP owners may inspect a maker's
explicit draft without gaining that maker's asset mutation identity.

## Hosted files: what to do with a file too big to ship

A deployment asset may be at most 20 MiB. The native-assets upload protocol
uses base64 in bounded upload batches inside the publisher's 128 MB Worker;
those bytes are not embedded in the deployed App's Worker. The platform Asset
report owns the current per-file and total limits. A larger hosted file is
fetched separately at runtime and does not automatically ship to celld; use
that route only when the App intentionally depends on an online file.

```txt
create_app_hosted_file_upload
  -> raw HTTP PUT to uploadUrl
  -> commit_app_hosted_file_upload   (returns the link)
  -> list_app_hosted_files / delete_app_hosted_file
```

`list_app_hosted_files` also reports what is used against the limits below.

- The upload session works exactly like a source Asset upload: bytes go to the
  signed URL as a raw PUT, never through MCP/RPC JSON.
- `commit` returns a `path`, not a whole URL, and the App fetches that path
  from **its own origin** — `fetch("/api/hosted-files/v1/...")`, or the same
  path in a `src`. Never prefix it with the control-plane host: that host is
  behind a login wall and will answer with a redirect instead of the file.
  Because it is a path, the same string works while the App is a preview and
  once it is published.

- Uploading the same name again replaces the contents and keeps the same path,
  so a released App keeps working without a redeploy.
- Browser code may fetch it directly. It is same-origin, and it supports range
  requests, so a large model can be streamed or resumed. An App Worker that
  wants a local copy can fetch it once and put it in its own R2 bucket or
  cache.
- `/api/hosted-files/v1/` is reserved. Do not give the App a route there; the
  platform answers first.
- One file may be at most 1 GiB and one App's hosted files 5 GiB together.
- The link is the whole of the permission. Treat it as a secret if the file is
  one, and do not use a hosted file for anything per-user: it is one file for
  the whole App.
- Hosted files are deleted when the App is deleted.

## Read the Asset report

The builder evaluates public source files, generated bundles, imported-source
data URLs, MIME evidence, byte sizes, digests, duplicates, and policy findings.
The report returned by the platform is the source of truth because policy can
change independently of this skill.

- Fix hard/error findings before treating the artifact as ready.
- Preserve and communicate warnings. A large-library or bundle warning does not
  block artifact readiness by itself.
- Use each diagnostic's code, severity, path, observed values, and returned
  limits. Do not copy numeric thresholds into prompts or infer a hidden limit.
- Changing a binary public file must change the source fingerprint and trigger a
  fresh evaluation, just like changing text source.

Install npm dependencies normally and let the builder bundle them. Do not switch
to CDN scripts or hand-vendored minified code to evade a bundle warning.

## Runtime media workflow

Use runtime Resources for files produced or uploaded after the build:

- R2 for general blobs, attachments, exports, and application-owned files.
- Image Library for tenant-owned images, variants, transforms, and deletion.
- Video Library for direct uploads, signed playback, transforms, and lifecycle
  management.
- Managed media services for composition, transcription, or final rendering.

Store queryable metadata in D1 or Durable Object storage when appropriate. Apply
the managed-service authentication, billing, moderation, and actor-forwarding
guidance for user or generated media. Do not convert runtime media into a build
bundle on each upload.

## Examples

Bad binary transport:

```json
{
  "path": "/app/public/hero.png",
  "contentEncoding": "base64",
  "content": "..."
}
```

Good transport:

```txt
create scoped upload -> raw PUT -> commit to Asset handle -> attach to public/hero.png
```

Bad lifecycle:

```txt
user uploads profile photo -> rewrite /app/public -> redeploy the App
```

Good lifecycle:

```txt
user uploads profile photo -> Image Library/R2 -> store runtime reference -> serve via app route
```

## Done checklist

- Every file is classified as source, deployment, runtime data, or a hosted file.
- Public authored assets use `/app/public`; authored app JavaScript stays in
  `/app/src` and is bundled.
- Binary bytes never appear in chat, JSON, RPC, MCP, source snapshot JSON, or
  Durable Object state.
- Private paths, signed upload URLs, staging keys, and storage internals are not
  exposed as public asset URLs.
- The current surface's typecheck and preview results both return an
  inspected `assetReport`/`assetSummary`.
- Hard findings are fixed; warnings remain visible without being promoted to
  failures.
- Runtime media uses the appropriate Resource and remains outside the immutable
  App artifact lifecycle.

---
name: "cloudflare-platform-media-libraries"
description: "Generated-app Image Library and Video Library facade methods, envelopes, jobs, and error codes."
---

# Image and Video Library Facades

Use this for tenant-owned image/video assets, transforms, playback, deletion, or recoverable media jobs. Load `cloudflare-platform-managed-service-auth` and `ai-credits-widget`; every facade call takes the incoming server `Request` as its final argument.

## Binding

```json
{
  "bindings": [
    {
      "type": "image_library",
      "name": "IMAGES",
      "grants": ["create", "read", "list", "delete", "transform", "inspect"]
    },
    {
      "type": "video_library",
      "name": "VIDEOS",
      "grants": [
        "create",
        "read",
        "list",
        "delete",
        "transform",
        "inspect",
        "direct_upload"
      ],
      "requireSignedPlayback": true
    }
  ]
}
```

## Contract

Reserved/freevibing-compatible endpoints that may return `501` until implemented in this deployment:

```txt
POST /v1/media/assets
GET  /v1/media/assets
GET  /v1/media/assets/:assetId
GET  /v1/media/assets/:assetId/content
DELETE /v1/media/assets/:assetId
POST /v1/media/jobs
GET  /v1/media/jobs
GET  /v1/media/jobs/:jobId
GET  /v1/media/jobs/by-key/:idempotencyKey
```

Prefer the frozen library facade over calling these endpoints yourself. Every
facade method takes the incoming generated-app server `Request` as its final
argument so Firecloud can forward only signed actor identity:

```ts
const created = await env.IMAGES.create(
  {
    idempotencyKey: `avatar:${userId}:v1`,
    dataBase64,
    contentType: "image/png",
    metadata: { purpose: "avatar" },
  },
  request,
);
const job = await env.IMAGES.transform(
  {
    action: "image_transform",
    assetId: created.asset.id,
    idempotencyKey: `avatar-webp:${created.asset.id}`,
    transform: { width: 512, height: 512, fit: "cover" },
    output: { format: "image/webp", quality: 85 },
  },
  request,
);
```

For image saves, keep a stable `idempotencyKey` before calling `create`. After a
lost response, call `operation(key, request)` to find the same save, then retry
`create` with the same key and equivalent content if it is unfinished. A changed
request with the same key is rejected. `create` returns `operationId` alongside a
ready `asset`; `operation` returns the job status and result asset ID. While the
save is pending or uncertain, the facade throws `FirecloudMediaLibraryError`
with `code`, `effect`, `retryable`, `operationId` when known, and
`retryAfterSeconds` when applicable. With a caller-supplied key, wait for the
reported interval and retry only with that same key and equivalent content.
Without a key, an uncertain save has `retryable: false`: inspect
`job(operationId, request)` when the handle is returned, and do not call
`create` again for that save. If the entire response is lost, inspect recent
`jobs(request)` before deciding whether another save is needed. Repeating a
no-key `create` always starts a separate save. Never treat an unfinished save
as ready.

Media jobs are idempotent and recoverable. Keep their `job.id`; if it is lost,
call `jobs(request)` and inspect recent state before starting another spendy
operation. Preview assets are isolated by app version and expire. Published
assets follow the library retention policy. Firecloud stores provider IDs and
object keys; generated code never receives Stream, Images, Media
Transformations, R2, or account credentials.

The `image_library`/`video_library` facade uses these stable envelopes:

- `create(input, request)` returns `{ asset, operationId, reused, effect }` for
  images and `{ asset }` for videos. `input` is one of `dataUrl`
  (a `data:` URL), `dataBase64` + `contentType`, or `sourceUrl` (HTTPS,
  public host only - Firecloud fetches it server-side, so do not fetch the
  URL yourself first); optional `metadata`. Supply a stable `idempotencyKey`
  for an image. Calls without one start separate saves, even for identical
  content; use a stable key when a lost response must be recoverable by retry.
- `get(id, request)` returns `{ asset }`. `content(id, request)` returns a
  `Response` with the raw asset bytes, not JSON.
- `list(request)` returns `{ assets }`, newest first, capped at 50 per call
  (`?limit=` on the underlying route, not exposed as a facade parameter).
- `delete(id, request)` removes the asset (and its Stream video, when the
  asset is video-backed).
- `transform(input, request)` returns `{ job, reused }`. `input.action` is
  `"image_transform"` (Image Library only; needs `assetId`, `transform`,
  `output`), `"video_transform"` or `"video_import"` (Video Library only),
  or `"video_direct_upload"`. Always pass a stable `idempotencyKey`; a
  repeated call with the same key returns the existing job (`reused: true`)
  instead of starting a new one and re-billing.
- `job(id, request)` and `operation(key, request)` return `{ job }`;
  `jobs(request)` returns `{ jobs }`. `operation` applies to image saves.
- An `asset` has `id`, `resourceId`, `mediaKind`, `sourceKind`, `status`,
  `contentType`, `byteSize`, `width`, `height`, `durationSeconds`,
  `metadata`, `contentPath`, `createdAt`, `updatedAt`.
- A `job` has `id`, `action`, `status`, `stage`, `progressPercent`,
  `inputAssetId`, `resultAssetId`, `input`, `output`, `error`, `createdAt`,
  `updatedAt`, `completedAt`.

<!-- GENERATED:media-image-reads:start -->

The image read contract is Media 0.1.0. Firecloud supplies its opaque scope from the signed incoming request; App code does not supply ownership or storage identifiers.

Use `list`, `get`, `content` on the Image Library facade. Listing returns newest images first, defaults to 25, and accepts route limits from 1 to 50. The facade uses the default limit. Consume the original byte stream to completion before treating the image as fully received.

Image read errors:

- `invalid_media_input` (HTTP 400; not automatically retryable): The read input is invalid; correct it before retrying.
- `grant_required` (HTTP 403; not automatically retryable): Current actor, scope or grant checks deny this read.
- `asset_not_found` (HTTP 404; not automatically retryable): No visible image has this identity in the authorized library.
- `asset_content_unavailable` (HTTP 404; not automatically retryable): The requested original is not currently available; no substitute is returned.
- `media_read_unavailable` (HTTP 503; retryable): A read dependency failed temporarily; retry without changing authority.
- `invalid_media_result` (HTTP 502; not automatically retryable): The returned metadata or bytes failed the read contract.

These read operations make no domain mutation. These declarations describe the contract; they do not establish deployment availability or Media pilot qualification.
<!-- GENERATED:media-image-reads:end -->

Facade failures, including non-OK `content()` responses, throw an `Error`
named `FirecloudMediaLibraryError`. Read its numeric `status` and stable
`code` fields for app behavior; `message` uses the server message when one is
available, otherwise the code. Named error codes: `invalid_media_capability` (401 -
the incoming request carried no verifiable signed actor context; this is
expected when a preview is opened signed out, and clears once a real
Firecloud session, not just an app-level API call, makes the request),
`grant_required` (403 - the current actor, scope or grant does not permit the action), `asset_not_found` / `job_not_found` (404),
`asset_content_unavailable` (404 - no stored bytes for this asset),
`asset_too_large` (413 - over the binding's `maxAssetBytes`),
`invalid_asset_input` (400 - none of `dataUrl` / `dataBase64` / `sourceUrl`
were usable), `unsupported_media_action` / `invalid_media_job` (400),
`stream_unavailable` (503 - Video Library delete/import needs Cloudflare
Stream).

Use app-owned R2 for ordinary files; use image/video libraries when Firecloud
must own transformation, Stream playback, cleanup, billing, or cross-Flow
asset identity.

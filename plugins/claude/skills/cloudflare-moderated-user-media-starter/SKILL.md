---
name: "cloudflare-moderated-user-media-starter"
description: "Build user media uploads with consented moderation, uploader status, and an owner review queue."
---

# Starter: Moderated User Media

Use this starter when a generated app lets end users upload, record, publish, or share videos/images/audio-visual posts, profile videos/photos, public galleries, feeds, marketplace media, classroom/kids media, dating/social media, or other user-generated media.

This starter is mandatory for user media apps. Do not only call `MEDIA_SERVICE`; implement the full moderation workflow so pending/rejected content has an owner/user-visible place to go.

## Ask before adding

Recommend moderation, but ask the owner before implementation and disclose credit costs:

```txt
This app lets end users upload or record media. I recommend managed moderation before public publishing. It uses platform credits. For video, the cost-controlled default is to sample 4 frames uniformly across the video. Should I add this moderation workflow?
```

If the owner says yes, implement the full pattern below.

## Required bindings

```json
{
  "bindings": [
    {
      "type": "d1",
      "name": "DB",
      "migrations": ["migrations/0001_schema.sql"]
    },
    { "type": "r2_bucket", "name": "MEDIA_BUCKET" },
    { "type": "media_service", "name": "MEDIA_SERVICE" }
  ]
}
```

Use app-specific names if useful (`VIDEO_BUCKET` is fine), but keep the role clear.

## Required schema

Create forward-only migrations. Do not edit already-applied migrations destructively.

```sql
CREATE TABLE IF NOT EXISTS media_items (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  author_user_id TEXT,
  author_email TEXT NOT NULL,
  r2_key TEXT NOT NULL,
  media_type TEXT NOT NULL, -- image | video
  moderation_status TEXT NOT NULL DEFAULT 'pending_review', -- approved | pending_review | rejected
  moderation_request_id TEXT,
  moderation_reason TEXT,
  moderation_code TEXT,
  moderation_checked_at TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS media_items_public_idx
  ON media_items(moderation_status, created_at);

CREATE INDEX IF NOT EXISTS media_items_author_idx
  ON media_items(author_email, created_at);

CREATE INDEX IF NOT EXISTS media_items_review_idx
  ON media_items(moderation_status, created_at);
```

If the app already has a `videos`/`photos` table, add equivalent columns with a new idempotent migration:

```txt
moderation_status
moderation_request_id
moderation_reason
moderation_code
moderation_checked_at
updated_at
```

## Required routes

Implement all relevant routes. Names may vary, but the capabilities must exist.

```txt
POST /api/media
  Auth required. Upload/record media, save to R2, call MEDIA_SERVICE, insert row.

GET /api/media
  Public feed. Return approved items only.

GET /api/my/media
  Auth required. Return current user's items across approved/pending_review/rejected.

GET /api/admin/review/media
  Owner/admin only. Return pending_review items.

POST /api/admin/review/media/:id/approve
  Owner/admin only. Set moderation_status='approved'.

POST /api/admin/review/media/:id/reject
  Owner/admin only. Set moderation_status='rejected'.

GET /api/media/:id/file
  Return file only if item is approved OR requester is author/owner/admin.
```

If you do not implement owner/admin role handling yet, still implement `GET /api/my/media` and keep pending media visible to the uploader.

## Moderation request contract

Never call Sightengine directly. Use `MEDIA_SERVICE` from a server route and forward platform actor headers.

### Images

```ts
const response = await env.MEDIA_SERVICE.fetch(
  "https://media.internal/v1/moderation/check",
  {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify({
      type: "image",
      dataUrl: imageDataUrl,
      models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
    }),
  },
);
```

### Videos: cost-controlled default

For recorded/uploaded video, browser-sample frames uniformly across duration with `<video>` + canvas. Ask the owner how many frames; default to 4.

```ts
const response = await env.MEDIA_SERVICE.fetch(
  "https://media.internal/v1/moderation/check",
  {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify({
      type: "video",
      moderationMode: "sampled_frames",
      frameSampleCount: 4,
      frames,
      models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
    }),
  },
);
```

Only use `moderationMode: "full_video"` after explicit owner opt-in because provider cost can multiply by analyzed frames.

## Decision handling

Use the platform-normalized `decision` field only. Do not use raw provider fields for app UX.

```ts
type DecisionStatus =
  | "allow"
  | "review"
  | "blocked"
  | "unavailable"
  | "credits_required"
  | "auth_required";
```

Mapping:

| decision.status    | DB status                  | UX                                                |
| ------------------ | -------------------------- | ------------------------------------------------- |
| `allow`            | `approved`                 | Published / visible publicly                      |
| `review`           | `pending_review`           | Saved, awaiting review                            |
| `blocked`          | `rejected`                 | Not published                                     |
| `unavailable`      | `pending_review`           | Saved, moderation unavailable; retry/review later |
| `credits_required` | no insert or pending draft | Show top-up/billing                               |
| `auth_required`    | no insert                  | Show sign-in                                      |

Non-200 moderation responses are not unsafe content. Parse JSON if possible and use `decision.status`. Provider failures should never become `rejected`; keep pending/retry.

Store these fields on the media row:

```txt
moderation_request_id = moderationJson.requestId
moderation_reason = moderationJson.decision.reason
moderation_code = moderationJson.code ?? moderationJson.decision.status
moderation_checked_at = now
```

## Upload route skeleton

```ts
async function createMedia(request: Request, env: Env) {
  const actor = requireAuthenticatedActor(request);
  if (!actor)
    return Response.json({ ok: false, code: "auth_required" }, { status: 401 });

  const form = await request.formData();
  const file = form.get("video") ?? form.get("image") ?? form.get("media");
  if (!(file instanceof Blob) || file.size === 0) {
    return Response.json(
      { ok: false, code: "media_required" },
      { status: 400 },
    );
  }

  const frames = collectFrameDataUrls(form); // frame_0, frame_1, ...
  const moderationRes = await env.MEDIA_SERVICE.fetch(
    "https://media.internal/v1/moderation/check",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({
        type: file.type.startsWith("video/") ? "video" : "image",
        moderationMode: file.type.startsWith("video/")
          ? "sampled_frames"
          : undefined,
        frameSampleCount: 4,
        frames,
        dataUrl: file.type.startsWith("image/")
          ? await blobToDataUrl(file)
          : undefined,
        models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
      }),
    },
  );
  const moderationJson = await moderationRes.json().catch(() => null);
  const status = moderationJson?.decision?.status;

  if (status === "credits_required") {
    return Response.json(moderationJson, { status: 402 });
  }
  if (status === "auth_required") {
    return Response.json(moderationJson, { status: 401 });
  }

  const moderationStatus =
    status === "allow"
      ? "approved"
      : status === "blocked"
        ? "rejected"
        : "pending_review";

  // Store file in R2, insert row with moderation fields, then return item.
}
```

## Browser frame sampling

Sample uniformly, not just the first frames. Example algorithm:

```ts
async function sampleVideoFrames(file: File, count = 4): Promise<string[]> {
  const video = document.createElement("video");
  video.muted = true;
  video.playsInline = true;
  video.preload = "metadata";
  video.src = URL.createObjectURL(file);
  await new Promise<void>((resolve, reject) => {
    video.onloadedmetadata = () => resolve();
    video.onerror = () => reject(new Error("Could not load video metadata."));
  });

  const duration =
    Number.isFinite(video.duration) && video.duration > 0 ? video.duration : 1;
  const canvas = document.createElement("canvas");
  const context = canvas.getContext("2d");
  if (!context) throw new Error("Could not create canvas context.");

  const frames: string[] = [];
  const sampleCount = Math.max(1, Math.min(12, Math.floor(count)));
  for (let index = 0; index < sampleCount; index += 1) {
    const t =
      sampleCount === 1 ? duration / 2 : (index / (sampleCount - 1)) * duration;
    video.currentTime = Math.min(duration - 0.05, Math.max(0, t));
    await new Promise<void>((resolve) => {
      video.onseeked = () => resolve();
    });
    canvas.width = video.videoWidth || 640;
    canvas.height = video.videoHeight || 360;
    context.drawImage(video, 0, 0, canvas.width, canvas.height);
    frames.push(canvas.toDataURL("image/jpeg", 0.76));
  }
  URL.revokeObjectURL(video.src);
  return frames;
}
```

## UI requirements

After upload, show the returned item even if it is not public yet.

- `approved`: “Published” and visible in public feed.
- `pending_review`: “Saved — awaiting review” or “Saved — moderation unavailable, review pending”.
- `rejected`: “Not published”.
- `credits_required`: show top-up UI.
- `auth_required`: show sign-in.

Do not refresh only the public feed after upload; also refresh `GET /api/my/media` or update local state with the POST response.

## Anti-patterns

- Public feed is the only place uploaders can see uploaded media.
- Pending media disappears after upload.
- No `my uploads` or review queue.
- Only storing `moderation_status` without request id/reason/code.
- Sending only `frame_0` when the owner asked for sampled video moderation.
- Treating provider errors as `rejected`.
- Calling Sightengine directly.

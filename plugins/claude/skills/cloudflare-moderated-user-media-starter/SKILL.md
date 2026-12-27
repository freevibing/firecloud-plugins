---
name: "cloudflare-moderated-user-media-starter"
description: "Keep uploaded media private, share with specific people or publish a preview. Add moderation with consent, uploader status and a review queue."
---

# Starter: Moderated User Media

Use this starter when a generated app lets end users upload, record, publish, or share videos/images/audio-visual posts, profile videos/photos, public galleries, feeds, marketplace media, classroom/kids media, dating/social media, or other user-generated media.

## Decide who can read each file

Start private. A content check answers whether an item passed review. It never
grants permission to share it. A file type check and a moderation result also
say nothing about malware. Keep unverified files out of distribution where a
scan is required.

- A personal draft that nobody else should reach can use
  `cloudflare-platform-user-files`. For shared files, authorize each read on the
  server before looking up the bytes in R2.
- Give every version its own unguessable id and immutable storage key. A public
  thumbnail is a separate item with its own review, title and audience. Strip
  private metadata. Never fall back to the original if the thumbnail is missing.
- Take the viewer's App user id from the signed-in request, following
  `cloudflare-platform-managed-service-auth`. Check permission to publish or
  grant access on the server. Never accept a storage key, grant, approval or
  actor id as proof from the caller.

## Ask before adding

Recommend moderation, but ask the owner before implementation and disclose credit costs:

```txt
This app lets end users upload or record media. I recommend managed moderation before public publishing. It uses platform credits. For video, the cost-controlled default is to sample 4 frames uniformly across the video. Should I add this moderation workflow?
```

If the owner says yes, use the managed checks below. If they decline, omit
the media service and its calls. Keep the access checks. Where review is
required, keep uploads pending for authorized human review. Never report an
automatic check that did not run.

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

Example for a new App with private, shared and public uploads. For existing
tables follow `apps-and-websites`, resource `references/storage-and-migrations.md`.
Keep existing explicit audiences. Never infer a public audience from old approval
records. Leave unknown audiences private.

```sql
CREATE TABLE IF NOT EXISTS media_items (
  id TEXT PRIMARY KEY NOT NULL,
  title TEXT NOT NULL,
  author_user_id TEXT NOT NULL,
  r2_key TEXT NOT NULL UNIQUE,
  audience TEXT NOT NULL DEFAULT 'private'
    CHECK (audience IN ('private', 'shared', 'public')),
  media_type TEXT NOT NULL, -- image | video
  moderation_status TEXT NOT NULL DEFAULT 'pending_review', -- approved | pending_review | rejected
  moderation_request_id TEXT,
  moderation_reason TEXT,
  moderation_code TEXT,
  moderation_checked_at TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS media_readers (
  media_id TEXT NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  user_id TEXT NOT NULL,
  PRIMARY KEY (media_id, user_id)
);

CREATE TABLE IF NOT EXISTS media_reviewers (
  media_id TEXT NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  user_id TEXT NOT NULL,
  PRIMARY KEY (media_id, user_id)
);

CREATE INDEX IF NOT EXISTS media_items_public_idx
  ON media_items(audience, moderation_status, created_at);

CREATE INDEX IF NOT EXISTS media_items_author_idx
  ON media_items(author_user_id, created_at);

CREATE INDEX IF NOT EXISTS media_items_review_idx
  ON media_items(moderation_status, created_at);
```

## List and deliver only what this viewer can read

Skip the public feed in a private App. For a public feed, return only public
fields and link to the file route by id. Use the same filter for search,
previews, counts and realtime updates.

```sql
SELECT id, title, media_type, created_at FROM media_items
WHERE audience = 'public' AND moderation_status = 'approved'
ORDER BY created_at DESC LIMIT 50;
```

For each download, bind the item id to `?1` and the authenticated viewer id
to `?2` (SQL null for a visitor). A shared file needs a current grant for
that exact item. Remove the grant when access ends. If another record owns
the right, such as enrollment in a course, check that live record instead of
copying a grant that could go stale.

```sql
SELECT r2_key FROM media_items AS item
WHERE id = ?1 AND moderation_status = 'approved'
  AND (audience = 'public' OR (audience = 'shared' AND EXISTS (
    SELECT 1 FROM media_readers
    WHERE media_id = item.id AND user_id = ?2
  )));
```

If the query finds nothing, return the same 404 as for a missing item. Otherwise
stream only that key from the private bucket. Keep the key on the server. Use
`Cache-Control: private, no-store` for revocable access, including on metadata
and range requests. Use safe content types and attachment delivery for untrusted
downloads. Do not leave a permanent public URL to a private file.

## Inspect an upload privately

Give the uploader and assigned reviewers a separate authenticated route to
the file itself. Bind the item id and signed-in user id in the same order as
above. Use the same private streaming and 404 rules. A reader grant never
qualifies someone to inspect a pending upload.

```sql
SELECT r2_key FROM media_items AS item
WHERE id = ?1 AND (author_user_id = ?2 OR (
  moderation_status = 'pending_review' AND EXISTS (
    SELECT 1 FROM media_reviewers
    WHERE media_id = item.id AND user_id = ?2
  )
));
```

Only authorized staff can assign reviewers. Keep assignments current, remove
them when access ends and check them again when approving or rejecting a
pending item. Authorship alone never grants review authority. Approval changes
only the moderation state. Keep uploader status visible when inspection is
restricted, for example while a file is quarantined.

## Required routes

Implement all relevant routes. Names may vary, but the capabilities must exist.

```txt
POST /api/media
  Auth required. Save privately in R2, create a pending row and request the agreed checks.

GET /api/media
  Optional public feed. Require both public audience and approved status.

GET /api/my/media
  Auth required. Return current user's items across approved/pending_review/rejected.

GET /api/admin/review/media
  Return only pending_review items this reviewer is authorized to inspect.

POST /api/admin/review/media/:id/approve
  Authorized reviewer for this item only. Set moderation_status='approved'.

POST /api/admin/review/media/:id/reject
  Authorized reviewer for this item only. Set moderation_status='rejected'.

GET /api/media/:id/file
  Apply the download query above before reading any bytes.

GET /api/media/:id/inspection
  Require sign-in. Apply the private inspection query before reading any bytes.
```

Without reviewer roles, keep the uploader's list and inspection route and
leave reviewer assignments empty.

## Moderation request contract

Never call Sightengine directly. Use `MEDIA_SERVICE` from a server route and forward platform actor headers.

### Images

```ts
const result = await env.MEDIA_SERVICE.moderate(
  {
    type: "image",
    dataUrl: imageDataUrl,
    models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
  },
  request,
);
```

### Videos: cost-controlled default

For recorded/uploaded video, browser-sample frames uniformly across duration with `<video>` + canvas. Ask the owner how many frames; default to 4.

```ts
const result = await env.MEDIA_SERVICE.moderate(
  {
    type: "video",
    moderationMode: "sampled_frames",
    frameSampleCount: 4,
    frames,
    models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
  },
  request,
);
```

A browser can send frames unrelated to the uploaded file. Use those samples
for triage. When publication requires checking the video itself, keep it
pending until an authorized reviewer or a trusted check inspects that version.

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
| `allow`            | `approved`                 | Available to its chosen audience                  |
| `review`           | `pending_review`           | Saved, awaiting review                            |
| `blocked`          | `rejected`                 | Not published                                     |
| `unavailable`      | `pending_review`           | Saved, moderation unavailable; retry/review later |
| `credits_required` | no insert or pending draft | Show top-up/billing                               |
| `auth_required`    | no insert                  | Show sign-in                                      |

Apply `allow` only to the bytes actually checked on a successful response.
Non-200 moderation responses are not unsafe content. Parse JSON if possible and use `decision.status`. Provider failures should never become `rejected`; keep pending/retry.

Store these fields on the media row:

```txt
moderation_request_id = moderationJson.requestId
moderation_reason = moderationJson.decision.reason
moderation_code = moderationJson.code ?? moderationJson.decision.status
moderation_checked_at = now
```

## Upload route skeleton

This route also reads the decision on HTTP failures. Keep the raw response for that case.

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
    moderationRes.ok &&
    file.type.startsWith("image/") &&
    status === "allow" &&
    moderationJson.decision.publishable === true
      ? "approved"
      : status === "blocked"
        ? "rejected"
        : "pending_review";

  // Store privately, record the moderation fields and return the uploader's
  // status and audience. Never return the storage key or raw provider data.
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

After upload, show the uploader the saved status and actual audience.

- `approved`: show who can see it. Say “Published” only after it is actually public.
- `pending_review`: “Saved — awaiting review” or “Saved — moderation unavailable, review pending”.
- `rejected`: “Not published”.
- `credits_required`: show top-up UI.
- `auth_required`: show sign-in.

Do not refresh only the public feed after upload; also refresh `GET /api/my/media` or update local state with the POST response.

## Check access after a change

With separate test users, approve a private upload and check that a visitor
can neither find nor download it. Share it with one person, check the bytes,
revoke access and try the same URL again. Publish a separate preview and prove
that its original stays private. Check pending and rejected items in the
uploader view and their absence from other people's results.

## Anti-patterns

- Public feed is the only place uploaders can see uploaded media.
- Pending media disappears after upload.
- No `my uploads` or review queue.
- Only storing `moderation_status` without request id/reason/code.
- Sending only `frame_0` when the owner asked for sampled video moderation.
- Treating provider errors as `rejected`.
- Calling Sightengine directly.

---
name: "cloudflare-platform-content-moderation"
description: "Generated-app user image, video, and reported-text moderation consent, cost, decision, and UX rules."
---

# Generated-App Content Moderation

Use this when a generated app accepts end-user uploaded/recorded images or videos, camera captures, profile photos, public galleries, user-generated media feeds, marketplaces, dating/social content, classroom/kids content, or customer-reported content.

## Product default

Recommend platform moderation when users are building features where end users can upload, record, publish, or share images/videos. Do not silently add it.

Before implementing, ask the owner whether to add moderation and explain:

- moderation calls use the managed `MEDIA_SERVICE`;
- each successful provider operation consumes owner/platform credits;
- the app should show clear upload/review states;

- if credits are insufficient, the app must handle `402 insufficient_runtime_credits` and show top-up/paywall UI.

Suggested wording:

```txt
This app lets end users upload/share media. I recommend adding managed content moderation for images/videos before publication. It uses the platform media service and costs credits per successful moderation call. Should I add it now?
```

## Text policy

Do not automatically send every chat message, comment, review, or text field to Sightengine. That is usually overkill and can burn credits quickly.

Use text moderation only when:

- the owner explicitly asks for automatic text moderation;
- a user reports content and an admin/reviewer opens or rechecks it;
- high-risk public profiles/listings need a specific text safety gate;
- the feature already has an intentional abuse/report workflow.

For normal messaging/comment systems, prefer local reporting, blocklists/rate limits, and human review first. Add managed text moderation only after user confirmation and cost disclosure.

## Architecture

Generated app Worker route:

```txt
browser upload/report action
  → generated app server route
  → env.MEDIA_SERVICE.fetch("https://media.internal/v1/moderation/check", ...)
  → managed-media-service
  → provider (Sightengine)
```

Manifest binding:

```json
{ "type": "media_service", "name": "MEDIA_SERVICE" }
```

`Env` typing:

```ts
export interface Env {
  MEDIA_SERVICE: Fetcher;
}
```

Load `cloudflare-platform-managed-service-auth` before implementation. Server
routes must forward only platform actor headers with
`managedServiceHeaders(request, ...)`; never expose provider credentials or
call Sightengine directly from generated app code or browser code.

## Endpoint

```txt
POST /v1/moderation/check
```

The platform returns a normalized decision. Generated apps must use `decision`, not raw provider fields:

```ts
type ModerationDecision =
  | { status: "allow"; publishable: true; reason: string }
  | {
      status: "review";
      publishable: false;
      reason: string;
      signals?: unknown[];
    }
  | {
      status: "blocked";
      publishable: false;
      reason: string;
      signals?: unknown[];
    }
  | {
      status: "unavailable";
      publishable: false;
      retryable?: boolean;
      reason: string;
    }
  | { status: "credits_required"; publishable: false; reason: string }
  | { status: "auth_required"; publishable: false; reason: string };
```

Decision handling rules:

- `allow` → approve/publish.
- `review` → keep pending and show in owner/admin review queue; do not tell the user they violated policy.
- `blocked` → reject with neutral language.
- `unavailable` → keep pending and show retry / “moderation unavailable”. Do not reject as unsafe.

- `credits_required` → show billing/top-up UI.

- `auth_required` → show sign-in.

JSON examples:

```ts
await env.MEDIA_SERVICE.fetch("https://media.internal/v1/moderation/check", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  body: JSON.stringify({
    type: "image",
    url: imageUrl,
    models: ["nudity-2.1", "weapon", "gore-2.0", "offensive", "text-content"],
  }),
});
```

```ts
await env.MEDIA_SERVICE.fetch("https://media.internal/v1/moderation/check", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  body: JSON.stringify({ type: "text", text: reportedText, lang: "en" }),
});
```

Multipart media uploads can pass `type=image|video`, `models`, and `media=<file>`.

JSON media inputs can use `url`, `mediaUrl`, `videoUrl`, `imageUrl`, `fileUrl`, or `contentUrl`. Recorded browser media can also use `dataUrl`/`mediaDataUrl`, or `base64`/`mediaBase64` with `mediaType` and optional `fileName`; the platform converts those to provider multipart upload. Prefer R2/public URLs for large files.

## Cost-saving video guidance

For free-tier/provider-limit safety, avoid sending every full video automatically.

Default video policy for generated apps:

1. Ask the owner how many frames to sample for video moderation. Default to 4 frames.
2. Browser-sample that many frames uniformly over the video's duration with `<video>` + canvas.
3. Submit the sampled frame data URLs to `MEDIA_SERVICE` as `type: "video"`, `moderationMode: "sampled_frames"`, `frameSampleCount`, and `frames`.
4. The platform will uniformly choose up to `frameSampleCount` frames, moderate them as image checks, combine the decisions, and bill by estimated visual operation groups × sampled frames.
5. Send the whole video (`moderationMode: "full_video"` and multipart `media=<video>`) only when the owner explicitly accepts the potentially much higher cost and the video is within provider limits.

Example sampled-frame request:

```ts
await env.MEDIA_SERVICE.fetch("https://media.internal/v1/moderation/check", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  body: JSON.stringify({
    type: "video",
    moderationMode: "sampled_frames",
    frameSampleCount: 4,
    frames: [frame0DataUrl, frame1DataUrl, frame2DataUrl, frame3DataUrl],
    models: ["nudity-2.1", "weapon", "gore-2.0", "offensive"],
  }),
});
```

Do not run FFmpeg, shell, or long synchronous frame extraction inside generated Workers. If heavy extraction is needed, ask before adding an async media job pipeline.

## Billing requirements

Managed moderation is billed to Firecloud account credits by the platform service per successful provider operation. Generated apps using moderation must still include:

- generated-app auth before spendy actions;

- balance/top-up/paywall UI from `/_firecloud/billing/*` or the billing widget;
- `402 insufficient_runtime_credits` / `decision.status === "credits_required"` handling on moderation routes;

- honest UI states for `queued`, `checking`, `needs review`, `rejected`, `approved`, and `provider unavailable` where appropriate.

Do not hide moderation costs. Mention credits in the owner-facing setup flow and any admin settings screen.

## Recommended app UX

- Show upload pending state: “Checking media before publishing…”.
- Store content as `pending_review` until moderation passes.
- Auto-publish only when `decision.status === "allow"` and `decision.publishable === true`.
- Send `review` results to an owner/admin review queue rather than deleting silently.
- Provide an authenticated “my uploads” list that includes the uploader's own `pending_review` and `rejected` media. The public feed can filter to `approved`, but pending uploads must not disappear.
- Store moderation request id, reason, code/status, and checked-at timestamp.
- For `unavailable`, keep content pending and offer retry; do not treat provider/request failures as unsafe content.
- Keep user-facing rejection language neutral.
- Let owners disable or configure thresholds from an admin/settings screen if requested.

## Anti-patterns

- Adding moderation without asking the owner.
- Calling Sightengine directly from generated app code or exposing API keys.
- Sending every piece of text automatically by default.
- Moderating every video frame or every keystroke.
- Skipping billing UI / `402` handling.
- Treating moderation as perfect; borderline results need review.
- Having only a public approved feed, so newly uploaded pending media disappears from the uploader's UI.

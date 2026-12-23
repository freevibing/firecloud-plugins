---
name: "cloudflare-platform-media-service"
description: "Authored React/Remotion video rendering, video merging, exact edits, timed speech transcription, private assets, prices and persistent jobs for agents and generated Apps."
---

# Managed Media Service

Use this for platform-run composition, transcription, muxing, caption burn-in, inspection, final render assembly, or owner-approved moderation. Load `cloudflare-platform-managed-service-auth` and `ai-credits-widget` before spendy calls.

## Binding

```json
{ "type": "media_service", "name": "MEDIA_SERVICE" }
```

```ts
import type { MediaService } from "./firecloud-services";

export interface Env {
  MEDIA_SERVICE: MediaService;
}
```

## Contract

Use `MEDIA_SERVICE` when the app needs platform-run media composition or processing of existing/staged assets, such as muxing, caption burn-in, transcription, metadata inspection, final render assembly, or content moderation of user-submitted images/videos/text. Browser-local previews are fine for immediate UI feedback, but final downloadable/rendered media should go through the service contract when supported.

For end-user images/videos, recommend moderation but do not silently add it. Ask the app creator first and explain that successful moderation provider operations are billed to Firecloud account credits by the platform service. For text, do not automatically moderate every message/comment by default; use text moderation only when creator-requested, report-triggered, or limited to a high-risk safety gate. Load `cloudflare-platform-content-moderation` for the full policy.

Do not use `MEDIA_SERVICE` for AI music/video/image generation. Use `AI_PROXY` generation endpoints for that; image, text-to-video, and music generation are supported when accepted priced models are returned by the AI model catalog, while speech may still return `501 not_implemented`.

Current endpoints:

```txt
GET  /v1/media/actions
GET  /v1/moderation/actions
POST /v1/moderation/check
POST /v1/media/compositions
POST /v1/media/compositions/quote
GET  /v1/media/compositions/:jobId
GET  /v1/media/compositions/:jobId/content
POST /v1/media/compositions/:jobId/cancel
```

The detailed moderation request, cost, consent, decision, and UX contract lives
in `cloudflare-platform-content-moderation`. Load it before implementing any
user-content moderation path; keep this service file focused on the service
boundary and action catalog.

Prefer `compose(input, request)` for JSON compositions and `moderate(input, request)` for authorized JSON moderation. Keep fetch for file bytes.

Action catalog pattern:

```ts
async function loadMediaActions(env: Env, request: Request) {
  const { actions } = await env.MEDIA_SERVICE.actions(request);
  return actions;
}
```

Rules:

- Do not run FFmpeg, shell commands, containers, or long synchronous media jobs inside generated Worker code.
- Do not promise final MP4/audio outputs until the selected media action succeeds and the app handles queued/failed job status.
- Use app-owned R2 for ordinary files; use image/video libraries when Firecloud must own transformation, Stream playback, cleanup, billing, or cross-Flow asset identity.

## Author any video with React and Remotion

Discover `render_video` first. Agents call that tool; Apps send the same input to
`POST /v1/media/compositions` through the signed `MEDIA_SERVICE` binding. Use it
for presentations, instructional videos, animated explanations, charts, title
sequences or any composition requiring precise scenes. The engine runs your TSX
component with React and Remotion; there is no fixed scene template to obey.

```json
{
  "action": "render_video",
  "version": 1,
  "engine": "remotion",
  "idempotencyKey": "app-introduction-v1",
  "source": "import React from 'react'; import {AbsoluteFill, Img, useCurrentFrame, interpolate} from 'remotion'; export default function Film({assets, title}) { const frame = useCurrentFrame(); return <AbsoluteFill style={{background:'#101828',color:'white',padding:64}}><h1 style={{opacity:interpolate(frame,[0,20],[0,1],{extrapolateRight:'clamp'})}}>{title}</h1><Img src={assets.screen} style={{width:'80%'}} /></AbsoluteFill>; }",
  "inputProps": { "title": "Meet your new App" },
  "assets": { "screen": "/v1/results/owned-screenshot-id" },
  "durationInFrames": 150,
  "fps": 30,
  "resolution": { "width": 1280, "height": 720 },
  "maxRenderSeconds": 60
}
```

Export one default React component. It receives `inputProps` plus `assets`, a map
of local URLs for named staged files. Use Remotion `Sequence`, `AbsoluteFill`,
`Img`, `OffthreadVideo`, `Audio`, `interpolate` and `spring` for exact composition,
soundtracks, captions and animation. Inline SVG and CSS are available. Import
`react` and `remotion` (currently 4.0.532); external packages, remote fonts, network
requests, credentials and custom build scripts are unavailable. Do not call
`registerRoot` or declare your own `Composition`; Firecloud supplies the root and
the output dimensions/frame count. Keep time deterministic with frame hooks.

Assets accept authorized `/v1/results/<id>` handles, `/v1/media/assets/<id>/content`
Library references or public HTTPS sources. Library access from an App also needs
its signed Library capability and current read grants; a Media binding alone does
not grant access. Assets remain private and are staged before rendering. Use only
supported image/audio/video files, never send a private asset through a public URL.

Price the render with `price_plan` or `POST /v1/media/compositions/quote`. The hold
uses `maxRenderSeconds` (30–1800, default 120), and the successful job settles its
measured sandbox compute up to that hold. This is compute time, not film length:
allow about 1.5 seconds per second of 30 fps film, plus 60.
Any separate narration, music or image generation has its own price. Current
limits are 64 KiB source, 16 KiB props, 32 named assets, 256 MiB per asset, 1 GiB
combined input/output and 600 seconds of film. The catalog owns current limits.

Retain the code, assets, inputs, key and job ID. Follow the same persistent-job
reading and retry rules below; no App code, browser recording workaround or new
download route is needed to deliver a video in chat. Show the returned playable
markdown. Revise the code with a new intentional key while reusing approved assets.
Use `cancel_media_composition_job` or POST to the cancellation endpoint to stop a
job. Poll until terminal; retry `media_job_busy` after 15 seconds. Confirmed
cancellation releases the hold. A render already completed keeps its result and
actual charge. Never replace an uncertain job with a new paid submission.

## Join video clips

For a longer video or several scenes from one request, load `video-production`
for shot planning, continuity, review and the single final deliverable.

Discover `merge_videos` in the action catalog first; `unavailable` means this
deployment has not enabled Firecloud's media processing. Platform agents use
`list_media_actions`, `compose_media`, and `get_media_composition_job`. When the
pieces need trimming or exact cuts, use `edit_video` instead (below). Apps use
the same contract through their signed `MEDIA_SERVICE` binding.

Composition follows the App binding's existing paid-use setting: the person
using it pays unless its builder has chosen to cover that use. Honor credit,
sign-in and paused-use refusals. Moderation retains its separate workspace-paid
policy.

```json
{
  "action": "merge_videos",
  "idempotencyKey": "episode-1-assembly-v1",
  "clips": ["/v1/results/clip-one-id", "/v1/results/clip-two-id"],
  "audio": "preserve",
  "resolution": { "width": 1280, "height": 720 },
  "fps": 24
}
```

Send this to `POST /v1/media/compositions`. The `clips` array sets playback
order. Inputs can be public HTTPS URLs or private managed result URLs the caller
can read. The service copies public sources into private storage before joining.
Use the catalog's limits for the current deployment. The action accepts 2–60
MP4s, each at most 1 GiB and 600 seconds, totaling at most 4 GiB and 1200 seconds
(20 minutes). Outputs are capped at 2 GiB. HTTPS sources should support byte
ranges and strong ETags so interrupted transfers can resume. It keeps clip audio
in playback order, re-encoded as stereo; a clip without sound is silent for its
length, so the sound stays in step. Clips of other sizes, shapes or frame rates
are fitted inside the output with black bars and played at its frame rate; the
default output is 1280×720 at 24 fps. A join too slow to finish in one run is
refused before any credits are held (`media_too_long`): at 1920×1080 and 30 fps
that is about ten minutes of clips. It does not create transitions, voice
continuity, or a timeline UI.

Persist the returned `job.id`; read its status no more often than every 15
seconds. In generated Think agents, `get_media_composition_job` waits up to five minutes inside one
tool call, emitting progress without intermediate model steps and respecting that
interval. Prefer its default wait; `waitMs: 0` only reads once. If the bounded wait
ends while pending, keep the same job id for the next wait. Native Firecloud builder
chats provide a 30-second bounded composition wait. Other MCP hosts and
direct binding callers own their polling schedule. Work continues after the caller
disconnects. Repeat the **same key and inputs** if submission times out. A changed
request needs a new key. Only a
`succeeded` job has a usable result; serve `result.contentUrl` through the signed
binding, and reuse `result.url` as a managed input. For chat, use the returned
markdown. A `needs_review` job may already have used paid processing: retain
the ID and report it for reconciliation, rather than submitting again. Credits
are held up front from the clips' lengths, settled from the measured processing
time up to that hold, and refunded on confirmed failure. A render that times
out, fails in its own code, is cancelled or makes too large a file is charged
for the seconds it ran. The catalog's ceiling is the most any job can hold.

## Edit and transcribe existing media

`edit_video` and `transcribe_audio` work on media that already exists, in
Firecloud's own processing sandbox. Platform agents call the `edit_video` and
`transcribe_audio` tools; Apps send the same objects to
`POST /v1/media/compositions`. Both return the same kind of job as a merge. Use
the same reading, retry and `needs_review` rules, and `get_media_composition_job`
or `GET /v1/media/compositions/:jobId` to follow them. To correct spoken
mistakes in a finished video, follow `video-production`.

```json
{
  "action": "transcribe_audio",
  "idempotencyKey": "news-words-6-12",
  "source": "/v1/results/final-video-id",
  "start": 6,
  "end": 12,
  "language": "it"
}
```

A succeeded transcription has `result.transcript`:
`{ "language", "start", "end", "text", "words": [[start, end, word], ...] }`.
Times are in seconds of the source, not of the window. Transcribe at most ten
minutes per job; keep windows short when only a few words matter.

```json
{
  "action": "edit_video",
  "idempotencyKey": "news-fix-v1",
  "segments": [
    { "source": "/v1/results/extended-intro-id", "end": 20.92 },
    { "source": "/v1/results/report-id", "start": 4.04 }
  ],
  "audioPatches": [
    {
      "source": "/v1/results/extended-intro-id",
      "sourceStart": 22.4,
      "sourceEnd": 23.48,
      "outputStart": 9.2,
      "outputEnd": 10.4,
      "insertAt": 9.25,
      "tempo": 0.94
    }
  ]
}
```

`segments` play in order, each with its own sound. A segment without `start` or
`end` uses the whole source. Cuts snap to frames and get short sound fades.
`audioPatches` replace sound in the edited timeline without changing the picture.
Each one silences `outputStart`–`outputEnd` and places the source's
`sourceStart`–`sourceEnd` at `insertAt` (default `outputStart`). Loudness matches
the replaced speech unless `gainDb` is set. `tempo` (0.8–1.25) changes speed but
not pitch. The output uses the first segment's size and frame rate, scaled
down to 1920×1080 and 60 fps, unless `resolution` or `fps` is given; other
sizes are fitted with bars. Without them the hold assumes 1920×1080 at 60 fps,
so set both for an edit longer than about five minutes. Read the
action catalog for the current source, segment, patch, size and duration limits.

Both actions hold credits from their sources' lengths and settle from the
sandbox seconds used, plus the minutes of speech transcribed. A failed job is
refunded, unless it timed out, was cancelled or made too large a file: then the
seconds it ran are charged. Its `error.message` says what to change, for example
a time past the end of a source.

For continuity, first generate each clip through `AI_PROXY` or `generate_ai_video`.
Read the selected model's schema and use only supported image, audio and video
references. Describe what each reference should guide, such as appearance,
motion, voice, music or ambience, within that endpoint's capabilities. Reuse
relevant references across clips and, when supported, the previous clip or its
ending frame. Audio reference conditioning does not imply that the supplied
recording plays unchanged. Review each result before merging; references improve
consistency but do not guarantee exact reproduction or seamless cuts. Composition
joins the chosen clips as they are.

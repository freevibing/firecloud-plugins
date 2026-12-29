# Video generation and review

For a longer film, multiple scenes, continuation or one assembled deliverable,
load `video-production` before planning paid shots.

Read `references/media.md` for task model discovery, diagnostic handling and authenticated result retrieval. Use the AI skill's binding and auth helper.

## Review a finished private export

On a Firecloud Cloud App host, check availability with a signed-in, same-origin JSON POST to `/_firecloud/ai/video-review`. Send `{action:"models", use:"AI_PROXY", export:{jobId,resultId}}` with the actual AI binding and the person's completed managed MP4. Omit `export` for discovery only. An empty list or unavailable endpoint means no native review.

For a returned model, show `estimatedCredits` separately from the temporary `maxCredits` hold. The estimate assumes a single two-frame-per-second pass. Actual reads can vary. Name the provider, audio capability and temporary upload (deletion attempted after review, one-hour expiry). The estimate needs no upload or hold. Unused credits return after settlement. Unconfirmed usage awaits reconciliation.

Require explicit approval for that scope and hold. A saved permission needs a visible limit, provider, expiry and way to revoke it. Submit `{action:"review", use, model, revision, maxCredits, jobId, resultId, prompt, allowTemporaryUpload:true, idempotencyKey}` to the same endpoint. Use the unchanged offer and a fresh UUID per approval, stable across retries. Reconfirm changed offers.

Only the person's own successful managed MP4 up to `maxBytes` is eligible. Never submit a media URL. Show actual `credits`, returned `releasedCredits` and temporary file cleanup from `deleted` and `expiresAt` (Unix seconds). Never retry a charge automatically.

Keep `feedback` separate from `evidence.frameSeconds`, `evidence.audioStarts` and `evidence.readsWithoutEvidence`. Audio start times do not establish duration. Null feedback means no usable review. Never describe sampled stills as a video review.

## Choose generation, editing or continuation

On Firecloud Cloud, choose a route and keep that account for the whole job. For managed OpenRouter query `GET /v1/models?task=text-to-video` through `AI_PROXY`. For a person's connected Higgsfield binding use `await env.HIGGSFIELD.call("video.models", {}, request)`. Use the actual binding name. Refresh before planning and replace the list only on success.

Use `models[].video.route`, `supportedTasks` and `taskRules[videoTask]` on both paths. Model IDs are `id` on managed AI and `modelId` on the connector. Only offer supported tasks. The catalog reports required inputs, frame positions, reference types, limits, supported sizes and durations, sound and qualification gaps. Never switch routes or accounts silently.

- `generate` creates a clip. A first or last frame anchors a picture. An ordered reference can guide the result. Neither continues motion.
- `edit` changes the supplied clip. Omit duration when the task uses the source length.
- `extend` needs a completed video as `sourceVideo` and a duration in added seconds. Follow `additionalReferences` for this task. The source consumes a video slot. Check `inputVideo` for frame rate, rotation and sizes before submitting. A provider may still reject encoded media.
- Only expose a sound switch for `sound: "toggle"`. Native sound, voices and visual identity may change between segments. Decide cuts, music and mixing in the App.
- Use the completed job's output mode. Append a `segment` once, replace the source with a `full` result, and stop automatic assembly for `inspect` until the App verifies what the result includes.

### Run a managed OpenRouter task

Use the model slug to preserve the selected provider. Quote through `POST /v1/quotes` with `{ steps: [{ kind: "video", request: input }] }` and check for a refusal. Submit the same input to `POST /v1/text-to-video` with `maxCredits` set to the approved step ceiling in Firecloud credits. Forward the same actor on each request.

```ts
const input = {
  model: model.slug,
  videoTask: "extend",
  sourceVideo: { url: previous.job.result.url },
  prompt,
  duration: 5,
  idempotencyKey: attemptKey,
};
```

Use an owned MP4 at `/v1/results/<id>`. Firecloud measures its length, checks access and gives OpenRouter a temporary link. Never pass provider job IDs. Poll the returned job as below. Read `job.outputMode` after success. Recover a lost handle or cancel an unsent attempt by posting `{ videoAction: "recover" | "cancel", idempotencyKey }` to the same endpoint.

### Run through a connected Higgsfield account

Use the person's connector. Only use `callFor` if the person granted continuing access. Use confirmed Higgsfield media IDs or completed job IDs from this account. Pass `referenceImageId` or `lastFrameImageId` for frames. Use ordered `references` with `type`, `mediaId` and actual `durationSeconds` for video or audio. Never forward private Firecloud URLs.

```ts
const input = {
  model: model.modelId,
  videoTask: "extend",
  prompt,
  duration: 5,
  sourceVideo: {
    mediaId: previous.job.job_id,
    durationSeconds: measuredSeconds,
  },
};
const call = (name, body) => env.HIGGSFIELD.call(name, body, request);
const { quote, error } = await call("video.quote", input);
if (error || !quote) throw new Error("Video quote unavailable");
// After approval in this account's Higgsfield credits
const receipt = await call("video.submit", {
  ...input,
  quoteId: quote.quoteId,
  maxCredits: approvedStepCeiling,
  idempotencyKey: attemptKey,
});
```

Check for `error` on each response. A changed account, schema or price needs a fresh quote. Recover and poll with `video.job` and `{ idempotencyKey }`. Read `job.status`, `job.job_id`, `job.result_url` and the receipt's `output`. Treat signed outputs as private. Use `video.cancel` with the same key to prevent dispatch.

### Run dependent and independent clips within one approval

Store a durable plan with explicit predecessor IDs, account, route, step ceilings and one stable 8–128 character key per attempt. Use letters, digits, dots, hyphens, underscores or colons. Approve the sum of ceilings separately for each payer and currency. Never add provider credits to Firecloud credits.

Run independent roots concurrently. Release a dependent step only after its predecessor succeeds. Requote with the real source and check the remaining budget atomically before dispatch. Stop descendants on failure, cancellation, ambiguous output or a quote above the approved ceiling. Reuse the same key after disconnects. Reconcile unknown or submitting attempts before any new purchase.

Cancellation can win only before submission. A submitted job may still finish and cost credits. Stop scheduling descendants and keep tracking that job. A fresh key represents a new purchase.

## Generate and poll managed video

Text-to-video pattern:

```ts
type AiGenerationJob = {
  id: string;
  model: string;
  result: null | {
    byteSize: number;
    contentType: string;
    id: string;
    url: string;
  };
  status: "pending" | "running" | "succeeded" | "failed";
};

async function startVideoGeneration(
  request: Request,
  env: Env,
  prompt: string,
  model: string,
) {
  const response = await env.AI_PROXY.fetch(
    "https://ai.internal/v1/text-to-video",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({
        model, // use an id returned by GET /v1/models?task=text-to-video
        prompt,
        duration: 4,
        aspectRatio: "16:9",
        resolution: "720p",
      }),
    },
  );

  const result = (await response.json().catch(() => ({}))) as {
    code?: string;
    error?: string;
    job?: AiGenerationJob;
    model?: string;
    payerKind?: "runtime_app_customer" | "firecloud_account";
  };

  if (!response.ok) {
    throw Object.assign(
      new Error(result.error ?? `AI video request failed: ${response.status}`),
      {
        status: response.status,
        body: result,
      },
    );
  }

  if (!result.job) throw new Error("AI video job was not returned.");
  return result.job;
}

async function loadVideoGenerationJob(
  request: Request,
  env: Env,
  jobId: string,
) {
  const response = await env.AI_PROXY.fetch(
    `https://ai.internal/v1/jobs/${jobId}`,
    {
      headers: managedServiceHeaders(request),
    },
  );
  const result = (await response.json().catch(() => ({}))) as {
    code?: string;
    error?: string;
    job?: AiGenerationJob;
  };
  if (!response.ok && response.status !== 202) {
    throw Object.assign(
      new Error(result.error ?? `AI video job failed: ${response.status}`),
      {
        status: response.status,
        body: result,
      },
    );
  }
  if (!result.job) throw new Error("AI video job was not returned.");
  return result.job;
}
```

`POST /v1/text-to-video` and `POST /v1/videos/generate` accept `{ prompt, model?, aspectRatio?, duration?, generateAudio?, negativePrompt?, quality?, resolution?, seed?, referenceImageUrl?, lastFrameImageUrl?, references? }`. `referenceImageUrl` is the image-to-video first frame and `lastFrameImageUrl` the optional last frame; both take an `https://` URL, a base64 `data:image/*` URL, or a managed AI result reference like `/v1/results/<id>` (the service inlines result references itself, so an earlier image generation's `result.url` can seed a video). They are only valid for models whose catalog entry advertises the matching frame support (`video.supportedFrameImages`); other models return `400` with `code: "invalid_media_input"`. Video generation is async by default: the service reserves estimated credits, starts the provider request or platform background job, and returns `202` with `job.id`. Poll `GET /v1/jobs/:id` with forwarded actor headers until `job.status === "succeeded"`, then render or proxy `job.result.url` through a generated-app route that forwards actor headers to `GET /v1/results/:id`. If the job handle is lost, recover recent video jobs with `GET /v1/jobs?taskType=text-to-video` rather than starting another paid attempt. The old immediate-result behavior is only for deliberate sync calls with `async: false`, `wait: true`, or `sync: true`. Responses include `payerKind` so callers can distinguish runtime app customer billing from Firecloud account billing. If no priced accepted adapter-backed model is available, it returns `503` with `code: "no_available_models"`. If the app requests a model that is not accepted for the task, it returns `400` with `code: "model_not_available"`.

- Query `GET /v1/models?task=text-to-video` before offering video model choices; only returned models are accepted, priced, and adapter-backed. Each entry carries the model's real input options — `video.supportedDurations`, `video.supportedResolutions`, `video.supportedAspectRatios`, `video.supportedFrameImages` (which reference frames it accepts), `video.seed`, and `video.generateAudio` — so build pickers from those instead of hardcoding values, and only show a reference-image input when `video.supportedFrameImages` is non-empty.
- For video generation, call `POST /v1/text-to-video` or `POST /v1/videos/generate`; by default this returns a job, so poll `GET /v1/jobs/:id` and render the completed `job.result.url` through a generated-app route that forwards actor headers to `GET /v1/results/:id`.

### Reference images, audio and video

`generate_ai_video` and the managed video endpoint accept `references: [{ type: "image" | "audio" | "video", url, durationSeconds? }]`. Discover a runnable model advertising **every** supplied `video.supportedReferenceTypes`; follow its `video.referenceLimits` and schema. Output audio or first-frame support alone does not imply reference-audio or mixed-reference support. Firecloud adapts the canonical array to each provider's native fields.

```json
{
  "model": "<compatible model id from discovery>",
  "prompt": "Use the supplied image for the coastal setting and the audio to guide the sea ambience. Show waves reaching the shore.",
  "references": [
    { "type": "image", "url": "/v1/results/owned-scene" },
    { "type": "audio", "url": "/v1/results/owned-audio", "durationSeconds": 4 }
  ]
}
```

- Include actual positive clip durations for audio/video. Counts, duration bounds, visual companions and combinations with first/last frames are provider- and endpoint-specific. Some endpoints require a visual reference with audio; others allow audio alone. Choose output options from the selected model's schema, including `duration: -1` only where supported for automatic duration.
- Describe each reference's intended purpose in the prompt, such as appearance, motion, voice, music, ambience or sound effects, within the selected endpoint's documented capabilities. Audio references are general inputs, not necessarily voice samples. Reference conditioning guides generated media; playing a supplied recording unchanged requires explicit soundtrack support and cannot be assumed from an audio-reference field.
- Preserve references and their per-kind order on retries; never drop one or fall back to an incompatible model. References do not guarantee exact reproduction or continuity. Do not invent controls or a specialized UI unless the user asks for one.
- URLs can be HTTPS, correctly typed base64 data URLs or owned `/v1/results/<id>` handles. Firecloud resolves private handles with caller permissions before billing and snapshots them for durable jobs. Do not publish private inputs to make them fetchable.
- Managed uploads/inline inputs accept JPEG/PNG/WebP, MP3/WAV and MP4/MOV, with 6 MiB per file and 16 MiB combined encoded inline input. Larger files require provider-fetchable HTTPS URLs within the selected model's limits. Providers validate actual codecs and durations.

When private uploads are needed, proxy `POST /v1/video-references?type=audio&durationSeconds=4&name=reference.mp3` with the raw body, its `Content-Type` and verified actor headers through `ai_service`. Use `type=image` without duration, or `type=video` with duration. The response's `reference.url` is an authorized reusable handle. `GET /v1/video-references` lists the caller's uploads (up to 100); `DELETE /v1/video-references?id=<resultId>` removes an owned upload, without changing already-started jobs. Forward only `{ type, url, durationSeconds? }` to generation.

### Offline H3 Max through fal

When discovery returns `minimax/h3-max/extend-video` or `minimax/h3-max/reference-to-video`, read its invocation schema before composing the request. These are asynchronous managed AI operations. Include a stable `idempotencyKey` (8–128 letters, digits, dots, colons, underscores or hyphens) for each intentional paid attempt. Repeat the same key and inputs after a disconnect to recover the same job. A conflicting retry is refused. Keep polling its job; a submission or settlement marked unconfirmed needs reconciliation, never an automatic new render.

- **Extend Video:** supply `sourceVideo: { url: "/v1/results/<owned-video-id>" }`. Firecloud checks the actual MP4 header: 1.625–60 seconds, at most 50 MB, aspect ratio 0.4–2.5. `duration` is new footage (0.71–15 seconds). The result is the **full extended video**, with the source included once and its original soundtrack retained. Optional audio references condition sound in the continuation; they are not an exact soundtrack replacement. Do not concatenate the source with this full result. Continuation-only output is not exposed: fal repeats 1.625 seconds of source context, and Media has no trim operation.
- **Reference to Video:** `references` accepts images or video, optionally mixed with audio, in their supplied order. Include at least one image or video reference when supplying audio. First/last frame images are separate controls and do not satisfy that requirement. Use the prompt to assign appearance, movement, music, ambience, effects or voice. Limits are nine images, three videos, three audio clips, twelve references overall; video/audio clips are 2–15 seconds each and at most 15 seconds per modality in total. Audio-only conditioning is rejected before billing. Output duration is 0.92–15 seconds.
- Choose resolution and aspect ratio from the endpoint's schema. H3 has native audio output and does not accept a `generateAudio` toggle. Provider-native controls such as `output`, `video_url`, `reference_conditions`, middle frames and safety overrides are not managed inputs. These endpoints do not provide realtime Director sessions.
- Price comprises generated seconds plus reference usage above a shared 4,096-token allowance. Firecloud reserves an estimate and settles the provider-reported request cost, including reference usage. A long or high-frame-rate reference can dominate the cost. An audio reference guides generation; exact playback of a supplied recording requires a separate explicit soundtrack capability.

Source videos are streamed from private storage to fal for the generation. Reference uploads retain the existing 6 MiB/file and 16 MiB combined inline limits. Results use resumable multipart retrieval with 10 MiB parts and a 2 GiB delivery limit; only a completed private result is registered and settled. Short-output qualification does not qualify the entire size envelope. Do not promise large full outputs before they are qualified.

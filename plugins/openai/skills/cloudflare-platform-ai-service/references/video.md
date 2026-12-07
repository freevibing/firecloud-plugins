# Video generation

For a longer film, multiple scenes, continuation or one assembled deliverable,
load `video-production` before planning paid shots.

Read `references/media.md` for task model discovery, diagnostic handling and authenticated result retrieval. Use the AI skill's binding and auth helper.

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

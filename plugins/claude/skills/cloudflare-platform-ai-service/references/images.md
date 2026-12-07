# Image generation and editing

Read `references/media.md` for task model discovery, diagnostic handling and authenticated result retrieval. Use the AI skill's binding and auth helper.

Text-to-image pattern:

```ts
async function generateImage(
  request: Request,
  env: Env,
  prompt: string,
  model?: string,
) {
  const response = await env.AI_PROXY.fetch(
    "https://ai.internal/v1/text-to-image",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({
        model, // optional; use an id returned by GET /v1/models?task=text-to-image
        prompt,
        width: 1024,
        height: 1024,
        steps: 4,
      }),
    },
  );

  const result = (await response.json().catch(() => ({}))) as {
    code?: string;
    error?: string;
    model?: string;
    payerKind?: "runtime_app_customer" | "firecloud_account";
    result?: {
      byteSize: number;
      contentType: string;
      id: string;
      url: string;
    };
  };

  if (!response.ok) {
    throw Object.assign(
      new Error(result.error ?? `AI image request failed: ${response.status}`),
      {
        status: response.status,
        body: result,
      },
    );
  }

  return result.result;
}
```

`POST /v1/text-to-image` and `POST /v1/images/generate` accept `{ prompt, model?, negativePrompt?, width?, height?, steps?, guidance?, seed?, referenceImageUrl? }`. `referenceImageUrl` (an `https://` URL, a base64 `data:image/*` URL, or a managed AI result reference like `/v1/results/<id>`) is only valid for models whose input modalities include `image` (image-editing models); other models return `400` with `code: "invalid_media_input"`. The service only runs accepted text-to-image offerings with pricing information and an adapter, reserves estimated credits before generation, stores successful image bytes in platform R2, records billing, and returns `result.url` for authenticated retrieval. Responses include `payerKind` so callers can distinguish runtime app customer billing from Firecloud account billing. If no priced accepted adapter-backed model is available, it returns `503` with `code: "no_available_models"`. If the app requests a model that is not accepted for the task, it returns `400` with `code: "model_not_available"`.

## 360° panoramas

For a sky, a room or any scene the viewer looks around in, send `panorama: true` instead of a width and height. Don't stretch an ordinary picture to 2:1, because its left and right edges won't meet. With `panorama: true` the service picks a model that makes 360° panoramas, unless you name one. The picture comes back as a 2:1 equirectangular image whose edges meet, and the reply carries `panorama: true`. Models that make panoramas are marked `panorama: true` in `GET /v1/models?task=text-to-image`. They are never the default for an ordinary picture.

A panorama is large (HY-World makes 7680×3840, about 34 MB) and can take a minute or more. Make it once, keep its result id, and give the visitor a "making your sky" state while it runs. Scale it down for the device before using it as a texture. If no panorama model is enabled, the call returns `503` with `code: "no_available_models"`. Naming a model that doesn't make panoramas returns `400` with `code: "invalid_media_input"`. Fall back to your own scene in either case.

- Query `GET /v1/models?task=text-to-image` before offering image model choices; only returned models are accepted, priced, and adapter-backed.
- For image generation, call `POST /v1/text-to-image` or `POST /v1/images/generate`; render returned images through a generated-app route that forwards actor headers to `GET /v1/results/:id`.

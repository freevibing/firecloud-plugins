# Image understanding

Read `references/text.md` for the model catalog, output budget, signed request and result/error handling. This adds image inputs to that same `/v1/text` contract.

For vision-capable models, user messages can include image parts, and the top-level `prompt` can be paired with `images`:

```ts
await env.AI_PROXY.fetch("https://ai.internal/v1/text", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  body: JSON.stringify({
    model: "openai/gpt-5.4", // choose a catalog model with capabilities including "vision"
    prompt: "Extract the visible invoice fields.",
    images: [
      { data: "data:image/png;base64,...", mediaType: "image/png" },
      // or { base64: "...", mediaType: "image/jpeg" }
    ],
  }),
});
```

Equivalent multimodal message shape:

```ts
{
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "Describe this screenshot." },
        { type: "image", image: "data:image/webp;base64,...", mediaType: "image/webp" },
      ],
    },
  ],
}
```

The service accepts data URLs or base64 image strings only; do not send arbitrary remote image URLs. Check `model.capabilities.includes("vision")` before sending images. `acceptedAttachmentMediaTypes` describes broad catalog acceptance and is not proof that a route can receive a direct attachment. If `model` is omitted, the service uses `defaultTextModelRouteId` from `GET /v1/models` when present, with `defaultTextModel` retained as a legacy raw-name fallback. If an unsupported model is supplied, the service returns `400` with `code: "model_not_available"`. If image input is sent to a text-only model, it returns `400` with `code: "unsupported_attachment_media_type"`. If an AI Gateway-backed model is selected but the platform service is not configured with its gateway secret, the service returns `503` with `code: "missing_ai_gateway_token"`.

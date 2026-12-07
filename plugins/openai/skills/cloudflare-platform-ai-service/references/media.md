# Shared generated-media contract

Use the AI skill's `AI_PROXY` binding and auth helper. Read this with the selected `references/images.md`, `references/video.md` or `references/audio.md` recipe. Text-only generation does not need this resource.

Task model catalog pattern:

```ts
type AiTaskModel = {
  adapterId: string;
  id: string;
  slug: string;
  name: string;
  provider: string;
  taskType: string;
  taskLabel: string;
  inputModality: string;
  outputModality: string;
  pricingSummary: string;
  defaultForTask: boolean;
  runnable: true;
};

async function loadTextToImageModels(env: Env) {
  const response = await env.AI_PROXY.fetch(
    "https://ai.internal/v1/models?task=text-to-image",
  );
  if (!response.ok)
    return { models: [] as AiTaskModel[], defaultModel: null as string | null };
  return response.json() as Promise<{
    defaultModel: string | null;
    models: AiTaskModel[];
    taskType: "text-to-image";
  }>;
}
```

Use the same task model catalog pattern for text-to-video and music generation by querying `GET /v1/models?task=text-to-video` or `GET /v1/models?task=music-generation`; only returned models are accepted, priced, and adapter-backed.

Capability discovery pattern:

```ts
type AiCapability = {
  acceptedModelCount: number;
  defaultModel: string | null;
  inputModality: string;
  outputModality: string;
  runnableModelCount: number;
  taskLabel: string;
  taskType: string;
};

async function loadAiCapabilities(env: Env) {
  const response = await env.AI_PROXY.fetch(
    "https://ai.internal/v1/capabilities",
  );
  if (!response.ok) return [] as AiCapability[];
  const body = (await response.json()) as { capabilities: AiCapability[] };
  return body.capabilities;
}
```

- Query `GET /v1/capabilities` before offering non-text AI tasks such as image generation; only show tasks with `runnableModelCount > 0`.

Runtime `think_agent` bindings can also use Platform MCP AI tools. Grant the platform connection `platform:ai:execute`, discover runnable models with `platform_list_ai_models`, then call `platform_generate_ai_image`, `platform_generate_ai_music`, `platform_generate_ai_speech`, or `platform_generate_ai_video`. To know what several steps will cost first, call `platform_price_plan` with each step's tool and arguments; it returns credits per step and a total and reserves nothing. These tools preserve a generated-app user's signed identity, runtime billing and private result ownership; owner/admin and builder tools use Firecloud account credits. Platform-issued test actors use the existing test allowance. Generated-app routes call `AI_PROXY` with forwarded actor headers, including when retrieving an agent-generated result from `/v1/results/:id`. Firecloud builder agents can save their returned managed result ids or `/v1/results/...` URLs to their workspace with `save_managed_ai_result_to_workspace`.

Always pass an explicit runnable task model id or slug returned by `platform_list_ai_models`. Prefer cheap/free models unless the user asks for higher quality. If the user asked for cheap/free or did not specify quality, choose the model yourself from the returned list; do not ask which model to use. On transient 5xx/provider failure, retry another cheap/free runnable model for the same task and report failed attempts if no model succeeds.

Failed media requests include a bounded `diagnostic` with version `managed-media-failure/v1`, a request ID, category, failed stage, retryability, and a next action. Provider status and numeric codes are included when available; private provider bodies and prompts are withheld. Direct Platform MCP preserves this object in its JSON error text. Inspect it before retrying: billing or configuration failures need correction, and result-processing failures may follow an already-completed provider call. Report the request ID when blocked. Missing provider details remain unknown; do not infer a provider outage or repeatedly spend on the same failing request.

For builder chat display, generated media must stay tied to the managed result URL or returned `displayUrl`. Paste the returned `markdown` exactly when mentioning media in the conversation; videos use media markdown such as `![result.mp4](/apps/name/managed-ai-results/id)`, not HTML `<video>` tags or fenced code. Workspace paths such as `/downloads/...` are storage locations and are not valid markdown image URLs. Use `read_image_attachment` only for model visual inspection.

Generated media result proxy pattern:

```ts
async function readGeneratedAiResult(
  request: Request,
  env: Env,
  resultUrl: string,
) {
  const response = await env.AI_PROXY.fetch(`https://ai.internal${resultUrl}`, {
    headers: managedServiceHeaders(request),
  });
  if (!response.ok) {
    return Response.json(await response.json().catch(() => ({})), {
      status: response.status,
    });
  }
  return new Response(response.body, {
    headers: {
      "Cache-Control": "no-store",
      "Content-Type":
        response.headers.get("Content-Type") ?? "application/octet-stream",
    },
  });
}
```

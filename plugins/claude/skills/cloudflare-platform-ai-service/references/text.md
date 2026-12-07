# Text generation

Use the AI skill's `AI_PROXY` binding and auth helper. This is the complete text-only contract; read the vision resource only when inputs include images.

Model catalog pattern:

```ts
type AiModel = {
  // Legacy raw provider model id, such as "deepseek/deepseek-v4-flash".
  // Prefer routeId for POST /v1/text because multiple providers can expose
  // the same raw model id.
  id: string;
  name: string;
  // The name a person reads in a model menu. When it is absent, show name.
  displayName?: string;
  provider: "workers-ai" | "ai-gateway";
  providerKind?: string;
  providerLabel?: string;
  providerQualifiedId?: string; // e.g. "cloudflare:deepseek/deepseek-v4-flash"
  providerSource?: "cloudflare" | "openrouter";
  routeId?: string; // e.g. "cloudflare-deepseek-deepseek-v4-flash"
  routedModelName?: string;
  runtimeProvider?: "workers-ai" | "ai-gateway";
  capabilities: string[]; // includes "vision" when /v1/text accepts image inputs for this model
  // Thinking levels this model takes, least first ("none", "minimal", "low",
  // "medium", "high", "xhigh", "max", or "on" for a model with no levels).
  // required: it cannot stop thinking. null: it never thinks. Absent: not
  // described yet (the list refreshes daily).
  thinking?: { levels: string[]; required: boolean } | null;
  defaultFor?: string[]; // ["text"] on the usual model
  featured?: boolean; // true on the models Firecloud suggests
  acceptedAttachmentMediaTypes?: string[];
  isDefault?: boolean;
  pricing: {
    inputPerMillionUsd: number;
    outputPerMillionUsd: number;
    cachedInputPerMillionUsd?: number;
    reasoningPerMillionUsd?: number;
  };
  tokenLimits: {
    contextWindowTokens: number;
    maxInputTokens: number;
    maxOutputTokens?: number;
  };
};

async function loadAiModels(env: Env) {
  const response = await env.AI_PROXY.fetch("https://ai.internal/v1/models");
  if (!response.ok)
    return {
      defaultDocumentOcrModelRouteId: null,
      defaultTextModel: null,
      defaultTextModelRouteId: null,
      documentOcrModelRouteIds: [],
      models: [] as AiModel[],
    };
  return response.json() as Promise<{
    defaultDocumentOcrModelRouteId: string | null;
    models: AiModel[];
    defaultTextModel: string | null;
    defaultTextModelProviderQualifiedId?: string | null;
    defaultTextModelRouteId?: string | null;
    documentOcrModelRouteIds: string[];
  }>;
}
```

For text models, choose and persist `routeId` when it is present, not `id`.
`id` is the raw model name and may be shared by multiple providers. Use
`providerSource`/`runtimeProvider` to distinguish Cloudflare-hosted Workers AI
routes from OpenRouter/AI Gateway routes. For example, choose the Cloudflare
route with `providerSource === "cloudflare"` and `runtimeProvider ===
"workers-ai"`, or choose the OpenRouter route with `providerSource ===
"openrouter"`. `POST /v1/text` accepts `routeId`, `providerQualifiedId`, or the
legacy raw `id`; raw ids are compatibility aliases and should not be used for new
model pickers when a route id is available.

The list marks the models Firecloud suggests (`featured: true`) and names the
usual one (`defaultFor: ["text"]` on its entry, `defaultTextModelRouteId` on the
list). A model menu shows each model by its `displayName`, or its `name` when it
has none, never by its route id. It shows the suggested models first, the rest
after, and starts on the usual one; build it from these, never from a list
written into the App.

## Chat replies that stream

For chat, send `stream: true` to `POST /v1/text` using the ordinary binding and
signed actor helper. Return the response body directly from the App route so
the browser can read the answer while the provider is still generating it:

```ts
const response = await env.AI_PROXY.fetch("https://ai.internal/v1/text", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  signal: request.signal,
  body: JSON.stringify({ model: selectedRouteId, messages, stream: true }),
});
return new Response(response.body, {
  status: response.status,
  headers: response.headers,
});
```

Admission failures retain their non-2xx JSON status and body. An admitted call
returns `application/x-ndjson`, with newline-delimited UTF-8 events:

- `start`: `version: 1`, `model`, `modelRouteId`, `provider`,
  `providerQualifiedId`.
- `text-delta`: append its `text` to the current assistant message immediately.
- `finish`: route identity, `finishReason`, final `usage`, `usageStatus`,
  `imageCount` and host billing metadata. A `length` finish is cut short; keep
  its partial text visible and say it is incomplete.
- `error`: safe `error` text and `code`, route identity and any available usage
  and billing metadata. Keep the partial answer and mark it incomplete.

Decode UTF-8 incrementally and parse complete lines: a network read is not an
event boundary. Require one terminal `finish`. EOF, a malformed frame or an
`error` before it means interruption, even after HTTP 200. Do not animate
buffered JSON to imitate streaming. Older hosts may still return JSON during
rollout; if supporting those hosts, consume that response once as JSON.

The browser's Stop action aborts its fetch. Abort on navigation/unmount too,
forward the incoming request's signal on the server, and cancel a reader when
leaving it. Do not swallow cancellation or await `.text()`/`.json()` on a
successful streamed response. Streams use the same model policy, output
allowance, quotas and payer as ordinary text calls; they do not need Think.

`usageStatus: "missing"` means some or all usage is unavailable. Hosted
`billing.status: "pending"` means accounting retains a hold for recovery or
review; it is not a final charge or a reason to repeat paid inference.
Structured `outputSchema` requests use the existing JSON mode: combining them
with `stream: true` returns 400 `stream_output_schema_unsupported`.

## Completed text generation

For a bounded background task or structured JSON output, keep the completed
text generation pattern:

```ts
function suggestionOutputBudget(model: AiModel) {
  // Leave room for reasoning and a complete answer. This is a ceiling,
  // not a requested answer length; actual usage is settled after the call.
  const target = 32_768;
  return Math.min(target, model.tokenLimits.maxOutputTokens ?? target);
}

async function generateSuggestion(
  request: Request,
  env: Env,
  prompt: string,
  model: AiModel, // selected from the current GET /v1/models catalog
) {
  const response = await env.AI_PROXY.fetch("https://ai.internal/v1/text", {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify({
      model: model.routeId ?? model.providerQualifiedId ?? model.id,
      prompt,
      maxOutputTokens: suggestionOutputBudget(model),
    }),
  });

  const result = (await response.json().catch(() => ({}))) as {
    code?: string;
    error?: string;
    model?: string;
    payerKind?: "runtime_app_customer" | "firecloud_account";
    text?: string;
    finishReason?: string | null;
    usage?: unknown;
    estimatedCostUsd?: number;
  };

  if (!response.ok) {
    throw Object.assign(
      new Error(result.error ?? `AI request failed: ${response.status}`),
      {
        status: response.status,
        body: result,
      },
    );
  }

  return { text: result.text ?? "", finishReason: result.finishReason ?? null };
}
```

In generated app API routes, preserve managed-service errors so browser code can react to prepaid-credit failures:

```ts
try {
  const catalog = await loadAiModels(env);
  const selectedModel =
    (catalog.defaultTextModelRouteId
      ? catalog.models.find(
          (item) => item.routeId === catalog.defaultTextModelRouteId,
        )
      : undefined) ??
    catalog.models.find((item) => item.id === catalog.defaultTextModel);
  if (!selectedModel) {
    return Response.json({ error: "AI model unavailable." }, { status: 503 });
  }
  return Response.json(
    await generateSuggestion(request, env, prompt, selectedModel),
  );
} catch (error) {
  const status =
    typeof (error as { status?: unknown }).status === "number"
      ? (error as { status: number }).status
      : 500;
  const body = (error as { body?: unknown }).body ?? {
    error: "AI request failed.",
  };
  return Response.json(body, { status });
}
```

In the browser, render `finishReason: "length"` as an incomplete result with a clear next step. Do not display its `text` as a finished answer, even when some text is present:

```tsx
function SuggestionAnswer({
  result,
}: {
  result: { text: string; finishReason: string | null };
}) {
  if (result.finishReason === "length") {
    return (
      <p role="alert">
        The answer was cut off. Ask for a shorter answer or try again with a
        larger limit.
      </p>
    );
  }
  return <p>{result.text}</p>;
}
```

`POST /v1/text` accepts either `{ prompt, system?, model?, maxOutputTokens?, temperature? }` or `{ messages, model?, maxOutputTokens?, temperature? }`. For text-only calls, `messages` can be `{ role: "system" | "user" | "assistant", content: string }[]`. Ordinary text calls and Think turns default to 32,768 output tokens, clamped to the selected model's `tokenLimits.maxOutputTokens`. Use at least that allowance for general answers and generated files, and raise it for larger work when the model supports it. The allowance bounds runaway output; ask for concise wording in the prompt instead of imposing a small token cap. Thinking can spend output tokens before the visible answer, so even a short requested answer needs room to finish. The service reserves the budget against prepaid credits before the call and settles actual usage afterward. If a spending limit blocks the call, raise the authorized limit or explain the required credit allowance. Do not silently reduce `maxOutputTokens` to make the reservation fit.

The generation timeout follows the effective output allowance, including when the cap is omitted. A model that supports the normal 32,768-token allowance gets up to five minutes; smaller supported allowances get proportionally less time. Many models think before they answer. For OpenRouter and direct OpenAI routes, the service asks for **no thinking** unless the request says otherwise; other provider routes keep their provider defaults. Thinking is billed as output and can use up the whole `maxOutputTokens` before an answer appears. Send `reasoning` to choose a level: `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `"on"` (thinking on, for a model without levels) or `"default"` (the model's own default). Offer people only the levels in the chosen model's `thinking.levels` from `GET /v1/models`; a level the model lacks becomes the nearest one it has, and a model that must think (`required: true`) gets its lightest level for `"none"`. Models that never think (`thinking: null`) ignore it. A structured reply that runs out of room returns `502 generation_failed` with `finishReason: "length"`; raise `maxOutputTokens` within the model's supported maximum before retrying.

If `model` is omitted, the service uses `defaultTextModelRouteId` from `GET /v1/models` when present, with `defaultTextModel` retained as a legacy raw-name fallback. An unsupported model returns `400 model_not_available`. An AI Gateway-backed model without the platform gateway secret returns `503 missing_ai_gateway_token`.

- Query `GET /v1/models` before offering text model choices; show names/prices/token limits from the service rather than hardcoding them. For text generation, use each model's `routeId` as the selected value when present.
- Pass the selected text model `routeId` as `model` to `POST /v1/text` when the user can choose a model; use `providerQualifiedId` only when a route id is unavailable, and use the raw `id` only for legacy compatibility.

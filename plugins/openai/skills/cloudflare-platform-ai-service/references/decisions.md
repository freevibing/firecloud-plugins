# Fast decisions among explicit options

Use decisions for classification, ordinal scores and choosing among known legal
actions. Use `/v1/text` when the output must be new prose or code. A distribution
reports the model's preferences among the supplied options; it does not certify
correctness or authorize an action.

## Discover routes

From the App Worker, request `AI_PROXY.fetch("https://ai.internal/v1/models?task=decisions")`.
The response is `{ taskType: "decisions", models: [...] }`. Each model has `id`
(the route to send), `modelId`, `provider`, and `capabilities`: `questionTypes`,
`maxQuestions`, `maxChoices`, `contextWindowTokens`, `maxTextBytes`, `maxImages`,
`maxImageBytes`, `maxTotalImageBytes`,
`imageMediaTypes`, `experimentalImages`, and `qualification` (`pending` or
`verified`). An empty list means no decision route is enabled. An own-server host
without a decision connection returns `501 not_implemented`.

Use the listed limits. The service's conservative text byte limit can be smaller
than the provider's token window. Do not advertise full context retention, model
quality or a request rate from the model name. A pending route is available for
qualification only; do not present it as verified. Prices and activation are
managed by the host, not a hardcoded builder roster.

## Call from the App's Worker

Load `cloudflare-platform-managed-service-auth` for `managedServiceHeaders`.
Browser code calls an App route; only that route calls the binding with the
incoming signed actor headers. Preserve the managed response and its status.

```ts
const response = await env.AI_PROXY.fetch("https://ai.internal/v1/decisions", {
  method: "POST",
  headers: managedServiceHeaders(request, {
    "Content-Type": "application/json",
  }),
  body: JSON.stringify({
    model: chosenRoute.id,
    state: { board: compactBoard, piece: currentPiece },
    questions: {
      placement: {
        type: "choice",
        instructions:
          "Choose the legal final placement that best preserves playable space.",
        criteria: legalPlacementsById,
      },
    },
  }),
});
return response;
```

The body contains `state` (string, object or array), `questions` (map), optional
`model`, optional `images` (embedded data URLs), and optional
`allowExperimentalImages: true` for a route that requires that opt-in. Remote image
URLs, image parts in question instructions or criteria, and arbitrary provider
controls are refused. Keep the whole request under
13 MiB, each decoded image under 4 MiB and all images under 8 MiB; routes can be
more restrictive. Resize Pictionary snapshots to a modest square such as 512×512.
Provider pixel limits still apply: Clef accepts up to 16 megapixels per image;
Jev's experimental images require each side between 256 and 1,568 pixels and
area between 78,400 and 2,458,624 pixels. Use PNG/JPEG for portable examples.

Question ids and choice ids use letters, digits, `_`, `.` and `-`, up to 100
characters. Supply descriptions, not cryptic ids alone. Questions are independent
and share the same state; batch independent questions to reduce calls. Never ask
one question to read another answer from the same request.

| Type     | Input criteria                                 | Answer                                                                          |
| -------- | ---------------------------------------------- | ------------------------------------------------------------------------------- |
| `choice` | Map of 2–255 ids to descriptions               | `choice`, all `probabilities`, `confidence`                                     |
| `noul`   | Optional descriptions under `true` and `false` | `noul`: probability of yes, from 0 to 1                                         |
| `score`  | Array of 2–10 ordered descriptions             | `score`: weighted zero-based index, all `probabilities`, `legend`, `confidence` |

The successful response includes `answers` under the original question ids,
`model`, `modelRouteId`, `provider`, `usage` (`inputTokens`, `outputTokens`, and
provider cost when reported), `reservationId`, `estimatedCostUsd`, `actualCredits`
when settled, and end-to-end `durationMs`. Confidence is distinct from the winning
option's probability. Show those labels accurately and evaluate thresholds with
real examples. Include an `unclear`/`other` candidate when none of the named
classes may fit.

## Bounded loops and recovery

- Pictionary: send only the visible drawing and a fixed candidate vocabulary plus
  `unclear`; never send the secret target. Show the best guesses and probabilities.
- Tetris: deterministic code enumerates and validates legal final placements. Ask
  once per piece, then animate locally. Compare a conventional heuristic on the
  same pieces; do not claim the model plays well without measuring it.
- Keep one request in flight. Debounce drawing changes, tag each state with a
  revision, ignore stale replies, and stop while paused, hidden or unmounted.
  Do not infer every animation frame. Set a session call/time cap and show usage.
- On `401`, show App sign-in. On `402`, use the shared paid-use/credits handling.
  On `429`, pause with backoff; on provider failure or `504`, show recovery and
  avoid an automatic tight retry loop. Cap retries explicitly. Failed requests
  may have reached the provider, so never promise that retrying is free.
- A response with a billing settlement warning has completed inference. Show the
  warning and stop the loop; do not replay it as a provider failure.

The host reserves a bounded whole-credit hold before work. Tiny successful costs
consume a durable prepaid fraction; later requests reuse the fraction rather
than charging one credit each. `actualCredits` is the integer ledger movement for
that settlement, so a zero movement does not mean zero inference cost. Aggregate
`estimatedCostUsd` for the session. A new request still needs enough available
whole credits for its reservation; a leftover fraction alone is not a new hold.
Model choices never replace ordinary permission checks, game rules or validation.

Clef and Clef Flash currently use a conservative 1,536-byte combined state/question
limit and 64 KiB of decoded images per request (also the per-image cap). These are
temporary host limits pending direct-provider qualification: OpenRouter reports
roughly 2,000-token text truncation and a base64-size preflight, while Cloudflare
documents larger native limits. Do not promise long-context retention or larger
images until staging evidence resolves the discrepancy. Jev keeps its separately
advertised limits. For incomplete Jev cost metadata, settlement can add up to two
bounded generation-record reads; include that accounting time in measured latency.

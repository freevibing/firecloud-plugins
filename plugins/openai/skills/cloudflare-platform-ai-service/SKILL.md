---
name: "cloudflare-platform-ai-service"
description: "Generated-App Live voice, text, decisions, document, vision and media AI through AI_PROXY; read only the task-specific contract."
---

# Managed AI Service

Use this for generated-app inference through `AI_PROXY`. Load `cloudflare-platform-managed-service-auth` and `ai-credits-widget` first; examples assume the auth skill's `managedServiceHeaders` helper.

## Binding

```json
{ "type": "ai_service", "name": "AI_PROXY" }
```

```ts
import type { ManagedAI } from "./firecloud-services";

export interface Env {
  AI_PROXY: ManagedAI;
}
```

Use `models(task, request)`, `text(input, request)`, `decide(input, request)`
and `getDecision(id, request)` for structured calls. Keep fetch for streams
and binary results. See `cloudflare-platform-service-bindings` for errors.

## Read the contract for this task

Read only the resources for the requested capability. For a text feature:

Read `skill://firecloud/platform/cloudflare-platform-ai-service/references/text.md` with `read_skill`. In a
filesystem installation, open that path inside this skill's directory.

| Need                                                                                | Resource                                                                                                                                               |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Text generation, summaries, rewriting or recommendations                            | `references/text.md`: live model catalog, requests, output budgets, responses and incomplete-answer handling                                           |
| Choose among candidates, classify, score, or run a bounded live decision loop       | `references/decisions.md`: decision discovery, typed questions, distributions, images and usage                                                        |
| Understand an image                                                                 | `references/vision.md` plus the text contract: supported image parts and model capabilities                                                            |
| Read PDF text/scans, import large PDFs, convert Office files or cite document pages | `references/documents.md`: choose the native-text, bounded OCR, durable import or conversion route                                                     |
| Generate or retrieve image, video, music or speech results                          | `references/media.md`: task discovery, billing/error handling, private result proxy and runtime-agent MCP tools; also read the selected modality below |
| Generate or edit images                                                             | `references/images.md`                                                                                                                                 |
| Generate video                                                                      | `references/video.md`                                                                                                                                  |
| Make a 3D object, or a character or animal that moves, from words or a picture      | `references/models-3d.md`                                                                                                                              |
| Talk with a person, share a screen or region, or delegate a spoken task to the App  | `references/live.md` for Firecloud cloud Live voice, browser events and cancellation                                                                   |
| Generate music or speech                                                            | `references/audio.md`                                                                                                                                  |

A text-only App needs the text contract, not the document or media recipes.
For a chat-native assistant with tools, also use `cloudflare-platform-runtime-agents`.

## Shared runtime rules

Use `AI_PROXY` for these AI operations. Creative generation such as
`/v1/music/generate` or `/v1/videos/generate` belongs here; `MEDIA_SERVICE`
handles media processing rather than those generation endpoints.

- Live uses a dedicated same-origin browser module. Keep other AI calls in Worker routes; browser code calls the App's own route.
- Do not call `env.AI.run(...)` from generated Apps or expose provider API keys.
- Forward only signed runtime actor headers from the incoming request to every
  mutating managed AI call, job lookup and result retrieval. Use the auth skill's
  `managedServiceHeaders`; do not invent an actor or bypass the App's payer.
- For background work with no person present (a Durable Object alarm, queue
  consumer or cron), `POST /v1/document/pages`, `/v1/pdf/text`, `/v1/markdown`,
  `/v1/text`, `/v1/decisions` and `GET /v1/decisions/:id` work with no actor
  headers at all — running as the App and billed to whoever the binding's
  who-pays setting names. To continue a person's work after their 10-minute
  headers expire, request a handle (`POST /v1/actor-handle` on `AI_PROXY`)
  while they are present, saying how long the work may take, and send
  `X-Firecloud-Actor-Handle` later; release it when the work is done (see
  `cloudflare-platform-managed-service-auth`).
- Discover current models and capabilities through the task's catalog contract.
  Do not hardcode provider model names, prices or unsupported input controls.
- Preserve non-2xx status codes and JSON bodies through the App route; show a
  helpful failure with a next action rather than fabricated output.

- Generated app routes should preserve managed-service status codes and JSON bodies: with `code: "runtime_actor_required"` (`401`) the page shows the App's sign-in; with `code: "use_paused"` or `"daily_share_used"` (`402`) it shows the plain `error`; with `code: "insufficient_runtime_credits"` (`402`) browser code shows top-up UI and refreshes billing state.

- Tests for AI features must not expect exact model output. Assert successful completion, non-empty result regions, status/schema fields, or graceful unsupported-feature messages instead of exact lyrics, summaries, prompts, images, music, or video content.

---
name: "cloudflare-platform-managed-services"
description: "Who pays for AI and other paid services in an App, what to show when credits run out (401, 402), and the rules for calling them."
---

# Call a managed service from an App

Use this with the skill of the service you chose; `cloudflare-platform-native` names it. Here
are the rules every service shares. Firecloud keeps the provider's keys, limits, records and
billing behind a binding, and the App gets a small set of methods. It never gets a raw
provider binding, a secret, a provider's address, a container or a shell.

## Steps

1. Check in `cloudflare-platform-bindings` that the service works in preview and when
   published.
2. Declare the binding in `firecloud.json`, one for each paid use, and type it in `Env`.
3. Read `cloudflare-platform-managed-service-auth` before a call that needs a signed-in person,
   changes something, touches a person's own data or costs credits.
4. Call the service from a Worker route. The browser calls the App's own route, never the
   binding. Only Live and calls talk from the browser, through the platform's browser modules.
5. Show what `401` and `402` mean before you test the ordinary case.
6. Show the states where the service is unavailable, waiting, failed or does not support the
   request. Never make up a result.

## How to call it

- Use the binding's own methods: `send` with signed headers for mail, `call` for a connector,
  `markdown` for text from a page, `run` for compute. Each service's skill gives the order of
  its arguments. New Apps have the types in `src/firecloud-services.d.ts`.
- Pass the original `Request` as the caller. The method adds the signed actor fields and the
  binding's configuration. If you forward a request yourself, pass on only the signed actor
  headers that came with it.
- Use HTTP for streams, files, upgrades and forwarding.
- Keep the status code, the structured error, the operation ID and the trace ID when you pass an
  answer on.
- Take the narrow service that owns the job. A Compute Task is for the rare job no service
  covers, not a way around a provider's rules.

`cloudflare-platform-service-bindings` covers earlier Apps, error handling and HTTP exceptions.

## Who pays

- Give each paid use its own binding (`ai_service`, `browser_service`, `flow_binding`,
  `calls`, `semantic_service`, `sandbox_task` or `think_agent`), with a short `description` for the
  builder, such as "Answers visitors' questions on the homepage". Two features that cost credits
  for different reasons get two bindings. The AI steps of a Flow count toward its `flow_binding`.
- At first, people pay for every use with their own credits. If the person asked for no sign-in or
  for something free, switch that use to the builder with `set_who_pays` and say so in one line.
- If a use serves visitors and nobody said who pays, suggest the builder in one plain sentence.
- `get_who_pays` shows who pays for each use.
- Never decide who pays in the App's code: the builder changes it in App settings, without a
  rebuild.

Both tools take the App's `appHandle`.

## What to show when a call is refused

Call the service with the request's actor headers, signed in or not, and let its answer decide:

| Answer                               | Show                                              |
| ------------------------------------ | ------------------------------------------------- |
| `401`, code `runtime_actor_required` | the App's sign-in                                 |
| `402`, code `use_paused`             | the plain `error`; the use returns on `resumesAt` |
| `402`, code `daily_share_used`       | the plain `error`                                 |
| `402 insufficient_runtime_credits`   | a way to get credits, as below                    |

- Load `ai-credits-widget` before implementing a spendy path. Build balance,
  top-up, and `402 insufficient_runtime_credits` recovery before the first
  happy-path test.

## Finished when

- The manifest and `Env` declare exactly the bindings the App uses.
- No browser code calls a binding.
- Routes that need it check who is signed in, and forward only signed actor headers.
- Every refusal in the table above leads somewhere for the person who meets it.

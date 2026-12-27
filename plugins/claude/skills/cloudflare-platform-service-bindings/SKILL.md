---
name: "cloudflare-platform-service-bindings"
description: "Connect an App to other services and Apps: people's own accounts such as Google Calendar, Slack or Notion, shared App logins, HTTP Connections, API keys and secrets, another App, and Firecloud's own services. Use Firecloud binding types, never raw service or Workflow bindings."
---

# Service Bindings

A generated App does not declare service bindings. Firecloud adds them itself,
underneath its own binding types, and points each one at the right Firecloud
service with the App's identity, grants and billing attached.

Preview and publish refuse a raw `{ "type": "service" }` or
`{ "type": "workflow" }` entry in `/app/firecloud.json` and name the binding.
Either would pick a Worker or Workflow by name inside Firecloud's own Cloudflare
account, where nothing checks who the App is or what it may do.

## What to declare instead

| The App needs to                              | Declare in `/app/firecloud.json`                                                               |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| call AI models                                | `ai_service`                                                                                   |
| send email                                    | `email_service`                                                                                |
| compose, transcribe or render media           | `media_service`                                                                                |
| run an assistant with tools or MCP            | `think_agent`                                                                                  |
| announce something that happened              | `app_events`                                                                                   |
| start durable, multi-step work                | `flow_binding` (one Firecloud Flow capability)                                                 |
| run its own long work, step by step           | `app_workflow` (the App's own Workflow class)                                                  |
| call another App's operations                 | that App's `mcpServer` tools; see `apps-and-websites` resource `references/app-integration.md` |
| read another published App's public route     | a plain `fetch()` to its `https://<name>.firecloud.app` URL                                    |
| use an individual account or shared App login | `connector`, see this skill's `references/connectors.md`                                       |

## Connect to an external service

Look up the service with `find_connectors`. A chat connection can help discover calls.
It gives the App no access. For each person's own account, use the returned connector
binding. For one account shared by everyone, add `"connection": "app"` and arrange
access on the App's page. Shared logins cannot move money. Never work around that
restriction with a custom API or ask for credentials in chat.

Check `get_platform_capabilities`. If it lists `connections`, read that topic for
the available vault and profile tools. The App needs separate permission and never
receives the credential. Otherwise check `connectors` for the access limit and
continue without credentialed HTTP calls.

`cloudflare-platform-bindings` lists each binding's availability and has Flow examples
in `references/provider-examples.md`.

## Call pattern

Prefer typed methods for structured operations on the App server. The starter
supplies `src/firecloud-services.d.ts`. Import only the types you need. For an
earlier scaffold read `references/service-types.md` from this skill and copy the
declarations you need. Use the focused skill for payloads, grants and responses.

```ts
import type { Knowledge, FirecloudServiceError } from "./firecloud-services";

export interface Env {
  LIBRARY: Knowledge;
}

async function search(request: Request, env: Env, query: string) {
  try {
    const { chunks } = await env.LIBRARY.query({ query }, request);
    return Response.json({ chunks });
  } catch (error) {
    const failure = error as FirecloudServiceError;
    if (failure?.name === "FirecloudServiceError") return failure.response;
    throw error;
  }
}
```

Pass the incoming Request, even after reading its body. Firecloud selects the
signed actor headers, signal and binding configuration. Where the service allows
background work, pass `"app"` explicitly or `{ handle }` for a person. Never
substitute `"app"` when a request fails. A method returns decoded data. On a
service refusal preserve `error.response` (status, original body and headers).
Read `error.code`, `error.body` and `error.retryAfter` when handling it locally.

Use typed Durable Object stub methods for plain data. Keep `fetch` for WebSocket
upgrades, HTTP forwarding, streaming, binary transfers, specialized options
without a method and older servers without these methods. Keep existing clients
working. A service URL only shapes its request for internal routing. Use the
binding's fetch with the focused skill's signed headers and config. Never call
an internal address through global fetch.

## Identity and payment handling

Before implementing managed service routes, load
`cloudflare-platform-managed-services` for the shared paid-use contract and
`cloudflare-platform-managed-service-auth` for signed actor forwarding and
platform sign-in, six-digit verification and logout UI. Do not duplicate auth
in App code or forward arbitrary browser headers.

Call each paid use with the incoming actor headers, signed in or not; the
service decides whether sign-in is required and who pays. Preserve its status
and error body. Implement `401`/`402` recovery before the first happy-path test.

Load `ai-credits-widget` for the billing balance, top-up, free-credit request
status and `402 insufficient_runtime_credits` contract.

Before finishing, verify that each service call uses its declared binding from
server code, forwards the required actor context, and handles the service's
failure states. Never use public fetch to reach Firecloud-internal services or
bypass a refused raw binding.

---
name: "cloudflare-platform-service-bindings"
description: "How a generated App reaches Firecloud's services and other Apps: Firecloud binding types, never raw service or Workflow bindings."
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
| call an external API with a stored credential | `connection`                                                                                   |
| let people use their own account on a service | `connector`; see this skill's `references/connectors.md`                                       |

`cloudflare-platform-bindings` lists every binding type and where each one
works. Its `references/provider-examples.md` owns Flow capability manifests,
start/status/cancel calls and brokered Connection operation examples. Read only
the relevant section; follow the gated credential boundary in
`cloudflare-platform-native` before choosing an external Connection.

## Call pattern

Fetcher-style managed services such as `ai_service` are called from server
code only. Load `cloudflare-platform-managed-service-auth` for the
`managedServiceHeaders` helper used here; the selected service skill owns its
payload and response contract:

```ts
export interface Env {
  AI_PROXY: Fetcher;
}

const response = await env.AI_PROXY.fetch("https://ai.internal/v1/text", {
  method: "POST",
  body: JSON.stringify(payload),
  headers: managedServiceHeaders(request, {
    "content-type": "application/json",
  }),
});
```

The hostname only shapes the request URL for routing inside the service. It is
not a real public dependency. Each service's skill, such as
`cloudflare-platform-ai-service`, gives its paths and bodies.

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

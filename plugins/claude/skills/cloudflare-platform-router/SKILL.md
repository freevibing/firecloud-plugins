---
name: "cloudflare-platform-router"
description: "Choose between similar options: D1, KV or browser storage; source or uploaded files; Queue, Workflow, Flow or event; AI call, search or assistant."
---

# Choose between similar options

Use this when two capabilities could both do the job. When you already know what the App
needs, `cloudflare-platform-native` names the skill to load. Look at the App's manifest and
`Env` first: it may already have what you need.

A product that exists on Cloudflare is not therefore available to an App.
`cloudflare-platform-bindings` says what is. Do not choose something unavailable, and do not
imitate it in the App.

## Where to keep data

| If the data is                                                   | Choose                                       | Because                                                                            |
| ---------------------------------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------- |
| Records people read and change, also from several devices        | D1, over the App's own HTTP routes           | Sharing alone needs no WebSockets.                                                 |
| Changing live between people: rooms, presence, games             | One Durable Object for each room or document | It puts changes in order. Save what matters, because it sleeps and wakes.          |
| One thing that must always be consistent, without live updates   | Durable Object storage behind `fetch()`      | All reads and writes of that thing go through one place.                           |
| Settings or a cache, written rarely                              | KV                                           | Changes take a while to show everywhere, so not for edits that must agree at once. |
| A setting that differs between preview and published, not secret | `app_config`                                 | It changes without changing the code.                                              |
| Only a preference of this browser                                | Browser storage                              | It may be lost. Never keep shared data there or in the Worker's memory.            |

D1, KV and Durable Object storage: `cloudflare-platform-data-storage`, with the last two in
its `references/storage-options.md`. Live rooms: `cloudflare-platform-realtime`. `app_config`:
`cloudflare-platform-bindings`, resource `references/provider-examples.md`.

## Where to keep files

- **Written with the App and the same for everyone**: files under `/app/public`. They need no
  storage binding. See `assets-and-media`.
- **Uploaded or made after publishing**: R2, or a managed picture or video library when they
  need resizing or playback. Never put them in the build. See
  `cloudflare-platform-data-storage` and `cloudflare-platform-media-libraries`.

## How to run work that takes time

| If the work is                                           | Choose                                 | Read                                                          |
| -------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------- |
| Many small messages that may be tried again              | A Queue                                | `cloudflare-platform-data-storage`, `references/queues.md`    |
| The App's own long job, step by step, until it is done   | The App's own Workflow, `app_workflow` | `cloudflare-platform-bindings`, `references/app-workflows.md` |
| An approved Firecloud process whose result the App needs | A Flow, `flow_binding`                 | `cloudflare-platform-service-bindings`                        |
| Telling others that something happened, whoever listens  | An App event                           | `apps-and-websites`, `references/app-integration.md`          |

A raw `workflow` binding is refused.

## AI call, search or assistant

- **One answer to one request**: an AI call, `cloudflare-platform-ai-service`.
- **Answers from a set of documents**: `cloudflare-platform-knowledge-index`.
- **A conversation that remembers and uses tools**: an assistant,
  `cloudflare-platform-runtime-agents`.
- **Other programs using this App**: its own MCP tools, which need no AI at all;
  `apps-and-websites`, resource `references/app-integration.md`.

`cloudflare-platform-ai-agents` compares these in more detail.

## Ready-made starting points

- Visitors share pictures or video: `cloudflare-moderated-user-media-starter`, with
  `cloudflare-platform-content-moderation`. Offer moderation, get the owner's yes and say what
  it costs.
- An App that makes private Apps for its users: `cloudflare-mini-app-creator-starter`, with
  `cloudflare-platform-runtime-agents`. It uses the real child-App tools.
- A live room: the room starter named in `cloudflare-platform-realtime`.

## What generated Apps cannot have

Raw database connection strings and mTLS profiles are unavailable. Credentials never go into
App code; `cloudflare-platform-native` says what to do instead. Cloudflare's own documentation
does not widen what Firecloud offers. To look up an outside API, use `apps-and-websites`,
resource `references/debug-and-browse.md`.

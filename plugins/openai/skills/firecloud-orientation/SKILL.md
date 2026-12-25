---
name: "firecloud-orientation"
description: "Portable Firecloud MCP orientation for hosts without built-in Firecloud agent instructions."
---

# Firecloud Orientation

What Firecloud is made of, for an assistant connected to it only through MCP.
To build or change an App, go straight to `apps-and-websites`; this page is not
needed first.

Firecloud offers two things on one connection:

- Tools read and change things.
- Skills say when and how to use those tools. `search_skills` finds one from a
  few words about the task.

## Firecloud Topology

Firecloud work is usually organized as:

- Projects: user-facing workspaces and ownership containers.
- Apps: generated or published Cloudflare-backed web apps.

Do not infer that a capability is missing from the visible top-level tool list.
Discover the active MCP tools/resources first, then call the exact tool exposed
by the server.

## App Building Defaults

For generated apps, read `apps-and-websites` before writing code. The default app
shape is:

- `/app/firecloud.json` is a Firecloud intent manifest.
- `/app/src/server.ts` is an ES-module Worker entry.
- `/app/src/client.tsx` and `/app/src/**` contain user-facing UI.
- `/app/public/index.html` is only a minimal shell and static assets.

Before asset-heavy app work involving images, fonts, audio, video, PDFs, WASM,
large public files, managed-AI results, or uploads, discover and read
`assets-and-media`. It distinguishes source/deployment assets from runtime media
and routes binary data through Asset handles and raw upload sessions rather than
MCP JSON or base64 file writes.

If the app uses storage, realtime, managed AI/email/media, billing, auth,
runtime agents, MCP connections, app events, app inputs, app skills, or tests,
read the matching Cloudflare platform skill before editing the manifest or code.

## Discovery Bias

For how to do something, read its skill first. For what exists, what is allowed
or which tools are available, use the Firecloud tools. Keep tool output compact by filtering, aggregating, and returning only
what is needed for the user's question.

---
name: "firecloud-orientation"
description: "Portable Firecloud MCP orientation for hosts without built-in Firecloud agent instructions."
---

# Firecloud Orientation

Use this skill first when a host is connected only to Firecloud MCP and does not
already provide Firecloud-specific system instructions.

Firecloud exposes both tools and guidance:

- Tools perform actions and reads.
- MCP skill resources explain when and how to use those tools.
- `skill://firecloud/START_HERE.md` is the short discovery guide.
- `skill://index.json` is the machine-readable skill index.
- `search_skills` finds task-focused skills and returns `SKILL.md` URIs.

## First Steps

1. Read `skill://firecloud/START_HERE.md`.
2. Read `skill://index.json` or call `search_skills` for the task.
3. Read the relevant `SKILL.md` before using tools for app/platform work.
4. Use capability metadata tools when you need granted scopes, available tool
   names, risk, or idempotency details.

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

For workflow guidance, prefer skill resources first. For inventory, scope, or
tool availability details, use the relevant Firecloud tools after reading the
guidance. Keep tool output compact by filtering, aggregating, and returning only
what is needed for the user's question.

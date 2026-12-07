---
name: "cloudflare-platform"
description: "Start here for Firecloud App architecture: find the supported capability, binding and implementation contract."
---

# Build with Firecloud capabilities

Use this entry point when building a Firecloud App from an external MCP host.
Read `apps-and-websites` for the App workspace and build loop, then
`cloudflare-platform-native` for the compact capability router and current
availability. Reuse either if it is already in context. For Platform MCP tool
discovery and remote workspace access, use `firecloud-orientation`.

Follow only the route matching the user's intended behavior. A static page
needs no additional service. If several primitives fit, use
`cloudflare-platform-router` to decide; `cloudflare-platform-bindings` owns the
manifest and `Env` contract. The selected capability skill owns its API,
examples and verification requirements.

The names above are registered skills, not files in the App workspace. In an
installed plugin, open the named skill's `SKILL.md`. Over Platform MCP, read
its catalog resource URI. Read a bundled reference only through its owning
skill's advertised resource path; do not guess repository source paths.

Before completion, use the relevant sections of
`cloudflare-platform-review-checklist` and prove the requested behavior on the
App's actual preview. Report any capability or verification boundary plainly.

---
description: "Compose flows, resources, and agents into a working automation."
argument-hint: "[the automation to build]"
---

Help me wire up a Firecloud automation (flows, resources, and agents working together). Inspect current platform elements first with the firecloud-platform MCP tools (get_platform_capabilities, list_projects, list_apps, list_flows, list_flow_capabilities). Resolve the project before creating anything; if new elements are needed, use create_resource and create_flow with the same projectId, declare the Flow's own trigger on its graph, then follow the orchestration patterns from the firecloud-orchestrator agent guidance.

Automation to build: $ARGUMENTS

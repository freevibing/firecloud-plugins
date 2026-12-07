# Firecloud plugins

Firecloud inside your AI tool: Firecloud's skills, so the tool knows how to
build apps well, and the Firecloud platform tools to build, preview, publish
and fix them in your Firecloud workspace.

## Claude Code

```text
/plugin marketplace add freevibing/firecloud-plugins
/plugin install firecloud@firecloud
```

## Codex

```sh
codex plugin marketplace add freevibing/firecloud-plugins
codex plugin add firecloud@firecloud
```

In ChatGPT, add the marketplace in the Plugins directory and install Firecloud.

## Signing in

Both plugins connect to `https://mcp.fire.cloud/mcp`.
The first time a Firecloud tool is used, your AI tool opens Firecloud's
sign-in page; sign in with your Firecloud account and pick the workspace
to connect. The plugins contain no key.

These files are generated from the Firecloud repository on each release; do
not edit them here.

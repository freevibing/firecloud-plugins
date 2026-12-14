# Edit App source efficiently

Read this for coordinated edits, Code Mode/state helpers, or workspace conflicts.
For a new React/Worker App, start with `initialize_app` as the foundation describes.

## Choose the current surface

- In an App chat, direct workspace tools edit `/app`. Inside `execute`, host
  operations use `tools.*`; workspace helpers use `state.*` as below. Neither is
  a connected MCP method. Discover connected operations with `search_mcp_tools`
  and use the exact returned `mcp.*` names and schemas; do not invent namespaces.
  Call App host operations as `tools.*`, never `functions.*`. `codemode.*` is
  reserved for the platform SDK (such as `codemode.search` / `codemode.describe`),
  not an App operation namespace.
- Through external Platform MCP, read with `list_app_files` / `read_app_file`;
  write text with `write_app_file` or atomically batch it with `import_app_files`.
  Use the same App’s `appHandle` throughout. Pass `workspaceFingerprint` from
  `get_app_workspace_state` unchanged as `expectedWorkspaceFingerprint`.
  For a root App, a current file or directory read can supply that fingerprint
  directly. Reuse it for the next edit based on that snapshot, then use the
  successful edit’s `workspaceState.workspaceFingerprint`. If a read omits the
  fingerprint, get state and reread the relevant files. When combining files
  or pages, check they share one fingerprint. If they differ or a write returns
  `workspace_fingerprint_conflict`, refresh state, reread and reconcile before
  retrying. Never use a saved `revisionId` read’s fingerprint, a file hash or
  an operation’s fingerprint to guard an edit.
  Check `list_app_activity` before editing a shared App.
  Local disk edits do not change this remote workspace until imported. The App
  chat's `state.*` helpers are not external Platform MCP tools.

Binary uploads and attachments belong to `assets-and-media`; text-write tools
are not a binary transport. Read live schemas for unfamiliar operations.

## Surgical editing and token economy

Treat token use, tool output, and patch size as real costs. Make high-quality
changes, but avoid paying for unnecessary unchanged code.

Do **not** use `execute`/codemode as a giant file writer for the first version of
an app. Long JavaScript execute bodies that embed many source files in template
strings or shell heredocs are fragile: nested backticks, `${...}` interpolation,
JSX strings, and escaped dollars commonly produce executor parse errors such as
`Failed to start Worker: Uncaught SyntaxError: Unexpected identifier '$'`. For
lengthy initial app creation, use direct workspace write/create-file tools for
new files and direct edit tools for existing files. Use `execute` mainly for
batching reads/checks/previews, small scripted transformations, or small writes
where escaping is trivial.

When changing existing files:

- Search first, then read only the relevant files or snippets when practical.
- Prefer small, exact replacements over rewriting an entire file.
- If several distant regions must change, use one coordinated edit plan with
  multiple small replacements.
- Preserve unrelated code, formatting, comments, and user choices exactly.
- Use full-file writes mainly for new files, tiny files, generated assets, or
  genuine structural rewrites where targeted edits would be less safe.
- For repetitive changes across a tree, use search-and-replace tooling instead
  of manually rewriting files.

Inside execute/codemode, prefer the `state.*` editing helpers for existing
files, but keep execute bodies short and low-escaping. If the content needs
nested backticks, heredocs, lots of `${...}` text, or large JSX/HTML/CSS blobs,
leave execute and use direct write/edit tools instead:

```js
async () => {
  const plan = await state.planEdits([
    {
      kind: "replace",
      path: "/app/src/client.tsx",
      search: "old small snippet",
      replacement: "new small snippet",
    },
    {
      kind: "replace",
      path: "/app/src/server.ts",
      search: "old route block",
      replacement: "new route block",
    },
  ]);
  return await state.applyEditPlan(plan);
};
```

Use `state.replaceInFile` for one localized change, `state.replaceInFiles` for a
transactional tree-wide search/replace, and `state.diffContent` or a dry-run edit
plan when uncertain. Avoid `state.writeFile` on substantial existing files unless
the rewrite is intentional and safer than patching.

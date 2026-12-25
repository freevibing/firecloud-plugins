# Edit App source efficiently

Read this for coordinated edits or workspace conflicts.
For a new React/Worker App, start with `initialize_app` as the foundation describes.

## The tools

Read with `list_app_files` and `read_app_file`. Change part of a file with
`edit_app_file`, which sends only the passages that change; write a new or fully
rewritten file with `write_app_file`, or batch several atomically with
`import_app_files`. Local disk edits do not change this remote workspace until
imported. Check `list_app_activity` before editing a shared App.

Use the same App's `appHandle` throughout. Pass `workspaceFingerprint` from
`get_app_workspace_state` unchanged as `expectedWorkspaceFingerprint`.
For a root App, a current file or directory read can supply that fingerprint
directly. Reuse it for the next edit based on that snapshot, then use the
successful edit's `workspaceState.workspaceFingerprint`. If a read omits the
fingerprint, get state and reread the relevant files. When combining files
or pages, check they share one fingerprint. If they differ or a write returns
`workspace_fingerprint_conflict`, refresh state, reread and reconcile before
retrying. Never use a saved `revisionId` read's fingerprint, a file hash or
an operation's fingerprint to guard an edit.

Binary uploads and attachments belong to `assets-and-media`; text-write tools
are not a binary transport. Read live schemas for unfamiliar operations.

## Surgical editing and token economy

Treat token use, tool output, and patch size as real costs. Make high-quality
changes, but avoid paying for unnecessary unchanged code.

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


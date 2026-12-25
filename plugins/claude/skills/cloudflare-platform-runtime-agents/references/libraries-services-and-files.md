# Give an assistant libraries, connected services, media and files

Read this when an assistant should search the App's documents, act in a service the person uses,
make pictures or sound, or keep files.

**If the binding has `chatTools`, list every tool you add on this page there too.** An unlisted
tool never reaches the assistant, and nothing warns you:

| Tools from           | Entry in `chatTools`             |
| -------------------- | -------------------------------- |
| A library            | `library:search_knowledge`       |
| A connected service  | `connector:slack_post_message`   |
| Firecloud's AI tools | `mcp:platform_generate_ai_image` |
| Its own files        | `files:read`                     |

## Search the App's own libraries

Name each `knowledge_index` binding:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "libraries": ["KNOWLEDGE"]
}
```

Each library becomes a tool named `search_<library>`, such as `search_knowledge`. The App writes no
route for it. To let the assistant read the submitted text too, select `library:read_knowledge`
beside `library:search_knowledge` in `chatTools`, and `library:list_libraries` to see which
libraries there are. Reading needs the grants `inspect` and `query`. The skill
`cloudflare-platform-knowledge-index` has examples of bounded reads and exact search.

- **What it returns.** The passages that match best, each with its document's
  name, its text and its score. The search shows in the stored conversation like
  any other tool call.
- **How many.** Up to the library's `maxResults`. The model may ask for fewer with
  the tool's `limit`.
- **As whom.** The App, with the library's own search mode. Everyone who chats
  searches the whole library. When a search must narrow by person, group or
  metadata, write that tool yourself.
- **Adding a library.** Only a build adds one. It seals the library for this App
  and puts that in `APP_AGENT_CONFIG`, so editing the settings can drop a library
  but can't add one. Each library takes about 1,100 bytes of the 5,120-byte budget.
- **What it can't name.** A library kept per group, because a conversation
  doesn't say which group it is for, and one whose `grants` leave out `query`.
  The build says so.
- **Your own servers.** It works the same way from runtime 1.109.0. A package
  that names libraries asks for that runtime.

## Use a service with the account of the person chatting

Call `find_connectors` for the service's id and calls, and name it in the binding:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "connectors": ["slack"]
}
```

Each of the service's calls becomes a tool named `<service>_<call>`, such as `slack_post_message`.

- **Whose account.** Always the person chatting, never the App's owner. Each call
  asks Firecloud again as that person, so someone who disconnects or is removed
  stops the next one. A visitor who isn't signed in doesn't get these tools.
- **Someone who hasn't connected.** The tool answers with a link to connect their
  own account. Tell the assistant in its instructions to repeat links whole.
- **Changing something.** A call that changes something asks the person first, so the App's chat
  must show approvals: see `references/browser-tools-and-approvals.md`. A call that only reads runs
  without asking.
- **Adding a service.** Only a build adds one. It seals the service for this App and
  puts that in `APP_AGENT_CONFIG`, so editing the settings can drop a service but
  can't add one. Each service takes about 450 bytes of the 5,120-byte budget.
- **Your own servers.** It works the same way, for a service the App itself names
  as a `connector` binding or the build adds one for: the assistant calls the service
  with the account the person connected on that server.
- **A service that isn't on the list.** Name it as a `connector` binding with its `service`, and
  list that binding's `connector` here; its tools are named after it. The connectors page of
  `cloudflare-platform-service-bindings` shows the binding.

## Make pictures, sound and video

The assistant can use Firecloud's own AI tools. An ordinary server route calls `AI_PROXY` instead,
with the same signed headers. Grant the tools:

```json
{
  "type": "think_agent",
  "name": "APP_AGENT",
  "agentName": "creative-assistant",
  "mcpConnections": ["platform"],
  "mcpConnectionScopes": {
    "platform": ["platform:ai:execute"]
  }
}
```

The order of calls:

1. `platform_list_ai_capabilities`.
2. `platform_list_ai_models` with `runnableOnly: true` and `taskType` set to `text-to-image`,
   `music-generation`, `text-to-speech` or `text-to-video`.
3. `platform_generate_ai_image`, `platform_generate_ai_music`, `platform_generate_ai_speech` or
   `platform_generate_ai_video`, with a model id or slug from that list.
4. Paste the returned markdown exactly, to show the result in the chat.

Rules:

- **Fill in the chosen model's own fields**: `invocation.inputSchema` in the list has them, with
  required ones, limits and conditions. Music fields go in `input`. Do not carry fields over from
  another model or invent any.
- **Choose a cheap or free model yourself** unless the person asked for quality. After a 5xx or
  provider error, try another one for the same task, and report the failures only if the
  final result fails.
- **Music works without a Flow.** That there is no `ai_music` Flow node does not matter here.
- **The person stays the person.** Whoever pays for the use pays, and people fetch their own results
  through `AI_PROXY`. An owner's, administrator's or builder's tool call uses Firecloud account
  credits. No argument or scope can choose a payer or raise someone's rights.
- **Test people** that Firecloud issues keep their test role and spend the organization's test
  allowance.
- **To show a result in the App**, forward `/v1/results/:id` through a route with its maker's signed
  headers. Never use the account's rights to read it.
- **Refusals**: people who use the App may get `insufficient_runtime_credits`, `use_paused` or
  `daily_share_used`; account tools `insufficient_account_credits`.

## Let it work with files

A managed assistant has files of its own and the tools `read`, `list` (or `ls`), `find`, `grep`,
`write`, `edit`, `delete` and `bash`.

- Paths start at `/`; `/workspace` is an ordinary folder. Search from `/` for a file an earlier
  conversation saved.
- `edit({ path, edits: [{ oldText, newText }] })` makes several replacements in one file. Copy the
  old text exactly: a mismatch returns an error and changes nothing. Older `old_string` and
  `new_string` calls still work.
- `bash` imitates a shell in JavaScript over these files. It has no Python, Node, `zip` or package
  manager. Run programs over tools with `references/code-mode.md`; installing Computer adds neither
  a separate way to run code nor more access.
- With a `documents` binding, documents come from `documents_generate`: see the skill
  `cloudflare-platform-documents`.
- With a `user_files` binding, it uses the signed-in person's shared files.
- For files that belong to the App and everyone in it, read `references/app-workspace.md`.

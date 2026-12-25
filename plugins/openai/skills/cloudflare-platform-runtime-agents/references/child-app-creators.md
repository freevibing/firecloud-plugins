# Let people make their own Apps inside an App

Read this when people who use an App should create mini-Apps, landing pages, client portals, forms,
dashboards or workflow Apps of their own. Firecloud keeps the drafts, builds, checks, previews and
publishes them. This App, the parent, is a chat, the proxy from the main page of this skill, and a
clear display of progress and links.

## Build it

1. Add the capability to the binding:

   ```json
   {
     "type": "think_agent",
     "name": "APP_AGENT",
     "agentName": "mini-app-creator",
     "capabilities": ["child_app_creator"],
     "instructions": "Help end users create private child app previews. Use the Platform MCP child-app tools; do not publish anything publicly."
   }
   ```

2. Build the chat as the main page of this skill shows, but leave `chatTools` out of the binding,
   so the assistant gets all the child-App tools. If you do set the list, name each one, such as
   `mcp:platform_create_child_app_draft`: an unlisted tool is missing without a warning.
3. The assistant works with these tools, in this order:

   | Tool                                        | Does                                          |
   | ------------------------------------------- | --------------------------------------------- |
   | `platform_create_child_app_draft`           | Starts a draft                                |
   | `platform_write_child_app_file`             | Writes its files                              |
   | `platform_run_child_app_typecheck`          | Checks the code                               |
   | `platform_preview_child_app`                | Builds a private preview                      |
   | `platform_run_child_app_smoke_test`         | Opens it and looks for errors                 |
   | `platform_publish_child_app`                | Publishes it, only when the person asks       |
   | `platform_get_child_app_publication_status` | Says when it is live, with the public address |

4. Show the person the real preview address the tools return.

- **Start from an existing App**: `platform_create_child_app_draft` takes `fromPublishedAppId`, a
  template from the parent's own catalogue or the Library.
- **The public address** is `https://<parent>-<slug>.<hosted app domain>`.
- **Scopes**: `child_app_creator` adds the `platform` connection and the smallest set of child-App
  scopes, `platform:child_apps:publish` among them. If you write scopes yourself, include only the
  `platform:child_apps:*` ones you need, and leave `publish` out when the parent only makes private
  previews.

Do not imitate any of this: no code from `AI_PROXY` served from the parent's own storage as a
"preview", no `/api/create-app` route, no tool of the App's own that pretends to create or publish. Do
not ask the person about MCP, scopes or manifests.

## Call Firecloud from the parent's server, without a model turn

The page can also offer buttons. The parent's server sends these through the same `think_agent`
binding, and none starts a model turn:

| Route                             | For                                                   | Grant on the parent                                                          |
| --------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------- |
| `/v1/child-app-assets`            | A picker for the maker's media                        | Named in `assets-and-media`                                                  |
| `/v1/child-app-previews/access`   | Playing a private preview                             | `platform:child_apps:read`                                                   |
| `/v1/child-app-publications`      | A Publish button                                      | `platform:child_apps:publish`                                                |
| `/v1/child-app-operations/status` | Progress of a publication or a test                   | `platform:child_apps:publish`, or `platform:child_apps:run_tests` for a test |
| `/v1/child-app-moves`             | Taking the child to the maker's own Firecloud account | `platform:child_apps:read`                                                   |

All are `POST`. Forward the current request's signed headers with `managedServiceHeaders`, from
`cloudflare-platform-managed-service-auth`, and never pass them to the browser. Firecloud checks the
person, the parent's grant and the plan itself; send only the fields shown here, because a body
that names an actor, an organization or a grant is refused.

For the media picker, the actions are `list`, `create_upload`, `get_upload`, `commit_upload` and
`attach`. Bytes go by raw `PUT` to the returned `uploadPath`, never as JSON. The skill
`assets-and-media` has the fields, scopes and recovery.

## Check there is room to publish

Before much work on a new child the maker wants published, call `get_child_app_publication_allowance`
without `draftId`. For a child that exists, pass its `draftId`: publishing it again needs no new room.
It needs the grant `platform:child_apps:publish`.

From outside the App, its owner reads the same numbers with `get_app_child_publication_allowance`,
with `appHandle` naming the parent and the scope `platform:apps:build:read`.

- It returns `maxActivePublishedApps`, `currentUsage`, `remaining`, `targetAlreadyPublished` and
  `canPublish`. A null limit means unlimited. A failed read does not.
- If `canPublish` is false, say that the parent has no room before spending on the build.
- The room is the **parent organization's**, not the maker's. The check moves no billing, adds no
  charge, keeps no place and publishes nothing. Another publication can take the place meanwhile, so
  publishing checks again.

## Let the maker play a private preview

Send `{ draftId, expectedArtifactId }` to `/v1/child-app-previews/access`. The maker must be signed in to
the parent. It returns `previewUrl`, `artifactId`, `expiresAt` and two handoffs, `frame` and `open`, each
`{ url, method: "POST", fields: { ticket } }`.

1. Submit `frame` as a form from the parent's page into a named iframe, or `open` into a new tab.
2. Allow the child's address in the parent's framing and `form-action` policy.
3. Keep an "Open preview" button, for browsers that restrict cookies in frames.
4. Ask for a new handoff when the preview changes or access ends.

- A handoff works once, for two minutes. Never put a ticket in an address.
- Access lasts fifteen minutes and is checked on each request against the maker's session and the build.
- Each handoff opens the real child at a fresh private address, so an old service worker cannot answer
  for it. Private previews install none. Keep the child's own requests on that address.
- Progress saved in the browser is separate at each address. Storage of the published App is untouched.

## Let the maker choose when to publish

For a Publish button, keep the scope `platform:child_apps:publish` and leave `publish_child_app` out of
the assistant's `allowedTools`. The assistant then ends with a preview and the maker decides. Send one of
these to `/v1/child-app-publications`:

- `{ action: "preview", draftId }` reads the draft, its `preview.artifactId`, `preview.ready` and public
  `publication`. It publishes nothing and gives no access to the preview.
- `{ action: "publish", draftId, expectedArtifactId, idempotencyKey }` publishes exactly the preview the
  maker chose.

Rules:

- Save the attempt and its key before sending. If the answer is lost, send the same ones: you get
  the same
  operation back, even if editing went on. It does not restart a publication that failed.
- **409**: the preview is no longer the newest. Ask the maker to build and look again. Never pick a newer
  one for them.
- Save `operation.operationId` and read its progress as the next section shows.
- Only the maker's click publishes, never a reconnect, a replayed chat or a status read.

## Read the progress of a saved operation

Save the `draftId` and `operationId` when work starts. After a closed tab, read the same id again:

```ts
const response = await env.APP_AGENT.fetch(
  "https://runtime-agent.internal/v1/child-app-operations/status",
  {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify({ kind: "publication", draftId, operationId }),
  },
);
if (!response.ok) throw new Error("Could not check this operation yet.");
const operation = await response.json();
```

- `kind: "tests"` reads a child's test operation.
- Only the draft's maker under that parent can read it. The route takes no assistant settings as
  permission and never repeats work.
- A publication is done only at `status: "succeeded"`. Open the live App before you show its link.
- For tests, look at `result.ok`, the assertions and the cleanup too: an operation can complete with
  failed tests.
- A missing result, a failed read or an interrupted operation is not success, and must not start another
  paid run by itself.

The App's owner can read a child's test operation from outside with
`get_app_operation { appHandle: <parent>, childDraftId, operationId }`, also after the grants were
removed. It neither acts as the maker nor resumes work.

## Let the maker take the child to their own account

The child becomes an App of the maker's own Firecloud account, which they build and publish there on
their own plan. For a "Take it to your account" button, send to `/v1/child-app-moves`:

- `{ action: "start", draftId }` answers `{ status: "ready", handoff, expiresAt }`. Submit the handoff at
  once as a real top-level form from the maker's click, and allow that Firecloud address in the App's
  `form-action` policy. Never `fetch()` it or put its ticket in an address. It works once, for five
  minutes; asking again replaces it.
- `{ action: "status", draftId }` answers `{ status: "none" | "waiting" | "moved", movedAt? }`, and keeps
  answering `moved` after the child has left.

Rules:

- **Say it before they start: the parent keeps no copy.** The draft, files, assets and preview leave this
  App. Afterwards read `status`, tell the maker, and drop the child from the App's lists.
- The maker signs in or creates an account, and agrees, on Firecloud's own page. This App can do neither
  for them. The account must use the email address they use here.
- Refusals carry a `code`: `not_found` (404), `not_enabled` (403), `already_moved` (409), and
  `published_from_parent` (409): unpublish it here first.

## On an own server

A parent taken to an own server keeps the same binding, tool names and approvals. Do not write a second
version of it. What is different:

- **An administrator allows it first.** The parent's page in the console has a switch, "This server's
  tools", off at the start. People (Limits) says who can build and how many Apps each may own. The server
  also needs the App builder add-on and a running license with the build mark. A tool that cannot work
  says which of these is missing. A server older than runtime 1.82.0 refuses the package and asks for an
  update.
- **The child belongs to the person who asked.** It is an ordinary App on the same server, named
  `<parent>-<slug>`, with that person as its administrator. They share it under "Apps you made", at the
  address the publish answer names; an administrator can give access too. The console shows its
  parent and
  its maker. A parent reaches only the children it made, for the person who made them.
- **A child gets no more than its parent has.** Scopes beyond the parent's are removed, and the check and
  the preview name them. A child that keeps `child_app_creator` makes nothing until an administrator
  allows it.
- **Not there yet.** These answer one plain sentence and change nothing:
  - pictures and other binary files, so write SVG, CSS and code;
  - `run_child_app_tests`: use the type check, the preview and the smoke test;
  - `fromPublishedAppId`, and browser `actions` in a smoke test.
- **The five routes above** answer `501` with `{ "error", "code" }`. Show that sentence, and let the
  assistant do the work in chat.

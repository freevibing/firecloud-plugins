# Using another service from this App

A connector lets the people using this App use their own account on another service,
or lets the App use an account of its own that everyone using it reaches. Firecloud
holds each connection. The App never sees a password or token.

## Find the service

Call `find_connectors` with the service's name, and use what it returns. Never guess
a service's id, its calls or their inputs. Each result gives:

- `connector`: the service's id.
- `manifestBinding`: what to put in `firecloud.json`, changing `name` if you like.
- `calls`: each call's name, what it does, its input, whether it changes something,
  and `answers`, the fields that come back. One marked `file: true` hands over a file.
- `callsAreLive`: the list needs a connected account. In Firecloud App chat, connect
  from + if offered and look up the service again. If you cannot see the calls, say so.
  A chat login gives the App no permission to use it.
- `ownAccountOnly`, when present, says why this service can't be the App's own account:
  each person connects theirs, and a build that names it as the App's own is refused.
- `appLogin`, when present, describes the shared account option. Its `blockedMoneyCalls`
  lists calls forbidden through that account, even if they appear in `calls`. For example,
  discovering Stripe does not let a shared login transfer money or run a marketplace.
- `useInTheAppServer`: the code to start from, with the binding's real name.
- `canConnect`: whether someone can connect it yet, on `cloud` and on an `ownServer`.
  When it's false where this App will run, say that the service isn't ready there
  yet and don't build a stand-in for it. Publishing refuses a service nobody can
  connect yet.

If nothing comes back, the service isn't on the list. Below is what to do when someone
has its address. With no address and no server in mind, say so plainly and don't ask
anyone for a key or token. For a regular HTTP API, follow this skill's external service
guidance. An HTTP origin is not an MCP server address.

## A service that isn't on the list

An App can name any MCP service where each person signs in or brings their own key.
Call `find_connectors` with its name and its `address`, and copy `manifestBinding` as it
comes, with its address, even when someone only gave you the address. Never send requests
to that address from the App's code: they'd act as nobody. `why` says what stands in the
way, if anything:

```json
{
  "bindings": [
    {
      "type": "connector",
      "name": "TOOLS",
      "connector": "acme-tools",
      "service": {
        "name": "Acme Tools",
        "url": "https://tools.acme.example/mcp"
      }
    }
  ]
}
```

- `connector` is your own name for it, which an assistant's `connectors` also uses.
- `service.url` is required to publish on the cloud, where a private address or one of
  Firecloud's own is refused. An App meant for someone's own server can leave it out:
  whoever runs the server enters the address, and yours is only their starting point.
- `service.key`, `{ "label": "…", "help": "…" }`, is for a service that takes a key
  instead of a sign-in: each person pastes their own, or, for the App's own account
  below, whoever connects it on the App's page pastes it there. A service that answers
  with no sign-in at all is refused, except as the App's own on someone's own server.
  Say so plainly.

People connecting see the address next to the name, because you chose the name.

## Name it in the App

```json
{
  "bindings": [{ "type": "connector", "name": "NOTES", "connector": "notes" }]
}
```

Adding or removing a service is a change to the App, which needs a new build. People
using the App see which services it uses.

## Call it for the person using the App

Pass the request, so the call acts as whoever made it:

```ts
const status = await env.NOTES.status(request, { returnTo: "/" });
if (!status.signedIn) return signIn();
if (!status.connected) return showConnect(status.connectUrl);

const notes = await env.NOTES.call("search_notes", { word }, request);
```

- `status.signedIn` is false until they sign in to the App, so the App needs its sign-in first.
- `status.account` is the account's name when the service says it. Many don't, so it can be
  `null`: never print it without checking.
- Open `status.connectUrl` with `target="_blank"` or a plain link, so the service's
  sign-in isn't trapped inside a frame. `status.reconnect` means the same link is
  needed again.
- `status.needsPermission` is true when an AI tool asks and the person hasn't let it use
  this service. See [Through an AI tool](#through-an-ai-tool).
- `call` answers that call's `answers` fields and nothing else, such as
  `const { notes } = await env.NOTES.call("search_notes", { word }, request);`.
- `call` throws a plain sentence when it can't, or when the service says no, such as
  "Connect Notes to use this." Show it to the person. It names what's wrong with a call
  the App got wrong, too.
- Each person only reaches their own account, so don't keep one person's answers
  where another person can read them.

## The App's own account

When everyone using the App should reach one shared account, such as a catalogue or a
company's shared calendar, name the service as the App's own:

```json
{
  "bindings": [
    {
      "type": "connector",
      "name": "CATALOGUE",
      "connector": "notes",
      "connection": "app"
    }
  ]
}
```

- It is sealed with the build: the App's code can't change it while running.
- The account is a login that belongs to the workspace. It is connected on the App's
  page, with a sign-in or a key, by someone who may change the App; another App can use
  the same login. Only whoever connected it, or a workspace admin, lets an App use it.
  Never ask for a key in chat or the App itself, and never name a login in the App's
  code: that never lets the App use it.
- `call` and `status` take the request as before, so Firecloud records who asked. It runs
  for everyone using the App, signed in or not. `callFor` is refused.
- `status.belongsToApp` is true and `status.connectUrl` is `null`: nobody using the App
  connects anything. Until it is connected, `call` throws a sentence saying who can
  connect it on the App's page. Show it.
- Calls that only read run at once. Each call that changes something is refused until
  whoever lent the account allows that call on the App's page; `call` throws a sentence
  naming the call. Show it. A call that moves money never runs through it, and a service
  known only by its address only reads.
- A preview never reaches the account everyone uses. It uses a test account connected
  for previews on the App's page, or `call` throws a sentence saying so.
- Never name a person's own account as the App's. Use an account meant to be shared.

## How much one call carries

One call carries up to 1 MB: the call's name and its whole input, as JSON. More is
refused before anything reaches the service, with "This is too much to send to a service
in one call. The most is 1 MB." Send larger work in several calls. It is the same on the
cloud, on someone's own server, with `callFor` and for an App's assistant.

A service on the list that takes plain web requests carries less: 64 KB in one request's
body. Its `calls` say what each input may hold.

## A call that hands over a file

A call marked `file: true` answers with the file itself. Ask for it with `file`, never
`call`, and say the largest file this App accepts, at most 2 GB:

```ts
const { name, type, size, body } = await env.NOTES.file(
  "export_notes",
  { id },
  request,
  { maxBytes: 25 * 1024 * 1024 },
);
await env.FILES.put(key, body);
```

- `body` is a stream. Store it or read it as it comes; never gather it all in memory.
- `name` and `size` are `null` when the service doesn't say, and `type` can be `null` too.
- A larger file throws a plain sentence, either from `file` or while `body` is read.
  Catch both, show it, and throw away what was stored so far.
- Choose `maxBytes` from what the App does with the file, not the largest allowed.
- With nobody there it is `fileFor(person, "export_notes", { id }, { maxBytes })`.

## Through an AI tool

When people sign in to the App's MCP server from an AI tool, such as Claude or ChatGPT,
the App's tools reach the same accounts. Pass on the request the tool's route received:

```ts
const { notes } = await env.NOTES.call("search_notes", { word }, request);
```

- The sign-in page lists each service the App uses for the person, and they choose which
  the AI tool may use. The App asks for nothing itself.
- A service they didn't allow is refused: `call` throws a sentence saying to connect the
  AI tool again, and `status.needsPermission` is true. Say that instead of "not connected".
- Connecting a service still happens in a browser. When `status.connected` is false and
  `needsPermission` is not set, give the person a whole address to open, since
  `connectUrl` is only a path: `new URL(status.connectUrl, request.url).href`.
- An App that adds a service has to be published, and people connect their AI tool again
  before it can use that service.
- This is only for a person who signed in. Another App calling the App's tools, or a call
  with a workspace key, reaches nobody's account.
- A call that spends the person's money there does so without the App's own screens in
  between. Say what it costs in the tool's description or answer.

## Work with nobody there

A nightly job or a queue has no request, so it names one person who agreed:

```ts
await env.NOTES.callFor(person, "search_notes", { word });
```

`status.keepWorkingUrl` is the page where someone agrees and can stop. Once they have,
`status.person` is what the App stores for them. It isn't a key: every call checks
that they still agree. Use `callFor` only for work with nobody present, never to give
a visitor something from another person's account. Show people that the App keeps
working for them and how to stop it.

## In a customer portal

The App's code stays the same: `call` and `status` act as the client who has it open,
and each client connects their own account. A portal App runs only while a client has
it open, so nothing can keep working later: `callFor` is refused and
`status.keepWorkingUrl` is `null`.

## On someone's own server

The App's code stays the same. Everything happens on that server and Firecloud sees none
of it: each person signs in there, and calls go straight to the service. Each service
needs one of these, and the server's console says which before anyone tries:

- A service with a sign-in is registered once on the server's Connectors page, by
  whoever looks after the server.
- A service that takes a key needs nothing there. Each person pastes their own.
- A service that isn't on the list has its address entered there first, even if the
  App suggested one, because it can differ for each company.

The App's own account is connected there too, in the App's page of the server's console,
by whoever runs the server: with a key, a sign-in through the registration above, or
nothing for a service that asks no one to sign in. It becomes a login of that server, which
another App there can use too; whoever runs the server lends it and allows each change.
The rules are the same as on the cloud, and the key stays on the server. A server has no
previews of it. Backups don't keep that permission, so a restored App is lent the login
again. A server too old for it refuses the App with a sentence saying so.

Say this when the App is meant for a server. If a company has to approve the service,
that happens on the service's own screens. Apps on a server reach public addresses
only, unless the console marks a service as being on the company's network.

## The server's own tools

On a server, an App can use that server's tools as the person signed in to it: list
Apps, and create, check, build and install one. There is no address and no key:

```json
{ "type": "connector", "name": "SERVER", "connector": "this-server" }
```

`this-server` is a reserved name and takes no `service`. Call it like any service, and
list it in an assistant's `connectors` the same way:

```ts
const status = await env.SERVER.status(request);
if (!status.available) return notAllowedYet();

const { text } = await env.SERVER.call("list_apps", {}, request);
const { apps } = JSON.parse(text);
```

- It is off until an admin of the server turns on **This server's tools** for this App
  in the console. Until then `status.available` is false and `call` throws a sentence
  saying who can allow it.
- Who can build, and how many Apps each may own, is set per person or group under
  **People** in the console (**Limits**), with one line for everyone else. A person who
  is not allowed, or who owns as many Apps as they can, gets that as the tool's answer
  in a sentence, and still has the tools that only read.
- A signed-in person is connected at once. `connectUrl` is never needed.
- Each answer is the tool's result as JSON in `text`.
- What a person builds is theirs: an App they install opens for them, and nobody
  reaches another person's draft or App. `callFor` is refused.
- On fire.cloud this isn't available, and publishing there says so.

## Test it

An App's tests have no connected account. Test what someone sees before they connect,
and keep what the App does with an answer in a function you can test on its own.

## An assistant

An App's assistant lists services with `"connectors": ["notes"]` on its `think_agent`
binding. The skill `cloudflare-platform-runtime-agents` explains it. It uses the account of the
person chatting.

## Whose account

| Use                                                          | Account                   | What to do                                                                             |
| ------------------------------------------------------------ | ------------------------- | -------------------------------------------------------------------------------------- |
| Someone using the App                                        | Their own                 | Build this                                                                             |
| An App's assistant                                           | The person chatting       | Build this                                                                             |
| A wiki or library copying a shared folder                    | The curator's, who agreed | Fine, and say whose account it is                                                      |
| Work while someone is away                                   | The person who agreed     | Fine, and show how to stop it                                                          |
| A public website showing visitors the owner's files          | The owner's               | Refuse. Copy what's needed into the App's own storage instead                          |
| An App running on the builder's account                      | The builder's             | Refuse. The builder's connections stay in the build chat, and things come in as copies |
| An assistant reading the owner's mail while a stranger chats | The owner's               | Refuse                                                                                 |
| Everyone reaching one account made for the App               | The App's own             | Build this, with `"connection": "app"`                                                 |
| One person's login shared by a whole company                 | Nobody's own              | Refuse. Use an account meant to be shared and name it as the App's own                 |

When someone asks for a refused one, say what would go wrong for them and build the
nearest good version. A person can agree to let an App act for them, so these can't be
made impossible; don't help an App get there.

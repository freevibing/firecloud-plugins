# App settings and metadata

Read this to set feature switches, the icon, emails, install and notifications, or
the App's public title and description. They live in `/app/firecloud.json`, which
states what the App intends and is not Wrangler configuration. Declare only what the
App needs.

## Feature switches

A switch lets the App's owner turn a feature on or off without a rebuild. Declare each
one in the top-level `switches` list:

```json
{
  "switches": [
    {
      "name": "help",
      "label": "Help",
      "description": "Show help content",
      "default": false
    }
  ]
}
```

The App owner can change a published switch with `set_app_switch` in the Platform MCP.

- **Read a switch on the server**: Firecloud sets the request header
  `X-Firecloud-App-Switches` to a JSON object of the current on/off values. Read it in
  `/app/src/server.ts` and return only the values the client needs from an API route.
- **Read a switch in the browser**: GET `/_firecloud/switches` on the App's own origin.
- **See the current values**: `get_app_summary` with `kind: "published"`.
- **In preview**: each switch starts from its declared default and keeps values of its
  own, apart from the published ones.
- **Add switches to a published App**: publish one version with both the declarations
  and the code that reads them. After that, a change by the owner reaches the running
  App in about a minute, without publishing again.
- **What a switch is not**: it shows or hides things. It never authorizes a paid or
  private operation.

## Icon

The App's icon is one file in `/app/public` that `firecloud.json` names in
`"icon"`. The `app-icons` skill says how to draw it, change it and swap in a
logo. The platform makes the favicon, Apple touch icon and install manifest from
it, so never add those by hand or load a tool pack for the icon. `"color"` beside
it is the App's main colour as `#rrggbb`, which its sign-in page uses.

## Emails

Every email sent for the App, its sign-in code, credits added, a buyer's receipt
and the emails it sends itself, wears its title, icon and `"color"`. An optional
`"email"` object sets a different button colour, the App's own reply-to address,
a short signature and the opening line of those built-in emails; the
`cloudflare-platform-email-service` skill lists its fields and how the App sends
its own emails as blocks.

## Offline

A published App gets a service worker from the platform: it opens quickly and
shows its name, icon and an offline page when the phone has no connection. Never
add one only for that. Register your own service worker only when the App must
work offline, a game for example; it then replaces the platform's, and shows
the App's notifications itself.

## Install

Every published App can be installed from the browser. An App people come back
to, a tracker, a shop for regulars or a team tool, offers it after something
worth coming back to: place `InstallOffer` as the `install-part` skill says. Never
offer it on the first screen of a first visit.

## Notifications

A published App can tell its signed-in people when something happens while
they are away: an order shipped, a booking, a reply, a reminder. Add the
`notifications` binding, place `NotificationsOffer` and send from the server
with `notify`, as the `notifications-part` skill says. Never ask for permission
before a tap.

## Title and description

The call that creates the App saves its `title` and `description` in the
`firecloudTemplate` object of `/app/firecloud.json`. Add there what is missing, and
change both when the App's purpose changes. Say what the App is really for and what it
does, and keep wording the owner chose.

- Preview reads them and replaces a default title or description, or one that came
  from the manifest before. It keeps a name or description someone set themselves, and
  any existing name whose origin is unknown.
- Renaming the chat, or setting only the HTML title, does not supply a description.
- An App without its own title and description can't be published. Search engines,
  shared links and Templates show both, so write them for the people who will use the
  App, in their language.
- Writing them does not share or publish the App.
- For an App cover, set `"thumbnail": "cover.webp"` inside `firecloudTemplate`.
  Paths start in `/app/public`. Optional `thumbnailLight` and `thumbnailDark`
  override one theme. A shared picture works in both. Firecloud tries the
  matching choice, common picture, other choice, a usable automatic frame
  and finally the App identity. Remove all three fields to return to automatic.
  Keep an existing choice unless asked to change it.
- Leave a good automatic picture alone. For graphics, slow, sign-in-first
  or empty pages, prefer a deliberate picture. Reuse suitable hero art,
  the owner's image, an original drawing or a composed screenshot with
  sample data. Follow existing permission and spending rules for generation.
  Never require a paid image. Use static PNG, JPEG, WebP or simple self-contained
  SVG, up to 4 MiB and 8 million pixels. Avoid scripts, linked files and animation.
- Check the actual public file in both 2:1 and 16:10 crops, in both themes.
  Keep the subject central, leaving bottom corners clear for controls.
  Avoid private data, tiny labels and claims the App cannot deliver.
  Run preview and review its actual screenshots and warnings separately.
  For canvas or a delayed scene, set `document.documentElement.dataset.firecloudCover`
  to `"loading"`, then `"ready"` after paint, or `"error"` or `"private"` to opt out.
  Repeat after a theme switch.
- The admin starter flow can fill in missing metadata. Writing the title and
  description stays the builder's job.

## Change the public profile when asked

It is changed on the App's page in Firecloud, unless one of your tools does it. Do not
claim an update you did not make.

## Sign-in and paid services

For sign-in/session UI and signed actor forwarding, load
`cloudflare-platform-managed-service-auth`. For who pays, separate paid-use
bindings and service-error recovery, load `cloudflare-platform-managed-services`
before implementing the service; its selected service skill owns the API.

For balance/top-up and insufficient-credit recovery UI, load `ai-credits-widget`.


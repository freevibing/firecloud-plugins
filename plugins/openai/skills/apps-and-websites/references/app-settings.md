# App settings and metadata

Read this for owner-controlled feature switches, public profile changes or
starter-template metadata. `firecloud.json` is the App intent manifest, not
Wrangler configuration; declare only settings the App needs.

## Feature switches

Declare each App feature flag as an on/off switch in the top-level `switches` list in `/app/firecloud.json`:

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

Use `get_app_summary` with `kind: "published"` to inspect current values. Preview starts from each declared default and has separate owner-set values. When adding switches to an existing published App, publish one version with both the declarations and the code that reads them. That publication installs the published declarations; later owner changes reach the running App in about a minute without republishing. On server requests, Firecloud replaces `X-Firecloud-App-Switches` with a JSON object of effective boolean values. Read that header in `/app/src/server.ts` and return only the values needed by the client from an App API route. The client can also GET `/_firecloud/switches` on its own origin. Treat switches as presentation controls, not authorization for paid or private operations.

## Icon

The App's icon is one file in `/app/public` that `firecloud.json` names in
`"icon"`. Draw it with `initialize_app` `icon` for a new App and change it with
`set_app_icon`; load `app-icons` for drawing guidance and logos. The platform
makes the favicon, Apple touch icon and install manifest from it, so never add
those by hand or load a tool pack for the icon. `"color"` beside it is the App's
main colour as `#rrggbb`, which its sign-in page uses; setting the icon sets it.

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
worth coming back to: call `add_install_part` and place `InstallOffer` as the
`install-part` skill says. Never offer it on the first screen of a first visit.

## Notifications

A published App can tell its signed-in people when something happens while
they are away: an order shipped, a booking, a reply, a reminder. Add the
`notifications` binding, call `add_notifications_part`, place
`NotificationsOffer` and send from the server with `notify`, as the
`notifications-part` skill says. Never ask for permission before a tap.

## Public profile and starter metadata

App title and description are part of building the App. Keep a `firecloudTemplate`
object with `title` and `description` in `/app/firecloud.json`, as the foundation
requires. Use the App's actual purpose and supported behavior, preserve deliberate
owner wording, and update it when that purpose changes. Preview reads these fields
and replaces default or previously manifest-managed titles and descriptions;
custom profile names and descriptions are preserved. Existing names without
manifest provenance are preserved too. Renaming the chat or setting the HTML title alone does not
supply a description. Writing metadata does not share or publish the App.

For a separately requested public profile change, discover `update_agent_summary` in
the optional App management tool pack. Load the pack if needed; its tools become
available on the next message turn. Do not claim a profile update or repeatedly
retry an unavailable tool. External harnesses should use the available surface's
live schema rather than assuming App-chat tool packs exist there.

Optional `thumbnailLight` / `thumbnailDark` in `firecloudTemplate` use paths
relative to `/app/public`. The admin starter flow can backfill metadata, but it
does not replace the builder's responsibility to write the title and description.

## Sign-in and paid services

For sign-in/session UI and signed actor forwarding, load
`cloudflare-platform-managed-service-auth`. For who pays, separate paid-use
bindings and service-error recovery, load `cloudflare-platform-managed-services`
before implementing the service; its selected service skill owns the API.

For balance/top-up and insufficient-credit recovery UI, load `ai-credits-widget`.


---
name: "app-icons"
description: "Create or replace an App's small icon with an SVG, a supplied logo or a requested AI-generated image. The platform makes the favicon, Apple touch icon and install icons."
---

# App icons

The wide App cover is separate. Keep the icon square and follow the App settings reference in `apps-and-websites` for `firecloudTemplate.thumbnail`.

Every App has one small icon. It shows in the browser tab, in Firecloud next to
the App's name, and on a phone's home screen when someone installs the App.

The App keeps the icon as one file in `/app/public`, named in `firecloud.json`
`"icon"`. The platform makes every size from it: the favicon, the Apple touch
icon, and the 192, 512 and maskable install icons with their web manifest.
Never make sizes by hand, never write a web manifest or favicon links for the
icon, and never load a tool pack for it.

`firecloud.json` `"color"` keeps the App's main colour as `#rrggbb`, and the
App's sign-in page uses it. It is the icon's background colour.

`initialize_app` takes `icon` for a new App. Always draw one, without being asked.
It saves the file and names it in `firecloud.json`, taking `"color"`
from the first `<rect>` if its fill is a hex colour.

To replace it later, or when the App has none, save the drawing as
`/app/public/icon.svg` with `write_app_file`, and name it in `/app/firecloud.json`,
beside what the file already holds:

```json
{ "icon": "/icon.svg", "color": "#1f6feb" }
```

Call `preview_app` afterwards to show it.

## Draw a good small icon

Follow the person's brief and existing brand. Check contrast and legibility
at 16 pixels. Use a square `viewBox`, for example `0 0 64 64`. Draw letters as
paths because text does not render. Omit `<image>`, `<foreignObject>` and scripts.

Example SVG:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="14" fill="#1f6feb"/>
  <path d="M40 14l10 10-18 18-12 2 2-12z" fill="#ffffff"/>
  <path d="M18 46c-4 4-4 6-6 6 0-4 2-8 6-10z" fill="#ffd33d"/>
</svg>
```

## Generate a logo on request

Once the App works, you may offer a logo if useful. Respect a refusal. Only
generate one when the person agrees. Follow their brief and existing identity.

1. `list_ai_models` with `taskType: "text-to-image"` and `runnableOnly: true`;
   pick a capable model.
2. `generate_ai_image` with `model` set to that model's id, equal `width` and
   `height` (1024 when the model allows it), `appHandle` set to the App, and
   a prompt describing the requested mark and its use at small sizes.

3. `attach_app_managed_ai_asset` with `resultId` set to the result's `id`,
   `desiredPath` such as `public/logo.png`, ending as the result's own type
   does, and the current `expectedWorkspaceFingerprint`.
4. Edit `/app/firecloud.json`: `"icon"` is that file, such as `"/logo.png"`, and
   `"color"` the logo's background colour. The platform makes every size.
5. `preview_app`, then tell the person the new logo is in place.

Keep the current icon until the new one is ready.

---
name: "app-icons"
description: "Draw an App's small icon as simple SVG, offer a proper logo after real work, and swap in an AI-generated logo. The platform makes the favicon, Apple touch icon and install icons."
---

# App icons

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
It saves the file and names it in `firecloud.json`, with the colour of the
drawing's background square as `"color"`.

To replace it later, or when the App has none, save the drawing as
`/app/public/icon.svg` with `write_app_file`, and name it in `/app/firecloud.json`,
beside what the file already holds:

```json
{ "icon": "/icon.svg", "color": "#1f6feb" }
```

Call `preview_app` afterwards to show it.

## Draw a good small icon

An icon is read at 16 pixels, so it carries one idea.

- `viewBox="0 0 64 64"`, no width or height.
- Start with a full-bleed rounded square, `rx` about 14, in one solid colour.
- Put one bold symbol in the middle, within roughly the central 60%. Pick the
  object the App is about: a brush for a paint App, a leaf for a garden
  planner, a ball for a game.
- Two or three colours with strong contrast. A light symbol on a deep colour,
  or a dark symbol on a pale one.
- Filled shapes, or strokes at least 5 units wide with round caps. No hairlines,
  gradients with many stops, shadows or fine detail.
- No text. Text does not render in icons; draw a letter as a path if a letter
  really is the idea.
- No `<image>`, `<foreignObject>` or scripts.

Before saving, picture it at 16 pixels: the background colour and one shape
should still read.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="14" fill="#1f6feb"/>
  <path d="M40 14l10 10-18 18-12 2 2-12z" fill="#ffffff"/>
  <path d="M18 46c-4 4-4 6-6 6 0-4 2-8 6-10z" fill="#ffd33d"/>
</svg>
```

## Offer a proper logo

After real work on an App, when it does what the person wanted, offer once in
plain words, such as "Want a logo for {the App's name}?". Do not offer while the App is still
being built, and do not ask again after a no.

On yes, generate it with AI image generation:

1. `list_ai_models` with `taskType: "text-to-image"` and `runnableOnly: true`;
   pick a capable model.
2. `generate_ai_image` with `model` set to that model's id, equal `width` and
   `height` (1024 when the model allows it), `appHandle` set to the App, and
   a prompt such as: "Flat app icon for a painting app: a single bold
   paintbrush, centred, simple shapes, solid deep blue background filling the
   square, no text, no border." Name the subject and colours the App already
   uses.

3. `attach_app_managed_ai_asset` with `resultId` set to the result's `id`,
   `desiredPath` such as `public/logo.png`, ending as the result's own type
   does, and the current `expectedWorkspaceFingerprint`.
4. Edit `/app/firecloud.json`: `"icon"` is that file, such as `"/logo.png"`, and
   `"color"` the logo's background colour. The platform makes every size.
5. `preview_app`, then tell the person the new logo is in place.

If they do not like it, generate again with their changes. The drawn icon stays
until a logo replaces it.

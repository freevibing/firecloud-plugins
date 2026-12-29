---
name: "app-design"
description: "Decide how an App or website looks: find a design direction in its subject, then choose fonts, colours, spacing, phone layout, movement, and empty, waiting and error states. Use for a new App, a redesign, or an App that looks plain or generic."
---

# Design an App

Use this before you draw a new App's first screen, and when someone says an App looks
plain, dated or like every other one. What the person or their brand already decided
stays decided: use these steps for the rest.

## Steps

1. **Name the moment.** Who opens the App, where are they standing, and what one thing
   did they come for? Someone at a pool's gate wants to know whether it is open.
2. **Give that one thing the first screen.** Make it the largest, and leave out or move
   down what does not help with it.
3. **Find the look in the subject.** List ten things you would see in its world:
   objects, materials, tools, signs, printed matter, weather, the clothes people wear.
   Take one and build the look on it.
4. **Test the choice.** Would the look suit an App about something else? Then it did not
   come from the subject: take another thing from the list.
5. **Let the idea do work where it can.** A glass that darkens while tea steeps is also
   the progress bar. One such idea is enough; keep everything around it quiet.
6. **Write it down as a Style** in `src/theme.css`, for light and for dark, before the
   components. `apps-and-websites` lists the variables.
7. **Look at the phone screenshot.** Find the weakest part and fix it. Then take away
   one thing that nobody would miss.

## How to decide

| What         | How to choose                                                                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lettering    | The voice the subject would speak in: a poster, a letter, a form, a ticket. Two kinds at most, one for headings and one for reading                                                 |
| Sizes        | Few, and far apart. The thing people came for is three times the size of the text, or more; the text is 16px or more                                                                |
| Colour       | Take it from the thing you chose. One colour fills most of the screen and one marks what can be pressed or what matters now. A strong background is as good a choice as a white one |
| Dark         | The same place at night, not the same colours turned round: choose its values too                                                                                                   |
| Space        | Close together what belongs together, far apart what does not. Space does this before lines and boxes do                                                                            |
| Cards        | Only for things that can be picked, moved or compared one by one. Text on a page needs none                                                                                         |
| Corners      | Like the material: paper and signs are square, pebbles and toys are round. The same everywhere                                                                                      |
| Pictures     | Real ones of the real thing, or none. CSS and SVG can draw a pattern or an object from the subject                                                                                  |
| Movement     | To show what changed, or that something is going on. Under 0.3 seconds, and none for `prefers-reduced-motion`                                                                       |
| Wide screens | Use the width for what is worth seeing side by side. Keep lines of text under 70 characters                                                                                         |

Fonts that every phone and computer has need no download: `system-ui` (plain),
`ui-serif, Georgia` (serif), `"Avenir Next Condensed", "Roboto Condensed", "Arial Narrow"`
(narrow, for signs), `ui-monospace` (typewriter). They differ between systems, so end
each list with `serif`, `sans-serif` or `monospace`.

For a custom text face use a licensed local WOFF2 in `public/`. In the CSS imported
by the client, declare `@font-face` with a URL like `/fonts/reading.woff2`. Name it
first in the text stack with a close system fallback. Use `font-display: optional`
so a slow download cannot change text someone has started reading. The builder
also applies this default to matching local and direct HTTPS text faces in
compiled CSS. If the owner wants to keep a hosted stylesheet, use the provider's
optional display setting where available. Firecloud can't change the provider's
CSS or a custom loader. Check a delayed response before relying on either.

Keep a distinctive mark small enough to ship with the first view, for example
as an SVG. Load other scripts, weights and display faces where needed. Check a
cold visit on a phone, including a slow or failed download. Keep text readable
and buttons in place. Never hide the page while waiting for fonts.

## Every state is a screen

- **Empty**: say what will be here and offer the first step. It is the first thing a new
  person sees.
- **Waiting**: keep the place of what is coming, so that nothing jumps when it arrives.
- **Failed**: say what happened and what to do now, beside the thing it happened to. Keep
  what the person typed.
- **Full**: try a long name, a word that does not wrap, and two hundred rows.
- **Done**: show it where it happened, not in a message far away.

## Rules

- Readable first: text has a contrast of 4.5:1 with what is behind it, in light and dark.
  Quiet text and the hints in fields count too.
- Buttons say what happens: "Open the vote", not "Submit". Use the same words afterwards.
- Write real content for this subject. Do not invent praise, customers or numbers.
- The keyboard's place stays visible, and colour is never the only sign of something.
- Your first idea is probably the one every App gets. If the page would look the same with
  another name on it, go back to step 3.

## Finished when

- One look at the phone screenshot says what the App is for, without reading its name.
- Someone could tell you which thing the look came from.
- Light, dark, empty and full all look meant.

`app-recipes` has four complete Apps that were made this way, for the way they work. Take
the look from your own subject, not from them.

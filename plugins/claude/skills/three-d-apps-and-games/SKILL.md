---
name: "three-d-apps-and-games"
description: "Build 3D scenes and games with three.js and React Three Fiber: model viewers, configurators, worlds, simulations and games. Covers setup, speed, light and picture, characters, controls and game feel, sound, multiplayer, and how to check the result."
---

# 3D Apps and games

Use this for anything drawn with WebGL: product viewers, configurators, editors,
data landscapes, worlds and games. The pages on play, sound and multiplayer also
help with flat games.

This page gives the decisions and the order of work. The references give the
technique and tested code. Read only the references your task needs. For a small
fix, read the one that matches the fault.

## Decide what this App is

Answer these from the brief before writing code. Ask the person only about what
would change the whole App. Decide the rest yourself and say what you chose.

- **What does a person do here, again and again?** Turn a product, steer, aim,
  place, explore. That action gets the most work.
- **What does it look like?** Name the place, the time of day, the materials and
  two or three colours, taken from the subject. A watch shop, a coral reef and a
  paper theatre share nothing.
- **Where does the person look from?** Around an object, over a shoulder, from
  above, from the side, through someone's eyes.
- **How does it begin?** A viewer opens on the product. A game can open inside
  its world, on a question or on a title. A centred title over a dark screen with
  a Play button is one choice among many. Scores, lives and leaderboards belong
  only where the play needs them.
- **What will somebody remember?** One thing that no other App has.

Nothing in these references sets a style. Their colours and sizes are there so the
code runs: replace them. If another title would fit your App just as well, the
decisions above are still too general.

## Work in this order

1. Put the real scale, camera and main action on the screen with plain shapes.
2. Make the main action feel right. Nothing later repairs it.
3. Light the scene and choose materials.
4. Replace the plain shapes. Characters, creatures, vehicles and products need a
   form of their own. A box with two eyes is a placeholder, and the work is
   unfinished while one is left. Keep simple shapes only where they are the style.
5. Add sound, screens, saving and the other parts the brief asks for.
6. Check the result as `references/checking.md` describes, and repair what you find.

Spend the effort on few things done fully: one place, one opponent and one action
that are finished say more than five that are not.

## Choose a reference

| You want to                                                    | Read                                  |
| -------------------------------------------------------------- | ------------------------------------- |
| Start a 3D App, add a library, load a model, fix a blank scene | `references/setup-and-speed.md`       |
| Make a slow scene fast                                         | `references/setup-and-speed.md`       |
| Light a scene, set up sky, shadows, materials, glow or fog     | `references/look.md`                  |
| Fix a flat, grey, washed-out or plastic picture                | `references/look.md`                  |
| Make a person, animal, monster or robot, and let it move       | `references/characters.md`            |
| Handle keys, touch and gamepads, or a camera that follows      | `references/play-and-feel.md`         |
| Make a game fair, readable and satisfying                      | `references/play-and-feel.md`         |
| Add music, effects or voices                                   | `references/sound.md`                 |
| Let people play together, save progress or compare results     | `references/multiplayer-and-saves.md` |
| Test a 3D App, or know whether the picture is right            | `references/checking.md`              |

Other skills own the neighbouring work: `assets-and-media` for files,
`cloudflare-platform-data-storage` for saved data, `cloudflare-platform-realtime`
for rooms, `testing-playwright` for tests.

For rain, water, vehicles, cloth or other advanced effects, look for
`firecloud-3d-graphics` in the available skills and read only the matching recipe.
Carry on with these references when it is not there.

## What every 3D App needs

- **It works without 3D graphics.** Some browsers have none, and neither has the
  browser behind Firecloud's previews and tests. Check first, and show a useful
  page instead. `Stage` in `references/setup-and-speed.md` does this.
- **It fits the devices people use.** Support touch as well as mouse and keys, and
  check a narrow screen. Anything essential is reachable without a gamepad.
- **Text and buttons are ordinary HTML above the canvas.** They stay sharp, can be
  translated and work with a keyboard and a screen reader.
- **Motion can be reduced.** With `prefers-reduced-motion`, drop camera shake,
  sway and flashes, and keep the action.
- **It has a cover.** Automatic pictures cannot show WebGL. Choose one from the
  App's own scene or art, unless the person already chose one. The cover rules are
  in `references/app-settings.md` of `apps-and-websites`.
- **Paid generation is agreed first.** Say what music, voices or pictures cost
  before you make them.

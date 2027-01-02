# Check a 3D App

## Know what Firecloud's browser can see

Previews, tests and screenshots draw WebGL in a slow lab browser, and WebGPU on a
computer with a graphics card. `testing-playwright` tells how to choose one, move the
App's clock and measure speed. Read `webgl` in every result:

- `drawn: true`: open the screenshots and look at them. A passing preview does not say
  that the scene is right.
- `drawn: false`: the App showed its fallback, and nothing proves anything about the
  scene. Say so in your report, and never describe a picture you have not looked at.

The fallback has to work without errors too. Check it once with `webgl: "never"`.

## Test what needs no graphics

Most of a game or configurator can be tested without drawing it, if the rules run
without the canvas as `references/play-and-feel.md` describes. That is faster too. Read
`testing-playwright` for the runner, then test what a person does and what follows:

- The main action through the real keys or buttons, and the change in the text or
  buttons around the scene.
- The way to the end and back to another try, where the App has one.
- Settings, saving, rooms and server routes, including wrong input.

Choose checks that fit this App. A puzzle has no movement to test, and a viewer has no
score. A timer that runs proves nothing about the action.

To make state visible, put it where people also profit from it, such as a live text for
a screen reader. Do not add buttons or globals only for a test.

## Look at the scene

Take a picture of each view after the actions that lead to it. If the result says that
the scene was not drawn, use a browser of your own with WebGL, or ask the person to open
the preview and name two or three things to look at.

Look at the real views during use, not only at the first one:

1. The first view, the brightest view, the darkest view and the busiest moment.
2. A wide and a narrow screen, and both themes if the App has them.
3. Two pictures a second apart while something moves. Feet, hands, wheels and shadows
   show mistakes that a single picture hides.

Ask these questions about each picture:

- Is it clear within a second what this is and what can be done?
- Would it be recognised as this App, and not as any 3D demo?
- Is a placeholder left: a box as a figure, a plain grey ground, an empty horizon?
- Does everything stand on something, and do light and shadow agree?
- Can text be read over the brightest part?

Repair the worst fault, look again, and repeat. Three rounds on one view improve an App
more than another feature.

## Measure the speed

Play the busiest moment in an App test with `webgl: "card"` and read `measureFrames`.
Aim for 60 frames a second there and on a laptop, and a steady 30 or
more on a phone of middle age, which only a real phone shows. The lab browser says
nothing about speed.

Play for some minutes as well. Memory that keeps growing in
`renderer.info.memory` means that something is made and never disposed.

# Controls, cameras and game feel

## Design the play around one action

- Write the loop in one sentence: a person does this, the world answers so, and that
  gives a reason to do it again. Build that first, without menus.
- Teach by the first situation instead of a page of text: a safe place, one thing to
  do, a visible result.
- Add one new idea at a time, alone first and then together with the earlier ones.
- Give real choices. Two ways that are both good at different moments beat one that
  is always best.
- Change the pace. After a hard moment comes a calm one.
- Let an ending teach something, and let people try again in under two seconds.

Points, lives, levels and timers are tools. Use them where this game needs them.

## Keep the rules apart from the picture

Put the rules in plain modules without three.js: state, a `step(state, input, h)`
function and a seeded random. The scene only reads the state. Such rules run in a
test, on a server for play together, and in a browser without graphics.

```ts
// src/game/time.ts
/** Runs game rules at a steady rate, whatever the screen's frame rate. */
export class FixedStep {
  private left = 0;
  constructor(
    readonly h = 1 / 60,
    private readonly maxSteps = 5,
  ) {}
  /** Returns how far (0 to 1) the picture is between the last two steps. */
  advance(dt: number, step: (h: number) => void): number {
    this.left += Math.min(dt, 0.1); // a hidden tab must not replay its absence
    let n = 0;
    for (; this.left >= this.h && n < this.maxSteps; n++) {
      step(this.h);
      this.left -= this.h;
    }
    if (n === this.maxSteps) this.left = 0;
    return this.left / this.h;
  }
}

/** The same seed gives the same level on every machine. */
export function seededRandom(seed: number) {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6d2b79f5) >>> 0;
    let t = Math.imul(a ^ (a >>> 15), a | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

Run them from a loop that does not need the canvas:

```ts
// src/game/useLoop.ts
import { useEffect, useRef } from "react";

/** Calls `frame` once per screen frame, with or without a 3D canvas. */
export function useLoop(frame: (dt: number) => void, running: boolean) {
  const latest = useRef(frame);
  useEffect(() => {
    latest.current = frame;
  });
  useEffect(() => {
    if (!running) return;
    let id = 0;
    let before = performance.now();
    const tick = (now: number) => {
      latest.current(Math.max(0, now - before) / 1000);
      before = now;
      id = requestAnimationFrame(tick);
    };
    id = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(id);
  }, [running]);
}
```

In the frame: `input.poll()`, then `clock.advance(dt, (h) => step(state, input, h))`.
Movement trembles on fast screens unless it is drawn between the last two steps. Copy
the position to `previous` at the start of each step, and draw at
`drawn.lerpVectors(previous, position, blend)`, where `blend` is the number that
`advance` returns.

`pressed` stays true for the whole frame. When one frame runs several steps, use the
press in the first step only.

Pause when `document.hidden` is true. Keep texts of the display in HTML and update
them only when the value changes.

## Read keys, touch and gamepads

```ts
// src/game/Input.ts
/** Name actions after what this App lets people do. */
export type Keys<A extends string> = Record<A, readonly string[]>;

export class Input<A extends string> {
  private down = new Set<string>();
  private virtual = new Set<A>();
  private tapped = new Set<A>();
  private before = new Set<A>();
  private now = new Set<A>();
  readonly look = { x: 0, y: 0 };

  constructor(
    private keys: Keys<A>,
    private padButtons: Partial<Record<A, number>> = {},
  ) {}

  listen(surface: HTMLElement) {
    const stop = new AbortController();
    const on = { signal: stop.signal };
    const actionOf = (code: string) =>
      (Object.keys(this.keys) as A[]).find((a) => this.keys[a].includes(code));
    window.addEventListener(
      "keydown",
      (e) => {
        const typing = (e.target as HTMLElement).closest?.(
          "input, textarea, select, button, a, [contenteditable]",
        );
        const action = actionOf(e.code);
        if (!action || typing) return;
        e.preventDefault(); // Space and arrows must not scroll the page
        if (!e.repeat) this.tapped.add(action);
        this.down.add(e.code);
      },
      on,
    );
    window.addEventListener("keyup", (e) => this.down.delete(e.code), on);
    window.addEventListener("blur", () => this.clear(), on);
    surface.addEventListener(
      "pointermove",
      (e) => {
        if (document.pointerLockElement !== surface && e.buttons === 0) return;
        this.look.x += e.movementX;
        this.look.y += e.movementY;
      },
      on,
    );
    return () => stop.abort();
  }

  /** For touch controls drawn by the App. */
  set(action: A, held: boolean) {
    if (held) this.tapped.add(action);
    this.virtual[held ? "add" : "delete"](action);
  }

  clear() {
    this.down.clear();
    this.virtual.clear();
    this.tapped.clear();
  }

  /** Call once per frame, before the game rules. */
  poll() {
    [this.before, this.now] = [this.now, this.before];
    this.now.clear();
    const pad = navigator.getGamepads().find((p) => p?.connected);
    for (const a of Object.keys(this.keys) as A[]) {
      const button = this.padButtons[a];
      const padHeld = button !== undefined && pad?.buttons[button]?.pressed;
      const keyHeld = this.keys[a].some((code) => this.down.has(code));
      // `tapped` keeps a press that began and ended between two frames.
      if (padHeld || keyHeld || this.virtual.has(a) || this.tapped.has(a))
        this.now.add(a);
    }
    this.tapped.clear();
  }

  held(a: A) {
    return this.now.has(a);
  }
  pressed(a: A) {
    return this.now.has(a) && !this.before.has(a);
  }
  /** Mouse or finger movement since the last call. */
  takeLook() {
    const { x, y } = this.look;
    this.look.x = this.look.y = 0;
    return { x, y };
  }
}
```

- Name the actions after this game, as in `new Input({ dive: ["Space"] })`. Call
  `listen(element)` once, and the function it returns when the scene closes.
- `e.code` names the place of a key, so the controls also fit other keyboards. Show
  people the letter on their own keyboard where the browser can tell.
- Touch: draw controls that fit the action, large enough for a thumb (48 pixels or
  more) and away from the edges, and call `set(action, held)`. Often a direct gesture
  is better than a drawn stick: drag the thing itself, or tap where to go.
- For mouse look, request pointer lock on a click, and always show how to leave.
- Say which control does what at the moment it is needed, for the device in use.

The left stick of a gamepad, with a dead zone that is the same in all directions:

```ts
// src/game/stick.ts
/** Left stick with a round dead zone. */
export function stick(deadZone = 0.15) {
  const pad = navigator.getGamepads().find((p) => p?.connected);
  const x = pad?.axes[0] ?? 0;
  const y = pad?.axes[1] ?? 0;
  const length = Math.hypot(x, y);
  if (length < deadZone) return { x: 0, y: 0 };
  const scale = Math.min((length - deadZone) / (1 - deadZone), 1) / length;
  return { x: x * scale, y: y * scale };
}
```

## Make movement feel good

These are starting points to adjust by playing:

- Reach full speed in 0.05 to 0.15 seconds and stop a little faster. Ice, ships and
  giants may take longer, because that is their character.
- Fall faster than you rise: 1.5 to 2 times the gravity on the way down. Let go of
  the key early for a lower jump. Derive the speed from height and time:
  `gravity = 2 * height / time²` and `speed = gravity * time`.
- Allow a jump for about 0.1 seconds after leaving an edge, and remember a press
  about 0.1 seconds before landing.
- Move relative to the camera, and turn a figure towards its movement quickly but not
  at once.
- Answer every input in the same frame, at least with a small movement or a sound.

Real gravity of 9.8 looks slow when the figure or the jump is larger than life.

## Make hits and events felt

Combine several small signs at the same moment: a pause of 0.03 to 0.08 seconds, a
push, a flash on the thing that was hit, particles in the direction of the blow, a
sound, and a short shake of the camera. Scale them with the importance of the event.
When everything shakes, nothing is important.

Shake by rotating the camera a little with smooth noise that fades quickly. Leave it
out under `prefers-reduced-motion`.

## Move the camera

This camera follows a target, can be turned, and comes closer when a wall is behind it:

```ts
// src/scene/FollowCamera.ts
import {
  MathUtils,
  Raycaster,
  Vector3,
  type Camera,
  type Object3D,
} from "three";

const wanted = new Vector3();
const focus = new Vector3();
const away = new Vector3();
const ray = new Raycaster();

/** A camera that orbits a moving target and never ends up behind a wall. */
export class FollowCamera {
  yaw = 0;
  pitch = 0.35;
  private seen: Vector3 | null = null;
  private room: number;

  constructor(
    public distance: number,
    public height: number,
    /** Higher follows faster. */
    public stiffness = 10,
  ) {
    this.room = distance;
  }

  turn(dx: number, dy: number, sensitivity = 0.0025) {
    this.yaw -= dx * sensitivity;
    this.pitch = MathUtils.clamp(this.pitch + dy * sensitivity, -0.3, 1.3);
  }

  update(camera: Camera, target: Vector3, walls: Object3D[], dt: number) {
    focus.copy(target);
    focus.y += this.height;
    this.seen ??= focus.clone();
    this.seen.lerp(focus, 1 - Math.exp(-this.stiffness * dt));

    away.setFromSphericalCoords(1, Math.PI / 2 - this.pitch, this.yaw);
    ray.set(this.seen, away);
    ray.far = this.distance;
    const hit = ray.intersectObjects(walls, true)[0];
    const free = hit ? Math.max(hit.distance - 0.3, 0.5) : this.distance;
    // Come in at once, go back out slowly.
    this.room =
      free < this.room ? free : MathUtils.damp(this.room, free, 3, dt);
    camera.position.copy(
      wanted.copy(this.seen).addScaledVector(away, this.room),
    );
    camera.lookAt(this.seen);
  }
}
```

- At `yaw = 0` the camera stands on the positive z side and looks towards negative z.
  To stand behind a figure that faces positive z and is turned by `rotation.y`, set
  `yaw` to `rotation.y + Math.PI`.
- Call `update` after the movement, with the drawn position and not the position of
  the last step. Pass only the walls, or simple shapes that stand for them.
- Show more of what lies ahead than of what lies behind, and widen the view a little
  with speed.
- From the side or above, follow only when the figure leaves a zone in the middle.
- Keep the horizon level. Rolling and sudden turns make people ill.
- Viewers and editors: `OrbitControls` from `three/addons`, with limits on distance
  and angle so that nobody ends up inside or under the object.

## Choose the physics

- **Your own rules** suit most games: move, test against boxes, spheres or a height,
  and push out along the shortest way. They are small, exact and easy to tune.
- **`three/addons/math/Octree.js` with `Capsule.js`** suits walking through a level
  that is a model.
- **`@react-three/rapier`** suits things that stack, roll, hang or break. Use its
  character controller for figures instead of a free body, or they slide and tip.

Fast things pass through thin walls in one step. Test the whole path, with a ray or a
swept sphere, and not only the end.

Decide once which way is forward and which way is up for angles, write it down, and
use the same value for the picture and the rules. A barrel that points down while the
shot goes up comes from two conventions.

## Make opponents fair and interesting

- Show an attack before it lands: 0.3 seconds or more with a clear pose and a sound.
- Each kind asks for a different answer. More health is not a new kind.
- Let them notice, search, give up and disagree. A short delay before reacting
  (0.2 to 0.4 seconds) makes them seem to think.
- In a group, let one or two attack while the others move into place.
- Keep them off the spot where a person appears, and out of view when they arrive.

## Design the screens for this game

- Open in the mood of the game. Its world, sound and type should be there from the
  first second.
- Show only what somebody needs now, near where they look. Show states in the world
  where that works: a crack, a limp, a light.
- Use type and shapes that belong to the subject, not a default card in the middle.
- Offer pause, sound and, where it matters, picture quality and control settings.
  Remember them.
- Keep the picture visible behind the screens, and give text enough contrast against
  the brightest frame.

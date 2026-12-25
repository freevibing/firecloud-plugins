---
name: "three-d-apps-and-games"
description: "Polished, fast 3D apps and games with three.js and React Three Fiber: the dependency set that builds, a scene kit, game loop, input, shell screens, the Arcade card contract, multiplayer notes and tests."
---

# 3D Apps and Games

Use this skill for anything drawn with WebGL: games, model viewers,
configurators, editors, generative scenes. It is the distilled recipe behind
the Firecloud Arcade templates (arcade-starter, neon-drift, arena-blaster,
void-squadron, tumble-physics, rally-point) and tools (voxel-forge,
character-foundry). Follow the sections in order. Every code block is meant to
be copied as is and then extended; the rules after each block are the ones
that were learned by getting them wrong.

Also load `cloudflare-platform-data-storage` for scores or saves (D1),
`cloudflare-platform-realtime` for rooms, `assets-and-media` for model,
texture or audio files, and `testing-playwright` before writing tests.

For cinematic lighting, believable motion, materials or rendering defects,
look for `firecloud-3d-graphics` in the available skills. If it is absent and
you can search for more skills, search by effect, then read only the relevant
recipe and example from the returned version. Continue here when unavailable.

## 1. The dependency set that builds

Use exactly these runtime dependencies. They install and bundle inside the
platform's build window; on the wire they cost about 500 KB gzip.

```json
{
  "dependencies": {
    "react": "~19.2.0",
    "react-dom": "~19.2.0",
    "three": "^0.186.0",
    "@react-three/fiber": "^9.7.0",
    "zustand": "^5.0.15"
  },
  "devDependencies": {
    "@types/react": "~19.2.0",
    "@types/react-dom": "~19.2.0",
    "@types/three": "^0.186.0",
    "@cloudflare/workers-types": "^5.20260902.1",
    "@playwright/test": "^1.55.0",
    "typescript": "^5.9.0"
  }
}
```

- Do NOT add `@react-three/drei`, `@react-three/postprocessing`,
  `postprocessing`, `maath` or `leva`. Together they pull in about 60 extra
  packages and push the dependency install past the build window every time.
  Everything you need from them ships inside `three` under `three/addons/*`:
  - lighting: `three/addons/environments/RoomEnvironment.js`
  - post-processing: `three/addons/postprocessing/{EffectComposer,RenderPass,UnrealBloomPass,ShaderPass,OutputPass}.js`
  - geometry: `three/addons/utils/BufferGeometryUtils.js` (`mergeGeometries`),
    `three/addons/math/SimplexNoise.js`
  - files: `three/addons/loaders/GLTFLoader.js`,
    `three/addons/exporters/GLTFExporter.js`
  - tools only: `three/addons/controls/OrbitControls.js` (games use the follow
    camera from §4 instead)
- Physics: `@react-three/rapier` on its own is fine, but it inlines about 1 MB
  of WASM into the client bundle. Keep the loading screen and declare
  `{ "build": { "timeoutSeconds": 900 } }` in `firecloud.json`. Arcade games
  rarely need it: boxes, spheres and a kinematic body (§4) cover platformers,
  racers, shooters and pucks.
- `tsconfig.json`: `"target": "ES2024"`, `"lib": ["ES2024", "DOM", "DOM.Iterable"]`,
  `"moduleResolution": "Bundler"`, `"jsx": "react-jsx"`, `"strict": true`,
  `"skipLibCheck": true`, `"types": ["@cloudflare/workers-types"]`,
  `"include": ["src/**/*", "tests/**/*"]`. Add `src/types/modules.d.ts` with
  `declare module "*.css";`.
- `public/index.html` stays a shell: `<div id="root"></div>`,
  `<script type="module" src="/client.js"></script>`, a viewport meta with
  `width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no`
  and a `theme-color` meta. All UI is TSX under `src/`.

## 2. File layout

```
src/client.tsx             theme bootstrap + window.__firecloudSetTheme, mounts <App/>
src/App.tsx                <GameShell scene={<GameCanvas><World/></GameCanvas>} … />
src/game.config.ts         the card: title, tagline, genre, controls, accent, scoring
src/scene/GameCanvas.tsx   Canvas defaults + SceneBoundary + SceneReady + AdaptiveDpr
src/scene/Env.tsx          RoomEnvironment image-based lighting
src/scene/Effects.tsx      bloom + multiplicative vignette + tone-mapped output
src/scene/Sky.tsx          gradient dome, stars or sun; its horizon is the fog colour
src/scene/useFollowCamera.ts
src/game/store.ts          zustand: phase machine, run stats, settings
src/game/loop.ts           FixedStep + seededRandom
src/game/physics.ts        AABB, spheres, KinematicBody, damp helpers
src/game/World.tsx         the actual game: the only file a copy has to replace
src/input/input.ts         InputManager (keyboard + gamepad + touch)
src/audio/audio.ts         WebAudio synth sfx + the fallback loop (no files)
src/audio/soundtrack.ts    plays the generated tracks by phase (§10.1)
src/arcade/*               bridge.ts AdSurface.tsx offline.ts Harness.tsx (§10)
src/shell/*.tsx            LoadingScreen MainMenu Hud PauseOverlay GameOver
                           SettingsPanel TouchControls ThemeToggle Leaderboard
src/lib/theme.ts           applyTheme / initialTheme / useTheme
src/shared/arcade.ts       GameCard + score types shared by client and server
src/server.ts              default fetch → src/server/routes.ts
src/server/{routes,scores,events,http,env,sw}.ts
migrations/0001_scores.sql (+ 0001_scores.down.sql)
public/index.html  public/thumbnail.svg  public/favicon.svg
public/music/*.mp3         the generated tracks, attached at build time (§10.1)
tests/api.spec.ts  tests/shell.spec.ts  tests/gameplay.spec.ts
tests/bridge.spec.ts  tests/music.spec.ts  tests/music-exclusive.spec.ts
```

Keep the scene mounted through every phase: the menu floats over the live
world. That one decision does more for "this looks finished" than any effect.

## 3. Scene kit (copy as is)

### GameCanvas

```tsx
import { Canvas, type CanvasProps } from "@react-three/fiber";
import { SceneBoundary } from "./SceneBoundary";
import { SceneReady } from "./SceneReady";
import { AdaptiveDpr } from "./AdaptiveDpr";

export function GameCanvas({ children, ...props }: CanvasProps) {
  return (
    <SceneBoundary>
      <Canvas
        shadows
        dpr={[0.75, 2]}
        gl={{
          antialias: false,
          powerPreference: "high-performance",
          stencil: false,
        }}
        camera={{ position: [0, 4, 9], fov: 50, near: 0.1, far: 600 }}
        {...props}
      >
        {children}
        <SceneReady />
        <AdaptiveDpr />
      </Canvas>
    </SceneBoundary>
  );
}
```

`SceneBoundary` is a class error boundary: `componentDidCatch` calls
`useGame.getState().markSceneError(message)` and it renders
`<div data-testid="scene-unsupported" />` instead of the canvas. The shell
then shows the menu anyway, so the app stays usable and testable without a
GPU. Wrap the canvas in a `position: fixed; inset: 0` element: a canvas inside
a zero-height flex child renders nothing at all.

### Env: image-based lighting for free

```tsx
import { useEffect } from "react";
import { useThree } from "@react-three/fiber";
import { PMREMGenerator } from "three";
import { RoomEnvironment } from "three/addons/environments/RoomEnvironment.js";

export function Env({ intensity = 0.6 }: { intensity?: number }) {
  const gl = useThree((s) => s.gl);
  const scene = useThree((s) => s.scene);
  useEffect(() => {
    const pmrem = new PMREMGenerator(gl);
    const env = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
    scene.environment = env;
    return () => {
      scene.environment = null;
      env.dispose();
      pmrem.dispose();
    };
  }, [gl, scene]);
  useEffect(() => {
    scene.environmentIntensity = intensity;
  }, [scene, intensity]);
  return null;
}
```

### Effects: bloom + vignette + tone mapping, from three/addons only

```tsx
import { useEffect, useMemo } from "react";
import { useFrame, useThree } from "@react-three/fiber";
import { Vector2 } from "three";
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { OutputPass } from "three/addons/postprocessing/OutputPass.js";
import { useGame } from "../game/store";

// three's stock VignetteShader mixes towards grey and turns dark scenes into
// haze. This one only ever darkens the edges.
const VignetteMultiply = {
  uniforms: {
    tDiffuse: { value: null },
    darkness: { value: 0.6 },
    offset: { value: 1.0 },
  },
  vertexShader: `varying vec2 vUv;
void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
  fragmentShader: `uniform sampler2D tDiffuse; uniform float darkness; uniform float offset;
varying vec2 vUv;
void main() {
  vec4 t = texture2D(tDiffuse, vUv);
  vec2 uv = (vUv - 0.5) * 2.0;
  float d = dot(uv, uv) * 0.5 * offset;
  gl_FragColor = vec4(t.rgb * (1.0 - darkness * smoothstep(0.2, 1.15, d)), t.a);
}`,
};

export function Effects({
  bloom = 0.8,
  threshold = 0.85,
  radius = 0.5,
  vignette = 0.6,
}) {
  const gl = useThree((s) => s.gl);
  const scene = useThree((s) => s.scene);
  const camera = useThree((s) => s.camera);
  const size = useThree((s) => s.size);
  const dpr = useThree((s) => s.viewport.dpr);
  const active = useGame((s) => s.settings.quality) !== "low";

  const rig = useMemo(() => {
    const composer = new EffectComposer(gl);
    composer.addPass(new RenderPass(scene, camera));
    const bloomPass = new UnrealBloomPass(
      new Vector2(1, 1),
      bloom,
      radius,
      threshold,
    );
    const vignettePass = new ShaderPass(VignetteMultiply);
    composer.addPass(bloomPass);
    composer.addPass(vignettePass);
    composer.addPass(new OutputPass());
    return { composer, bloomPass, vignettePass };
  }, [gl, scene, camera]); // eslint-disable-line react-hooks/exhaustive-deps

  useEffect(() => {
    rig.bloomPass.strength = bloom;
    rig.bloomPass.threshold = threshold;
    rig.bloomPass.radius = radius;
    rig.bloomPass.enabled = bloom > 0;
    rig.vignettePass.uniforms.darkness.value = vignette;
    rig.vignettePass.enabled = vignette > 0;
  }, [rig, bloom, threshold, radius, vignette]);
  useEffect(() => {
    rig.composer.setPixelRatio(dpr);
    rig.composer.setSize(size.width, size.height);
  }, [rig, size, dpr]);
  useEffect(() => () => rig.composer.dispose(), [rig]);

  // Priority 1 takes rendering over from fiber; "low" quality renders plainly.
  useFrame(
    () => (active ? rig.composer.render() : gl.render(scene, camera)),
    1,
  );
  return null;
}
```

### AdaptiveDpr and SceneReady

```tsx
const CAP = { low: 1, medium: 1.5, high: 2 } as const;

export function AdaptiveDpr() {
  const setDpr = useThree((s) => s.setDpr);
  const quality = useGame((s) => s.settings.quality);
  const current = useRef(1);
  const slow = useRef(0);
  const fast = useRef(0);
  const cap = () => Math.min(CAP[quality], window.devicePixelRatio || 1);

  useEffect(() => {
    current.current = cap();
    setDpr(current.current);
  }, [quality, setDpr]); // eslint-disable-line react-hooks/exhaustive-deps

  useFrame((_, dt) => {
    if (dt > 0.024) {
      slow.current += 1;
      fast.current = 0;
    } else if (dt < 0.013) {
      fast.current += 1;
      slow.current = 0;
    }
    if (slow.current > 45 && current.current > 0.75) {
      current.current = Math.max(0.75, current.current - 0.25);
      setDpr(current.current);
      slow.current = 0;
    } else if (fast.current > 300 && current.current < cap()) {
      current.current = Math.min(cap(), current.current + 0.25);
      setDpr(current.current);
      fast.current = 0;
    }
  });
  return null;
}

export function SceneReady() {
  const done = useRef(false);
  useFrame(() => {
    if (done.current) return;
    done.current = true;
    useGame.getState().markSceneReady();
  });
  return null;
}
```

## 4. Game loop, store, physics

```ts
// src/game/loop.ts
export class FixedStep {
  private acc = 0;
  constructor(
    public readonly h = 1 / 60,
    private readonly maxSteps = 5,
  ) {}
  /** Runs `simulate` at a fixed rate; returns the interpolation alpha. */
  step(dt: number, simulate: (h: number) => void): number {
    this.acc += Math.min(dt, 0.1); // a hidden tab must not replay seconds of gameplay
    let n = 0;
    while (this.acc >= this.h && n < this.maxSteps) {
      simulate(this.h);
      this.acc -= this.h;
      n += 1;
    }
    if (n === this.maxSteps) this.acc = 0;
    return this.acc / this.h;
  }
}

/** mulberry32: a seeded generator so a level is the same on every machine. */
export function seededRandom(seed: number): () => number {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6d2b79f5) >>> 0;
    let t = a;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

```ts
// src/game/store.ts (zustand)
export type Phase = "loading" | "menu" | "playing" | "paused" | "gameover";
export type Quality = "low" | "medium" | "high";
interface GameState {
  phase: Phase;
  sceneReady: boolean;
  sceneError: string | null;
  run: {
    score: number;
    best: number;
    lives: number;
    level: number;
    elapsedMs: number;
    counters: Record<string, number>;
  };
  settings: {
    sound: boolean;
    music: boolean;
    quality: Quality;
    touch: boolean;
  };
  runId: string; // fresh per run; the score API requires it
  markSceneReady(): void;
  markSceneError(m: string): void;
  start(): void;
  pause(): void;
  resume(): void;
  end(): void;
  backToMenu(): void;
  addScore(d: number): void;
  setLives(n: number): void;
  setLevel(n: number): void;
  updateSettings(p: Partial<GameState["settings"]>): void;
}
export const useGame = create<GameState>()((set, get) => ({/* … */}));
/** Non-React access for code inside useFrame. */
export const game = {
  get: () => useGame.getState(),
  isPlaying: () => useGame.getState().phase === "playing",
};
```

`markSceneReady` moves `loading` to `menu`; `start` resets `run` and `runId`;
`end` persists `best` in localStorage; `settings` default `quality: "high"`
and `touch: matchMedia("(pointer: coarse)").matches`, persisted too.

The frame, in `World.tsx`:

```tsx
useFrame((_, dt) => {
  input.beginFrame();
  const g = game.get(); // never useGame(selector) for per-frame values
  if (g.phase === "playing") {
    stepper.current.step(dt, (h) => simulate(h)); // gameplay at a fixed h
    animate(dt); // damping, particles, camera: frame-rate dependent is fine here
  }
  input.endFrame();
});
```

- Gameplay math (movement, collisions, spawns, scoring) only inside the fixed
  step; cosmetic motion with `dt`.
- No allocations in the loop: `const tmp = new Vector3()` at module scope and
  reuse it; `Object3D` dummies for instance matrices; `Color` scratch objects.
- `InstancedMesh` writes end with `instanceMatrix.needsUpdate = true` (and
  `instanceColor.needsUpdate` when colours change). Hide an unused slot with a
  zero-scale matrix instead of resizing the mesh.
- Physics helpers to write once: `aabb(center, size)`, `aabbIntersects`,
  `spheresIntersect`, `sphereIntersectsAabb`, a `KinematicBody` (position,
  velocity, `grounded`, gravity, resolved axis by axis against static boxes),
  `damp = MathUtils.damp` and a `dampAngle` that takes the shortest arc.
- Follow camera: `useFollowCamera(targetRef, { offset, lookAt, lambda })`
  damps position and look target every frame; add a little look-ahead in the
  movement direction and a clamp on pitch. Convention: forward is −z, so
  `move.y = +1` (W) becomes `velocity.z = -speed`.

## 5. Input

One `InputManager` singleton (`input`) that game code reads every frame; no
component subscribes to DOM events itself.

```ts
export type Action = "jump" | "fire" | "boost" | "pause" | "interact" | "menu";
export interface InputState {
  move: { x: number; y: number }; // WASD / arrows / left stick / touch stick, x right+, y forward+
  look: { x: number; y: number }; // right stick / pointer-locked mouse delta
  buttons: Record<
    Action,
    { held: boolean; pressed: boolean; released: boolean }
  >;
  pointer: { x: number; y: number; ndcX: number; ndcY: number; down: boolean };
  device: "keyboard" | "gamepad" | "touch";
}
```

- Keyboard by physical `e.code` (`KeyW`, `Space`), never `e.key`; ignore
  `e.repeat`; ignore events whose target is an `INPUT`/`TEXTAREA`; call
  `preventDefault` on `Space` and the arrows so the page never scrolls; clear
  every key on `blur`.
- Gamepad is polled in `beginFrame` (`navigator.getGamepads()`), dead zone
  0.15, d-pad folded into `move`, standard mapping: 0 jump, 2 fire, 1 boost,
  9 pause.
- Touch: an on-screen stick (`setTouchStick(x, y, active)`) and buttons
  (`setTouchButton(action, down)`), rendered only when `settings.touch`.
  `pointerdown` on `button, a, input, .touch` must not count as an aim/fire
  pointer.
- `beginFrame` computes `pressed`/`released` from the previous frame's `held`
  plus a queue of presses that happened between frames; `endFrame` clears
  `pressed`/`released`. `pointer.ndcX/Y` are ready for `raycaster.setFromCamera`.

## 6. Shell screens

Phases map to screens; the world stays behind all of them.

- Loading: title, genre eyebrow, a progress bar, "Warming up the GPU…". If no
  first frame arrives within 12 s, go to the menu anyway (the shell sets a
  timer). The stage element carries `data-testid="scene-booting" | "scene-ready" | "scene-unsupported"`.
- Menu: big title, tagline, a `Play` button (`<button>Play</button>`, the
  first focusable element), `Settings`, `Leaderboard`, a controls legend with
  `<kbd>` keys, the theme toggle, best score. Enter also starts.
- HUD: score with `data-testid="hud-score"`, lives/level/timer as the game
  needs, a `Pause` button, toasts. Small, semi-transparent, never covering the
  centre.
- Pause: `Escape` or `P` toggles; the overlay says "Paused" and offers
  `Resume`, `Settings`, `Quit to menu`. Also pause on `visibilitychange` to
  hidden.
- Game over: final score, best, a name field (1–24 chars, remembered) and
  `Save score`, then the leaderboard with the new entry highlighted;
  `Play again` and `Menu`.
- Settings: graphics quality `Low / Medium / High` as `aria-pressed` buttons
  inside a `<fieldset>` labelled "Graphics quality", sound and music toggles,
  touch controls toggle. Persist in localStorage.
- Theme: `applyTheme(theme)` sets `document.documentElement.dataset.theme`,
  `style.colorScheme` and the `theme-color` meta, then dispatches a window
  event that `useTheme()` listens to so the scene can swap palettes.
  `client.tsx` exposes `window.__firecloudSetTheme = (t) => applyTheme(t, true)`
  and applies `initialTheme()` (saved value, else `prefers-color-scheme`).
- CSS: one `styles.css` with custom properties per theme, `.stage { position: fixed; inset: 0 }`,
  overlays with `backdrop-filter`, a 44 px minimum touch target, `env(safe-area-inset-*)`
  padding, and a `stagger` fade-in for menu items. No UI library is needed.

## 7. Visual rules that make a low-poly scene look finished

1. Two palettes, one per theme, each with: background, fog (the same colour as
   the background or the sky horizon), one accent from `game.config.ts`, and
   two or three material tones. Dark is a deep tinted navy or charcoal, never
   pure black; light is bright but not white. Rebuild materials from
   `useTheme()` and test both.
2. Colours: `new Color().setHSL(h, s, l, SRGBColorSpace)` and
   `setRGB(r, g, b, SRGBColorSpace)`. Without the colour-space argument those
   values are linear and the result looks washed out. Hex strings are sRGB
   already.
3. Lighting recipe: `<Env intensity={0.6} />`, one directional key light with
   shadows (`shadow-mapSize={[2048, 2048]}`, a tight orthographic frustum
   around the play area, `shadow-bias={-0.0005}`), a hemisphere fill with sky
   and ground colours from the palette. Anything that should glow gets an
   `emissive` colour with `emissiveIntensity` 1–3 and lets bloom do the rest.
4. Bloom per theme. Dark: strength 0.6–0.9, threshold 0.8–0.9. Light: strength
   0.1–0.3 with threshold ≥ 0.95, or off. A bright sky or floor blooms the whole
   frame into haze; that was the first thing wrong in every light-theme
   screenshot. Vignette 0.5–0.7 dark, 0.2–0.4 light.
5. Geometry: `flatShading: true` low-poly with `MeshStandardMaterial`
   (roughness 0.6–0.9, metalness 0–0.2); `mergeGeometries` for static clutter;
   `InstancedMesh` for anything repeated (tiles, trees, enemies, bullets,
   particles). Aim for a few hundred draw calls at most.
6. Sky: a large inverted sphere with a vertical gradient shader; stars and a
   moon in dark, a sun disc in light; `scene.fog = new Fog(horizonColour, near, far)`
   so distant geometry dissolves into the sky instead of popping.
7. Motion: ease everything with `damp`, never jump. Camera follows with damping
   and look-ahead. Add juice: squash on landing, hit flash (swap emissive for a
   few frames), camera shake ≤ 0.15 units that decays, particle bursts from a
   pooled `InstancedMesh`, an FOV kick on boost.
8. Readability: the player is the highest-contrast object; enemies and pickups
   have distinct silhouettes and colours; the ground has a subtle grid or noise
   so speed is visible; obstacles cast shadows.
9. Look at it. After each preview, open both themes' screenshots and fix what
   is wrong before adding features: washed-out light theme, invisible player,
   hazy vignette, sky seam, popping fog, and a menu card hiding the best part of
   the scene were each caught only by looking.

## 8. Performance

- `AdaptiveDpr` handles resolution; `settings.quality = "low"` bypasses the
  composer. Cap shadow maps at 2048 and cast shadows from one light only.
- Headless and virtual machines rasterise on the CPU (SwiftShader, llvmpipe):
  read `WEBGL_debug_renderer_info` once and, when it matches
  `/swiftshader|llvmpipe|software/i`, skip `Env` and shadow maps, unmount
  `Effects` and drop DPR to 0.5 after the first input. Tests and previews stay
  responsive and screenshots still show the full look for the first seconds.
- Read store state with `useGame.getState()` inside the loop; subscribe from
  React only to values that change a few times per second (score, lives).
- Dispose what you create outside JSX: geometries, materials, textures,
  render targets, composers, PMREM. JSX-declared objects are disposed by fiber.
- Audio: synthesise sfx with WebAudio oscillators and noise buffers (jump,
  coin, hit, boost, land, ui); unlock the context on the first pointer or key
  event. Music is generated for the game (§10.1); the synthesised loop is only
  the fallback while no track exists. No audio dependency.
- Bundle: keep game code under about 50 KB; import addons by file, never
  through a barrel.

## 9. Server, game card, thumbnail

```ts
// src/server/routes.ts (Worker side; the client is a static SPA)
if (path === "/api/health")
  return json({
    ok: true,
    app: GAME.slug,
    version: GAME.version,
    music: musicFiles(GAME).length,
  });
if (path === "/api/game-card")
  return json(
    { ...GAME, url: url.origin },
    { headers: { "access-control-allow-origin": "*" } },
  );
if (path === "/api/scores" && request.method === "GET") {
  const limit = Number(url.searchParams.get("limit") ?? 10);
  return json({ scores: await listScores(env, limit) });
}
if (path === "/api/scores" && request.method === "POST") {
  /* validate, insert, emit event, 201 */
}
if (path.startsWith("/_firecloud/mcp-tools/") && request.method === "POST") {
  /* get_game_card, list_scores */
}
```

The card (`src/game.config.ts`, type `GameCard` in `src/shared/arcade.ts`) is
what directories such as the Firecloud Arcade hub read to list a game:

```ts
export const GAME: GameCard = {
  arcade: 1,
  slug: "my-game",
  title: "My Game",
  tagline: "One sentence hook.",
  description: "Two sentences for the detail page.",
  genre: "Platformer",
  tags: ["3d", "singleplayer"],
  engine: "react-three-fiber",
  template: "arcade-starter",
  kind: "game",
  players: "1",
  controls: [
    { input: "WASD / Arrows / Left stick", action: "Move" },
    { input: "Space / A", action: "Jump" },
  ],
  accent: "#e0742a",
  scoring: { kind: "score", order: "desc", unit: "points" },
  thumbnail: "/thumbnail.svg",
  version: "1.0.0",
};
```

- Scores: D1 table `scores(id, name, value, meta_json, run_id UNIQUE, created_at)`
  via `migrations/0001_scores.sql`; validate name (1–24 chars), a finite
  `value ≥ 0` and a UUID `runId`; answer 400 for bad input, 409 for a repeated
  `runId`, 201 with `{ entry, rank }`. Emit an app event
  (`arcade.score.submitted`) after the insert with `ctx.waitUntil`.
- `firecloud.json`: `assets.not_found_handling: "single-page-application"`,
  `assets.run_worker_first: ["/api/*", "/_firecloud/mcp-tools/*"]`, bindings
  `{ "type": "d1", "name": "DB", "migrations": ["migrations"] }` and
  `{ "type": "app_events", "name": "APP_EVENTS" }`, `appEvents` for the score
  event, and `mcpServer` tools `get_game_card` and `list_scores` backed by the
  `/_firecloud/mcp-tools/*` routes so agents can read the game without HTML.
  A template also sets `firecloudTemplate.title/description`.
- `public/thumbnail.svg` (640×360) is a designed cover, not a screenshot: a
  gradient background from the dark palette, a soft radial accent glow,
  simple clip-art of the play (the hero, the arena, the projectile's arc) and
  the title in a bold sans-serif. Make sure the art agrees with the game (a
  cannon pointing the wrong way on the cover was reported as a bug).
- Registration with the Firecloud Arcade hub (https://games.firecloud.app):
  `POST /api/register` with `{ "url": "https://<app>.firecloud.app" }`, or with
  the card inline as `{ "url", "card" }` when the hub cannot fetch it.

## 10. Arcade bridge, sponsor surfaces, offline play

Games listed on the Firecloud Arcade hub run inside a frame on the hub. The
`arcade-starter` kit ships the game side of that contract under
`src/arcade/` (`bridge.ts`, `AdSurface.tsx`, `offline.ts`, `Harness.tsx`);
copy it unchanged and wire the calls below. Outside the hub every call is a
no-op and the game keeps its own leaderboard.

```ts
// src/game.config.ts — the card tells the hub what the game can do
adSlots: [{ id: "sky-banner", ratio: 2, label: "Banner over the field" }],
offline: true, // ships a service worker (src/server/sw.ts, route /sw.js)
bridge: 1, // speaks bridge protocol 1 (src/arcade/bridge.ts)

// src/shell/GameShell.tsx — once, when the shell mounts; then every phase change
bridge.ready(GAME.adSlots ?? [], Boolean(GAME.offline));
useEffect(() => {
  if (phase !== "loading") bridge.phase(phase);
}, [phase]);

// src/shell/GameOver.tsx — once per run, with the run's fresh runId
if (useBridge.getState().connected)
  bridge.score(runId, run.score, { level: run.level });

// src/game/World.tsx — one surface per adSlots entry; the face is local +z
<AdSurface
  slot="sky-banner"
  size={[8, 4]}
  position={[0, 6, -20]}
  brightness={dark ? 1 : 0.8}
/>;
```

- Messages, game → hub: `arcade:ready` (version, slug, adSlots, offline),
  `arcade:score` (ticket, value, meta), `arcade:ad-view` (slot, campaignId,
  imageId), `arcade:phase`, `arcade:offline-ready`. Hub → game: `arcade:hello`
  (player, record, best, ads, ticket), `arcade:saved` (rank, record, xp,
  badges), `arcade:ads` (ads, or null to clear them). Read them through the
  `useBridge` store: the menu shows the record to beat and the player's best,
  the game-over card shows how the saved run ranked.
- `bridge.ready` repeats until the hub answers; `bridge.score` refuses a
  `runId` it already sent, so a re-render cannot post a run twice.
- Sponsor surfaces: `AdSurface` draws the hub's image (cropped like
  `object-fit: cover`) on a plane of `size` world units whose width ÷ height
  equals the slot's `ratio`. It works inside moving parent groups and reports
  one view per surface per run once the plane has been on screen for a second
  within `maxViewDistance` (default 120). Without a sponsor image, offline,
  and for pass holders it shows `fallback` art (default: a house panel in the
  game's accent). Put two or three surfaces where the camera really looks
  (stadium screens, roadside billboards, a banner beside the first island),
  never over the play area, and keep `brightness` under 1 in daylight scenes.
  Verify readable sponsor art from the actual gameplay camera on desktop and
  narrow screens, including camera motion or tilt. Move or turn the surfaces
  to fit the view without hiding hazards or controls. Count a view only while
  playing and the image is sufficiently large, front-facing and unobstructed
  on screen for the required interval; menus, overlays and offscreen objects
  are not impressions.
- Offline: `registerOffline()` in `src/client.tsx` installs the worker served
  by the `/sw.js` route. `src/server/sw.ts` holds the script as a string and
  `firecloud.json` lists `/sw.js` under `run_worker_first`, because the policy
  checker refuses authored JavaScript under `public/`. The worker caches the
  shell and the bundle on the first visit, answers `arcade:offline-ready`,
  and never caches sponsor images.
- Harness: `/_arcade/harness` (a React page reached through the SPA fallback)
  frames the game and plays the hub's part with a fake ad for every slot.
  `tests/bridge.spec.ts` opens it and checks that `arcade:ready` lists the
  slots, a run posts `arcade:score`, and every slot reports an
  `arcade:ad-view` during normal play. Inspect gameplay screenshots as well:
  an event alone does not prove the sponsor art is visible. Check that menus
  and pause do not produce views, then exercise the moving camera and check
  each placement without injecting bridge messages or changing game state.
- Self-promotion needs nothing in the game: on the hub, the maker's game page
  has "Promote this game", which paints a poster from the card and shows it on
  the other games' surfaces (never inside the game itself).

### 10.1 Game music

Every game ships its own generated music. Generating it is part of building
the game, like the thumbnail: do it before the first publish, not as a later
extra. Music is a metered service, so say what it costs before you spend.

Prefer `elevenlabs/music-v2` for music quality unless the maker explicitly
chooses another model or a cheaper option. Keep existing tracks when improving
a game unless replacing them is part of the maker's request.

```txt
loop     one instrumental play loop, 45–90 seconds
song     a calmer menu theme (45 seconds) + play track (90 seconds)
songs    menu (45 seconds) + play (90 seconds) + game-over (20 seconds)
```

- Quote the selected model's current price from `list_ai_models` before
  generating. ElevenLabs charges per output second: sum the requested track
  durations (including all output sections in a composition plan). MiniMax
  `music-2.6` charges a flat $0.15 per song regardless of duration; it is an
  optional budget alternative, not a duration-priced model. Verify catalogue
  prices and the current credit conversion; do not reuse a flat per-song
  ElevenLabs estimate. Firecloud currently charges 250 credits per provider
  dollar, so $0.15 is about 38 credits.
- Ask once for the music tier with its calculated credit estimate. When the
  brief already selects a tier/model (the Arcade studio asks the maker before
  building), honor it without asking again. For an unspecified model, favor
  ElevenLabs; for an unspecified tier, use one instrumental play loop.
- Generate with `list_ai_models` (`taskType: "music-generation"`) and
  `generate_ai_music` (`model`, `appHandle`, `input`). Each model has its own
  strict input schema (`invocation.inputSchema` in the listing; unknown keys
  are rejected): `minimax/music-2.6` takes `prompt`, `instrumental: true`,
  `outputFormat: "mp3"` and no duration; `elevenlabs/music-v2` takes
  `prompt`, `duration` in seconds, `instrumental: true`,
  `outputFormat: "mp3_44100_128"`. Write the prompt from the game: genre,
  mood, tempo, instruments, "steady energy, no intro, no outro, no fade so it
  loops cleanly, instrumental only". A menu track is calmer than the play
  track; a game-over track is short and does not loop.
- Store the result with the game, as a file such as `public/music/play.mp3`;
  `assets-and-media` says which tool copies a generated result. Never move audio bytes through chat or
  text-file tools. Names: `menu.mp3`, `play.mp3`, `gameover.mp3`.
- Declare the files on the card so the hub, the service worker and the tests
  know about them:

```ts
// src/game.config.ts
music: { menu: "/music/menu.mp3", play: "/music/play.mp3" },
```

- The kit plays them: `src/audio/soundtrack.ts` follows the phase (menu track
  on the menu, play track during a run, game-over track once), honours the
  music setting, retries after the first gesture when the browser refused
  autoplay, pauses in a hidden tab, stops the previous track before fading in
  the next, and falls back to the
  synthesised loop (`GameShell` `music` prop) when a file is missing. The
  service worker keeps a copy of each track from its first play (the page
  warms the listed files when idle) and answers the browser's range requests
  from that copy, so the music works offline too. `/api/health` reports
  `music: <count>` (`musicFiles` from `src/shared/arcade.ts`, §9).
- `tests/music.spec.ts` checks that the soundtrack follows the phase, that the
  setting silences it, and that every listed file is served as `audio/*` and
  named in `/sw.js`. Keep it; it fails when a file was declared but never
  attached.
- Keep only one background player active, including the synthesised fallback;
  sound effects may overlap. Cancel obsolete fades and autoplay retries when
  changing tracks, muting, or hiding the page. A delayed `play()` promise must
  not restart a player after its track has been replaced.
- Keep `tests/music-exclusive.spec.ts` alongside the file checks. Observe every
  real audio player, including players the soundtrack no longer references,
  while driving menu, play, game over, retry, pause/resume, and quit through
  the actual controls. Check rapid transitions and mute; a phase label alone
  cannot prove that the old song stopped. Adapt the test to the game's real
  completion path and controls, without forcing its state.
- Do not put the composition prompt or the model output in tests (§12), and
  do not generate again for a small twist: reuse a track when the mood fits.

## 11. Multiplayer rooms

Load `cloudflare-platform-realtime` and its room starter first, then apply
these game-specific rules (rally-point):

- One Durable Object per room code; codes use letters without I, L and O.
  Hibernation-compatible WebSockets; the 20 Hz tick runs only while a socket
  is connected. Bots fill empty slots so a single player still has a game.
- The simulation lives in `src/shared/` and runs on both sides with the same
  `stepMotion(player, cmd, dt)`. The server is authoritative.
- Client: send `{ seq, x, y, dash }` every tick, apply it locally at once
  (prediction), keep unacknowledged commands, re-simulate them on each
  snapshot and hide the residual with a decaying visual offset. Other players
  are rendered 100 ms in the past, interpolated between snapshots.
- Renderers read a mutable per-slot record filled by the network layer; no
  React state on the hot path. Connect to `wss://${location.host}/ws/rooms/CODE`.

## 12. Tests

Organize authored tests around the features this game actually provides. Arcade
kit examples include `tests/api.spec.ts` (card, scores and input validation),
`tests/bridge.spec.ts` (declared bridge features on the harness),
`tests/shell.spec.ts` (available menus, settings and themes), and
`tests/gameplay.spec.ts` (intended interactions and observable core-loop outcomes).
For games with music, `tests/music.spec.ts` checks playback, mute and served
files; `tests/music-exclusive.spec.ts` observes all background players across
transitions the game supports. These are examples, not a required set of mechanics
or filenames for every game.

Define the game's intended interactions and core loop before writing its tests.
Assert the observable results that make those interactions work: a puzzle may
change its board, a strategy game may advance a turn, and a racer may move its
vehicle. Stationary games and games without shooting or a player character are
valid. There is no universal movement, projectile, score or damage requirement.
A timer or score changing alone is insufficient when the intended interaction
should change something else. Exercise completion, retry or the equivalent
transition where the game offers it, through normal controls rather than forced
state. For a rendered scene, inspect screenshots or read-only renderer observations
where needed; simulation state alone can change while the display stays frozen.
Music exclusivity and sponsor visibility checks apply when those features are
present and must use this game's actual audio players, camera and layout.

```ts
async function openMenu(page: Page) {
  await page.goto("/");
  await expect(page.getByRole("button", { name: /^play$/i })).toBeVisible({
    timeout: 30000,
  });
  await expect(
    page.getByTestId(/scene-(ready|booting|unsupported)/),
  ).toBeVisible();
}
```

- The test browser renders on a CPU at about one frame per second: wait up to
  30 s for the menu, switch quality to Low before playing, and assert visible
  outcomes (HUD text, overlays) rather than timing.
- Run the saved suite as `testing-playwright` says; an App's own assistant that
  builds child Apps uses `platform_run_child_app_tests`. Give the whole suite a `timeoutMs` budget up to
  720000 (12 minutes). Inspect the complete result, including `notRun` if the
  budget is reached; use `pattern` to select files when a suite exceeds it.
  For child tests, poll `platform_get_child_app_test_status` until terminal;
  queued/running is not a pass. Preserve the operation/idempotency key after a
  disconnect. An interrupted or unknown run may have spent credits: do not
  automatically repeat it. An unavailable or failing test remains visible and
  must not be reported as passed.
- The runner's `expect` is a subset of Playwright's: no `toBeEmpty`,
  `arrayContaining` or `toBeFocused` (use `expect.poll`); the `request`
  fixture hides response headers (fetch inside `page.evaluate` instead).
- The single-page fallback answers navigation requests only: a `fetch` of a
  client route such as the harness needs `accept: text/html` or it gets 404.
- The runner's `expect` takes no custom message: `expect(x, "why").toBe(y)`
  reports only the bare mismatch. When a status is not what you expected,
  `throw new Error(...)` carrying the response body instead, so the failure
  says what the server said.
- `test.setTimeout` does not exist in the runner. Give a slow request its own
  budget (`page.request.post(url, { data, timeout: 150_000 })`) and rely on
  the tool's `timeoutMs` for the whole file.
- Tests run against the workspace files as they are now, never against the
  last preview: push your edits first. The other way round, publishing
  refuses a preview older than the workspace, so preview again before
  publishing.
- Preview smoke screenshots are the visual check: look at light and dark.

## 13. Bugs seen more than once

- Sign conventions: decide once whether pitch up is `+rotation.x` or
  `-rotation.x`, write it as a comment, and feed the same value to the visible
  mesh and to the simulation. A barrel drawn pointing down while the shot flew
  up shipped once. Verify with a screenshot that the shot goes where the model
  points.
- Drag direction: dragging up aims up, exactly like the arrow keys; do not
  invert one input path and not the other.
- `e.key` instead of `e.code` breaks on non-QWERTY layouts and with Shift.
- A `useFrame` with priority > 0 disables fiber's own render; if nothing draws,
  that is why.
- `Color.setHSL` without `SRGBColorSpace` (§7.2) and the stock
  `VignetteShader` (§3) both make a scene look wrong in a way that is hard to
  name.
- Bloom tuned in dark mode and never checked in light mode.
- A hidden tab stops `requestAnimationFrame`; clamp `dt` (done in `FixedStep`)
  and pause on `visibilitychange`, or the player dies while away.
- HUD buttons under the canvas: overlays need `pointer-events: auto` on their
  own container and the stage `pointer-events: none` while a menu is open.
- Score posted without a fresh `runId`, so the second run is rejected with 409.
- Dependencies added "just for one helper" and the build timing out on
  install.
- three logs `THREE.Clock` and `PCFSoftShadowMap` deprecation warnings through
  fiber's canvas. They are warnings, not errors: tests collect `pageerror`
  only, never `console` warnings.

## 14. Ship checklist

- [ ] Only the §1 dependencies; the first build succeeded without a timeout.
- [ ] Menu over the live scene, HUD, pause, game over, settings, touch
      controls, theme toggle; `window.__firecloudSetTheme` works.
- [ ] Gameplay inspected in both themes at Low, Medium and High quality,
      including a narrow viewport: the player, hazards, play area and sponsor
      art stay readable. Bright skies or floors must not bloom into a veil;
      reduce bloom/exposure or disable bloom for daylight when needed.
- [ ] Declared input methods trigger this game's intended interactions; handled
      keys do not scroll the page during play.
- [ ] Fixed-step loop, no allocations per frame, adaptive DPR, Low quality path.
- [ ] `GET /api/game-card`, scores API with validation, D1 migration, app
      event, MCP tools, designed `thumbnail.svg` that matches the game.
- [ ] Card declares the features the game provides. When it has sponsor slots,
      each slot has an `AdSurface` visibly encountered from the gameplay camera on desktop and
      narrow screens; view events require actual visibility during play;
      `/sw.js` served by the Worker; `tests/bridge.spec.ts` green.
- [ ] When music is included, it matches the chosen tier, is attached under `public/music/`,
      listed in the card's `music`; `tests/music.spec.ts` and
      `tests/music-exclusive.spec.ts` green.
- [ ] The whole authored Playwright suite passes under the appropriate test
      tool with a sufficient `timeoutMs` budget.
- [ ] Published, then the published URL's `/api/game-card` and `/thumbnail.svg`
      checked from outside.

# Set up a 3D App and keep it fast

## Add the packages

Add these to the App's ordinary React setup. React, TypeScript and Worker types
stay as `references/dependencies.md` of `apps-and-websites` gives them.

```json
{
  "dependencies": {
    "three": "^0.186.0",
    "@react-three/fiber": "^9.7.0"
  },
  "devDependencies": {
    "@types/three": "^0.186.0"
  }
}
```

Keep the versions of an App that already works. New releases of three.js remove
and rename parts, so change the version only for a reason.

## Decide whether to add a helper library

three.js brings most of what a scene needs under `three/addons/`, including
loaders, controls, sky, effects and shape builders. Import each file by its own
path. Add a library when it saves real work:

| Library                       | Good for                                           | Adds to the download |
| ----------------------------- | -------------------------------------------------- | -------------------- |
| `@react-three/drei`           | Viewer controls, labels in the scene, soft shadows | about 30 KB and up   |
| `@react-three/postprocessing` | Effects, if the `three/addons` ones are not enough | about 125 KB         |
| `@react-three/rapier`         | Stacks, ragdolls, vehicles, things that tumble     | about 850 KB         |
| `zustand`                     | State shared by the scene and the HTML around it   | about 1 KB           |

three.js with fiber is about 300 KB by itself. All sizes are compressed.

All of them together build within the normal time limit, in about four minutes. Use
`@react-three/drei` 10, `@react-three/postprocessing` 3, `@react-three/rapier` 2 and
`zustand` 5 with these versions of three.js and fiber.

Some drei helpers fetch files from other servers while the App runs: `Environment`
with a `preset`, `Text` without its own `font`, and compressed models in `useGLTF`.
Put those files in the App and pass their paths.

## Put the scene on the page

`Stage` checks for graphics, fills the window and lowers the resolution when frames
get slow. Put the HTML of the App next to it, above the canvas.

```tsx
// src/scene/Stage.tsx
import { Component, useEffect, useRef, type ReactNode } from "react";
import { Canvas, useFrame, useThree } from "@react-three/fiber";

/** Ask first: creating the renderer without WebGL logs errors and throws. */
export const canDraw = () => {
  const context = document.createElement("canvas").getContext("webgl2");
  context?.getExtension("WEBGL_lose_context")?.loseContext();
  return context !== null;
};

class SceneBoundary extends Component<
  { fallback: ReactNode; children: ReactNode },
  { failed: boolean }
> {
  state = { failed: !canDraw() };
  static getDerivedStateFromError() {
    return { failed: true };
  }
  render() {
    return this.state.failed ? this.props.fallback : this.props.children;
  }
}

/** Lowers the resolution when frames are slow and raises it again slowly. */
function AdaptiveResolution({ min = 0.75, max = 2 }) {
  const setDpr = useThree((s) => s.setDpr);
  const state = useRef({ dpr: 0, slow: 0, fast: 0 });
  useEffect(() => {
    state.current.dpr = Math.min(max, window.devicePixelRatio || 1);
    setDpr(state.current.dpr);
  }, [max, setDpr]);
  useFrame((_, dt) => {
    const s = state.current;
    s.slow = dt > 0.024 ? s.slow + 1 : 0;
    s.fast = dt < 0.0175 ? s.fast + 1 : 0;
    const top = Math.min(max, window.devicePixelRatio || 1);
    let next = s.dpr;
    if (s.slow > 45) next = Math.max(min, s.dpr - 0.25);
    else if (s.fast > 600) next = Math.min(top, s.dpr + 0.25);
    else return;
    s.slow = s.fast = 0;
    if (next !== s.dpr) setDpr((s.dpr = next));
  });
  return null;
}

export function Stage(props: {
  fallback: ReactNode;
  camera: { position: [number, number, number]; fov: number };
  children: ReactNode;
}) {
  return (
    <div style={{ position: "fixed", inset: 0 }}>
      <SceneBoundary fallback={props.fallback}>
        <Canvas
          shadows="percentage"
          gl={{ antialias: false, powerPreference: "high-performance" }}
          camera={{ near: 0.1, far: 400, ...props.camera }}
        >
          {props.children}
          <AdaptiveResolution />
        </Canvas>
      </SceneBoundary>
    </div>
  );
}
```

- `fallback` is what people see without WebGL: a picture of the product, a list, or
  a sentence and a way on. Keep the rest of the App usable, and use `canDraw()` to
  leave out hints such as "Drag to turn" where there is nothing to turn.
- Check before mounting the canvas, as here. An error boundary alone still logs
  errors, and Firecloud's preview then reports a failed page.
- `camera` gives the first view. A camera looks at the origin until something else
  moves it, such as `OrbitControls` or `FollowCamera` in `references/play-and-feel.md`.
- The wrapper needs a real height. A canvas in a box without height draws nothing.
- Set `near` and `far` to the scene. A very small `near` with a very large `far`
  makes distant surfaces flicker.
- `dpr` belongs to `AdaptiveResolution` here, so do not also set it on the canvas.

## Load models and textures

Put files under `public/` as `assets-and-media` explains, and load them with
`GLTFLoader` and `TextureLoader` through fiber's `useLoader`, inside `<Suspense>`.
Show real progress for anything that takes more than a second.

- Use `.glb` for models. Keep a hero model under about 5 MB and a prop far below.
- Colour textures need `texture.colorSpace = SRGBColorSpace`. Roughness, normal and
  other data textures do not. The glTF loader sets this itself.
- A model that appears more than once is cloned. Use `SkeletonUtils.clone` from
  `three/addons/utils/SkeletonUtils.js` when it has bones.
- Use only models and textures the person owns or whose licence allows it, and keep
  the credit a licence asks for.

## Make a slow scene fast

Find the cause first. Halve the size of the window: if the speed jumps, the
graphics card is busy with pixels. If nothing changes, there are too many objects or
too much script.

- **Too many pixels.** Lower the resolution, switch off one effect at a time, and
  reduce large transparent surfaces that lie over each other.
- **Too many objects.** `renderer.info.render.calls` counts the draws in the last
  pass. Draw repeated things with `InstancedMesh`, and join fixed parts that share
  a material with `mergeGeometries`. Aim for a few hundred draws.
- **Too much script.** Create no objects inside the frame. Keep vectors, matrices
  and colours outside and reuse them. Never set React state every frame: change the
  object through a ref.
- **Shadows.** Let one light cast them, at 2048 or less, and only from things whose
  shadow is seen.
- **A viewer that rests.** Set `frameloop="demand"` and call `invalidate()` when
  something changes. A still product then costs nothing. Leave `AdaptiveResolution`
  out there: it takes every pause for a slow frame.

After writing matrices to an `InstancedMesh`, set `instanceMatrix.needsUpdate` and
call `computeBoundingSphere()`, or the group vanishes at the edge of the view.

fiber frees what you write in JSX. Call `dispose()` yourself on geometries,
materials, textures, render targets and passes that you made with `new`.

## Find out why nothing is drawn

- The wrapper has no height, or HTML lies over the canvas.
- The camera is inside an object, looks away, or the object is beyond `far`.
- A `useFrame` with a priority above 0 takes drawing over from fiber. Something must
  then draw the scene in that callback, as `Finish` in `references/look.md` does.
- A standard material without any light or environment is black.
- The model is a hundred times too large or small. Measure it with `Box3`.

fiber prints a warning that `THREE.Clock` is deprecated. It is harmless.

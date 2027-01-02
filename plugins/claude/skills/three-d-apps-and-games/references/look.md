# Make the picture good

## Light first

Light decides more than detail does. Plain shapes in good light look finished, and
detailed models in flat light do not.

1. Choose one main light and where it stands. Light from the side or from behind
   shows form. Light from the camera flattens everything.
2. Fill the shadows from the surroundings with an environment map. Without one,
   metal is black and every other material looks like plastic.
3. Add a small light only for a reason: a lamp that is seen, or an edge that has to
   stand out from the background.
4. Set the exposure last, for the whole picture.

Avoid a strong `ambientLight`. It lifts every shadow by the same amount, and the
picture turns grey.

## Light a scene outdoors

Here one sun makes the sky, the light, the shadows and the reflections, so they
always agree. `SunLight` fits its shadows to the camera by itself, near and far.

```tsx
// src/scene/Daylight.tsx
import { useEffect } from "react";
import { useThree } from "@react-three/fiber";
import { Color, FogExp2, PMREMGenerator, Scene, Vector3 } from "three";
import { SunLight } from "three/addons/lights/SunLight.js";
import { Sky } from "three/addons/objects/Sky.js";

interface DaylightProps {
  /** Degrees above the horizon, and compass direction. */
  elevation: number;
  azimuth: number;
  sunColor: string;
  sunIntensity: number;
  hazeColor: string;
  hazeDensity: number;
  /** The physical sky is far brighter than 1, so daylight needs about 0.3-0.6. */
  exposure: number;
}

/** One sun drives the sky, the key light, its shadows and all reflections. */
export function Daylight(p: DaylightProps) {
  const gl = useThree((s) => s.gl);
  const scene = useThree((s) => s.scene);
  useEffect(() => {
    const toSun = new Vector3().setFromSphericalCoords(
      1,
      ((90 - p.elevation) * Math.PI) / 180,
      (p.azimuth * Math.PI) / 180,
    );
    const sky = new Sky();
    sky.scale.setScalar(300); // stay inside the camera's far distance
    sky.material.uniforms.sunPosition.value.copy(toSun);

    const sun = new SunLight(p.sunColor, p.sunIntensity);
    sun.position.copy(toSun); // it shines from here towards the origin
    sun.castShadow = true;
    sun.shadow.mapSize.set(2048, 2048);
    sun.shadow.camera.far = 80; // how far from the camera shadows are drawn
    sun.shadow.normalBias = 0.03;

    // Light the scene with its own sky, without the sun disc.
    const pmrem = new PMREMGenerator(gl);
    const skyOnly = new Scene();
    sky.material.uniforms.showSunDisc.value = 0;
    skyOnly.add(sky);
    const environment = pmrem.fromScene(skyOnly, 0, 0.1, 1000);
    sky.material.uniforms.showSunDisc.value = 1;

    scene.add(sky, sun);
    scene.environment = environment.texture;
    scene.fog = new FogExp2(new Color(p.hazeColor), p.hazeDensity);
    gl.toneMappingExposure = p.exposure;
    return () => {
      gl.toneMappingExposure = 1;
      scene.remove(sky, sun);
      scene.environment = null;
      scene.fog = null;
      sky.geometry.dispose();
      sky.material.dispose();
      sun.dispose();
      environment.dispose();
      pmrem.dispose();
    };
  }, [
    gl,
    scene,
    p.elevation,
    p.azimuth,
    p.sunColor,
    p.sunIntensity,
    p.hazeColor,
    p.hazeDensity,
    p.exposure,
  ]);
  return null;
}
```

- The sky is much brighter than white paper, so daylight needs a low `exposure`. An
  exposure of 1 gives a white sky and pale colours. Exposure works through the tone
  mapping, which fiber switches on for you.
- Take `hazeColor` from the sky just above the horizon as it appears on the screen.
  Otherwise the edge of the ground shows as a line.
- A low sun gives long shadows and warm colour. A high sun is hard and plain.
- For night, dusk in a style of your own or a painted sky, draw the sky on a large
  sphere and light the scene from that in the same way.

## Light a product or a small stage

This gives soft studio reflections, one main light whose shadow fits the subject, and
a floor that shows only the shadow. The page background can then be one plain colour.

```tsx
// src/scene/StudioLight.tsx
import { useEffect } from "react";
import { useThree } from "@react-three/fiber";
import { PMREMGenerator } from "three";
import { RoomEnvironment } from "three/addons/environments/RoomEnvironment.js";

/** For a subject at the origin whose largest measure is `size`. */
export function StudioLight(props: {
  size: number;
  mainLight: number;
  reflections: number;
  shadow: number;
}) {
  const { size, reflections } = props;
  const gl = useThree((s) => s.gl);
  const scene = useThree((s) => s.scene);
  useEffect(() => {
    const pmrem = new PMREMGenerator(gl);
    const room = new RoomEnvironment();
    const environment = pmrem.fromScene(room, 0.04);
    scene.environment = environment.texture;
    return () => {
      scene.environment = null;
      environment.dispose();
      room.dispose();
      pmrem.dispose();
    };
  }, [gl, scene]);
  useEffect(() => {
    scene.environmentIntensity = reflections;
  }, [scene, reflections]);
  return (
    <>
      <directionalLight
        position={[-size * 1.5, size * 2.5, size]}
        intensity={props.mainLight}
        castShadow
        shadow-mapSize={[2048, 2048]}
        shadow-normalBias={0.004 * size}
        shadow-radius={6}
      >
        <orthographicCamera
          attach="shadow-camera"
          args={[-size * 2, size * 2, size * 2, -size * 2, 0.1, size * 8]}
        />
      </directionalLight>
      {/* Shows only the shadow, so the background runs on without an edge. */}
      <mesh rotation-x={-Math.PI / 2} receiveShadow>
        <planeGeometry args={[size * 20, size * 20]} />
        <shadowMaterial opacity={props.shadow} />
      </mesh>
    </>
  );
}
```

- Set the background with `<color attach="background" args={["#..."]} />`. The tone
  mapping changes it a little, so compare it with the colours of the page.
- The reflections describe the surface. For metal and gloss, build a small scene with
  large bright panels where a photographer would put them, and use that instead of
  `RoomEnvironment`.
- Shadows with stripes need a larger `normalBias`. A light gap under the subject
  needs a smaller one.
- A lamp that is on lights its own shade. Give the shade an `emissive` colour as well
  as the light inside, and `side: DoubleSide`, so that it also casts a whole shadow.
- Turned objects such as lamps, vases and wheels come from `LatheGeometry`. Use 64
  steps or more, and 20 or more points along the profile, or the outline shows corners.

A room is lit the same way, with the light coming in where a window or lamp is seen.

## Choose materials that differ

People recognise a material by how it reflects, more than by its colour.

| Material         | `metalness` | `roughness` | Also                                        |
| ---------------- | ----------- | ----------- | ------------------------------------------- |
| Painted wall     | 0           | 0.8 to 1    |                                             |
| Wood, leather    | 0           | 0.5 to 0.8  | A little variation in roughness             |
| Skin, wax, fruit | 0           | 0.45 to 0.6 | `MeshPhysicalMaterial` with a soft `sheen`  |
| Car paint        | 0           | 0.4         | `clearcoat` 1                               |
| Brushed metal    | 1           | 0.3 to 0.5  | A normal map with fine lines                |
| Glass            | 0           | 0 to 0.1    | `transmission` 1 with a `thickness`; costly |
| Water            | 0           | 0.05        | Moving normals; colour comes from the depth |

- Use metalness 0 or 1. Values between them suit dirt and worn edges.
- Nothing real is pure black or fully saturated. Keep colours between about 5% and
  90% brightness, and the light can work.
- Break up large even surfaces with noise in colour and roughness, or with texture.
- Round the edges that come near the camera, with `RoundedBoxGeometry` from
  `three/addons/geometries/RoundedBoxGeometry.js`. An edge without any roundness
  never catches the light, and looks computed.
- Hex colours are converted for you. `setHSL` and `setRGB` need `SRGBColorSpace` as
  their last argument to match a colour picker.

## Compose the view

- Give the eye one place to go: the strongest contrast of light, colour or size.
- Use three depths. Something near and dark, the subject, something far and pale.
- Keep the subject readable as a silhouette. Fill it with black in your mind: you
  should still know what it is.
- Limit the palette to a few colours, and keep one for what matters most, such as
  the thing a person can touch.
- Show size with something known: a door, a step, a person, a tree.
- Put plants, stones and houses in groups with gaps between them, in different sizes
  and turns. Even spacing looks computed.
- Water and ground need something to see: shallow and deep places, small waves, paths,
  stones, tufts. One even colour up to the horizon looks empty.
- A narrow field of view (25 to 40) suits products and portraits. A wide one (60 to 75) gives speed and space.

## Finish the picture

Dark contact where things meet does the most for realism. Glow is a spice.

```tsx
// src/scene/Finish.tsx
import { useEffect, useMemo } from "react";
import { useFrame, useThree } from "@react-three/fiber";
import { HalfFloatType, Vector2, WebGLRenderTarget } from "three";
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { GTAOPass } from "three/addons/postprocessing/GTAOPass.js";
import { OutputPass } from "three/addons/postprocessing/OutputPass.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";

interface FinishProps {
  /** Size in world units of the corners that should darken. */
  contactRadius: number;
  /** 0 turns the glow off. */
  glow: number;
  /** Only colours brighter than this glow. Keep it above the sky. */
  glowAbove: number;
}

export function Finish({ contactRadius, glow, glowAbove }: FinishProps) {
  const { gl, scene, camera, size } = useThree();
  const dpr = useThree((s) => s.viewport.dpr);
  const rig = useMemo(() => {
    const target = new WebGLRenderTarget(1, 1, {
      type: HalfFloatType,
      samples: 4, // smooth edges; the canvas's own antialias does not reach here
    });
    const composer = new EffectComposer(gl, target);
    const contact = new GTAOPass(scene, camera);
    const bloom = new UnrealBloomPass(new Vector2(1, 1), 0, 0.5, 1);
    composer.addPass(new RenderPass(scene, camera));
    composer.addPass(contact);
    composer.addPass(bloom);
    composer.addPass(new OutputPass()); // last: tone mapping and sRGB
    return { composer, contact, bloom };
  }, [gl, scene, camera]);

  useEffect(() => {
    rig.contact.updateGtaoMaterial({ radius: contactRadius });
    rig.bloom.strength = glow;
    rig.bloom.threshold = glowAbove;
    rig.bloom.enabled = glow > 0;
  }, [rig, contactRadius, glow, glowAbove]);
  useEffect(() => {
    rig.composer.setPixelRatio(dpr);
    rig.composer.setSize(size.width, size.height);
  }, [rig, size, dpr]);
  useEffect(
    () => () => {
      for (const pass of rig.composer.passes) pass.dispose();
      rig.composer.dispose();
    },
    [rig],
  );
  // Priority 1 takes drawing over from fiber.
  useFrame(() => rig.composer.render(), 1);
  return null;
}
```

- `OutputPass` comes last. Without it the picture is dark and has wrong colours.
- Glow needs a colour brighter than `glowAbove`, where 1 is a white wall in full light.
  Start with 1.5 indoors and about 4 under the physical sky, which would glow
  otherwise. Give a lamp an `emissiveIntensity` above that value.
- Check glow and exposure on the brightest view, not only on the dark one.
- fiber sets ACES tone mapping, which is strong in contrast and shifts bright colours.
  `AgXToneMapping` is softer. `NeutralToneMapping` keeps product colours true. Set
  one with `toneMapping` in the `gl` settings of the canvas in `Stage`.
- Add depth of field, grain, vignette or colour grading only when the style asks for
  it. Each costs speed, and they soon look alike.

## Repair a picture that looks wrong

| What you see                  | Usual cause                                            |
| ----------------------------- | ------------------------------------------------------ |
| Flat and grey                 | Too much ambient light, or the light is at the camera  |
| Washed out, white haze        | Exposure too high, or the sky is above `glowAbove`     |
| Metal is black                | There is no environment map                            |
| Everything looks like plastic | One roughness everywhere, and no environment map       |
| Things float                  | No contact shadow, or the shadow's `bias` is too large |
| Dark stripes on lit surfaces  | `normalBias` is too small                              |
| Shadow stops at a line        | The shadow camera is too small or too short            |
| Far surfaces flicker          | `near` is too small, or two surfaces lie in one place  |
| A hard line at the horizon    | Haze and sky have different colours there              |
| Stairs on every edge          | The composer's render target has no `samples`          |

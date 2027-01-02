# Make characters and creatures

A character is what people remember, so it gets its own design. Decide who it is,
then its outline, then how it moves. Detail on the surface comes last.

## Choose how to make the body

- **The person has a model**, or agrees to one being bought or made: load the `.glb`
  and play its clips with `AnimationMixer`. Blend between clips over 0.15 to 0.3
  seconds.
- **Build it in code**: smooth bodies from rings, as below. This suits creatures,
  robots, stylised people and anything unusual, and the design stays your own.
- **Have one generated** when `list_ai_models` with `taskType=text-to-3d` lists a model:
  a character or animal of your own design, with a skeleton and named motions, from a
  description or a picture. It costs credits, so always tell the person the model
  and the credits from `price_plan`, and wait for their yes.
  `cloudflare-platform-ai-service` has the steps in `references/models-3d.md`.
- **Flat figures** in a flat or paper-like style: shapes or pictures on planes.

Ready-made character packs make different games look the same. Use one only when the
person asks for it.

## Design the outline

- Write one sentence about who this is and what it wants. Every choice follows.
- Exaggerate one proportion: long arms, a heavy chest, a tiny head, a huge tail.
  Average proportions make a dummy.
- Draw it as a black shape. It should be recognisable at the size it has in play,
  and different from every other character in the App.
- Give friend and foe different shapes, not only different colours.
- Lean the body. A curve from foot to head and a shifted weight look alive, and a
  symmetrical stance looks like a toy.
- Make the surface one body. Parts stuck together with visible gaps, or spheres at
  the joints, look like a puppet, unless it is one.

## Build a smooth body from rings

List a few cross-sections along the body. The function runs one skin through them and
rounds both ends. The line may bend: an animal can go from the tail through the body,
the neck and the head in one piece, and a wing or a horn can go sideways.

```ts
// src/scene/loftBody.ts
import { CatmullRomCurve3, Vector3 } from "three";
import { LoftGeometry } from "three/addons/geometries/LoftGeometry.js";

/** A cross-section: its centre, half its width (left to right), half its depth. */
export interface Ring {
  at: [x: number, y: number, z: number];
  width: number;
  depth: number;
}

const ROUND = [0.25, 0.5, 0.75, 1].map((k) => (k * Math.PI) / 2);

/** One smooth skin along the centres of the rings, with rounded ends. */
export function loftBody(rings: Ring[], around = 24, between = 6) {
  const path = new CatmullRomCurve3(rings.map((r) => new Vector3(...r.at)));
  const size = new CatmullRomCurve3(
    rings.map((r) => new Vector3(r.width, r.depth, 0)),
  );
  const side = new Vector3(1, 0, 0);
  const sections: Vector3[][] = [];
  const add = (t: number, angle: number) => {
    const along = path.getTangent(t);
    if (!sections.length && Math.abs(along.x) > 0.9) side.set(0, 0, -1);
    side.addScaledVector(along, -side.dot(along)).normalize();
    const front = new Vector3().crossVectors(side, along);
    const half = size.getPoint(t);
    const end = (t === 0 ? -0.5 : 0.5) * Math.min(half.x, half.y);
    const centre = path
      .getPoint(t)
      .addScaledVector(along, end * Math.sin(angle));
    const w = Math.max(half.x * Math.cos(angle), 0.0005);
    const d = Math.max(half.y * Math.cos(angle), 0.0005);
    sections.push(
      Array.from({ length: around }, (_, j) => {
        const a = (j / around) * Math.PI * 2;
        return centre
          .clone()
          .addScaledVector(side, Math.sin(a) * w)
          .addScaledVector(front, Math.cos(a) * d);
      }),
    );
  };
  const steps = (rings.length - 1) * between;
  for (const angle of ROUND.toReversed()) add(0, angle);
  for (let i = 0; i <= steps; i++) add(i / steps, 0);
  for (const angle of ROUND) add(1, angle);
  return new LoftGeometry(sections, { capStart: true, capEnd: true });
}
```

- Work in metres, with feet at `y = 0` and the face towards positive z. Five to ten
  rings describe a torso or a whole bird.
- Put rings where the outline turns: hip, waist, ribs, shoulder, neck. Move their
  centres forward and back for a belly, a chest or a bent spine.
- `width` goes from left to right. `depth` goes across that and across the line: front
  to back in something upright, top to bottom in something that lies flat.
- Rings that shrink to almost nothing make a point, for a beak, a tail or a claw.
- A part that moves by itself, such as a head that turns, is its own piece. Let it
  start inside the body, so that no gap opens.

## Bend arms and legs

Decide where the hand or foot is, and compute the elbow or knee from that. Feet then
stay on the ground and hands on what they hold.

```ts
// src/scene/solveTwoBones.ts
import { Vector3 } from "three";

const dir = new Vector3();
const bend = new Vector3();

/**
 * Finds the knee or elbow. `pole` is the direction the joint points to.
 * Writes the joint into `joint`, and moves `end` closer if it is out of reach.
 */
export function solveTwoBones(
  start: Vector3,
  end: Vector3,
  upper: number,
  lower: number,
  pole: Vector3,
  joint: Vector3,
) {
  dir.subVectors(end, start);
  const reach = Math.min(
    Math.max(dir.length(), Math.abs(upper - lower) + 1e-4),
    (upper + lower) * 0.999,
  );
  dir.normalize();
  end.copy(start).addScaledVector(dir, reach);
  const along = (upper ** 2 - lower ** 2 + reach ** 2) / (2 * reach);
  const out = Math.sqrt(Math.max(upper ** 2 - along ** 2, 0));
  bend.copy(pole).addScaledVector(dir, -pole.dot(dir)).normalize();
  joint.copy(start).addScaledVector(dir, along).addScaledVector(bend, out);
}
```

`makeLimb` puts one skin over those two bones, so the joint bends without a gap:

```ts
// src/scene/makeLimb.ts
import {
  Bone,
  Float32BufferAttribute,
  MathUtils,
  Skeleton,
  SkinnedMesh,
  Uint16BufferAttribute,
  Vector3,
  type Material,
} from "three";
import { loftBody, type Ring } from "./loftBody";
import { solveTwoBones } from "./solveTwoBones";

const DOWN = new Vector3(0, -1, 0);

/**
 * An arm or leg in one piece. Rings run from the hand or foot (y = -length)
 * up to the shoulder or hip (y = 0). Add `mesh` to the body.
 */
export function makeLimb(
  rings: Ring[],
  upper: number,
  lower: number,
  material: Material,
) {
  const geometry = loftBody(rings);
  const y = geometry.getAttribute("position");
  const index: number[] = [];
  const weight: number[] = [];
  const soft = Math.min(upper, lower) * 0.25; // how far the joint's bend spreads
  for (let i = 0; i < y.count; i++) {
    const bent =
      1 - MathUtils.smoothstep(y.getY(i), -upper - soft, -upper + soft);
    index.push(0, 1, 0, 0);
    weight.push(1 - bent, bent, 0, 0);
  }
  geometry.setAttribute("skinIndex", new Uint16BufferAttribute(index, 4));
  geometry.setAttribute("skinWeight", new Float32BufferAttribute(weight, 4));

  const [top, middle, tip] = [new Bone(), new Bone(), new Bone()];
  middle.position.y = -upper;
  tip.position.y = -lower;
  top.add(middle.add(tip));
  const mesh = new SkinnedMesh(geometry, material);
  mesh.add(top);
  mesh.bind(new Skeleton([top, middle, tip]));
  mesh.castShadow = mesh.receiveShadow = true;
  mesh.frustumCulled = false; // its bounds do not follow the bones

  const joint = new Vector3();
  const reached = new Vector3();
  const along = new Vector3();
  /** All three in the space of the mesh's parent. */
  function pose(start: Vector3, end: Vector3, pole: Vector3) {
    reached.copy(end);
    solveTwoBones(start, reached, upper, lower, pole, joint);
    mesh.position.copy(start);
    top.quaternion.setFromUnitVectors(
      DOWN,
      along.subVectors(joint, start).normalize(),
    );
    along.subVectors(reached, joint).normalize();
    along.applyQuaternion(top.quaternion.clone().invert());
    middle.quaternion.setFromUnitVectors(DOWN, along);
  }
  return { mesh, tip, pose };
}
```

- Add `limb.mesh` to the body and call `limb.pose(hip, foot, pole)` each frame. All
  three are in the space of the body.
- `pole` is the side the joint points to. With the face towards positive z that is
  `(0, 0, 1)` for knees and `(0, 0, -1)` for elbows. The joint that is seen in the
  leg of a bird, a cat or a horse is the heel, and it points backward.
- List the rings from the foot at `y = -(upper + lower)` up to the hip at `y = 0`, with
  one at the joint.
- Attach a hand, a shoe or a tool to `limb.tip`.
- Keep the hip lower than the full length of the leg, so the knee is always a little
  bent. A straight leg snaps.

## Make a walk that does not slide

- A foot on the ground keeps its place **in the world** while the body moves over it.
  Convert that place into the body's space each frame.
- When the foot is too far behind, lift it and swing it to a point ahead of the hip:
  the speed times half the time it will stay on the ground.
- One foot swings at a time when walking. In a run there is a moment without any.
- Lower the body slightly when both feet are on the ground, move the hip over the
  standing leg, and turn the shoulders against the hips.
- Put the foot at the height of the ground under it, found with a ray downwards.
- Drive the steps by the distance covered, never by the clock.

## Make it look alive

- **Before, during, after.** Every strong action has a short movement the other way
  first, and settles a little too far before it rests.
- **Parts follow late.** Head, tail, ears, cloth and antennae trail behind the body.
  A damped spring for each is enough.
- **The eyes go first.** Look, then turn the head, then the body. People look at the
  eyes, so give them a direction and let them blink now and then.
- **Nobody is still.** Breathing, a shift of weight, a glance. Start each of several
  figures at another moment.
- **It reacts.** A hit, a noise or a near miss shows in the body at once.

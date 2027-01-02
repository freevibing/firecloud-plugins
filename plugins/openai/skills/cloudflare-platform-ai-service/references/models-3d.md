# 3D objects, characters and animals

Make a 3D model from a description or a picture while the App runs. The result is one
web-ready `.glb` file. Read `references/media.md` for errors and private results, and use
the AI skill's binding and auth helper.

To make a model while you build the App, use `generate_ai_3d` instead. Always ask the
person first, whichever model is used, and also before `add_ai_3d_motions`:

1. Get the credits from `price_plan`.
2. Say what you will make, with which model and for how many credits. When a cheaper
   model is listed, name it and its credits too.
3. Wait for their yes. An earlier wish such as "add a dog" is not a yes to paying.
4. Order, poll `get_ai_generation_job`, and save the file with the model's result id.

Ask again for every further order, also for a new try at a model they did not like.

## Find what can be made

`GET /v1/models?task=text-to-3d` lists the models that run now. Hide the feature when
the list is empty. Each entry has `model3d`:

- `kinds`: `object`, `character` (stands on two legs) and `animal` (on four legs).
- `motions`: the motion names each kind can have. Show only these.
- `maxMotions`, `fromPicture` and `addMotions`.
- `details`: how fine the model can be. Not every model has `high`.
- `separateParts`: whether a door or a wheel can move on its own. When it is false, an
  object is one solid piece: order the door by itself and turn it in the App.

Leave `model` out of a request and the standard model is used. To let people choose,
for example a cheaper one, show `name`, `description` and the quoted credits of
each listed entry, and send the chosen `id` as `model`. Take the choices from the list
every time. Never write a model's name into the App, so that a better one can take over.

## Show the price, then order

Ask `POST /v1/quotes` with `{ steps: [{ kind: "model3d", request: order }] }`. In the
answer, `steps[0].credits` counts eighths of a credit, so show
`Math.round(credits / 8)` credits. `steps[0].refused.error` says what to correct.

Order after the person agrees. Credits are held when the order starts, charged when the
model is saved, and released if it fails.

```ts
const order = {
  kind: "character", // or "object" or "animal"
  prompt: "A lighthouse keeper in a yellow raincoat, friendly, painted wood",
  motions: ["idle", "walk", "wave"], // left out for an object
  heightMeters: 1.7, // without it the size is only a guess
  detail: "standard", // "light" for many on screen, "high" for a close-up
  idempotencyKey: orderId, // 8 to 128 letters, digits, dots, hyphens, underscores, colons
};
const response = await env.AI_PROXY.fetch(
  "https://ai.internal/v1/3d/generate",
  {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": "application/json",
    }),
    body: JSON.stringify(order),
  },
);
const { job } = await response.json(); // 202
```

- To start from a picture, send `image: { url }` with an owned `/v1/results/<id>` or a
  `data:image` base64 URL: a PNG or JPEG of at most 8 MB. Web addresses are refused, so
  read such a picture first and send its bytes. Show the whole subject alone on a plain
  background, and a character with its arms away from its body.
- Save the order and its `idempotencyKey` in the App's database before sending. The same
  key with the same order returns the same job and never pays twice. A new key is a new
  purchase.

## Wait without an open page

The order continues when the page is closed and while the App is updated. It takes some
minutes. Save `job.id`, and read `GET /v1/jobs/<id>` about every 15 seconds while
someone is looking, and again when they return.

- `succeeded`: `job.result.id` is the file, and `job.model3d` describes the model:
  `size` in meters (`width`, `height`, `depth`), `triangles`, `hasSkeleton`, `byteSize`
  and `motions` with `name` and `seconds`.
- `failed`: the credits are released. Say so, and offer to try again as a new order.

Serve the file through the App's own route from `/v1/results/<id>` with the person's
actor headers. Copy it to the App's storage when other people need to see it.

## Add motions later

`POST /v1/3d/motions` with `{ source, motions, idempotencyKey }`, where `source` is the
result id of a finished character or animal. The answer is a job whose new file has the
old motions and the new ones. The earlier file stays. Price it with the quote kind
`model3dMotions`.

## Put the model in a scene

```ts
const { scene, animations } = await new GLTFLoader().loadAsync(url);
scene.traverse((part) => {
  if (part instanceof Mesh) part.castShadow = true;
  // A moving body leaves the box it was measured in and would vanish.
  if (part instanceof SkinnedMesh) part.frustumCulled = false;
});
const mixer = new AnimationMixer(scene);
const walk = mixer.clipAction(AnimationClip.findByName(animations, "walk"));
walk.play(); // and mixer.update(deltaSeconds) in every frame
```

- Look clips up by the names in `job.model3d.motions`. Blend over 0.15 to 0.3 seconds.
- A walk or run may carry the body forward and jump back when it repeats. When the App
  moves the character itself, take the forward travel out of the position track of the
  hip or root bone and keep its up and down.
- Use `clone` from `three/addons/utils/SkeletonUtils.js` for several of one character. An
  ordinary clone shares one skeleton.
- Bone names differ between models. Search for a bone such as the head without regard to
  case or prefix, and carry on when it is missing.

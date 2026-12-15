# From a working App to a finished film

Use `app-presentation-video` for an overview and `app-instructional-video` for a
step-by-step task. An ordinary film is made by filling in the ready film
described here: you plan the scenes and their spoken lines, record the App, and
hand both to `render_video` as `film`. You write no film code for it. Use the
managed operations directly, without asking an embedded agent to do the work or
adding export routes to the App.

For ads, vertical cuts, press kits and revisions, follow `app-campaign.md`
instead of the standard questions and individual speech clips below. Use
the recording instructions here for the App itself. For every film include
`delivery` beside `film` on render_video, with a title, suggested launch copy
and any timed captions as described there. Reuse a settled goal or approved
plan from this conversation. Ask again if scope or cost changes. For approval,
use the `videoPlan` card in `app-campaign.md` and include three visual beats,
the full read and the destination. Keep the decline choice last.

## A focused card for a phone ad

Record a stationary card in a portrait viewport with detail on and the
pointer off. Wait for the item by its exact name. Make the first focus the
entire card, including its label and the place where the result will appear.
Tap a locator inside it. Check the confirmed state on that same item. Use a
short hold before the tap and let the result settle.

Use the ready film recipe in `app-campaign.md`. Put `spot: true` and `accent`
inside `film`. Give the scene `clip: take.url`, `timeline: take.timeline.url`,
`feature: true` and the approved headline as `label`. Do not hand-code a
translation or crop in custom TSX. For exact lengths record a little extra,
check the cut point and budget an `edit_video` trim. A recording overrides
the scene's `seconds`. Verify frames before and after the tap at phone size.
Keep class names, dates and other specifics identical in the launch copy.

## The whole route

Inside `execute` the platform operations are globals named
`mcp.platform_<tool>`: call them as written, without searching for them. Their
answers arrive parsed. One `execute` call lasts five minutes at most, so a long
wait spans several calls: read the same operation or job again and never start
it a second time. The sections after this one hold the detail for each step.

1. **Ask the kind.** When the person has not said it, ask “Which kind of
   video?” with the choices “Presentation”, “How-to video”, “Social ad” and “Not now”,
   before any other work. Nothing is priced yet, so the question stays short.
   Write this question and the next, and every choice, in the language the
   person writes in: the words here give their meaning. Keep the choice that
   declines last.
2. **Plan and price.** Plan the shortest film of that kind that shows the App
   well, as a few scenes. Open on a concrete need. Read the lines aloud in
   your head. Use one breath per thought, speak numbers as people say them,
   and put the name of the control near the press. Keep the same speaker,
   language and register from the first line to the last. Use a quiet
   instrumental without vocals if music fits. A scene is one thing the App does, with one or two
   short spoken lines about exactly that: the line is heard while its scene
   shows it. Write every word of the film in the language the person writes
   in, and name that language in the plan: each line is then spoken by a voice
   native to it. Write the plan once, as below, then quote every part in one
   call:

   ```js
   const plan = {
     // The language the film is written in, as a code: "it", "de", "fr",
     // "pt-BR". Without it the voice can be English, whatever the lines say.
     language: "en",
     accent: "#82b3ff", // a six-digit colour from the App
     title: "Tidy Tasks", // the film opens on it
     copy: "Turn your to-do list into a plan for today.",
     subtitle: "Your day, in one list",
     ending: "Open Tidy Tasks and add your first task",
     musicPrompt: "calm, light, modern instrumental with a steady pulse",
     scenes: [
       // name: the recording's name. label: a few words under the App.
       {
         name: "add",
         label: "Add a task",
         lines: ["Type a task and press Add."],
       },
       {
         name: "done",
         label: "Tick it off",
         lines: ["One tap marks it done."],
       },
     ],
   };
   const lines = plan.scenes.flatMap((scene) => scene.lines);
   // A line takes about 2.6 words a second; a scene its lines plus its actions.
   const words = (text) => text.trim().split(/\s+/).length;
   const filmSeconds = Math.ceil(
     5 +
       plan.scenes.reduce(
         (sum, scene) => sum + 3 + words(scene.lines.join(" ")) / 2.6,
         0,
       ),
   );
   const [voices, songs] = await Promise.all(
     ["text-to-speech", "music-generation"].map((taskType) =>
       mcp.platform_list_ai_models({ taskType, runnableOnly: true }),
     ),
   );
   // Use one narrator throughout. Honour an explicit model or voice request first.
   // For English and Italian these are the tutorial narrators, Bella and Matilda.
   const locale = plan.language.toLowerCase().split(/[-_]/)[0];
   const narrator = { en: "hpp4J3VqNfWAUOO0d1Us", it: "XrExE9yKIg1WjnnlVkGX" }[
     locale
   ];
   const eleven =
     narrator &&
     voices.models.find(
       (m) =>
         m.modelId === "elevenlabs/eleven-multilingual-v2" &&
         m.invocation?.inputSchema?.properties?.voiceId,
     );
   const voiceModel = (eleven || voices.models[0])?.modelId ?? null;
   const voiceId = eleven ? narrator : null;
   const musicInput = (model) => {
     // A music model's schema is often a choice of shapes (`anyOf`): the
     // first is the plain prompt, and it says which of these it takes.
     const schema = model.invocation.inputSchema;
     const takes =
       (schema.anyOf ?? schema.oneOf ?? [schema])[0].properties ?? {};
     return {
       prompt: plan.musicPrompt,
       ...(takes.duration ? { duration: filmSeconds + 5 } : {}),
       ...(takes.instrumental ? { instrumental: true } : {}),
     };
   };
   const quote = await mcp.platform_price_plan({
     steps: [
       {
         tool: "render_video",
         arguments: {
           action: "render_video",
           idempotencyKey: "quote-film",
           source: "export default () => null;",
           resolution: { width: 1920, height: 1080 },
           durationInFrames: filmSeconds * 30,
           maxRenderSeconds: Math.ceil(filmSeconds * 1.5 + 60),
         },
       },
       ...(voiceModel ? lines : []).map((text) => ({
         tool: "generate_ai_speech",
         arguments: {
           model: voiceModel,
           text,
           language: plan.language,
           ...(voiceId ? { voiceId } : {}),
         },
       })),
       ...songs.models.map((model) => ({
         tool: "generate_ai_music",
         arguments: { model: model.modelId, input: musicInput(model) },
       })),
     ],
   });
   const amount = (step) => step.credits ?? step.highCredits;
   const blocked = quote.steps.filter(
     (step) =>
       step.tool !== "generate_ai_music" &&
       (step.refused || amount(step) == null),
   );
   if (blocked.length) return { blocked }; // correct and re-quote before offering
   const credits = (steps) =>
     steps.reduce((sum, step) => sum + (amount(step) ?? 0), 0);
   const upToTen = (n) => Math.ceil(n / 10) * 10;
   const music = quote.steps
     .filter(
       (step) => step.tool === "generate_ai_music" && amount(step) != null,
     )
     .sort((a, b) => amount(a) - amount(b))[0];
   const base = credits(
     quote.steps.filter((step) => step.tool !== "generate_ai_music"),
   );
   return {
     withoutMusic: upToTen(base), // M
     withMusic: music ? upToTen(base + amount(music)) : null, // N
     voiceModel,
     voiceId,
     musicModel: music?.model ?? null,
     musicInput: music
       ? musicInput(songs.models.find((m) => m.modelId === music.model))
       : null,
     refused: quote.steps.filter((step) => step.refused),
   };
   ```

   Recording runs on the test allowance and is outside the quote. For
   `blocked`, fix the rejected input or select another runnable narrator in
   the film's language and quote again. Only offer a price for a complete plan.
   When no speech model can run, say the film will have captions only in
   the price question. Leave out unpriced music.

3. **Ask about music, with the prices.** Ask “With music?” and say in the same
   question that the prices cover voice, music and putting the video together,
   and that the chat is charged as usual. The choices are “With music, about N
   credits”, “Without music, about M credits” and “Not now”, with the two
   numbers the quote call returned. Music is usually the largest part, so never
   fold it into one price.
   When no music can be quoted, ask “Make the video? It will have no music.
   The price covers making the video; the chat is charged as usual.” with the
   choices “Yes, about M credits” and “Not now”. Renders cost credits whatever
   the film holds, so this question is never skipped. The choices carry the prices: write no plan, no prices and no sums before a question. A priced choice is the go-ahead for that
   amount: do not ask again. An answer given for an earlier film does not
   count for this one.
4. **Make it: voice first, then the recording, then the film.** One call does
   all three, in the order that keeps the words with the picture. Each line
   gets its own voice clip, and the clip's length paces its scene: the
   recording calls `say` where the line belongs, the scene waits for the line,
   and the film plays the clip at that mark. Copy the call whole, fill in the
   top and write `recording` for this App; leave the rest as it is. It ends
   as soon as the film is started and never waits for it, so it fits in one
   call:

   ```js
   const appHandle = AGENT_NAME; // the App's
   const plan = PLAN; // the plan you priced, unchanged
   const voiceModel = VOICE_MODEL; // from the quote call, or null
   const voiceId = VOICE_ID; // same voice as quoted, or null
   const musicModel = MUSIC_MODEL; // null when the person chose no music
   const musicInput = MUSIC_INPUT; // from the quote call
   // What an earlier call already made. On a second call, fill these in from
   // what the first one returned: nothing is ever made twice.
   const have = { said: null, music: null, operationId: null, recordings: [] };

   // The recording: Playwright with one recordScene per plan scene, under the
   // plan's scene names and in the plan's order. It runs later, in the App's
   // browser, where `page`, `expect`, `recordScene` and `say` exist; use
   // nothing else from this call inside it.
   // say(director, scene, line) marks the moment that line is heard.
   // { on: "word" } starts an action as that word of the line is heard.
   // { pointer: false } leaves the pointer to the film, which draws it better;
   // { detail: true } records sharper pictures for the film's close-ups.
   const recording = async () => {
     await recordScene(
       "add",
       async (director) => {
         await director.pause(400); // a breath before the first words
         await say(director, 0, 0); // "Type a task and press Add."
         const name = page.getByRole("textbox", { name: "New task" });
         await director.click(name, { on: "task" });
         await director.type("Water the tomatoes");
         const add = page.getByRole("button", { name: "Add" });
         await director.click(add, { on: "Add" });
         await director.pause(600);
       },
       { pointer: false, detail: true },
     );
     await recordScene(
       "done",
       async (director) => {
         await director.pause(400);
         await say(director, 1, 0); // "One tap marks it done."
         const done = page.getByRole("checkbox", {
           name: "Water the tomatoes",
         });
         await director.click(done, { on: "tap" });
         await expect(done).toBeChecked();
         await director.pause(800); // let the result be seen
       },
       { pointer: false, detail: true },
     );
   };

   // a. Keep every successful clip. A partial voice track is unfinished.
   const speak = async (text, clip) => {
     if (!voiceModel) return { text };
     if (clip?.voice) return clip;
     try {
       const { managedAi } = await mcp.platform_generate_ai_speech({
         appHandle,
         model: voiceModel,
         text,
         language: plan.language,
         ...(voiceId ? { voiceId } : {}),
       });
       const { url, seconds } = managedAi.result;
       return { text, voice: url, seconds };
     } catch {
       return { text };
     }
   };
   const said = await Promise.all(
     plan.scenes.map((scene, i) =>
       Promise.all(
         scene.lines.map((text, j) => speak(text, have.said?.[i]?.[j])),
       ),
     ),
   );
   if (voiceModel && said.flat().some((line) => !line.voice || !line.seconds))
     return { ...have, said, status: "incomplete_speech" };

   // b. The music is made while the App is recorded.
   const music =
     have.music ??
     (musicModel
       ? mcp
           .platform_generate_ai_music({
             appHandle,
             model: musicModel,
             input: musicInput,
           })
           .then(
             ({ managedAi }) => managedAi.result.url,
             () => null, // a film without music is still a film
           )
       : null);

   // c. Record. Each line's length goes along, so its scene waits for it.
   const code =
     "const said = " +
     JSON.stringify(said) +
     ";\nconst say = (director, scene, line) => director.say(said[scene][line].text, { seconds: said[scene][line].seconds });\nawait (" +
     recording +
     ")();";
   let take;
   if (have.operationId)
     take = await mcp.platform_get_app_operation({
       appHandle,
       operationId: have.operationId,
       waitMs: 25000,
     });
   else {
     const { workspaceFingerprint } =
       await mcp.platform_get_app_workspace_state({ appHandle });
     take = await mcp.platform_record_app_video({
       appHandle,
       expectedWorkspaceFingerprint: workspaceFingerprint,
       idempotencyKey: `film-take-${Date.now()}`, // new for every take
       code,
     });
   }
   const operationId = take.operationId ?? have.operationId;
   for (let i = 0; i < 6 && ["queued", "running"].includes(take.status); i++)
     take = await mcp.platform_get_app_operation({
       appHandle,
       operationId,
       waitMs: 25000,
     });
   const recordings = [
     ...have.recordings,
     ...(take.result?.recordings ?? []),
   ].map(({ name, url, durationSeconds, timeline }) => ({
     name,
     url,
     durationSeconds,
     timeline: { url: timeline.url },
   }));
   const made = { said, music: await music, operationId, recordings };
   const missing = plan.scenes
     .map((scene) => scene.name)
     .filter((name) => !recordings.some((clip) => clip.name === name));
   if (missing.length)
     return { ...made, status: take.status, missing, error: take.error };

   // d. The ready film: scenes, lines and music. No film code.
   const started = await mcp.platform_render_video({
     action: "render_video",
     idempotencyKey: `film-${Date.now()}`, // new for every render
     resolution: { width: 1920, height: 1080 },
     delivery: {
       title: plan.title,
       copy: plan.copy || plan.ending || plan.title,
       ...(plan.captions?.length ? { captions: plan.captions } : {}),
     },
     film: {
       title: plan.title,
       accent: plan.accent,
       subtitle: plan.subtitle,
       ending: plan.ending,
       scenes: plan.scenes.map((scene, index) => {
         const clip = recordings.find((made) => made.name === scene.name);
         return {
           clip: clip.url, // the scene lasts as long as this recording
           timeline: clip.timeline.url,
           label: scene.label,
           lines: said[index],
         };
       }),
       ...(made.music ? { music: made.music } : {}),
     },
   });
   return started.job
     ? { ...made, jobId: started.job.id }
     : { ...made, started }; // without a job, the answer says why
   ```

   For `incomplete_speech`, stop before music, recording or render. Recover
   a missing URL or duration from the original result where possible. Check
   the failed operation before retrying. Keep successful clips in `have.said`
   and retry only confirmed missing lines within the approved amount. Report
   anything that prevents completing the narration.

   Use `{ pointer: false, detail: true }` on every scene. Keep the
   1280 × 720 layout. Detail records up to 1.5× the pixels on each axis,
   capped at 1920 × 1080. Leave detail off for long or motion-heavy takes
   near the recording size limit. Always pass the timeline: the film draws
   the pointer on every frame and moves its camera to what is pressed or
   typed in, and back. Call `focus` only for a result nobody presses, such as
   a total, and leave room to see it.

   Put each `say` at the moment its line belongs: just before the action it
   describes, or just after the result it names. Then tie each action to the
   word that names it: `director.click(add, { on: "Add" })` presses Add as
   "Add" is heard, so the viewer sees what the voice says as it says it. Write
   each line so its words come in the order of its actions, and name in it
   what is pressed. An action whose word has already passed starts at once.
   The actions go on while the line is heard, a later line waits for the one
   before it, and a scene does not end before its last line does. Begin a
   scene with a short pause, so its first words do not fall on the cut. So the film is as long as what is shown
   and said, with no silent stretch and no line cut off. For a longer film,
   show and say more in the recording: a scene lasts as long as its recording,
   which the film reads from the recording itself. Give a scene no `seconds`
   of your own; a number written there is ignored.

   When the call returns `missing`, nothing is lost. While `status` is
   "queued" or "running", call again with `have` filled in from the answer.
   When the take ended without a scene, read `error`, correct that scene in
   `recording`, leave out the scenes already in `recordings`, and call again
   with `have.said`, `have.music` and `have.recordings` filled in and
   `have.operationId` left null, so only the missing scene is recorded.

   Leave `viewport` out for the default 1280 × 720 layout. Film the App as it is: changing its files for a take makes the
   fingerprint stale and the take is lost.

5. **Wait for the film.** In this chat a read of the job waits up to 30
   seconds by itself. A 30-second film renders for about a minute, so read
   again in the next call:

   ```js
   let read;
   for (let i = 0; i < 8; i++) {
     read = await mcp.platform_get_media_composition_job({ jobId });
     if (read.status !== "queued" && read.status !== "running") break;
   }
   return read.job; // job.markdown shows the film once job.status is "succeeded"
   ```

   End the reply with the finished film's Markdown.

## Discover, plan and price

The route above names every operation and what it takes; search for a live
schema only when a call is refused. Load `cloudflare-platform-media-service`
only when a render is refused or you need a limit it names, and
`testing-playwright` → `references/isolated-tests.md` only when the App needs
someone signed in for the demonstration. These operations are available through
the native Firecloud Platform connection as well as authorized external clients. If an operation is absent,
report the gap before spending. Do not buy a separate general-browser session or
substitute still frames with an animated cursor for a continuous walkthrough.

Keep a durable production plan outside the App's deployed source: intent,
audience, App identity and source fingerprint, scene actions and captions,
authorized budget/payer, captured result handles, narration/music handles,
measured durations, composition source, attempt keys, operation IDs and final
result. Update it after each successful step; resuming work starts from this plan.

Use real available demo data. Reuse existing authorized images, songs and clips;
do not generate a new library to decorate each take. Price any necessary fixture
generation, narration, music, transcription and rendering with `price_plan`
(`steps: [{tool, arguments}]`) before paid work. Browser work uses the ordinary
test allowance; identify that separately from the render hold. Call
`get_test_allowance`, bound the number and duration of recording attempts, and
include every paid App action the demonstration will trigger. Prefer replaying
existing content when it proves the task. The allowance is a safety ceiling,
not a price or permission to spend it. State separately any browser infrastructure
cost that the tools cannot attribute; do not call unmeasured infrastructure free.
Quote the media operations and planned retries before paid work, distinguishing
quoted service charges from estimates. `price_plan` totals only its priced
operations: normal agent conversation and code execution are additional, including
planning, tool calls and preparing a quote. Disclose these costs alongside the
media estimate; never present the subtotal as the whole video's maximum cost.
For a strict all-inclusive cap, if those additional costs cannot be bounded,
explain that before generating media and ask whether a scoped media budget plus
normal chat/code charges is acceptable. Do not spend on media or claim the cap
is satisfied until the authorization covers that scope. Reuse existing approval
when it already covers it; a quote-only request never authorizes media execution
and does not make the surrounding chat or code execution free.
Discover speech
models with `list_ai_models` (`taskType: "text-to-speech", runnableOnly: true`),
then use `generate_ai_speech` with the selected schema. Discover music models
the same way (`taskType: "music-generation"`) and quote music as its own
price: it usually costs more than the voice and the render together, so the
person chooses with or without it. Narrated presentations and
walkthroughs use natural, high-quality AI speech through Firecloud, with a
consistent voice and checked pronunciation and timing. Never silently replace
failed AI speech with operating-system speech; reuse an approved result or report
the failure before an intentional retry.

Explain the quoted credits and the maximum render hold, which settles against
actual compute. Do not equate video duration with render time, promise a fixed
render speed or hard-code a price. Stay inside the authorized budget; available
credits are not permission to spend more. When the person asks for a video of
their App, ask the two short questions of the route above, one at a time: the
kind first, with no price, then “With music?” with both prices in its choices,
both in the language the person writes in.
Skip a question the person already answered. Accepting a priced choice supplies
the video decision; do not ask for the same decision again. The page shows how
the film stands from your recording and render calls, so report nothing about
that; end with the finished film.

## Record actual interactions once

Read `get_app_workspace_state` for the exact fingerprint. Call `record_app_video`
with `appHandle`, `expectedWorkspaceFingerprint`, a stable `idempotencyKey` and
Playwright `code`; `viewport` is 1280 × 720 when left out. The code starts on
the real App and receives
`page`, `context`, `request`, `expect`, `recordScene` and optional `captureScene`.

Each scene receives a director. Act through it rather than `page.mouse` or
`locator.click()`: it glides the pointer along a smooth curve, waits until a
control takes clicks and never presses one that moved, types at a human pace,
scrolls smoothly, and writes every step to the scene's timeline.

```js
await recordScene(
  "add-task",
  async (director) => {
    director.step("Add a task");
    await director.say("Name the task, then press Add.", { seconds: 2.4 });
    await director.click(page.getByRole("textbox", { name: "New task" }));
    await director.type("Water the tomatoes");
    await director.click(page.getByRole("button", { name: "Add" }), {
      on: "Add", // pressed as the word is heard
    });
    const task = page
      .getByRole("listitem")
      .filter({ hasText: "Water the tomatoes" });
    await expect(task).toBeVisible();
    await director.say("Your task appears at the top of the list.");
    await director.moveTo(task, { on: "top" });
    await director.pause(800); // Let the viewer read the result.
  },
  { caption: "Add a task", pointer: false },
);
await recordScene(
  "finish",
  async (director) => {
    const done = page.getByRole("checkbox", { name: "Water the tomatoes" });
    await director.scroll(done);
    await director.click(done);
    await director.skip("Saving", () => expect(done).toBeChecked());
    await director.pause(1200);
  },
  { caption: "Tick it off", pointer: false },
);
```

- `click(locator)` moves to the control and presses it; `moveTo(locator)` only
  points. Either also takes `{x, y}`. Off-screen targets scroll into view first.
  The pointer takes longer over a long way than a short one, as a hand does.
- `click(locator, { at: 0.6 })` presses no earlier than 60% through the last
  line said, for a line whose word is hard to name; prefer `{ on: "word" }`.
- `type(text)` types into the focused field; click the field first.
- `scroll(locator)` brings it into view; `scroll(y)` scrolls the page to a pixel
  position.
- `say(line, {seconds})` marks where a spoken line is heard and holds later
  lines, and the scene's end, until it is over. Pass the length the line's
  speech result reports; without it the length is estimated from the words.
- `{ on: "word" }`, as the last argument of `click`, `moveTo`, `type`, `scroll`
  or `focus`, starts that action as the word of the last line said is heard; a
  press lands on the word. `when("word")` only waits for the word. The word
  must be in that line; one already heard does not hold the action back.
- `focus(locator, {scale})` frames and zooms the film yourself; the frame
  follows the element if it moves, and `focus(null)` returns to the whole
  window. The ready film already goes closer to what is pressed and typed, so
  use `focus` only for something nobody presses, such as a chart or a total.
  A scene with a `focus` mark is framed by its marks alone.
- `step(label)` names a chapter, `pause(ms)` holds the picture, and
  `skip(label, wait)` marks a wait the film may cut short, such as an AI answer.

Adapt actions and assertions to the App; inspect its real controls first. Set up
an authorized demonstration session with the isolated test helpers when needed.
Give movements and results enough screen time to follow. Ordinary Playwright
calls still work but are neither smoothed nor in the timeline. Typed values are
never logged. Do not substitute screenshot slides for an instructional
walkthrough. `captureScene` remains useful for an optional poster or a
supporting still image.

The browser delivers about 20–25 pictures per second, so a pointer drawn in the
picture moves at that rate. For a film, pass `pointer: false`: the ready film
then draws the pointer, its presses and the camera from the timeline, at the
film's own frame rate. Add `detail: true` for sharp close-ups. Keep the default
pointer only for a clip shown as it is, without a film around it.

Respect the live duration, count and size limits. Await the returned operation
with `get_app_operation`; recover that same operation after a disconnect. Its
`recordings` contain named private WebM URLs, measured duration, frame count,
route, viewport, App/revision and demonstration actor provenance, `capture`
(pictures per second and the longest gap while something moved), plus private
JSON `timeline` handles. Below 20 pictures per second or with gaps over 150 ms
scrolling and page changes look uneven; record that scene once more and keep the
better take. Save all handles; they survive browser and test cleanup.
The recording contains browser pixels; add narration and authorized music as
separate audio tracks. Completed clips survive a later failed action; inspect the
partial result before deciding what needs another take.

Do not silently mix revisions in one task walkthrough. When the App changes,
deliberately choose which clips need recording again. A render failure never
requires new demo data or new recordings when saved inputs are still valid.

## Narrate, compose and render

A line is heard while its scene shows what it says. So every spoken line is
its own speech clip, made before the recording: its result gives the clip's
`url` and its length in `seconds`. Give `generate_ai_speech` the `language` the
line is written in, as a code such as `it`, `de` or `fr-CA`, whichever speech
model is used: the model can then use that language where supported. Without it the
voice can be English, and an English voice reads Italian or French with a
strong English accent. Pass the clip's
length to
`say(line, { seconds })` in the recording, and the scene waits for the line.
One clip for the whole voice-over, laid from the film's first frame, runs ahead
of the picture and leaves the end silent: never make the voice that way.
For a silent presentation use readable captions; do not call a silent film
narrated.

### The ready film

Give `render_video` a `film` and it builds the whole film:

```js
await mcp.platform_render_video({
  action: "render_video",
  idempotencyKey: `film-${Date.now()}`,
  film: {
    title: "Tidy Tasks", // the opening
    subtitle: "Your day, in one list",
    ending: "Open Tidy Tasks and add your first task", // the closing line
    scenes: [
      {
        clip: recording.url,
        timeline: recording.timeline.url,
        label: "Add a task", // a few words under the App
        lines: [{ text: "Type a task and press Add.", voice: url, seconds }],
      },
    ],
    music: musicUrl, // leave out for no music
    accent: "#0f766e", // the App's own colour; blue when left out
    theme: "light", // the one the App is not; dark when left out
  },
});
```

- The App plays in a window of its own shape, never squeezed, on a quiet
  moving backdrop, with the label and the spoken line below it. The line's
  words light up as they are said.
- `accent` is the film's one colour, as `#rrggbb`: take the App's own. It
  colours the opening and closing cards, the progress line and each press.
  `theme` is `dark` or `light`: choose the one the App is not, so its window
  stands out. `camera: "still"` keeps the whole window in view throughout,
  `focus` marks included.
- A recording made with `pointer: false` gets the film's pointer: it follows
  the recorded path at the film's frame rate, dips on a press and leaves a
  ring where it pressed.
- Each line's clip starts at its `say` mark in that scene's recording. A scene
  lasts as long as its recording, and longer when its lines need it: the
  picture then rests on its last frame. The recording's length is read from
  the recording, so a scene made from one takes no `seconds`; only a clip
  that is not a recording of the App needs its length there.
- Each press of the pointer is heard as a soft click and each key typed as a
  key tap, at the moments the recording's timeline holds. A scene without a
  `timeline` has neither.
- A line without `voice` is a caption only, shown for as long as it would take
  to say.
- The camera goes closer to each control as the pointer travels to press it,
  stays while it is typed in, and returns to the whole window when the pointer
  leaves or the scene ends. A recording's own `focus` marks replace this for
  that scene.
- Every line plays at the same loudness, whatever level its clip came at, and
  starts on its first word. The renderer measures MP3 and WAV speech; the film
  measures what it cannot. Use one voice for a whole film.
- The music plays a fixed step under the voice, lower still while a line is
  heard, and fades out with the ending. Choose one continuous score long
  enough for the film.
- The film's length and its render time follow from the scenes: give no
  `source`, `assets`, `inputProps`, `durationInFrames` or `maxRenderSeconds`.
  `fps` and `resolution` are 30 and 1280 × 720 when left out.

The ready film needs no test piece first. A `skip` wait in a recording is
shown at its full length.

### A film of your own

Write the film yourself only when the ready film cannot show what the person
asked for: another layout, cut waits or pictures between scenes.
Call `render_video` with `action: "render_video"`, default-export TSX `source`,
`assets` mapping names to owned media URLs and timelines, `inputProps`,
`durationInFrames`, `maxRenderSeconds` and a new `idempotencyKey`.

- Pass the TSX as a string in the same `execute` call that renders it. A film
  saved as a file of the chat is read there with
  `await state.readFile({ path })`.
- Sound goes through `Audio` only. A sound file given to `OffthreadVideo` or
  `Video` fails the render without saying why.
- Give every line its own `Audio` inside a `Sequence` that starts at the
  line's `say` mark in its scene, and make each scene at least as long as its
  lines. Loop the music or ask for it at the film's real length.
- A 60-second film at 30 fps renders in about a minute and a half, whatever
  it shows: allow about 1.5 seconds of render per second of film, plus 60, up
  to the 30-minute ceiling. A render that times out is refunded but returns nothing,
  and the wait is lost. Check a short excerpt before the full render.

The component receives local staged URLs in `assets`. This minimal 1280×720
film has one scene with one spoken line:

```tsx
import React from "react";
import {
  AbsoluteFill,
  Audio,
  OffthreadVideo,
  Sequence,
  interpolate,
  useCurrentFrame,
} from "remotion";
// The App plays in a window at 80% of the frame; captions have the band below.
const WINDOW = { left: 128, top: 58, width: 1024, height: 576 };
function AppWindow({ src }) {
  return (
    <div
      style={{
        position: "absolute",
        ...WINDOW,
        borderRadius: 14,
        overflow: "hidden",
        boxShadow: "0 24px 60px #0008",
      }}
    >
      <OffthreadVideo
        src={src}
        muted
        style={{ width: "100%", height: "100%" }}
      />
    </div>
  );
}
function Caption({ text, frames }) {
  const opacity = interpolate(
    useCurrentFrame(),
    [0, 6, frames - 7, frames - 1],
    [0, 1, 1, 0],
    { extrapolateLeft: "clamp", extrapolateRight: "clamp" },
  );
  return (
    <div
      style={{
        position: "absolute",
        top: WINDOW.top + WINDOW.height,
        bottom: 0,
        width: "100%",
        display: "grid",
        placeItems: "center",
        fontSize: 28,
        opacity,
      }}
    >
      {text}
    </div>
  );
}
// line: { text, seconds }; sceneFrames: the clip's length, or the line's if longer.
export default function Film({ assets, data, line, sceneFrames }) {
  const frame = useCurrentFrame();
  // Where the recording called `say`, in frames from the scene's start.
  const said = data.timeline.director.find((step) => step.type === "say");
  const lineFrom = Math.round(((said?.timeMs ?? 400) / 1000) * 30);
  const lineFrames = Math.ceil(line.seconds * 30);
  return (
    <AbsoluteFill style={{ background: "#111827", color: "white" }}>
      <Sequence from={0} durationInFrames={45}>
        <AbsoluteFill style={{ justifyContent: "center", padding: 80 }}>
          <div
            style={{
              fontSize: 72,
              transform: `translateY(${interpolate(frame, [0, 20], [50, 0], { extrapolateRight: "clamp" })}px)`,
            }}
          >
            Your music, one click away
          </div>
        </AbsoluteFill>
      </Sequence>
      <Sequence from={45} durationInFrames={sceneFrames}>
        <AppWindow src={assets.clip} />
        <Sequence from={lineFrom} durationInFrames={lineFrames}>
          <Caption text={line.text} frames={lineFrames} />
          <Audio src={assets.voice} />
        </Sequence>
      </Sequence>
      {assets.music && <Audio src={assets.music} loop volume={0.08} />}
    </AbsoluteFill>
  );
}
```

Use `45 + sceneFrames` total frames, and give the clip's `timeline.url` in
`assets` as `timeline`: JSON arrives parsed in `data`. The custom opening is
only an example; agents can author entirely different scenes.

Keep the App in clear view. A caption, step label or title laid over the
recording hides the controls the narration talks about. Show the recording in
a window inset on the film's backdrop, at about 80% of the frame, with captions
in the band below it and any step label in the band above. Fade each caption out
before the next line begins: a voice line often starts a quarter of a second
after the last one ends, and a caption that vanishes at full strength reads as a
glitch. Return the camera to the whole window before a clip ends, so the
crossfade to the next clip joins two whole views, not two zoom levels. Hold a
clip's pointer and first step label until the crossfade into it is over, so two
of them never show at once.

Time captions, zoom, the pointer, click highlights and voice-over from each
clip's saved timeline. Pass its `timeline.url` in `assets` under its own name;
JSON sources arrive parsed in `data` rather than `assets`. Its `viewport` gives
the clip's size and its `director` list every step in ms from the clip's start:
each move's curve (`from`, `control1`, `control2`, `to` as `{x, y}` viewport
pixels between `startMs` and `endMs`), clicks with the pressed `target` box,
typing, scrolls, `focus` frames with their `box` and `scale`, voice-over lines
and skippable waits. This draws the pointer for a clip recorded with
`pointer: false`, shown in its window from `startFrame`:

```tsx
function Pointer({ timeline, startFrame }) {
  const ms = ((useCurrentFrame() - startFrame) / 30) * 1000;
  const moves = timeline.director.filter((step) => step.type === "move");
  const move = moves.findLast((step) => step.startMs <= ms) ?? moves[0];
  if (!move) return null;
  const u = Math.min(
    1,
    Math.max(0, (ms - move.startMs) / (move.endMs - move.startMs || 1)),
  );
  const w = u ** 0.8; // The recorder's easing: off quickly, slowing to arrive.
  const t = w ** 3 * (10 - 15 * w + 6 * w * w);
  const at = (key) =>
    (1 - t) ** 3 * move.from[key] +
    3 * (1 - t) ** 2 * t * move.control1[key] +
    3 * (1 - t) * t ** 2 * move.control2[key] +
    t ** 3 * move.to[key];
  const { width, height } = timeline.viewport;
  return (
    <svg
      viewBox="0 0 24 24"
      style={{
        position: "absolute",
        width: 28,
        left: `${(at("x") / width) * 100}%`,
        top: `${(at("y") / height) * 100}%`,
      }}
    >
      <path d="M3 2l7 19 2.5-8 8-2.5z" fill="white" stroke="black" />
    </svg>
  );
}
```

To zoom, move and scale one layer holding the clip, pointer and click pulses
inside the window, and let the window crop it, so the pointer stays on its
control. React and Remotion are installed in the isolated render image. Jobs
have no external network, credentials, package installation or authored webpack
configuration. Stage inputs as assets; use supported components to author the
scenes freely. Keep source/props/assets and output inside discovered limits.

## Recover, verify and deliver

Persist the returned job ID immediately. Follow `get_media_composition_job`
using its live wait/poll contract. Reuse the same key and identical input after an
uncertain submission; inspect an existing job before any new paid attempt. A
new key is an intentional revised render, not a way to hide a timeout. Cancel
only with the available cancellation operation and confirm its terminal state.
Keep successful recordings, speech and music when correcting source or timing.

Inspect opening, action, transition and ending frames, captions and actual audio.
Check that nothing covers a control the narration names and that no caption
disappears mid-view.
Check that the authorized viewer can play and download the final private result.
Do not claim to have listened if no audio inspection was available. A failed or
pending render is not a finished video. Return the single final MP4 using its
returned Markdown/player reference, with actual duration and any material limit.
When the owner wants this presentation on a template, discover
`set_template_presentation`. Attach the completed MP4 by its result ID and exact
template ID, explicitly acknowledging public access with `makePublic: true`.
Creating a private film alone does not authorize publishing it. Keep the source
recordings, narration and other private inputs private.

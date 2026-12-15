# Make an App campaign

Use this for ads, vertical video, press kits and revisions. Keep the App agent
responsible for facts, permission, spending and delivery. Use the managed media
operations directly. Never publish or buy an ad as part of making a kit.

## Decide what to make

Use the App and the person's request to identify the audience, the one action
that matters, and where the film will play. Ask only for missing decisions.
A presentation shows the benefit. A tutorial shows the exact action and its
settled result. An ad needs a human reason to care. Offer a product-only edit
when someone wants to avoid generated footage. For a kit, propose distinct
edits for each destination. Let the person pick a subset.

Keep the plan in this conversation. Record the checked App revision, demo actor,
product facts, title, destination, aspect, seconds, spoken script, three visual
beats, planned captures and existing private media references for each edit.
Use the person's language. Quote only missing work with price_plan, including
each generation and render. Show the scope, total and exclusions before any
paid work. A revision request, a skipped question or a prior quote for a
different edit grants no additional spend. Keep the approved ceiling and the
remaining allowance with the plan.

## Find an idea worth watching

For a broad social brief, invent three different hooks privately. Discard any
that work unchanged for a competitor. Pick the most recognisable small human
problem the actual App can solve. Open on evidence of that problem in motion.
Give the audience a turn they would tell a friend about. Put the real action
at that turning point and earn the invitation with a reaction. A beautiful
location, an unoccupied room and a generic slogan rarely make a story.

A campaign can share one hero, cover, timed captions and post copy. Offer
different edits for different placements. Give each a reason to exist.
Avoid invented testimonials, discounts, promises and fabricated App details.
For an actor write a fictional scene. Direct a specific action, expression,
eyeline and natural light in one location. Write dialogue someone would
actually say to another person, with subtext. Read it aloud. Cut words until
there is time to breathe, react and see what changed. Reserve the bottom
third for the final brand invitation. Let post copy add a fresh detail.

## Direct the edit

- Write the lines together. Give the speaker a reason to say them. For an ad,
  let the picture supply the product detail while the performance carries the
  story. Avoid speaking the headline, instructions or buttons aloud. Keep
  accessibility subtitles separate. For teaching, naming a button is useful.
- Audition a whole read or a synchronized on-camera performance. Preserve the
  breath and pause around the action. If delivery fails, reconsider the whole
  take. Keep the same audio running through visual cutaways. Avoid incidental
  music in generated shots. Use one continuous score with a musical ending.
- Capture the actual App with safe sample data. Generated footage supplies the
  surroundings and people. Never rely on it for the UI, brand spelling, prices
  or claims. Frame one phone action at readable size, hold the confirmed state
  and leave space for player controls. Use a pointer only on desktop.
- Save operation IDs, timings, private handles, costs and approved copy as you
  go. On an interrupted wait poll the same job. Reuse successful assets across
  edits. If a single shot fails or changes, replace only that shot and render
  only affected cuts. Keep the last complete film available.
- Inspect the exported frames at phone size and check the soundtrack, lip sync,
  transitions, tap timing, captions and legibility. Check the story muted too.
  State any inspection you could not perform. Deliver successful edits even if
  one is still blocked. Never report an unfinished film as ready.

## Assemble the actual cuts

Use `ask_question` with the optional `videoPlan` on a priced proposal. Supply
`title`, `format` (destination, aspect and duration), `script` (omit for silence)
and `shots` (three short descriptions). Put the paid choices first and supply
`videoPlan.mediaCredits` as an array of their numeric totals, one per paid
choice in order. The buttons add those prices automatically. Keep the option
names free of prices. For a single talking take put that option first, set
`videoPlan.onCamera` to true and put only the exact words in script. Keep
directions in shots. A written change needs a new priced choice. State that normal chat and code charges are separate. A
different idea needs a revised plan and quote. Keep the decline choice last.
For a silent product-only spot skip model discovery. Use the existing App.
Do not rebuild it, deploy it or update its preview. Price before capturing.
For each edit set `width`, `height` and `seconds` to the planned output.
Set `hasPerformance` for a continuous performance. For it match the native
footage resolution and use 24 fps. The generated duration is the ENTIRE edit.
Allow 240 seconds of render time for decoding and mixing the performance,
both here and when rendering. Never increase a hold to retry without approval. This
source sizes the compute hold before there are any clips. Never render the
placeholder. Include any missing generated assets as additional steps, using
the actual model, inputs and duration from discovery.

```js
const quote = await mcp.platform_price_plan({
  steps: [
    {
      tool: "render_video",
      arguments: {
        action: "render_video",
        idempotencyKey: "quote-film",
        source: "export default () => null;",
        resolution: { width, height },
        fps: hasPerformance ? 24 : 30,
        durationInFrames: Math.ceil(seconds * (hasPerformance ? 24 : 30)),
        maxRenderSeconds: hasPerformance ? 240 : Math.ceil(seconds * 1.5 + 60),
      },
    },
  ],
});
return quote;
```

Use `total.highCredits ?? total.credits` only when every planned step is priced. When a requested
component cannot be priced, offer a priced scope that leaves it out.

Call `mcp.platform_record_app_video` inside execute with the checked workspace
fingerprint as in `app-video.md`. For portrait use a viewport of 390 × 844,
`{pointer:false, detail:true}` and `director.click(locator)`. The recorder uses
a real touch event. Focus on the relevant control, pause briefly, tap once,
assert the new state and hold it. Keep the recording's timeline with the clip.
For one stationary phone card on the initial screen prefer the short form
below. No hand-authored recording script is needed. Read the real markup.
Set card to a stable Playwright selector scoped to one item and control to
a selector within it. confirmedText is the new text the action makes visible
in that card. Keep the card selector valid through confirmation.
Repeated items need two distinguishing details. Combine :has-text() filters
on the actual enclosing element. A class name guessed from its appearance or
the full concatenated text of a row is fragile. For custom code use
`await director.focus(cardLocator)` before the click, even when the tap is
obvious. A missing box makes the renderer keep the entire viewport.

```js
const { workspaceFingerprint } = await mcp.platform_get_app_workspace_state({
  agentName,
});
let op = await mcp.platform_record_app_video({
  agentName,
  expectedWorkspaceFingerprint: workspaceFingerprint,
  idempotencyKey: captureKey,
  code: { phoneTap: { card, control, confirmedText } },
});
const operationId = op.operationId;
for (let i = 0; i < 6 && ["queued", "running"].includes(op.status); i++) {
  op = await mcp.platform_get_app_operation({
    agentName,
    operationId,
    waitMs: 25000,
  });
}
return { operationId, status: op.status, take: op.result?.recordings?.[0] };
```

Use a desktop recording for a wide tutorial. Avoid stretching one to fit both.

For an on-camera ad, plan one continuous take of the chosen length (usually
10–15 seconds), including the seconds under the App insert. Choose a runnable
video model supporting the aspect, duration and native audio. Use the same
arguments for pricing and generation: model, prompt, aspectRatio, duration,
generateAudio:true and any required resolution. Give it the exact dialogue
word for word in one quoted block with timing, room tone and a quiet tail.
Keep everything about the product insert out of the generation prompt.
Show the face and the back of any device throughout. Place the camera where
it can see the performance during the return. Leave a pause for the insert. Ask for a single uncut shot
with no captions, text, graphics, screen or fake UI. If the story wants a
score, direct one subtle bed with a resolution in that take. Otherwise use
production sound. Never layer another score or duplicate the voice.

Start one paid job at a time. Save the returned aiJob.id immediately. Poll
get_ai_generation_job with jobId and agentName. If the handle is lost,
check list_ai_generation_jobs for this exact attempt. A reservation reduces
the available balance even while a job is still running. Never replace it
because an unrelated step failed. A non-retryable error ends that step.
If optional music fails, preserve native sound and disclose the omission.
For a required failure stop and report the blocker. Never loop on it.

The example below uses one approved talking video and a real App cutaway.
Use the video's managed url and full duration. Choose insertAt in seconds
at a natural beat. Leave at least one second before the recording and two
after it. Measure the recording first. If it is too long, shorten the capture
or move the cut. Keep the performance. The renderer cuts back to the same
frame the actor would have reached, with the original sound uninterrupted.
Use the approved brand, short headline, invitation and post copy. Captions
are a transcript of audible words only. Use real timings from a measured
take, or a priced and approved transcribe_audio job on the source. Do not
turn headlines, directions or calls to action into captions. Without timing
evidence set captions to an empty array and disclose the missing transcript.
`take` is one member of result.recordings. Quote again if the hold increases.

```js
const started = await mcp.platform_render_video({
  action: "render_video",
  idempotencyKey: renderKey,
  fps: 24,
  maxRenderSeconds: 240,
  resolution: { width, height },
  film: {
    spot: true,
    title: brand,
    ending,
    performance: { source: video.url, seconds: duration },
    cutawayAtSeconds: insertAt,
    scenes: [
      {
        clip: take.url,
        timeline: take.timeline.url,
        feature: true,
        label: headline,
      },
    ],
  },
  delivery: {
    title: deliveryTitle,
    copy,
    ...(captions?.length ? { captions } : {}),
  },
});
return started.job.id;
```

Use `feature:true` only for a stationary phone card whose first focus contains
both the control and the final result. A different layout after the tap needs
the full viewport. Review the rendered frame to catch that change.

Leave out cutawayAtSeconds for silent work, voiceover, multiple scenes or a
custom edit. A spot opens on action and shows the ending over the final shot.
For a manual return to a talking clip, use
`trimSeconds` equal to the elapsed edit time. Its `seconds` is the duration of
the excerpt. Leave recorded timelines intact. Reuse the same source and
performance on a recut without buying them again. Give each edit its own
`delivery`, also for tutorials and custom TSX. Derive captions in seconds
from the exported timeline, including any title lead-in. Use the exact approved
spelling. Keep delivery under 16 KiB and omit captions for silent cuts. Check
the returned job, link the completed cuts and point to All videos → Press kit.

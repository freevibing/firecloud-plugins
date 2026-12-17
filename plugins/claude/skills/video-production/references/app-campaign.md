# Make an App campaign

Use this for ads, vertical video, press kits and revisions. Keep the App agent
responsible for facts, permission, spending and delivery. Use the managed media
operations directly. Never publish or buy an ad as part of making a kit.

## Understand the commission

Use the business, actual App, audience, channel and the owner's words to
decide what this work should achieve. Find the value that needs to come
through and the most fitting way to express it. The form is yours to choose.
For a broad brief, make a creative decision. Respect “surprise me”. A short
question makes sense if a missing fact would change your approach and the
App or conversation cannot answer it. Avoid asking the owner to direct
the work they have just delegated.

See `creative-direction.md` for optional help with audience insight, visual
ideas, dialogue, performance, sound, product evidence, cutting and review.
No particular tone, narrative, asset type or production method is assumed.

## Agree on scope

Keep approved facts, relevant App revision, destination, creative intent,
deliverables, timing, private source handles, prices and progress together.
Describe a kit in terms of the material the owner can actually use. Reuse
assets across edits. Check claims against evidence. Never invent testimonials,
offers, capabilities or results. Only show a real interface when representing
the product. Keep sample data safe. Preserve existing cuts.

Use the person's language. Quote missing work with price_plan, including
each paid step. Show scope, total and exclusions before production. Feedback,
a skipped question or an approval for a different edit grants no additional
spend. Keep the approved ceiling and remaining allowance with the plan.
Review exported media at its intended size with and without sound, including
any speech, text, product state, timing and ending. Verify which media the
reviewer actually received. Disclose any inspection you could not perform.
Return completed work even if a different deliverable remains blocked.

## Approval card and pricing

Use `ask_question` with the optional `videoPlan` on a priced proposal. Supply
`title`, `format` (destination, aspect and duration), `script` (omit for silence)
and `shots` (a concise visual summary, grouping material as useful). Put the paid choices first and supply
`videoPlan.mediaCredits` as an array of their numeric totals, one per paid
choice in order. The buttons add those prices automatically. Keep the option
names free of prices. For a single talking take put that option first, set
`videoPlan.onCamera` to true and put only the exact words in script. Keep
directions in shots. A written change needs a new priced choice. State that normal chat and code charges are separate. A
different idea needs a revised plan and quote. Keep the decline choice last.
For a silent product-only spot skip model discovery. Use the existing App.
Do not rebuild it, deploy it or update its preview. Price before capturing.

## Optional render estimate example

For this example set `width`, `height` and `seconds` to the planned output.
Set `hasPerformance` for a continuous performance. Here the source is 24 fps and plays throughout. Its duration includes any
cutaway. Match actual resolution, timebase and frame count for your edit.
Decoding video can dominate even a short, silent edit. Budget at least 240
render seconds for a spot, more for complex edits. Quote and render with the
same output dimensions and time limit. Actual compute settles within that
hold. Never increase a hold to retry without approval. This
source sizes the compute hold before there are any clips. Never render the
placeholder. Include any missing generated assets as additional steps, using
the actual model, inputs and duration from discovery.

```js
const fps = hasPerformance ? 24 : 30;
const durationInFrames = Math.ceil(seconds * fps);
const quote = await mcp.platform_price_plan({
  steps: [
    {
      tool: "render_video",
      arguments: {
        action: "render_video",
        idempotencyKey: "quote-film",
        source: "export default () => null;",
        resolution: { width, height },
        fps,
        durationInFrames,
        maxRenderSeconds: Math.max(
          240,
          Math.ceil((durationInFrames / fps) * 1.5 + 60),
        ),
      },
    },
  ],
});
return quote;
```

Use `total.highCredits ?? total.credits` only when every planned step is priced. When a requested
component cannot be priced, offer a priced scope that leaves it out.

## Optional capture of a stationary phone card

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

## Managing approved jobs

Use the same model and supported inputs you priced, including any authorized
references. With an approved onCamera script, set generateAudio:true and
include the exact spoken words together in the prompt. Protect the UI from
fabrication. A cropped device, an offscreen interaction, a real recording
or a verified screen replacement can suit different shots. Never present
generated controls as the working App.

Start one paid job at a time. Save the returned aiJob.id immediately. Poll
get_ai_generation_job with jobId and agentName. If the handle is lost,
check list_ai_generation_jobs for this exact attempt. A reservation reduces
the available balance even while a job is still running. Never replace it
because an unrelated step failed. A non-retryable error ends that step.
If optional music fails, preserve native sound and disclose the omission.
For a required failure stop and report the blocker. Never loop on it.

## Checking the proposed edit against the renderer

A ready spot opens on the first frame of footage. Its title is not an opening
card. An optional ending overlays the last shot and can hide the product state
you meant to show. Check the actual text placement and timing against the
approved idea. If the layout cannot express it, omit the overlay or use custom
source. An action being recorded does not mean its result is legible. Inspect
the frame after the change at the audience's viewing size.

## Keeping sound from a clip

Ready film scene clips play muted, including when there is only one.
For a continuous soundtrack, use `film.performance: { source, seconds }`
with the actual video or audio URL and duration, even when the picture
comes from the same video. No cutaway is needed. Set `film.interactionSounds`
to false to omit automatic clicks and typing. Keep a deliberately silent
edit silent.

For atmosphere or an accent tied to an action, `film.effects` accepts
`{source, atSeconds, seconds, trimSeconds?, gainDb?, fadeInSeconds?, fadeOutSeconds?}`
entries. Time them from the first frame of the export, including any title.
An effect can bridge a cut. Its default gain is −12 dB. Check the actual
onset in the source and listen at phone volume. Make room for the voice.
For a score with a long lead-in or a late resolution, place excerpts here
instead of playing the entire track as music. Listen across the join.
Leave peak headroom for sounds playing together. Raise quiet recordings
only after measuring them. Check the whole mix for clipping.

Use owned audio when it fits. For a new effect, discover runnable
`music-generation` models. If offered, ElevenLabs Sound Effects v3 uses
`generate_ai_music` with its explicit model ID and `input` containing
`prompt`, `duration` (0.5 to 30 seconds) and optional `loop`. Quote exactly
that input with the other media and wait for approval. If unavailable,
do not substitute a song. A seamless source still plays only once in an
effect cue. Use custom audio placement for a more involved mix.

Inspect the resulting audio, since a
container can include an audio track whose samples are all silent.

## Optional continuous performance with a real cutaway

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
  maxRenderSeconds: Math.max(
    240,
    Math.ceil((Math.ceil(duration * 24) / 24) * 1.5 + 60),
  ),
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

---
name: "video-production"
description: "Make App ads, vertical videos and press kits, create a finished video from a longer request, or correct one already made: plan shots, extend footage or join clips, keep image/audio/video references consistent, fix spoken mistakes without regenerating, review continuity, and deliver a single playable film."
---

# Produce finished videos

For an App ad, social cut, launch or press kit, or a revision of one, read
`references/app-campaign.md` first. Each chosen destination gets its own edit.
Use `references/app-video.md` for real App capture. For a phone card, follow
the focused card recipe there. An estimated crop can advertise the wrong item.
Check the card, confirmation, duration and copy against the approved plan.
For an open ad brief, develop the human premise before choosing footage.
Use a single native performance and film.cutawayAtSeconds when the idea
returns to a speaker. Save each job ID before starting another paid step.
Never loop on a permanent provider failure or buy a pending shot twice.

Use this when a person asks for a film, story, advertisement, music video, longer
clip, or several scenes that should become one video. Carry the request through
generation and assembly. Individual shots and a page containing several players
are intermediate work when the requested deliverable is one film.

Read `cloudflare-platform-ai-service` and its `references/video.md` for generation
and reference inputs. Read `cloudflare-platform-media-service` for composition.
Those contracts and live discovery own current limits, prices and parameters.

For a presentation of an App, use `app-presentation-video`; for teaching a real
App task, use `app-instructional-video`. Both use this skill's
`references/app-video.md` for real UI capture and its ready film, which takes
the scenes, their lines and the music and needs no film code.

## Plan the film before spending

Infer reasonable creative choices from the request. Ask only for a missing choice
that materially changes the result or cost. Keep a compact shot plan in the
available workspace or durable conversation state, then update it as work finishes:

```json
{
  "targetSeconds": 60,
  "aspectRatio": "16:9",
  "story": "Establish the place, follow the action, reveal its result.",
  "continuity": "Same subject, clothing, palette, location and light.",
  "audio": "Natural sound in each shot; no exact external soundtrack requested.",
  "shots": [
    {
      "id": "opening",
      "seconds": 10,
      "action": "Establish the subject and place."
    },
    {
      "id": "action",
      "seconds": 30,
      "action": "Develop the action in supported shot lengths."
    },
    {
      "id": "ending",
      "seconds": 20,
      "action": "Show the result and a deliberate ending."
    }
  ]
}
```

This is a narrative plan, not a provider payload: split each section into durations
the selected model actually accepts. Assign each supplied asset a role: subject
appearance, setting, movement, opening/ending frame, voice, music, or ambience.
Keep its authorized handle and actual duration. Generate missing reference images
only when useful to the requested result; retain a consistent subject and style.

Discover runnable video models and their invocation schemas with `list_ai_models`
and `get_ai_model_schema`, and processing actions with `list_media_actions`.
Runtime MCP names may carry the `platform_` prefix. Generated App routes use the
same discovery through their signed AI and Media bindings. A skill mentioning an
endpoint does not make it available: use only enabled models and available actions.

Price the media operations with `price_plan`: list each generation, extension,
join, edit and planned retry with the arguments you will use. It returns each
step's credits and a subtotal without reserving or charging those operations.
Normal agent conversation and code execution remain additional, even for a
quote-only request. Disclose that scope alongside the media estimate; do not
present it as an all-inclusive task cap. If the person requires a strict total
cap and those additional costs cannot be bounded, explain the gap before paid
media work and ask whether a scoped media budget plus normal chat/code charges
is acceptable. Reuse authorization that already covers that scope. Weigh the
priced operations, reference input usage, revisions and additional costs against
the person's authorized budget and the actual payer.
Credit availability is not permission to exceed that budget. If an essential operation
is unavailable, explain the concrete limitation before generating unusable pieces.

## Choose extension or separate shots

- **Extend** when the next action belongs to the same continuous shot. Check the
  endpoint's source duration/size, reference support and new-footage limit before
  each extension. With H3 Extend, `sourceVideo` is an owned video result and
  `duration` is new footage. Its output contains the full source once: replace the
  current cut with that result. Never merge the source with its full extension,
  or merge successive full extensions together. Repeated extensions can drift
  and eventually exceed source limits; do not promise arbitrary-length continuity.
- **Generate separate shots and join them** for changes of scene, angle or time.
  Keep one aspect ratio for every shot; a join fits other shapes with bars. Repeat
  the relevant subject/style references and explicit continuity details in every
  prompt. Where supported, use the preceding clip or its ending frame to guide
  the next shot. Extract a frame only through a real available operation; do not
  invent an extraction tool or treat a video URL as an image.

Keep ordered references and explain their roles in the prompt. Match every input
type to the selected model's schema; do not drop a reference to make a model fit.
References guide appearance and sound, but do not guarantee matching faces, voices,
motion or seamless cuts. Audio conditioning does not play a recording unchanged.
Exact supplied music or narration needs an available soundtrack/mux action. Merging
currently preserves the audio already in each clip; it does not mix one soundtrack
across the film. `edit_video` trims, reorders and patches sound; discover
transitions and captions before promising them.

Plan around measured output durations, not just requested seconds. Some generators
return additional frames. If exact duration is essential, verify a supported trim
operation before spending; otherwise describe the result's actual duration honestly.

## Generate, review and recover

Retain each shot's prompt, references, model, intentional attempt key, job id,
result id, actual duration, cost and actor/App/conversation scope in the plan.
Call generation through `generate_ai_video` or the signed managed AI endpoint.
Use stable idempotency keys where supported. Follow the current surface's completion
contract: builder video tools may resume the conversation automatically; runtime
agents use `get_ai_generation_job` for the exact job id until it succeeds or
fails. In generated Think agents, this status tool and `get_media_composition_job` wait up to five
minutes per call, with progress and no intermediate model steps. Use their default
wait; `waitMs: 0` is only an immediate status check. If still pending at the deadline,
retain the job id and continue waiting within the turn's remaining budget. Native
Firecloud builder chats expose a 30-second bounded composition wait instead. Other
hosts must honor the live tool's polling contract and wait controls; do not invent
a separate wait tool. Preserve the remaining plan across continuations. Composition
has its own job id and needs its own completed status before delivery.

Recover existing jobs after timeouts or disconnects. An uncertain submission,
settlement or `needs_review` state calls for reconciliation, not another paid
attempt. A confirmed failure may justify one bounded correction within the allowed
budget and retry policy; retain every input and never regenerate successful shots
merely because their job handle or conversation context was lost. Do not borrow
another conversation's result or isolated-test media to fill a missing shot.

Review completed shots before assembly: subject/style consistency, intended action,
opening and ending frames, visible artifacts, duration, audio and the proposed cut.
Use the available visual/audio inspection tools. If a modality cannot be inspected,
record that limit; do not claim to have watched or listened. Replace a poor shot only
within the authorized revision budget, keeping the approved shots and their order.

## Assemble and deliver

For separate shots, call `compose_media` with `action: "merge_videos"`, the ordered
owned result URLs, the output size and frame rate, and a stable assembly key. Follow
`get_media_composition_job` until this exact job succeeds. Include a full extended
shot once. One already-complete video needs no merge.

Check the final saved video's playback, measured duration, scene order, cuts and
audio with available inspection tools. A succeeded job alone does not
prove that the final private result can be retrieved and played by this person.
Keep original results private and serve through the authorized App/result route;
never publish private references to make an assembly work.

Deliver the **single final video** using its returned media Markdown or the App's
authenticated player/download URL. State actual duration and material limitations
briefly. Intermediate shots may be optional supporting assets, but do not present
them as the finished film. If blocked, preserve the plan, completed results and job
ids, and say precisely what remains rather than claiming completion.

## Correct a finished video

When the person asks to fix part of a finished video, such as a word said wrongly,
a stumble, or a line that is missing, correct that video. Never generate the whole
video again: that repeats its full cost and changes everything that was right.

1. **Find the exact moments.** Call `transcribe_audio` on the final video with
   its language and a short window around each named time (the whole video if it
   is short). Each word comes back as `[start, end, word]` in seconds of that
   video. Match the person's description to words, not to their rough time.
2. **Removing speech** needs no new footage. Cut it out with `edit_video`
   segments: end the segment before it at the end of the last word to keep, and
   start the next one at the first word to keep. Cut in the gap between words,
   never inside one.
3. **New or corrected speech** must come in the same voice. Make one short
   extension (for example H3 Extend) of the shot that ends where the new words
   belong, with a prompt in which the same speaker goes on to say the new line. If another word elsewhere
   is wrong, have the speaker say the correct word again in that extension too.
   A few seconds of extension cost a small fraction of a new video. Transcribe the
   extension to find the new words.
4. **Edit once.** One `edit_video` builds the corrected film from the original
   pieces and the extension:
   - Where the new line belongs, use the extension in place of its source shot.
     It already contains that shot once, so end its segment after the new line.
   - Replace a single wrong word with an `audioPatches` entry. Silence the old
     word (`outputStart`–`outputEnd`, in the edited timeline) and place the
     correct word from the extension (`sourceStart`–`sourceEnd`, about 50 ms of
     margin on each side) at `insertAt`. Set `tempo` so its length matches the
     old word. Leave `gainDb` out so loudness is matched.
   - Shift every time after a cut: the edited timeline is the sum of the segments
     before it.
5. **Check it.** Transcribe the same short windows of the result. Confirm that the
   right words are there, in order, with no leftover stumble or doubled word.
   Then deliver the corrected video, saying exactly what changed.

A patched word keeps the original picture, so lips may not match it exactly. Keep
patches to single words or short phrases; for a whole new line, use the
extension's footage instead, where the speaker is actually saying it. If the
extension says something slightly different from what was asked, say so plainly
and offer one more try instead of hiding it.

# Live voice in a generated App

For a spoken conversation in a Firecloud cloud App, give Live a separate paid
use in the `bindings` array of `firecloud.json` and build the preview.

```json
{
  "type": "ai_service",
  "name": "VOICE",
  "live": true,
  "description": "Talk through the current activity"
}
```

The owner chooses who pays as with other AI uses. With a fixed duration
(`seconds`, 15 to 600, default 120), Live holds the full amount up front.
For an open-ended conversation, use `rolling: true` and omit `seconds`.
Live holds two minutes of credits and reserves the next two with about a
minute left on the same call. Explain the rate and
automatic renewal before Start. Show elapsed time and keep Stop visible.
If the next hold fails, the `ending` event gives the remaining
`seconds` and Live stops at the funded deadline. Never reconnect automatically.

Enabling video reserves at the higher rate. Unused credits return on settlement.
A muted mic still costs credits. End a paid call with Stop and start a fresh one to resume.
The App's own agent or other paid tools use their usual bindings and limits.

## Connect from the App page

Import the module at runtime on the App's HTTPS host. With a bundler,
use a variable for the path and keep the dynamic import external.
It works in a private preview and on a published App with Live configured.
Firecloud checks the active build and the current person. The voice model
defaults to GPT-Live 1.2. No provider key, builder access or additional SDK.

```js
const path = "/_firecloud/ai/live/client.js";
const { createLive } = await import(path);
let call;
startButton.onclick = async () => {
  if (call) return;
  call = createLive({
    use: "VOICE",
    seconds: 90,
    instructions:
      "Speak briefly. Delegate changes and lookups. Wait for a confirmed result before saying something changed.",
    onEvent(event) {
      if (event.type === "started") call.note(currentStep());
      if (event.type === "ended") call = undefined;
      renderCallState(event);
    },
    async delegate({ id, text, signal }) {
      const answer = await askMyAgent({ id, text, signal });
      signal.throwIfAborted();
      return answer;
    },
  });
  try {
    await call.start();
  } catch (error) {
    handleCallFailure(error.status, error.code);
  }
};
stopButton.onclick = () => call?.stop();
```

Supply the App functions in this example. Start only from the person's
explicit click, explain what leaves the device first and show when the mic
or screen is active. Include Stop while connecting, mute with `call.mute(true)`
and unmute with `false`. End on leaving the activity, including component
unmount. Page exit also stops the call. Handle permission refusal and playback
errors, provide a text alternative and never reconnect automatically.
Handle 401 and 402 as in the managed services skill, 409 for a call already
running and 503 for unavailability. A missing binding returns 403.

- Show Stop from `connecting`. The `microphone` event carries `active` as soon
  as capture starts and when it ends.
- For a microphone picker check the module's `supportsMicrophoneSelection`.
  List local `audioinput` devices with `navigator.mediaDevices.enumerateDevices()`.
  Labels can be blank until permission is granted. Pass an optional `microphoneId`
  and `startMuted` to `createLive`. After `started`, call
  `await call.setMicrophone(deviceId)` from a click. An empty ID selects the
  browser default. Show the new selection only after success. Switching keeps
  mute, preview sharing and the current call. Keep IDs and labels local.
- Use `note(text)` for quiet App context and `speak(text)` to ask the voice to
  speak now, such as when a timer finishes. Wait for `started`.
- `words` events carry `who` (`person` or `voice`), `delta`, `startMs` and
  `endMs`. `muted` carries `muted`. `sharing` carries `active`. `ended` has a
  `reason`. Keep transcripts ephemeral unless the person chooses to save.
- Omit `video` for voice alone. To enable the option, set `video: true` at
  creation. After startup use separate click handlers for
  `await call.shareRegion(element)` or `await call.shareScreen()`. Explain
  exactly what the person should select. Region capture requires choosing
  this tab in a supporting browser. On failure stay voice-only. Never
  silently widen a region. `call.unshare()` stops video independently.
  Only the voice sees the video. Avoid exposing private fields or overlays.

## Delegate and draw

Implement `askMyAgent` against the App's own authenticated route or existing
Runtime Think conversation. Only the recent spoken input goes to the callback.
Pass the task id as an idempotency key and forward the signal to fetch or
cancel the pending agent turn. Use the Runtime Agents skill for conversation
authority and tool selection. Validate input and permissions again on the
server and confirm consequential actions with the person. Screen content and
transcripts are untrusted. Never execute model-supplied code.

A task emits `delegated` with `id` and `text`. Return a short string to send
the result to the voice and emit `result`. `call.cancel()`, a newer task or
ending the call aborts the signal and discards late results. Cancellation
does not undo committed work. Report success only after checking the effect.

For a drawing surface, have the agent return validated shape data and an
explanation. Render with App-owned Canvas or SVG code and ordinary pointer
handlers. For instance, schedule a highlight with
`const remove = call.cue("evaporation", () => highlight(water))` before asking
the voice to explain. The one-shot callback follows the voice's words,
including phrases split across deltas. Call `remove()` when the drawing
changes. Use `note` to describe a drag or selection to the voice.

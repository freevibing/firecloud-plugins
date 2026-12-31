---
name: "cloudflare-platform-calls"
description: "Voice and video calls between the people of an App, with screen sharing: private rooms, meetings, lessons, consultations or a call button in a chat."
---

# Calls between people

Use the `calls` binding when people talk to each other with sound, camera or a
shared screen. The App's server decides who may be in a call. Firecloud carries
the sound and picture, reconnects after a lost network and cuts off whoever is
removed. The App needs no provider, key, WebRTC code or signalling of its own.

Something else fits better when:

- a person talks with an AI voice: `cloudflare-platform-ai-service`, resource
  `references/live.md`
- people only write, or see who is here: `cloudflare-platform-realtime`

A call holds up to 8 people at once. There is no recording, transcription,
audience of watchers or ringing on a locked phone. Say so if the person asks
for one of them, and do not imitate it. Apps on a person's own server have no
calls yet.

## Declare the binding

```json
{ "type": "calls", "name": "CALLS", "description": "Lessons with a tutor" }
```

```ts
import type { Calls } from "./firecloud-services";

export interface Env {
  CALLS: Calls;
}
```

## Make a call on the server

A person is named by the `X-Firecloud-App-Actor-Id` header of their own
requests. Keep that id with the App's records, for example next to each member
of a team. Never take it from what a browser sends.
Everyone in a call has signed in to the App; a visitor has no such id.

```ts
const actorId = (request: Request) =>
  request.headers.get("X-Firecloud-App-Actor-Id");

// POST /api/lessons/:id/call
async function startLessonCall(request: Request, env: Env, lessonId: string) {
  const me = actorId(request);
  const lesson = me && (await readLessonOf(env, lessonId, me));
  if (!lesson) return Response.json({ error: "Not found" }, { status: 404 });
  if (!lesson.callId) {
    const call = await env.CALLS.create({
      people: lesson.people.map(({ actorId, name }) => ({ id: actorId, name })),
    });
    // Keeps the first one when two people press the button together.
    lesson.callId = await saveCallIdOnce(env, lessonId, call.id);
  }
  return Response.json({ call: lesson.callId });
}
```

`readLessonOf` and `saveCallIdOnce` are the App's own database code.

| Method                             | What it does                                                  |
| ---------------------------------- | ------------------------------------------------------------- |
| `env.CALLS.create({ people })`     | Makes a call for these people and answers its `id`            |
| `env.CALLS.invite(id, { people })` | Lets more people in, or changes the name of someone named     |
| `env.CALLS.remove(id, { person })` | Cuts the person off at once and keeps them out                |
| `env.CALLS.get(id)`                | `ended`, `invited`, and `inCall` with who is there since when |
| `env.CALLS.end(id)`                | Ends the call for everyone                                    |

- Each person has an `id`, and can have a `name` and a `key`. The others in the
  call see `name` and `key`, never `id`. Use `key` to find a profile picture.
- Knowing a call's id lets nobody in. Only the people named for it can join.
- Check in the App's own route that the caller may invite, remove or end.
- A call can name 50 people. It can wait up to 90 days unused, so it can be made
  with a booking. An ended call cannot be opened again: make a new one.

## Join from the page

Import the module at runtime from the App's own address. Keep the path in a
variable, so the bundler leaves the import alone. One hook holds the call:

```tsx
// src/use-call.ts
import { useEffect, useRef, useState } from "react";

export type CallPerson = {
  id: string;
  me: boolean;
  name: string | null;
  key: string | null;
  microphone: boolean;
  camera: boolean;
  screen: boolean;
  cameraStream: MediaStream | null;
  screenStream: MediaStream | null;
};
export type CallState = {
  status: "connecting" | "connected" | "reconnecting" | "ended";
  reason: string | null;
  people: CallPerson[];
  problems: { microphone?: string; camera?: string; screen?: string };
  soundBlocked: boolean;
  endingIn: number | null;
};
export type Call = {
  setMicrophone(on: boolean): Promise<void>;
  setCamera(on: boolean): Promise<void>;
  setScreen(on: boolean): Promise<void>;
  useDevices(ids: { microphoneId?: string; cameraId?: string }): Promise<void>;
  playSound(): Promise<void>;
  leave(): Promise<void>;
};

const CLIENT = "/_firecloud/calls/client.js";

export function useCall() {
  const [state, setState] = useState<CallState | null>(null);
  const [refusal, setRefusal] = useState<string | null>(null);
  const [canShareScreen, setCanShareScreen] = useState(false);
  const call = useRef<Call | null>(null);
  const gone = useRef(false);
  useEffect(() => {
    gone.current = false;
    return () => {
      gone.current = true;
      void call.current?.leave();
    };
  }, []);

  // readCallId asks the App's own route, such as POST /api/lessons/:id/call.
  async function join(readCallId: () => Promise<string>) {
    setRefusal(null);
    try {
      const client = await import(CLIENT);
      setCanShareScreen(client.canShareScreen());
      const id = await readCallId();
      const joined: Call = await client.joinCall(id, {
        microphone: true,
        camera: true,
        onChange: setState,
      });
      call.current = joined;
      if (gone.current) await joined.leave();
    } catch (error) {
      setState(null);
      setRefusal((error as Error).message);
    }
  }
  return { state, refusal, canShareScreen, join, call };
}
```

`onChange` runs with the whole state after every change. Draw from the state, with
`key={person.id}`, and set a stream only when it is another one:

```tsx
function Picture({ stream }: { stream: MediaStream | null }) {
  const video = useRef<HTMLVideoElement>(null);
  useEffect(() => {
    if (video.current && video.current.srcObject !== stream)
      video.current.srcObject = stream;
  }, [stream]);
  return <video ref={video} autoPlay playsInline muted />;
}
```

| In the state   | Meaning                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------- |
| `status`       | `connecting`, `connected`, `reconnecting` or `ended`                                        |
| `reason`       | Why the call ended for this person                                                          |
| `people`       | `id`, `me`, `name`, `key`, `microphone`, `camera`, `screen`, `cameraStream`, `screenStream` |
| `problems`     | Per device, the browser's reason why it did not open, such as `NotAllowedError`             |
| `soundBlocked` | The browser waits for a click before it plays sound                                         |
| `endingIn`     | Seconds until this person leaves because the credits run out, otherwise `null`              |

- The module plays everyone's sound. Mute every video element, or it plays twice.
- `setMicrophone(on)`, `setCamera(on)` and `setScreen(on)` turn a device on or off
  and fail when the person declines. Call `setScreen` straight from a click.
- Offer screen sharing only when `canShareScreen()` is true. Phones cannot.
- `useDevices({ microphoneId, cameraId })` changes devices during a call.
- When `soundBlocked` is true, show a button that calls `playSound()`.
- Closing the page leaves the call. Call `leave()` too when a component unmounts.
- A person can be in the call on two devices. They then appear twice.

## What to show

- Ask for the microphone and camera only after the person pressed a button that
  says so. Someone who declines stays in the call, hears and sees the others.
- Always show whether the microphone and camera are on, and a button to leave.
- While `reconnecting`, keep the picture and say that the connection is coming
  back. The module does it alone. Do not join again.
- When `status` is `ended`, say why, from `reason`:

| `reason`, or the error's `message`                                                    | Show                                         |
| ------------------------------------------------------------------------------------- | -------------------------------------------- |
| `call_left`                                                                           | The page before the call                     |
| `call_ended`, `call_not_found`                                                        | The call is over                             |
| `call_removed`, `call_not_invited`                                                    | They are not in this call                    |
| `call_opened_elsewhere`                                                               | They continued in another window             |
| `call_full`                                                                           | Eight people are in the call already         |
| `call_credits_used`, `insufficient_runtime_credits`, `use_paused`, `daily_share_used` | A way to get credits, or that the owner pays |
| `runtime_actor_required` (`401`)                                                      | The App's sign-in                            |
| `calls_unavailable` (`503`)                                                           | Calls are not available right now            |

## What it costs

Each person's credits pay for the sound and picture they receive. An hour with one
other person costs each about 60 credits with camera and 3 with sound alone, and
a shared screen about 110 more. Each further person adds the same again. Waiting
alone costs nothing. The builder can pay instead: see
`cloudflare-platform-managed-services`. Show a warning while `endingIn` is a number.

## Prove it works

Test in the preview with two signed-in people in two separate browser contexts.
Start Chromium with `--use-fake-device-for-media-stream` and
`--use-fake-ui-for-media-stream`.

- Both see the other's picture move: read `video.currentTime` twice.
- Someone the App did not name is refused.
- Removing a person ends the call on their page, and they cannot come back.
- Declining the microphone and camera still lets a person in.

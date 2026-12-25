---
name: "notifications-part"
description: "The App's tested notifications part as source an App owns: an offer a signed-in person taps to get the App's notifications, and the helper its server sends one with, with which Apps should send them and when."
---

# Notifications part: tell people when something happens

A published App can send its signed-in people notifications: in the browser on
Android and computers, and on iPhone and iPad once the App is on the home
screen. A notification has a title, a line of text, the page of the App a tap
opens and, where the device shows one, a number on the App's icon. Firecloud
keeps where each person can be reached and does the sending, so the App holds
no keys.

The part has two files: `NotificationsOffer`, which a person taps to turn the
App's notifications on or off on this device, and `notify`, which the App's
server sends one with. They are tested: they type-check, pass the App guards,
and each way the offer shows is exercised against the platform's own
addresses. Once placed they are the App's own files.

When calling the binding directly in a new Worker, type it as `Notifications`
from `./firecloud-services` and use `await env.NOTIFICATIONS.send(notification)`.
The supplied `notify` helper also works on earlier hosts and turns service
errors into a result. Use only one of these paths for a given notification.

## Which Apps send them

Send one when something happens while the person is away that they would want
to know about: their order shipped, a booking was confirmed or moved, a reply
arrived, a reminder they set is due, it is their turn in a game. Never send
marketing, and never send one only because the person opened the App.

## Setting it up

Add the binding to `/app/firecloud.json`:

```json
{ "bindings": [{ "type": "notifications", "name": "NOTIFICATIONS" }] }
```

Call `add_notifications_part` with the App's `appHandle`, and `workspaceFingerprint` from
`get_app_workspace_state` as `expectedWorkspaceFingerprint`. It writes both files under the App's root and leaves a file alone when it differs from the tested one.

Without Firecloud's tools, copy the files from the end of this skill, unchanged,
to the paths given above them.

Do not retype the source, and do not write permission, push subscription or
service worker code by hand.

Call it also when the App has the part already. A copy placed before the part
last changed may lack something, and the tool names what: call it again with
`replace: true` to put the tested files in their place. A change made inside
the files is lost, so keep the App's own changes in its pages, server and
stylesheet.

## Where the offer goes

```tsx
import { NotificationsOffer } from "./components/notifications-offer";
```

| Part                 | What it shows                                                                                                | Where it goes                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `NotificationsOffer` | "Turn on notifications", with Turn on; once on, "Notifications are on." with Turn off. It takes `className`. | Where hearing back matters: an order's page, after a booking, the person's settings. |

Give it `name`, the App's name as the person knows it, and `about`, one
sentence on what the App will tell them, such as "We'll tell you when your
order ships." Only a tap on Turn on asks the browser for permission, so the
browser never asks on its own as the page opens.

It shows only to a signed-in person. On iPhone and iPad in the browser it says
to add the App to the home screen and open it from there, so place the install
part from the `install-part` skill near it. In the preview it says
notifications work once the App is published. Where the person blocked them it
says so, and where the browser cannot get them it shows nothing.

## Sending

From the App's server, when the thing has happened:

```ts
import { notify, type NotificationsEnv } from "./lib/notify";

const result = await notify(env, {
  to: order.email,
  title: "Your seeds shipped",
  body: "Two packets of tomato seeds are on their way.",
  url: "/orders/" + order.id,
});
```

`to` is the email the person signs in with, or their id in the App. `title` is
at most 80 characters and `body` at most 240. `url` is a page of this App; a
tap opens it, and the App's first page when it is left out. `badge` sets the
number on the App's icon and 0 clears it. A newer notification with the same
`tag` takes the older one's place.

`notify` never throws. It answers `sent`, with how many of the person's push services
accepted it (not proof the device showed it); `nobody_to_reach`, when the person has not turned notifications on
or is not one of the App's people, and always in the preview; or `failed`, with
`error` in words. Keep the App working whatever it answers: a notification
points to something the App also shows. An App sends at most 20 an hour to one
person and 1,000 an hour in all.

## Limits

The platform's service worker shows the notifications and opens the page a tap
names. An App that registers its own service worker shows them itself: handle
`push`, whose data is JSON with `title`, `body`, `url`, `badge` and `tag`, and
`notificationclick` by opening `url`. Installed Apps use the same binding and
parts on runtime 1.55.0 or later. The runtime keeps keys and subscriptions on
the customer's server and sends directly to browser push services, without a
Firecloud account or relay. Use a secure App address and allow outbound HTTPS
to those providers; the phone or browser also needs its vendor connection. A
fully isolated network cannot deliver background Web Push. Durable Object
alarms can call `notify` directly; a Flow is optional. Notifications are best
effort and cannot guarantee an exact-time audible phone alarm.

## The source

<!-- FIRECLOUD_NOTIFICATIONS_PART_START -->

### `/app/src/components/notifications-offer.tsx`

Holds NotificationsOffer, the offer a signed-in person taps to turn the App's notifications on or off on this device.

```tsx
// Offers a signed-in person the App's notifications on this device. Only a
// tap on Turn on asks the browser for permission; then Firecloud keeps where
// to reach them. On iPhone and iPad it says to open the App from the home
// screen first, and it shows nothing where this browser cannot get them.
// Firecloud-owned, tested source. Style the part through its className prop
// and the App's own stylesheet. Leave the calls as they are.
import { useEffect, useState } from "react";

const WORDS = {
  thisApp: "this App",
  thisAppStart: "This App",
  onFailed: "Notifications could not be turned on. Try again.",
  offFailed: "Notifications could not be turned off. Try again.",
  afterPublish: "Notifications work once {name} is published.",
  homeScreen:
    "To get notifications, add {name} to your home screen, then open it from there.",
  blocked: "Notifications from {name} are blocked in this browser's settings.",
  on: "Notifications are on.",
  turnOff: "Turn off",
  offerTitle: "Turn on notifications",
  offerText: "{name} can tell you when something needs you.",
  turnOn: "Turn on",
};

// Puts each value where its {name} is in the words.
function fill(words: string, values: Record<string, string>) {
  return words.replace(/\{(\w+)\}/g, (_, name: string) => values[name] ?? "");
}

const PATHS = {
  key: "/_firecloud/notifications/key",
  status: "/_firecloud/notifications/status",
  subscribe: "/_firecloud/notifications/subscribe",
  unsubscribe: "/_firecloud/notifications/unsubscribe",
};

type Answer = {
  code?: string;
  error?: string;
  on?: boolean;
  publicKey?: string;
  signedIn?: boolean;
};

async function call(path: string, body?: unknown) {
  const response = await fetch(path, {
    body: body === undefined ? undefined : JSON.stringify(body),
    credentials: "include",
    headers: body === undefined ? {} : { "content-type": "application/json" },
    method: body === undefined ? "GET" : "POST",
  });
  const answer = (await response.json().catch(() => ({}))) as Answer;
  return { answer, ok: response.ok };
}

// A page shown inside another one, such as Firecloud's preview.
function framed() {
  try {
    return window.top !== window.self;
  } catch {
    return true;
  }
}

function installed() {
  try {
    return (
      window.matchMedia("(display-mode: standalone)").matches ||
      (navigator as Navigator & { standalone?: boolean }).standalone === true
    );
  } catch {
    return false;
  }
}

// iPhone and iPad give notifications only to an App opened from the home
// screen. An iPad asks for the computer version of pages, so it names itself
// a Mac with touch.
function needsHomeScreen() {
  const apple =
    /iPhone|iPad|iPod/.test(navigator.userAgent) ||
    (navigator.platform === "MacIntel" && navigator.maxTouchPoints > 1);
  return apple && !installed();
}

function supported() {
  return (
    "serviceWorker" in navigator &&
    "PushManager" in window &&
    "Notification" in window
  );
}

function keyBytes(key: string) {
  const text = atob(key.replace(/-/g, "+").replace(/_/g, "/"));
  return Uint8Array.from(text, (letter) => letter.charCodeAt(0));
}

// A browser that does not say which key it subscribed with is taken at its
// word.
function sameKey(subscription: PushSubscription, key: string) {
  const current = subscription.options.applicationServerKey;
  if (!current) return true;
  const had = new Uint8Array(current);
  const wanted = keyBytes(key);
  return (
    had.length === wanted.length &&
    had.every((value, index) => value === wanted[index])
  );
}

// Tells Firecloud where this browser can be reached, for whoever is signed in.
async function subscribe(key: string) {
  const registration = await navigator.serviceWorker.ready;
  let subscription = await registration.pushManager.getSubscription();
  if (subscription && !sameKey(subscription, key)) {
    await call(PATHS.unsubscribe, { endpoint: subscription.endpoint });
    await subscription.unsubscribe();
    subscription = null;
  }
  subscription ??= await registration.pushManager.subscribe({
    applicationServerKey: keyBytes(key),
    userVisibleOnly: true,
  });
  return call(PATHS.subscribe, { subscription: subscription.toJSON() });
}

type Shown = "add-to-home-screen" | "after-publish" | "blocked" | "off" | "on";

let senderKey = "";

async function check(): Promise<Shown | null> {
  if (framed()) return "after-publish";
  const [status, key] = await Promise.all([
    call(PATHS.status, {}),
    call(PATHS.key),
  ]);
  if (status.answer.code === "notifications_after_publish")
    return "after-publish";
  if (!status.ok || !status.answer.signedIn) return null;
  if (needsHomeScreen()) return "add-to-home-screen";
  if (!supported() || !key.answer.publicKey) return null;
  senderKey = key.answer.publicKey;
  if (Notification.permission === "denied") return "blocked";
  const registration = await navigator.serviceWorker.ready;
  const subscription = await registration.pushManager.getSubscription();
  if (!subscription) return "off";
  // The browser may have been turned on by someone else signed in before.
  const mine = await call(PATHS.status, { endpoint: subscription.endpoint });
  if (!mine.answer.on) return "off";
  if (
    Notification.permission === "granted" &&
    !sameKey(subscription, senderKey)
  )
    return (await subscribe(senderKey)).ok ? "on" : "off";
  return "on";
}

/**
 * The offer to turn on the App's notifications on this device, and to turn
 * them off again. Place it where getting told about something matters to the
 * person: their orders, bookings, replies or reminders. It shows only to a
 * signed-in person.
 */
export function NotificationsOffer(props: {
  // What the App will tell them, such as "We'll tell you when your order ships."
  about?: string;
  className?: string;
  // The App's name, as the person knows it.
  name?: string;
}) {
  const [shown, setShown] = useState<Shown | null>(null);
  const [busy, setBusy] = useState(false);
  const [problem, setProblem] = useState("");
  const name = props.name || WORDS.thisApp;

  useEffect(() => {
    let live = true;
    check().then(
      (next) => live && setShown(next),
      () => live && setShown(null),
    );
    return () => {
      live = false;
    };
  }, []);

  async function turnOn() {
    setBusy(true);
    setProblem("");
    try {
      // The browser asks the person now, from their tap, before anything
      // else is waited for.
      const permission = await Notification.requestPermission();
      if (permission !== "granted") {
        setShown(permission === "denied" ? "blocked" : "off");
        return;
      }
      const saved = await subscribe(senderKey);
      if (saved.ok) setShown("on");
      else setProblem(saved.answer.error || WORDS.onFailed);
    } catch {
      setProblem(WORDS.onFailed);
    } finally {
      setBusy(false);
    }
  }

  async function turnOff() {
    setBusy(true);
    setProblem("");
    try {
      const registration = await navigator.serviceWorker.ready;
      const subscription = await registration.pushManager.getSubscription();
      if (subscription) {
        await call(PATHS.unsubscribe, { endpoint: subscription.endpoint });
        await subscription.unsubscribe();
      }
      setShown("off");
    } catch {
      setProblem(WORDS.offFailed);
    } finally {
      setBusy(false);
    }
  }

  if (!shown) return null;
  if (shown === "after-publish")
    return (
      <p className={props.className}>{fill(WORDS.afterPublish, { name })}</p>
    );
  if (shown === "add-to-home-screen")
    return (
      <p className={props.className}>{fill(WORDS.homeScreen, { name })}</p>
    );
  if (shown === "blocked")
    return <p className={props.className}>{fill(WORDS.blocked, { name })}</p>;
  return (
    <div className={props.className}>
      {shown === "on" ? (
        <>
          <p>{WORDS.on}</p>
          <button type="button" disabled={busy} onClick={turnOff}>
            {WORDS.turnOff}
          </button>
        </>
      ) : (
        <>
          <p>
            <strong>{WORDS.offerTitle}</strong>
          </p>
          <p>
            {props.about ||
              fill(WORDS.offerText, { name: props.name || WORDS.thisAppStart })}
          </p>
          <button type="button" disabled={busy} onClick={turnOn}>
            {WORDS.turnOn}
          </button>
        </>
      )}
      {problem ? <p role="alert">{problem}</p> : null}
    </div>
  );
}
```

### `/app/src/lib/notify.ts`

Holds notify, which the App's server sends one of its people a notification with.

```ts
// Sends one of the App's signed-in people a notification from the App's
// server. Firecloud keeps where each person can be reached and does the
// sending, so the App holds no keys. It needs the Notifications binding in
// firecloud.json: { "type": "notifications", "name": "NOTIFICATIONS" }.
// Firecloud-owned, tested source. Leave the call as it is.

export interface NotificationsEnv {
  NOTIFICATIONS: {
    fetch(input: string, init?: RequestInit): Promise<Response>;
  };
  NOTIFICATIONS_CONFIG: string;
}

export type AppNotification = {
  // The person: the email they sign in with, or their id in the App.
  to: string;
  // At most 80 characters.
  title: string;
  // At most 240 characters.
  body?: string;
  // The page of the App a tap opens, such as "/orders/42"; its first page if
  // left out.
  url?: string;
  // The number on the App's icon, where the device shows one; 0 clears it.
  badge?: number;
  // A newer notification with the same tag takes the older one's place.
  tag?: string;
};

export type NotifyResult = {
  // sent: accepted by at least one push service, not proof it was shown.
  // nobody_to_reach: they have not turned notifications on, or are not one of the App's
  // people; a preview always answers this. failed: error says why.
  status: "sent" | "nobody_to_reach" | "failed";
  // How many push services accepted the message for this person's devices.
  sent: number;
  error?: string;
};

const NOT_SENT = "The notification was not sent.";
const NO_BINDING =
  'Notifications need { "type": "notifications", "name": "NOTIFICATIONS" } in firecloud.json\'s bindings.';

/** Sends the notification; it answers what became of it and never throws. */
export async function notify(
  env: NotificationsEnv,
  notification: AppNotification,
): Promise<NotifyResult> {
  if (!env.NOTIFICATIONS)
    return { error: NO_BINDING, sent: 0, status: "failed" };
  try {
    const response = await env.NOTIFICATIONS.fetch(
      "https://notifications.firecloud.internal/v1/notifications/send",
      {
        body: JSON.stringify(notification),
        headers: {
          "content-type": "application/json",
          "X-Firecloud-Notifications-Config": env.NOTIFICATIONS_CONFIG,
        },
        method: "POST",
      },
    );
    const result = (await response.json().catch(() => null)) as {
      error?: string;
      sent?: number;
      status?: string;
    } | null;
    if (result?.status === "sent" || result?.status === "nobody_to_reach")
      return { sent: result.sent ?? 0, status: result.status };
    return { error: result?.error || NOT_SENT, sent: 0, status: "failed" };
  } catch {
    return { error: NOT_SENT, sent: 0, status: "failed" };
  }
}
```

<!-- FIRECLOUD_NOTIFICATIONS_PART_END -->

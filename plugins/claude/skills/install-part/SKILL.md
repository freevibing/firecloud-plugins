---
name: "install-part"
description: "The App's tested install part as source an App owns: an offer to install the App on a phone or computer, with which Apps should offer it and when."
---

# Install part: offer to install the App

Every published App can be installed: the platform gives it an install file,
an icon and an offline page. Installed, it opens from the home screen or the
computer's app list in its own window, like any other app. Android and
computers can install it from the browser's install prompt. On iPhone and iPad
the person takes two short steps: Share, then Add to Home Screen.

The install part offers this at a moment the App chooses. It is tested: it
type-checks, it passes the App guards, and each way it shows is exercised. It
is plain React and follows the App's text colour and font. Once placed it is
the App's own file.

## Which Apps offer it

Offer it in an App people come back to: a tracker, a journal, a habit or
workout log, a shop for regulars, a booking page for a regular appointment, a
team tool, a game. Leave it out of a page read once: a landing page, a
portfolio, an event page, a form filled in once.

## When it shows

Show it after the person did something worth coming back to: their first saved
entry, an order, a booking, joining a team, a finished game. Never on the first
screen of a first visit, and never over what they are doing. Put it in the
page, below the confirmation of what they just did.

It shows only where this browser can install the App, and renders nothing
elsewhere: the App is already installed, the page is inside Firecloud's
preview, or the browser has no way to install it. Once the person says Not
now, or follows the iPhone steps, it stays away on this address.

## Placing it

Call `add_install_part` with the App's `appHandle`, and `workspaceFingerprint` from
`get_app_workspace_state` as `expectedWorkspaceFingerprint`. It writes the file under the App's root and leaves it alone when it differs from the tested one.

Without Firecloud's tools, copy the file from the end of this skill, unchanged,
to the path given above it.

Do not retype the source, and do not write install prompt or Add to Home Screen
code by hand.

Call it also when the App has the part already. A copy placed before the part
last changed may lack something, and the tool names what: call it again with
`replace: true` to put the tested file in its place. A change made inside the
file is lost, so keep the App's own changes in its pages and stylesheet.

## The part

```tsx
import { InstallOffer } from "./components/install-offer";
```

| Part           | What it shows                                                                                                                                    | Where it goes                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| `InstallOffer` | "Install", with Install and Not now. Install opens the browser's install prompt, or on iPhone and iPad the Share, then Add to Home Screen steps. | Below the confirmation of something worth coming back to. |

It takes `className` and `name`, the App's name as the person knows it.
`isInstalled()`, from the same file, is true when the page runs as the
installed App, for an App that shows something else there.

## The source

<!-- FIRECLOUD_INSTALL_PART_START -->

### `/app/src/components/install-offer.tsx`

Holds InstallOffer, the offer to install the App, with the browser's install prompt and the iPhone steps.

```tsx
// Offers to install this App on the person's phone or computer: the browser's
// own install prompt where it has one, and on iPhone and iPad the two steps in
// the Share menu. It stays away once the App is installed, where this browser
// cannot install it, and after the person says Not now.
// Firecloud-owned, tested source. Style the part through its className prop
// and the App's own stylesheet. Leave the calls as they are.
import { useEffect, useState } from "react";

const WORDS = {
  thisApp: "this App",
  addNamed: "Add {name}",
  addTitle: "Add {name} to your home screen",
  tapShare: "Tap Share",
  tapShareAfter: ". If you don't see it, tap ··· first.",
  chooseAdd: "Choose Add to Home Screen, further down the list.",
  ok: "OK",
  installTitle: "Install {name}",
  openLikeApp: "Open it like any other app on this device.",
  install: "Install",
  notNow: "Not now",
};

// Puts each value where its {name} is in the words.
function fill(words: string, values: Record<string, string>) {
  return words.replace(/\{(\w+)\}/g, (_, name: string) => values[name] ?? "");
}

type InstallPrompt = Event & {
  prompt: () => Promise<void>;
  userChoice: Promise<{ outcome: "accepted" | "dismissed" }>;
};

// The browser offers to install once, as the App loads: keep that offer for
// the moment the App shows the part.
let waiting: InstallPrompt | null = null;
const watching = new Set<() => void>();

function changed() {
  for (const update of watching) update();
}

if (typeof window !== "undefined") {
  window.addEventListener("beforeinstallprompt", (event) => {
    event.preventDefault();
    waiting = event as InstallPrompt;
    changed();
  });
  window.addEventListener("appinstalled", () => {
    waiting = null;
    changed();
  });
}

/** True when this page runs as the installed App. */
export function isInstalled() {
  try {
    return (
      window.matchMedia("(display-mode: standalone)").matches ||
      (navigator as Navigator & { standalone?: boolean }).standalone === true
    );
  } catch {
    return false;
  }
}

// iPhone and iPad, where a person adds the App from the Share menu. An iPad
// asks for the computer version of pages, so it names itself a Mac with touch.
function addsFromShareMenu() {
  return (
    /iPhone|iPad|iPod/.test(navigator.userAgent) ||
    (navigator.platform === "MacIntel" && navigator.maxTouchPoints > 1)
  );
}

// A page shown inside another one, such as Firecloud's preview, cannot be
// installed.
function framed() {
  try {
    return window.top !== window.self;
  } catch {
    return true;
  }
}

// Kept on this address once the person answers, so the offer stays away.
const ANSWER_COOKIE = "install_offer";

function answered() {
  try {
    return document.cookie
      .split("; ")
      .some((entry) => entry.startsWith(ANSWER_COOKIE + "="));
  } catch {
    return false;
  }
}

function remember() {
  try {
    document.cookie =
      ANSWER_COOKIE + "=answered; path=/; max-age=31536000; samesite=lax";
  } catch {
    // A browser that keeps nothing offers again next time.
  }
}

function ShareIcon() {
  return (
    <svg
      aria-hidden="true"
      width="1em"
      height="1em"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      strokeWidth="2"
      strokeLinecap="round"
      strokeLinejoin="round"
      style={{ verticalAlign: "-0.15em" }}
    >
      <path d="M12 3v12M7.5 7.5 12 3l4.5 4.5M8 10H6v11h12V10h-2" />
    </svg>
  );
}

/**
 * The offer to install the App. Place it where a person has just done
 * something worth coming back to, not on the first screen of a first visit.
 * It shows only where this browser can install the App.
 */
export function InstallOffer(props: {
  className?: string;
  // The App's name, as the person knows it.
  name?: string;
}) {
  const [way, setWay] = useState<"prompt" | "share-menu" | null>(null);
  const [steps, setSteps] = useState(false);

  useEffect(() => {
    if (isInstalled() || framed() || answered()) return;
    if (addsFromShareMenu()) {
      setWay("share-menu");
      return;
    }
    const update = () => setWay(waiting && !isInstalled() ? "prompt" : null);
    update();
    watching.add(update);
    return () => {
      watching.delete(update);
    };
  }, []);

  if (!way) return null;
  const name = props.name || WORDS.thisApp;

  function close() {
    remember();
    setWay(null);
  }

  async function install() {
    if (way === "share-menu") {
      setSteps(true);
      return;
    }
    const offer = waiting;
    if (!offer) return;
    // The browser lets each offer be used once.
    waiting = null;
    try {
      await offer.prompt();
      const choice = await offer.userChoice;
      if (choice.outcome !== "accepted") remember();
    } catch {
      // The browser withdrew the offer: nothing to show.
    }
    setWay(null);
    changed();
  }

  if (steps) {
    return (
      <div
        className={props.className}
        role="dialog"
        aria-label={fill(WORDS.addNamed, { name })}
      >
        <p>
          <strong>{fill(WORDS.addTitle, { name })}</strong>
        </p>
        <ol>
          <li>
            {WORDS.tapShare} <ShareIcon />
            {WORDS.tapShareAfter}
          </li>
          <li>{WORDS.chooseAdd}</li>
        </ol>
        <button type="button" onClick={close}>
          {WORDS.ok}
        </button>
      </div>
    );
  }

  return (
    <div className={props.className}>
      <p>
        <strong>{fill(WORDS.installTitle, { name })}</strong>
      </p>
      <p>{WORDS.openLikeApp}</p>
      <button type="button" onClick={install}>
        {WORDS.install}
      </button>{" "}
      <button type="button" onClick={close}>
        {WORDS.notNow}
      </button>
    </div>
  );
}
```

<!-- FIRECLOUD_INSTALL_PART_END -->

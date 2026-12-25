---
name: "sign-in-parts"
description: "The App's tested sign-in parts as source an App owns: signing in with a passkey, the offer to save one after an email code, the list of saved passkeys, and Continue with Google or Microsoft, with how each is used."
---

# Sign-in parts: passkeys, Google and Microsoft

Activate the `cloudflare-platform-managed-service-auth` skill first: it says
how the App's sign-in works. This skill says how the sign-in parts are used
and holds their source.

A passkey lets a returning visitor sign in with their face, fingerprint or
screen lock instead of an emailed code. It belongs to the App's own address
and signs in to this App alone, with the same session and roles an email code
gives. The platform keeps the passkeys and checks them; the App only shows the
parts.

The parts are tested: they type-check, they pass the App guards, and each one
is exercised against the platform's passkey calls. They are plain React and
follow the App's text colour and font. Once placed they are the App's own
file.

## Placing them

Call `add_sign_in_parts` with the App's `appHandle`, and `workspaceFingerprint` from
`get_app_workspace_state` as `expectedWorkspaceFingerprint`. It writes the files under the App's root and leaves each alone when it differs from the tested one.

Without Firecloud's tools, copy the files from the end of this skill, unchanged,
to the paths given above them.

Do not retype the source, and do not write passkey, WebAuthn or OAuth code by
hand.

Call it also when the App has the parts already. A copy placed before a part
existed lacks it, and the tool names what the copy lacks: call it again with
`replace: true` to put the tested file in its place. A change made inside the
file is lost, so keep the App's own changes in its pages and stylesheet.

## The parts

```tsx
import {
  PasskeyList,
  PasskeySignIn,
  SavePasskeyOffer,
} from "./components/passkeys";
import { ProviderSignIn } from "./components/provider-sign-in";
```

| Part               | What it shows                                                                                      | Where it goes                                       |
| ------------------ | -------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `PasskeySignIn`    | A "Sign in with a passkey" button.                                                                 | Beside the email form of the sign-in screen.        |
| `SavePasskeyOffer` | After an email-code sign-in, an offer to save a passkey, with "Not now". It stays away after that. | A page people see after signing in.                 |
| `PasskeyList`      | The person's passkeys, each with Remove, and "Add a passkey".                                      | The account page, beside the visible Sign out link. |
| `ProviderSignIn`   | "Continue with Google" and "Continue with Microsoft", for each provider the App turned on.         | Beside the email form of the sign-in screen.        |

Each part takes `className`. `PasskeySignIn` also takes `redirectTo`, the
same-origin address to open after signing in, and `onSignedIn`, called
instead when the App refreshes its own session state. `ProviderSignIn` takes
`redirectTo`, by default the page it is on, and `onEmailToConfirm`, called
with the email to fill in the email form when a code is still needed.

## Google and Microsoft

`ProviderSignIn` shows a button for each provider turned on in
`/app/firecloud.json` `"signIn": { "providers": [...] }`, and nothing when
none is. The visitor signs in on the provider's page and comes back signed in.
The first time with Microsoft, or with an email Google did not confirm, the
part says to sign in once with an email code; after that, the button signs
them straight in. Inside a frame the provider's page opens in a new tab.

## Keep the email form

Each part shows only where this browser and the App's address can use
passkeys, and renders nothing elsewhere: an older browser, an address where
passkeys are not offered, or a server of the App's own. So the email form
stays: a person with no passkey, or on another device, signs in with a code,
and the offer to save a passkey comes after.

When the App moves to another address, passkeys saved on the old one do not
work there. The parts fall back to the email code and offer to save a new
passkey.

Inside a frame where the browser keeps no sign-in, `PasskeySignIn` shows the
same link that opens the App in a new tab as the email form does.

<!-- FIRECLOUD_SIGN_IN_PARTS_START -->

### `/app/src/components/passkeys.tsx`

Holds PasskeySignIn, SavePasskeyOffer and PasskeyList, with the passkey calls they make.

```tsx
// Passkeys for this App's visitors: signing in with one, saving one after an
// email code, and seeing and removing them. A passkey belongs to this App's
// address and signs in to this App alone, with the same session an email
// code gives.
// Firecloud-owned, tested source. Style the parts through their className
// props and the App's own stylesheet. Leave the calls as they are.
import { useEffect, useState } from "react";

export type SavedPasskey = {
  createdAt: number;
  id: string;
  lastUsedAt: number | null;
  name: string;
  // Kept by the person's password manager, so it is on their other devices too.
  synced: boolean;
};

const PASSKEY_PATH = "/_firecloud/auth/passkey";
const SESSION_PATH = "/_firecloud/auth/session";
const WORDS = {
  tryAgain: "That did not work. Please try again.",
  notUsable:
    "This passkey could not be used. Please try again, or use your email.",
  alreadyKept: "This device already keeps a passkey for you.",
  notSaved: "The passkey could not be saved. Please try again.",
  signingIn: "Signing in…",
  signIn: "Sign in with a passkey",
  openInNewTab: "Open this App in a new tab",
  saved: "Passkey saved. Next time, sign in with it.",
  offerTitle: "Sign in faster next time",
  offerText:
    "Save a passkey on this device and sign in with your face, fingerprint or screen lock instead of a code.",
  saving: "Saving…",
  save: "Save a passkey",
  notNow: "Not now",
  none: "No passkeys yet.",
  added: "Added {day}",
  lastUsed: ", last used {day}",
  removeNamed: "Remove {name}",
  remove: "Remove",
  add: "Add a passkey",
};

// Puts each value where its {name} is in the words.
function fill(words: string, values: Record<string, string>) {
  return words.replace(/\{(\w+)\}/g, (_, name: string) => values[name] ?? "");
}

export class PasskeyError extends Error {
  code: string | null;
  status: number;
  constructor(message: string, status: number, code: string | null = null) {
    super(message);
    this.name = "PasskeyError";
    this.code = code;
    this.status = status;
  }
}

async function call<T>(path: string, body?: Record<string, unknown>) {
  const response = await fetch(PASSKEY_PATH + path, {
    method: body === undefined ? "GET" : "POST",
    credentials: "include",
    headers:
      body === undefined
        ? { Accept: "application/json" }
        : { Accept: "application/json", "Content-Type": "application/json" },
    body: body === undefined ? undefined : JSON.stringify(body),
  });
  const answer = (await response.json().catch(() => null)) as
    (T & { code?: string; error?: string }) | null;
  if (!response.ok || !answer) {
    throw new PasskeyError(
      answer?.error ?? WORDS.tryAgain,
      response.status,
      answer?.code ?? null,
    );
  }
  return answer;
}

/** Whether this browser can use passkeys at all. */
export function canUsePasskeys() {
  return (
    typeof window !== "undefined" &&
    typeof window.PublicKeyCredential === "function" &&
    Boolean(navigator.credentials)
  );
}

function bytes(text: string) {
  const base64 = text.replace(/-/g, "+").replace(/_/g, "/");
  const padded = base64 + "===".slice((base64.length + 3) % 4);
  const binary = atob(padded);
  const out = new Uint8Array(binary.length);
  for (let index = 0; index < binary.length; index += 1) {
    out[index] = binary.charCodeAt(index);
  }
  return out;
}

function text(buffer: ArrayBuffer | null) {
  if (!buffer) return undefined;
  let binary = "";
  for (const byte of new Uint8Array(buffer))
    binary += String.fromCharCode(byte);
  return btoa(binary)
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=+$/, "");
}

type CredentialJSON = {
  id: string;
  transports?: string[];
  type: "public-key";
};

function credentials(list: CredentialJSON[] | undefined) {
  return (list ?? []).map((credential) => ({
    id: bytes(credential.id),
    transports: credential.transports as AuthenticatorTransport[] | undefined,
    type: credential.type,
  }));
}

type SignInOptionsJSON = Omit<
  PublicKeyCredentialRequestOptions,
  "allowCredentials" | "challenge"
> & { allowCredentials?: CredentialJSON[]; challenge: string };

type SaveOptionsJSON = Omit<
  PublicKeyCredentialCreationOptions,
  "challenge" | "excludeCredentials" | "user"
> & {
  challenge: string;
  excludeCredentials?: CredentialJSON[];
  user: { displayName: string; id: string; name: string };
};

function answerOf(credential: PublicKeyCredential) {
  const response = credential.response as AuthenticatorResponse & {
    attestationObject?: ArrayBuffer;
    authenticatorData?: ArrayBuffer;
    getTransports?: () => string[];
    signature?: ArrayBuffer;
    userHandle?: ArrayBuffer | null;
  };
  return {
    authenticatorAttachment: credential.authenticatorAttachment ?? undefined,
    clientExtensionResults: credential.getClientExtensionResults(),
    id: credential.id,
    rawId: text(credential.rawId),
    response: response.attestationObject
      ? {
          attestationObject: text(response.attestationObject),
          clientDataJSON: text(response.clientDataJSON),
          transports: response.getTransports?.() ?? [],
        }
      : {
          authenticatorData: text(response.authenticatorData ?? null),
          clientDataJSON: text(response.clientDataJSON),
          signature: text(response.signature ?? null),
          userHandle: text(response.userHandle ?? null),
        },
    type: credential.type,
  };
}

/** Closed by the person, timed out, or replaced by a newer question. */
function dismissed(error: unknown) {
  const name = (error as { name?: string } | null)?.name;
  return name === "NotAllowedError" || name === "AbortError";
}

type SignInQuestion = { askedAt: number; options: SignInOptionsJSON };

// A question is good for five minutes; one older than four is asked again.
const QUESTION_KEPT_MS = 4 * 60 * 1000;

function askToSignIn(): Promise<SignInQuestion> {
  return call<{ options: SignInOptionsJSON }>("/sign-in/options", {}).then(
    ({ options }) => ({ askedAt: Date.now(), options }),
  );
}

/**
 * Asks for one of this App's passkeys and signs in with it. Null when the
 * person closes the question.
 */
export async function signInWithPasskey(
  redirectTo?: string,
  question?: SignInQuestion | null,
) {
  const asked =
    question && Date.now() - question.askedAt < QUESTION_KEPT_MS
      ? question
      : await askToSignIn();
  let credential: Credential | null;
  try {
    credential = await navigator.credentials.get({
      publicKey: {
        ...asked.options,
        allowCredentials: credentials(asked.options.allowCredentials),
        challenge: bytes(asked.options.challenge),
      },
    });
  } catch (error) {
    if (dismissed(error)) return null;
    throw new PasskeyError(WORDS.notUsable, 0);
  }
  if (!credential) return null;
  const signedIn = await call<{ redirectTo: string }>("/sign-in", {
    answer: answerOf(credential as PublicKeyCredential),
    redirectTo,
  });
  remember(SAVED_HERE);
  return signedIn;
}

/** Saves a new passkey on this device for the signed-in visitor. Null when they close the question. */
export async function savePasskey() {
  const { options } = await call<{ options: SaveOptionsJSON }>(
    "/add/options",
    {},
  );
  let credential: Credential | null;
  try {
    credential = await navigator.credentials.create({
      publicKey: {
        ...options,
        challenge: bytes(options.challenge),
        excludeCredentials: credentials(options.excludeCredentials),
        user: { ...options.user, id: bytes(options.user.id) },
      },
    });
  } catch (error) {
    if ((error as { name?: string } | null)?.name === "InvalidStateError") {
      remember(SAVED_HERE);
      throw new PasskeyError(WORDS.alreadyKept, 0);
    }
    if (dismissed(error)) return null;
    throw new PasskeyError(WORDS.notSaved, 0);
  }
  if (!credential) return null;
  const { passkey } = await call<{ passkey: SavedPasskey }>("/add", {
    answer: answerOf(credential as PublicKeyCredential),
  });
  remember(SAVED_HERE);
  return passkey;
}

export async function listPasskeys() {
  return (await call<{ passkeys: SavedPasskey[] }>("/list")).passkeys;
}

export async function removePasskey(id: string) {
  await call("/remove", { id });
}

// What this browser remembers on this address: that a passkey is saved here,
// or that the visitor said not now. A new address remembers neither, so the
// offer comes back after the App moves to one.
const OFFER_COOKIE = "passkey_offer";
const SAVED_HERE = "saved";
const NOT_NOW = "not-now";

function remembered() {
  try {
    const saved = document.cookie
      .split("; ")
      .find((entry) => entry.startsWith(OFFER_COOKIE + "="));
    return saved ? saved.slice(OFFER_COOKIE.length + 1) : null;
  } catch {
    return null;
  }
}

function remember(answer: string) {
  try {
    document.cookie =
      OFFER_COOKIE + "=" + answer + "; path=/; max-age=31536000; samesite=lax";
  } catch {
    // A browser that keeps nothing asks again next time.
  }
}

async function signedIn() {
  const response = await fetch(SESSION_PATH, { credentials: "include" });
  const session = (await response.json().catch(() => null)) as {
    authenticated?: boolean;
  } | null;
  return Boolean(response.ok && session?.authenticated);
}

function errorText(error: unknown) {
  return error instanceof PasskeyError ? error.message : WORDS.tryAgain;
}

/**
 * The passkey button for the App's sign-in screen, beside the email form.
 * It shows only where this browser and this address can use passkeys, so
 * the email form stays the way in everywhere else.
 */
export function PasskeySignIn(props: {
  className?: string;
  // Called after signing in, with where to go; left out, the page goes there.
  onSignedIn?: (redirectTo: string) => void;
  redirectTo?: string;
}) {
  const [question, setQuestion] = useState<SignInQuestion | null>(null);
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [notKept, setNotKept] = useState(false);

  useEffect(() => {
    if (!canUsePasskeys()) return;
    let current = true;
    askToSignIn().then(
      (asked) => {
        if (current) setQuestion(asked);
      },
      () => {
        // Passkeys are not offered on this address: the email form stays.
      },
    );
    return () => {
      current = false;
    };
  }, []);

  if (!question) return null;

  async function signIn() {
    setBusy(true);
    setError(null);
    setNotKept(false);
    try {
      const done = await signInWithPasskey(props.redirectTo, question);
      if (done) {
        if (props.onSignedIn) props.onSignedIn(done.redirectTo);
        else window.location.assign(done.redirectTo);
        return;
      }
    } catch (failed) {
      setNotKept(
        failed instanceof PasskeyError && failed.code === "sign_in_not_kept",
      );
      setError(errorText(failed));
    } finally {
      setBusy(false);
    }
    // Each question is answered once: ask the next one.
    askToSignIn().then(setQuestion, () => setQuestion(null));
  }

  return (
    <div className={props.className}>
      <button type="button" disabled={busy} onClick={signIn}>
        {busy ? WORDS.signingIn : WORDS.signIn}
      </button>
      {error ? (
        <p role="alert">
          {error}
          {notKept ? (
            <>
              {" "}
              <a href={window.location.href} target="_blank" rel="noreferrer">
                {WORDS.openInNewTab}
              </a>
            </>
          ) : null}
        </p>
      ) : null}
    </div>
  );
}

/**
 * Offers a signed-in visitor to save a passkey, so next time they sign in
 * with one touch. Place it on a page they see after signing in. It shows
 * once per browser: after a passkey is saved or used here, or "Not now",
 * it stays away.
 */
export function SavePasskeyOffer(props: { className?: string }) {
  const [shown, setShown] = useState(false);
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [saved, setSaved] = useState(false);

  useEffect(() => {
    if (!canUsePasskeys() || remembered()) return;
    let current = true;
    signedIn()
      .then((yes) => (yes ? listPasskeys().then(() => true) : false))
      .then(
        (offer) => {
          if (current && offer) setShown(true);
        },
        () => {
          // Passkeys are not offered on this address.
        },
      );
    return () => {
      current = false;
    };
  }, []);

  if (!shown) return null;

  async function save() {
    setBusy(true);
    setError(null);
    try {
      if (await savePasskey()) setSaved(true);
    } catch (failed) {
      setError(errorText(failed));
    } finally {
      setBusy(false);
    }
  }

  if (saved) {
    return (
      <div className={props.className} role="status">
        <p>{WORDS.saved}</p>
      </div>
    );
  }

  return (
    <div className={props.className}>
      <p>
        <strong>{WORDS.offerTitle}</strong>
      </p>
      <p>{WORDS.offerText}</p>
      <button type="button" disabled={busy} onClick={save}>
        {busy ? WORDS.saving : WORDS.save}
      </button>{" "}
      <button
        type="button"
        disabled={busy}
        onClick={() => {
          remember(NOT_NOW);
          setShown(false);
        }}
      >
        {WORDS.notNow}
      </button>
      {error ? <p role="alert">{error}</p> : null}
    </div>
  );
}

function day(ms: number) {
  return new Date(ms).toLocaleDateString(undefined, {
    day: "numeric",
    month: "short",
    year: "numeric",
  });
}

/**
 * The signed-in visitor's passkeys for this App, each with Remove, and a
 * button to save another. Place it on the App's account or settings page.
 */
export function PasskeyList(props: { className?: string }) {
  const [passkeys, setPasskeys] = useState<SavedPasskey[] | null>(null);
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let current = true;
    listPasskeys().then(
      (list) => {
        if (current) setPasskeys(list);
      },
      () => {
        // Signed out, or passkeys are not offered on this address.
      },
    );
    return () => {
      current = false;
    };
  }, []);

  if (!passkeys) return null;

  async function act(change: () => Promise<unknown>) {
    setBusy(true);
    setError(null);
    try {
      await change();
      setPasskeys(await listPasskeys());
    } catch (failed) {
      setError(errorText(failed));
    } finally {
      setBusy(false);
    }
  }

  return (
    <div className={props.className}>
      {passkeys.length === 0 ? (
        <p>{WORDS.none}</p>
      ) : (
        <ul>
          {passkeys.map((passkey) => (
            <li key={passkey.id}>
              <span>{passkey.name}</span>{" "}
              <small>
                {fill(WORDS.added, { day: day(passkey.createdAt) })}
                {passkey.lastUsedAt
                  ? fill(WORDS.lastUsed, { day: day(passkey.lastUsedAt) })
                  : ""}
              </small>{" "}
              <button
                type="button"
                disabled={busy}
                aria-label={fill(WORDS.removeNamed, { name: passkey.name })}
                onClick={() => act(() => removePasskey(passkey.id))}
              >
                {WORDS.remove}
              </button>
            </li>
          ))}
        </ul>
      )}
      {canUsePasskeys() ? (
        <button type="button" disabled={busy} onClick={() => act(savePasskey)}>
          {WORDS.add}
        </button>
      ) : null}
      {error ? <p role="alert">{error}</p> : null}
    </div>
  );
}
```

### `/app/src/components/provider-sign-in.tsx`

Holds ProviderSignIn, the Continue with Google and Microsoft buttons, with the call it makes.

```tsx
// Google and Microsoft for this App's visitors, through Firecloud: a button
// for each provider the App turned on in firecloud.json. The visitor signs in
// on the provider's page and comes back to this App's address signed in, with
// the same session an email code gives. The first time, Microsoft, or an
// email Google did not confirm, needs one email code to finish.
// Firecloud-owned, tested source. Style the part through its className prop
// and the App's own stylesheet. Leave the calls as they are.
import { useEffect, useState } from "react";

export type SignInProviderOption = {
  id: string;
  name: string;
  // Where its button posts; the platform answers it.
  start: string;
};

export type ProviderOptions = {
  // An email to finish with by code, when one is still needed.
  email: string | null;
  // What happened on the last try, such as a code still needed to finish.
  notice: string | null;
  providers: SignInProviderOption[];
};

const OPTIONS_PATH = "/_firecloud/auth/provider/options";
const WORDS = {
  continueWith: "Continue with {provider}",
};

// Puts each value where its {name} is in the words.
function fill(words: string, values: Record<string, string>) {
  return words.replace(/\{(\w+)\}/g, (_, name: string) => values[name] ?? "");
}
const NONE: ProviderOptions = { email: null, notice: null, providers: [] };

/** The providers this App offers, and what happened on the last try. */
export async function loadProviderOptions(): Promise<ProviderOptions> {
  const response = await fetch(OPTIONS_PATH, {
    credentials: "include",
    headers: { Accept: "application/json" },
  });
  const answer = (await response
    .json()
    .catch(() => null)) as Partial<ProviderOptions> | null;
  if (!response.ok || !answer) return NONE;
  return {
    email: answer.email ?? null,
    notice: answer.notice ?? null,
    providers: answer.providers ?? [],
  };
}

// The providers' pages do not open inside another page.
function framed() {
  try {
    return window.top !== window.self;
  } catch {
    return true;
  }
}

function here() {
  return (
    window.location.pathname + window.location.search + window.location.hash
  );
}

/**
 * "Continue with Google" and "Continue with Microsoft" for the App's sign-in
 * screen, beside the email form. It shows a button for each provider the App
 * offers and nothing when it offers none. Inside a frame, the button opens a
 * new tab.
 */
export function ProviderSignIn(props: {
  className?: string;
  // Called with the email still to confirm by code, to fill the email form.
  onEmailToConfirm?: (email: string) => void;
  // The same-origin page to return to; left out, this page.
  redirectTo?: string;
}) {
  const [options, setOptions] = useState<ProviderOptions | null>(null);
  const { onEmailToConfirm } = props;

  useEffect(() => {
    let current = true;
    loadProviderOptions().then(
      (loaded) => {
        if (!current) return;
        setOptions(loaded);
        if (loaded.email && onEmailToConfirm) onEmailToConfirm(loaded.email);
      },
      () => {
        // Not offered on this address: the email form stays.
      },
    );
    return () => {
      current = false;
    };
  }, [onEmailToConfirm]);

  if (!options || (options.providers.length === 0 && !options.notice)) {
    return null;
  }
  const redirectTo = props.redirectTo ?? here();
  const target = framed() ? "_blank" : undefined;

  return (
    <div className={props.className}>
      {options.notice ? <p role="alert">{options.notice}</p> : null}
      {options.providers.map((provider) => (
        <form
          key={provider.id}
          method="post"
          action={provider.start}
          target={target}
        >
          <input type="hidden" name="redirectTo" value={redirectTo} />
          <button type="submit">
            {fill(WORDS.continueWith, { provider: provider.name })}
          </button>
        </form>
      ))}
    </div>
  );
}
```

<!-- FIRECLOUD_SIGN_IN_PARTS_END -->

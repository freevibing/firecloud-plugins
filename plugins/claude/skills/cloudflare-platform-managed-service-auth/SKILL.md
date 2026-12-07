---
name: "cloudflare-platform-managed-service-auth"
description: "Generated-app sign-in, logout, test-session, and signed actor-header forwarding for managed services."
---

# Managed-Service Auth and Actor Forwarding

Use this before a generated-app route calls an authenticated, mutating, user-owned, or spendy managed service. Service-specific files own their APIs; this file owns the shared identity boundary.

## Binding

Auth is platform-owned and needs no app binding. Browser UI uses `/_firecloud/auth/*`; Worker routes receive signed actor headers on the incoming `Request`.

## Contract

Use the platform's standard auth endpoints for generated-app sign-in. Firecloud hosting provides magic links and one-time codes; an installation on the customer's server provides local accounts, and the same links and codes once its operator adds a mail server. Do not implement custom magic-link tables, OTP tables, token/code hashing, sign-in email delivery, auth verification routes, or session cookies inside the generated app. The platform already owns those concerns so authenticated runtime actors can be billed and authorized consistently.

Non-negotiable auth bundle: if a generated app implements login/sign-in/session UI, it must also implement logout in the same pass. Render a visible logout control for authenticated users, call `POST /_firecloud/auth/logout` with `credentials: "include"`, then follow its same-origin `redirectTo` when present, or refresh session state. A login-only auth implementation is incomplete.

Generated-app managed services are authenticated by the platform. The platform injects signed actor headers into requests that reach the generated app Worker. Server routes in the generated app must forward those headers when calling spendy/mutating managed service endpoints.

Platform-owned auth endpoints are automatically handled before the generated app Worker runs. Prefer the `/_firecloud/auth/*` paths in new code:

```txt
POST /_firecloud/auth/request-link  { email, redirectTo? }     # sends both a magic link and a 6-digit one-time code
GET  /_firecloud/auth/verify                                  # opens the platform sign-in page without consuming a link
POST /_firecloud/auth/verify       token=...                    # platform page submits the emailed link secret as form data
POST /_firecloud/auth/verify       { email, code, redirectTo? } # consumes the emailed 6-digit code and sets the session cookie
GET  /_firecloud/auth/session
POST /_firecloud/auth/logout
```

Emailed links use `/_firecloud/auth/verify#token=...`. The fragment never
reaches the server: the platform page reads it, clears the address bar, then
posts the token in the request body. A successful token POST sets the session
cookie and redirects to the return address saved with the link. Do not put the
secret in a query string or implement this page in the generated App. Opening
the emailed link performs this flow automatically; the six-digit-code POST
continues to return JSON for the App's own verification widget.

Compatibility aliases such as `/auth/request`, `/auth/verify`, `/auth/session`, and `/auth/logout` are also intercepted by the platform, but new generated apps should use `/_firecloud/auth/*` so the platform boundary is obvious.

Check `/_firecloud/auth/session` before rendering sign-in. It returns the same
`{ ok, authenticated, actor }` shape on Firecloud and on the local runtime
(1.11.0 or later). If signed out and `signInUrl` is present, navigate to that
same-origin address instead of showing the email form. Local accounts use the
runtime's password page; local email-code requests return `local_sign_in_required`
with that `signInUrl`. A runtime released after 1.36.0 with a mail server leaves
`signInUrl` out of the signed-out session answer and answers `request-link` and
`verify` exactly as Firecloud hosting does, so the same email form and code
widget work there unchanged; a page of an App open only to its people still
goes to the server's sign-in page, which offers the code too. Do not infer the login method from a hostname, invent a
second App session, or use the console administrator as the App's user. Worker
routes continue to read the signed actor headers below. Verify session recognition,
sign-out and returning after expiry on every deployment surface promised to the user.

On the local runtime (1.24.0 or later) `signInUrl` can carry `?return=` with the
page the person is on, and sign-in brings them back there; navigate to it exactly
as given. Its operator can open an App to anyone who reaches the server. Visitors
who are not signed in then reach the App's pages, files and API with no actor
headers, and AI the App calls for them answers `401` with code `sign_in_required`
and a `signInUrl`: show the App's sign-in then, as for `runtime_actor_required`
below, and keep public pages working without a person.

After `POST /_firecloud/auth/request-link` succeeds, always show a polished verification widget, not just a “check your email” sentence. The widget must keep the email address in state, display six separate digit inputs ready for paste/typing, auto-advance between digits, submit `POST /_firecloud/auth/verify` with `{ email, code, redirectTo }`, and redirect or refresh session state on success. Also provide a secondary “Open the link in your email instead” hint and a “Resend code” action. Do not create your own OTP storage or email template; only build the browser UI that calls the platform endpoints.

Show the same sign-in form inside a frame (the Firecloud preview, a template's "Try it", an embed); do not hide it when `window.top !== window.self`. The platform keeps the sign-in wherever the browser allows one, inside a page of another site too. Where this browser keeps none in that place, the code `POST` answers `409` with `{ code: "sign_in_not_kept", error }` before the code is used. Then replace the code form with `error` and a link that opens the App's own address (`window.location.href`) in a new tab (`target="_blank" rel="noreferrer"`), where the person signs in and stays signed in. Do not show that answer as a wrong code.

For generated app tests only, `run_app_tests` provides short-lived signed test-auth values in `process.env.FIRECLOUD_TEST_AUTH_CONTEXT`, `process.env.FIRECLOUD_TEST_AUTH_SIGNATURE`, and `process.env.FIRECLOUD_TEST_AUTH_EMAIL`. The email uses the configured test inbox domain, currently `testinboxagent+<run-id>@tests.fire.cloud`, so full email smoke tests can route messages into `TestInboxAgent`. Fast tests can create a session without email delivery:

```ts
await page.goto("/");
const signIn = await page.evaluate(
  async ({ context, signature }) => {
    const response = await fetch("/_firecloud/auth/test-session", {
      method: "POST",
      headers: {
        "X-Firecloud-Test-Auth-Context": context,
        "X-Firecloud-Test-Auth-Signature": signature,
      },
      credentials: "include",
    });
    return {
      ok: response.ok,
      status: response.status,
      body: await response.text(),
    };
  },
  {
    context: process.env.FIRECLOUD_TEST_AUTH_CONTEXT!,
    signature: process.env.FIRECLOUD_TEST_AUTH_SIGNATURE!,
  },
);
expect(
  signIn.ok,
  `test sign-in failed: ${signIn.status} ${signIn.body}`,
).toBeTruthy();
await page.goto("/");
```

This browser-side helper intentionally navigates before calling `fetch`. Do not call app-relative `fetch()` from `about:blank`, and do not rely on the Playwright `request` fixture for browser sign-in cookies unless the runner explicitly maps it to `page.request`.

Do not use `/_firecloud/auth/test-session` in app code; it requires a platform signature and is only for automated tests.

Browser code should use those endpoints to sign users in before enabling AI/email/media actions. Example session check:

```ts
type AppSession = {
  ok: true;
  authenticated: boolean;
  actor: null | {
    actorId: string;
    actorKind: "app_user" | "owner_admin";
    email: string;
    roles: string[];
  };
};

async function loadSession() {
  const response = await fetch("/_firecloud/auth/session", {
    credentials: "include",
  });
  return response.json() as Promise<AppSession>;
}

async function requestMagicLink(email: string, redirectTo = "/") {
  const response = await fetch("/_firecloud/auth/request-link", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    credentials: "include",
    body: JSON.stringify({ email, redirectTo }),
  });
  if (!response.ok) throw new Error("Could not send sign-in link.");
}

async function verifyOneTimeCode(
  email: string,
  code: string,
  redirectTo = "/",
) {
  const response = await fetch("/_firecloud/auth/verify", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    credentials: "include",
    body: JSON.stringify({ email, code, redirectTo }),
  });
  if (!response.ok) throw new Error("Invalid or expired sign-in code.");
  return response.json() as Promise<{ ok: true; redirectTo: string }>;
}

async function logout() {
  const response = await fetch("/_firecloud/auth/logout", {
    method: "POST",
    credentials: "include",
  });
  if (!response.ok) throw new Error("Could not sign out.");
  return loadSession();
}
```

Verification widget checklist:

- Render immediately after the email/code request succeeds.
- Use six visible one-character inputs with `inputMode="numeric"`, `autocomplete="one-time-code"`, paste support, and auto-submit or an obvious submit button when all six digits are present.
- Keep the submitted email visible and editable/resendable.
- On successful `POST /_firecloud/auth/verify`, call `/_firecloud/auth/session` or navigate to the returned `redirectTo`.
- Keep the magic-link path as an alternative; users can still click the emailed link instead of entering the code.
- After authentication succeeds, render account/session UI with a visible Sign out/Logout button wired to `POST /_firecloud/auth/logout`.

## Passkeys

On Firecloud hosting, returning visitors can also sign in with a passkey: their
face, fingerprint or screen lock. The platform keeps each App's passkeys under
`/_firecloud/auth/passkey/*`, bound to the App's own address, and a passkey
sign-in gives the same session and roles as an email code. Use the tested
parts: call `add_sign_in_parts` and place them as the `sign-in-parts` skill
says. Do not write passkey or WebAuthn code by hand: those paths are called
through the parts. The parts show only where passkeys work, so the email form
stays.

## Google and Microsoft

On Firecloud hosting, visitors can also continue with Google or Microsoft. The
provider's page names Firecloud, which signs the visitor in and sends them
back to the App's own address with the same session and roles an email code
gives. The App never sees the provider's tokens. Turn each provider on in
`/app/firecloud.json`, then place `ProviderSignIn` from the tested parts
beside the email form:

```json
{ "signIn": { "providers": ["google", "microsoft"] } }
```

Only `google` and `microsoft` are offered. A returning visitor is recognised by
the provider's own id. The first time, an email Google confirmed joins the
account with that email; for Microsoft, or an email Google did not confirm,
the part asks for one email code to finish. So keep the email form, and pass
`onEmailToConfirm` to fill it. Do not write OAuth code or call the
`/_firecloud/auth/provider/*` paths by hand.

Browser code may call `/_firecloud/auth/session` to render signed-in/signed-out UI. Worker/server routes should not call `fetch("/_firecloud/auth/session")` to authenticate their own requests; the platform has already injected actor headers into the incoming request. In server routes, check those headers directly:

```ts
function requireAuthenticatedActor(request: Request) {
  const actorContext = request.headers.get("X-Firecloud-Actor-Context");
  const actorSignature = request.headers.get("X-Firecloud-Actor-Signature");
  const email = request.headers.get("X-Firecloud-App-Actor-Email");
  if (!actorContext || !actorSignature || !email) return null;
  return {
    email,
    actorId: request.headers.get("X-Firecloud-App-Actor-Id"),
    actorKind: request.headers.get("X-Firecloud-App-Actor-Kind"),
    roles: JSON.parse(
      request.headers.get("X-Firecloud-App-Actor-Roles") ?? "[]",
    ) as string[],
  };
}
```

Forward only the platform actor headers, not all browser-controlled headers:

```ts
const MANAGED_SERVICE_ACTOR_HEADERS = [
  "X-Firecloud-Actor-Context",
  "X-Firecloud-Actor-Signature",
  "X-Firecloud-App-Actor-Id",
  "X-Firecloud-App-Actor-Kind",
  "X-Firecloud-App-Actor-Email",
  "X-Firecloud-App-Actor-Roles",
  "X-Firecloud-Runtime-App-Id",
  "X-Firecloud-Owner-User-Id",
];

function managedServiceHeaders(request: Request, extra?: HeadersInit) {
  const headers = new Headers(extra);
  for (const name of MANAGED_SERVICE_ACTOR_HEADERS) {
    const value = request.headers.get(name);
    if (value) headers.set(name, value);
  }
  return headers;
}
```

A visitor who has not signed in gets signed headers too, `X-Firecloud-Actor-Context` and `X-Firecloud-Actor-Signature` only, and `managedServiceHeaders` forwards them as they are. A paid use whose builder pays for it serves visitors, so do not check sign-in in the App's own route before calling one: call it, and show the App's sign-in when it answers `401` with code `runtime_actor_required`.

## Work with nobody behind it, and work that outlasts a visit

Signed headers last ten minutes. Never store them, put them in a queue message or replay them later: a call with headers past their time is refused with `401` and code `runtime_actor_expired`.

**The App's own work.** A Durable Object alarm, queue consumer, timer or webhook can call the App's own bindings with no actor headers at all:

- `think_agent` (`POST /v1/think-step`)
- `ai_service` (`POST /v1/document/pages`, `/v1/pdf/text`, `/v1/markdown`, `/v1/text`, `/v1/decisions` and `GET /v1/decisions/:id`)
- `knowledge_index` (everything except `/v1/knowledge/chat`, still forwarding `X-Firecloud-Knowledge-Config`)
- `semantic_service` (`POST /v1/embeddings` and `/v1/rerank`)

Each binding runs the call as the App itself. Paid uses (`think_agent`, `ai_service`, `semantic_service`) are billed to the builder when the builder pays for that use, counting toward that use's limits under the App's name; when the use's people pay, the call answers `401` with code `runtime_actor_required`. The App's own MCP tools that a background assistant step calls see `X-Firecloud-App-Actor-Kind: app` and `X-Firecloud-App-Actor-Id: app:<runtimeAppId>`, with no email and no roles, so a tool can tell the App from a person. Media generation, grounded knowledge chat, web reading and `user_files` still need a person. Files the App keeps for itself go in an App workspace, which the runtime-agents guide describes and which the App reaches with no person behind the call.

**Work a person started.** While their headers are live, ask any of those bindings (`think_agent`, `user_files`, `ai_service`, `knowledge_index` or `semantic_service`) for a handle and keep the handle instead of the headers. The handle runs as that person, only through this App's own bindings, until the work ends. Visitors, MCP tokens and App tool calls get none.

The request body is optional JSON:

- `label`: what the work is, in a few words the person understands ("Import the season"), up to 120 characters. It names the work among the person's background tasks, and the App's owner sees the same name.
- `lifetimeSeconds`: how long the work may take. Without it the handle lasts a day, or as long as its run. Ask for what the work needs: nothing else shortens it, unless the workspace or the own server limits how long Apps may act for people.
- `roles`: App roles the work needs. The handle stops once the person no longer has one of them.
- `run`: `{ workflow, instanceId }`, the App's own Workflow run that does the work (its binding name and the run's id). The handle then lasts as long as the run, and the run and its handle show as one background task under the handle's label. Start the run first; the App's Workflows reference shows how the run gets its handle.

```ts
// While the person is here, in the route that queues their work:
const response = await env.APP_AGENT.fetch("https://agent/v1/actor-handle", {
  method: "POST",
  headers: {
    ...managedServiceHeaders(request),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    label: "Import the season",
    lifetimeSeconds: 3 * 24 * 60 * 60,
  }),
});
const { handle, expiresAt } = await response.json<{
  handle: string;
  // null when nothing but the work's own end limits the handle.
  expiresAt: string | null;
}>();
await env.JOBS.send({ documentId, handle });

// Later, in the queue consumer:
await env.APP_AGENT.fetch("https://agent/v1/think-step", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-Firecloud-Agent-Config": env.APP_AGENT_CONFIG,
    "X-Firecloud-Actor-Handle": message.body.handle,
  },
  body: JSON.stringify(step),
});

// When the work is done, release the handle:
await env.APP_AGENT.fetch("https://agent/v1/actor-handle", {
  method: "DELETE",
  headers: { "X-Firecloud-Actor-Handle": message.body.handle },
});
```

Treat a handle like a password: keep it server-side, never return it to the browser or log it.

The person sees their background tasks at `/_firecloud/auth/work` on the App's own address, and can stop any of them there; link to that page where the App shows the work. The App's owner sees and stops them too. Stopping a task stops its run as well. A handle that was released or stopped is refused from then on, as is one whose person no longer uses the App.

A refused call says which case it is:

- `401` `runtime_actor_required`: nobody is behind the call, and this needs someone.
- `401` `runtime_actor_expired`: the headers or the handle ran out. Ask for a new handle the next time the person uses the App.
- `403` `runtime_actor_stopped`: the person or the App's owner stopped this work. Stop it too; don't ask for a new handle on their behalf.
- `403` `runtime_actor_not_allowed`: the person no longer uses the App or lacks one of the work's roles, or the handle belongs to another App.

`user_files` puts the same code in `authCode`.

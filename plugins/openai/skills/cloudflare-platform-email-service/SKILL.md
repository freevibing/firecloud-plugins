---
name: "cloudflare-platform-email-service"
description: "Generated-app transactional email contract for the managed email service: blocks, sender, look and firecloud.json email settings."
---

# Managed Email Service

Use this for transactional email initiated by a generated-app Worker route. Load `cloudflare-platform-managed-service-auth`; examples assume its `managedServiceHeaders` helper.

## Binding

```json
{ "type": "email_service", "name": "EMAIL_SERVICE" }
```

```ts
export interface Env {
  EMAIL_SERVICE: Fetcher & {
    send(
      payload: unknown,
      actorHeaders?: Record<string, string>,
    ): Promise<{ ok: true }>;
  };
}
```

## Contract

Send the email's words as **blocks**. Firecloud draws them in the App's own
frame: its name, icon and main colour at the top, a layout that reads well on
phones and in dark mode, and a footer that says who sent it and how to reach
the App. Do not write HTML for an email.

Endpoint:

```txt
POST /v1/messages
```

Payload:

```ts
{
  to: string | string[];  // up to 50 addresses, who all see each other
  subject: string;        // what the email is about, in a few words
  preview?: string;       // the line an inbox shows after the subject (≤200)
  blocks: EmailBlock[];   // 1 to 60 blocks, in reading order
  reason?: string;        // why this person gets it, shown in the footer (≤300)
  idempotencyKey?: string; // this email's own name (≤200), so a retry can't send it twice
}
```

Blocks:

| `type`         | Fields                                     | Use for                                    |
| -------------- | ------------------------------------------ | ------------------------------------------ |
| `heading`      | `text` (≤200)                              | The email's one headline, first            |
| `text`         | `text`                                     | A paragraph                                |
| `small`        | `text`                                     | A quieter line: details, small print       |
| `button`       | `label` (≤80), `href` (https)              | The one thing to do next                   |
| `code`         | `value` (≤64)                              | A code to type or copy                     |
| `facts`        | `rows: { label, value, strong? }[]` (1–30) | An order, a booking, a receipt             |
| `quote`        | `text`                                     | Words someone else wrote                   |
| `notice`       | `tone: "warn" \| "ok"`, `text`             | Something to watch out for, or all is well |
| `meter`        | `label`, `detail`, `percent` (0–100)       | How much of something is used              |
| `preformatted` | `text` (≤10,000)                           | A short log or code sample                 |
| `rule`         | none                                       | A dividing line                            |
| `link`         | `href` (https), `lead?`                    | A web address the reader can copy          |

`text`, `small` and `notice` take a string, or a list of words and links:
`["Your ", { text: "print", strong: true }, " ships. ", { text: "Track it", href: "https://…" }]`.

A wrong block is refused with `400` and names it, for example
`blocks[2]: a button needs a label and a web address.` Fix that block and send again.

Pattern:

```ts
async function sendOrderShipped(
  request: Request,
  env: Env,
  order: { id: string; email: string; trackUrl: string },
) {
  const response = await env.EMAIL_SERVICE.fetch(
    "https://email.internal/v1/messages",
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/json",
      }),
      body: JSON.stringify({
        to: order.email,
        idempotencyKey: `order-${order.id}-shipped`,
        subject: "Your order is on its way",
        preview: "It left the studio today. Track it any time.",
        blocks: [
          { type: "heading", text: "Your order is on its way" },
          { type: "text", text: "It left the studio today." },
          { type: "facts", rows: [{ label: "Order", value: order.id }] },
          { type: "button", label: "Track your order", href: order.trackUrl },
        ],
        reason: "You ordered a print.",
      }),
    },
  );

  if (!response.ok) {
    const { error } = (await response.json().catch(() => ({}))) as {
      error?: string;
    };
    throw new Error(error ?? `Email request failed: ${response.status}`);
  }

  return response.json() as Promise<{ ok: true }>;
}
```

Prefer the existing send method for structured mail. Pass only the signed
runtime-actor headers as its second argument:

```ts
await env.EMAIL_SERVICE.send(
  {
    to,
    subject: "Welcome to Lantern Press",
    preview: "Your account is ready.",
    blocks: [{ type: "text", text: "Your account is ready." }],
  },
  Object.fromEntries(managedServiceHeaders(request)),
);
```

Without that second argument the platform rejects the send with the same
`401 runtime_actor_required` gate as the fetch form.

Older Apps that send `{ to, subject, html, text? }` still work, but their
email goes out as written, without the App's frame or footer. Move them to
blocks when you touch that code.

## How many it can send

Each address counts as one email. A workspace's Apps share one number of emails
a day, and each person signed in to an App can have it send some of them every
few minutes. Firecloud's own emails, such as sign-in codes, never count.

| Answer                    | What it means, and what to do                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `429 email_limit_reached` | No room now. Nothing was sent. Tell the person, or keep the email and send it after the `Retry-After` seconds; don't loop. |
| `409 email_in_progress`   | The same `idempotencyKey` is being sent right now. Try again after `Retry-After` with the same key.                        |
| `403 app_not_live`        | This App was deleted or unpublished after the request began. Nothing to retry.                                             |
| `403 another_apps_email`  | The binding belongs to another App. Send with the headers of a request to this App. Nothing to retry.                      |
| `423 app_paused`          | Firecloud paused this App. Nothing is sent until it is open again.                                                         |
| `502`                     | The email did not go out. Try again with the same `idempotencyKey`.                                                        |

Give an email that a retry, a double click or a repeated webhook could send
twice an `idempotencyKey` made from what it is about, such as
`order-${order.id}-shipped`. Within a day, the same key, subject and addresses
send once, and the repeat answers `{ ok: true }` like the first.

`send` throws instead of answering, with the same code at the start of the
message: `email_limit_reached: …`.

Write to one person per email unless they know each other. Never take the
address to write to from a public form without a limit of your own.

## Who it comes from

Firecloud sets the sender, so don't put a `from` in the payload:

- A published App sends from its own address under its name, such as
  `Lantern Press <lantern-press@…>`.
- A preview, or an App whose address can't send yet, sends as
  `Lantern Press via Firecloud`.
- A name that sounds like Firecloud or its staff ("Firecloud", "Support Team",
  "Billing Department", "No-Reply", "Admin") is refused with
  `422 sender_name_refused`. Give the App a name of its own in firecloud.json
  `"title"`.

The footer names the App, who made it, how to contact it and how to report the
email. "Sent with Firecloud" appears when the App page shows the Firecloud badge.

## The App's look: firecloud.json `"email"`

Everything is optional. Without it, emails use the App's `"title"`, `"icon"`
and `"color"`.

```json
{
  "title": "Lantern Press",
  "color": "#2563eb",
  "email": {
    "color": "#1d4ed8",
    "replyTo": "help@lanternpress.example",
    "signature": "The Lantern Press team",
    "wording": {
      "signIn": "Here is your key to the press.",
      "creditsAdded": "A little something to print with.",
      "receipt": "Thank you for supporting the press."
    }
  }
}
```

- `color`: the button and accent colour, `#rrggbb`, when it should differ from
  `"color"`. Firecloud keeps the button readable whatever the colour.
- `replyTo`: where replies go. It can't be a Firecloud address.
- `signature`: a short line under every email (≤120).
- `wording`: the opening line of the emails Firecloud sends for the App — the
  sign-in code, free credits added, and a buyer's receipt (each ≤300). The
  code, the safety line and the request details stay as Firecloud writes them.

Rules:

- Send email from Worker/server routes only, never directly from browser code.
- Forward runtime actor headers from the incoming generated-app request to `POST /v1/messages`.
- Do not invent SMTP, Mailgun, SES, or Resend secrets in the app manifest.
- Do not send sign-in codes, receipts or "credits added" emails yourself: Firecloud already sends them in the App's name. Reword them with `"email.wording"`.
- Use confirmation/intent checks before sending user-triggered outbound email.
- Store audit-relevant app data in D1/KV before or after sending when the feature needs history.

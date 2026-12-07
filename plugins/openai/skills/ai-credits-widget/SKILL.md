---
name: "ai-credits-widget"
description: "Generated-app credits API, drop-in credits widget, billing UI, placement, theme and 402 recovery guidance."
---

# AI Credits Widget and Billing API

Use this skill for every generated-app credits UI. It is the focused reference
for both the drop-in widget and the complete same-origin browser API needed to
build an equivalent native billing surface.

Use the widget when the app needs a fast, consistent billing affordance or has
no custom account/billing page. Build native UI against the same endpoints when
the app already has a polished navbar, settings page, paywall, or account area.

## Authentication

All billing endpoints except the widget script require a generated-app user
session from `/_firecloud/auth/*`. Browser requests must use
`credentials: "include"`. An unauthenticated request returns:

```json
{
  "error": "Sign in before topping up credits.",
  "code": "generated_app_auth_required"
}
```

with HTTP `401`. Do not call these same-origin browser endpoints from the
generated app Worker or forward/sign actor headers for them.

## Complete billing endpoint contract

Use only these canonical paths in new generated-app code:

```txt
GET  /_firecloud/billing/balance
POST /_firecloud/billing/checkout
POST /_firecloud/billing/claim-sponsored-credits
POST /_firecloud/billing/request-free-credits
GET  /_firecloud/billing/widget.js
```

The same structured contract is returned by Platform MCP
`get_platform_capabilities` as `generatedAppBilling`, so orchestrator,
app-developer, and runtime agents can discover it without relying on prompt
copies.

### Balance and request status

`GET /_firecloud/billing/balance` is the read model for native UI. It returns
the current balance, payment settings, top-up/subscription packs, sponsored
credit state, and `latestFreeCreditRequest`.

```ts
type RuntimeCreditPack = {
  id: string;
  name: string;
  creditAmount: number;
  amountMinor: number;
  baseAmountMinor: number;
  marginAmountMinor: number;
  marginPercent: number;
  platformFeeAmountMinor: number;
  currency: "usd";
  description: string;
};

type GeneratedAppCreditRequest = {
  id: string;
  runtimeAppId: string;
  appUserId: string;
  appUserEmail: string;
  orgId: string;
  agentName: string;
  status: "pending" | "approved" | "declined";
  requestedAmountCredits: number | null;
  messageText: string | null;
  resolutionKind: "one_time_transfer" | "monthly_allowance" | "declined" | null;
  resolvedAmountCredits: number | null;
  resolvedMonthlyAllowanceId: string | null;
  resolvedAt: string | null;
  createdAt: string;
  updatedAt: string;
};

type SponsoredCreditBlock = {
  amountCredits: number;
  claimActionVisible: boolean;
  grantKind: string;
  reasonMessage: string | null;
};

type GeneratedAppBillingBalance = {
  ok: true;
  enabled: boolean;
  balanceCredits: number;
  freeCreditRequestEmailsEnabled: boolean;
  freeCreditRequestsEnabled: boolean;
  marginPercent: number;
  userSubscriptionsEnabled: boolean;
  freeInitialCredits: number;
  monthlySponsoredCredits: number;
  latestSponsoredCreditBlock: SponsoredCreditBlock | null;
  latestFreeCreditRequest: GeneratedAppCreditRequest | null;
  topupPacks: RuntimeCreditPack[];
  subscriptionPacks: RuntimeCreditPack[];
  packs: RuntimeCreditPack[]; // compatibility mirror of topupPacks
};
```

Stripe Checkout redirects to the supplied `returnTo` with
`credits=success&freevibing_checkout_session_id=cs_...`. Forward that session
id to the next balance request so the purchase appears immediately, then remove
the Checkout parameters from the browser URL. Balance loads also reconcile
recent unfulfilled sessions as a safety net.

```ts
async function loadBilling(): Promise<
  { authenticated: false } | GeneratedAppBillingBalance
> {
  const url = new URL(window.location.href);
  const checkoutSessionId =
    url.searchParams.get("freevibing_checkout_session_id") ??
    url.searchParams.get("session_id");
  const query = checkoutSessionId
    ? `?freevibing_checkout_session_id=${encodeURIComponent(checkoutSessionId)}`
    : "";
  const response = await fetch(`/_firecloud/billing/balance${query}`, {
    credentials: "include",
  });
  if (response.status === 401) return { authenticated: false };
  const body = await response.json().catch(() => ({}));
  if (!response.ok) {
    throw new Error(body.error ?? "Could not load credits.");
  }
  if (checkoutSessionId) {
    url.searchParams.delete("freevibing_checkout_session_id");
    url.searchParams.delete("session_id");
    url.searchParams.delete("credits");
    history.replaceState(history.state, "", url.toString());
  }
  return body as GeneratedAppBillingBalance;
}
```

Render free-credit request state from `latestFreeCreditRequest.status`:

- `pending` — the request was sent and is awaiting owner review. Keep the
  request button disabled; do not create another request.
- `approved` — show the granted amount/resolution and refresh balance. A
  `one_time_transfer` is a single grant; a `monthly_allowance` may grant again
  in later plan periods.
- `declined` — show a neutral resolved state and allow a later new request if
  `freeCreditRequestsEnabled` remains true.

### Request free credits

Only show this action when the balance response has
`freeCreditRequestsEnabled: true`.

```ts
async function requestFreeCredits() {
  const response = await fetch("/_firecloud/billing/request-free-credits", {
    method: "POST",
    credentials: "include",
  });
  const body = (await response.json().catch(() => ({}))) as {
    ok?: true;
    created?: boolean;
    request?: GeneratedAppCreditRequest;
    error?: string;
  };
  if (!response.ok || !body.request) {
    throw new Error(body.error ?? "Could not request free credits.");
  }
  return body;
}
```

The endpoint is idempotent while a request is pending: a new request returns
`{ ok: true, created: true, request }`; a repeat returns the existing pending
request with `created: false`. Persist/render the returned `request`, then use
the next balance load to observe owner resolution.

### Start Checkout

`POST /_firecloud/billing/checkout` accepts JSON:

```ts
type CheckoutInput = {
  packId?: string; // defaults to "starter"
  recurring?: boolean; // false for top-up, true for subscription
  returnTo?: string;
};

async function startCheckout(packId: string, recurring = false) {
  const response = await fetch("/_firecloud/billing/checkout", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    credentials: "include",
    body: JSON.stringify({
      packId,
      recurring,
      returnTo: location.pathname + location.search,
    }),
  });
  const body = (await response.json().catch(() => ({}))) as {
    ok?: true;
    checkoutUrl?: string;
    error?: string;
  };
  if (!response.ok || !body.checkoutUrl) {
    throw new Error(body.error ?? "Could not start Checkout.");
  }
  location.href = body.checkoutUrl;
}
```

Use `topupPacks` with `recurring: false`. Only offer `subscriptionPacks` with
`recurring: true` when `userSubscriptionsEnabled` is true.

### Claim sponsored credits

When `latestSponsoredCreditBlock.claimActionVisible` is true, the user may
retry the sponsored-credit claim:

```ts
async function claimSponsoredCredits() {
  const response = await fetch("/_firecloud/billing/claim-sponsored-credits", {
    method: "POST",
    credentials: "include",
  });
  const body = await response.json().catch(() => ({}));
  if (!response.ok) {
    throw new Error(body.error ?? "Could not claim credits.");
  }
  return body as {
    ok: true;
    balanceCredits: number;
    latestSponsoredCreditBlock: SponsoredCreditBlock | null;
  };
}
```

## Drop-in widget

### Basic install

```html
<script src="/_firecloud/billing/widget.js" defer></script>
```

The widget loads the same balance contract, renders sponsored/free-credit
request state, starts top-up/subscription Checkout, handles Checkout return
parameters, and recovers from `402 insufficient_runtime_credits`.

### Placement options

```html
<script
  src="/_firecloud/billing/widget.js"
  data-placement="float-bottom-right"
  defer
></script>
```

Supported placements:

- `float-bottom-right` — default; dashboards and chat apps.
- `float-top-right` — when the chat composer uses bottom-right space.
- `float-bottom-left` — when the primary action lives bottom right.
- `float-top-left` — when both right corners are busy.
- `bar-bottom` — mobile-first tools and editors without bottom navigation.
- `bar-top` — when bottom space is reserved for controls.
- `side-left` — immersive/canvas apps that expand inward from the left.
- `side-right` — maps, editors, and content-heavy apps.

### Theme options

```html
<script
  src="/_firecloud/billing/widget.js"
  data-placement="side-right"
  data-palette="indigo"
  data-mode="system"
  defer
></script>
```

Palettes: `slate`, `indigo`, `emerald`, `rose`, `amber`.

Modes: `system` (default), `light`, `dark`.

Match the app brand, keep contrast high, and use `system` unless the app has a
fixed light or dark design.

### Programmatic API

The script exposes `window.FirecloudBilling`:

```ts
window.FirecloudBilling?.open();
await window.FirecloudBilling?.refresh();
window.FirecloudBilling?.setPlacement("bar-bottom");
window.FirecloudBilling?.setTheme({ palette: "emerald", mode: "dark" });
window.FirecloudBilling?.configure({
  placement: "side-left",
  palette: "rose",
  mode: "system",
});
```

Set defaults before the script loads:

```html
<script>
  window.FirecloudBillingConfig = {
    placement: "float-top-right",
    palette: "slate",
    mode: "system",
  };
</script>
<script src="/_firecloud/billing/widget.js" defer></script>
```

Events provide the same controls:

```ts
window.dispatchEvent(new Event("freevibing:billing-open"));
window.dispatchEvent(new Event("freevibing:billing-refresh"));
window.dispatchEvent(
  new CustomEvent("freevibing:billing-configure", {
    detail: { placement: "side-right", palette: "indigo", mode: "dark" },
  }),
);
```

## 402 recovery

Refresh billing state after any app action that may spend credits. On HTTP
`402` with `code: "insufficient_runtime_credits"`, show native top-up UI or
open the widget; do not retry the paid action in a loop.

```ts
const response = await fetch("/api/generate", {
  method: "POST",
  credentials: "include",
});
const body = await response.json().catch(() => ({}));

window.FirecloudBilling?.refresh();

if (response.status === 402 && body.code === "insufficient_runtime_credits") {
  window.FirecloudBilling?.open();
  throw new Error("Top up credits to continue.");
}
```

## Rules

- Implement sign-in gating and billing UI before the first happy-path test for
  any route that can spend credits.
- Refresh balance/request state after paid actions, sponsored-credit claims,
  Checkout returns, and free-credit request submission.
- Do not hardcode pack IDs, amounts, prices, currencies, enablement, or request
  status. Render the latest balance response.
- A pending free-credit request is already being processed. Disable the action
  and poll only on deliberate refresh/navigation; do not create a busy loop.
- Treat `approved` and `declined` as resolved states. Use `resolutionKind`,
  `resolvedAmountCredits`, and `resolvedAt` for accurate UI copy.
- Keep managed-service calls in generated-app Worker routes. The billing API is
  the same-origin browser surface and the widget is platform-owned browser code.

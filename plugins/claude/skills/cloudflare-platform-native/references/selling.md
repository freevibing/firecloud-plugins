# Who can sell in the App?

Before building checkout, identify the seller responsible to the buyer, who
receives the proceeds, and when. Ask only about missing facts that change the
answer. Assess each sale separately. A directory can sell its own membership
even when it cannot take payment for a listing's seller.

## Choose the right path

- **The workspace sells its own goods or services.** Use the managed shop
  when available. A buyer can pay after accepting the work. That gives no
  guarantee of payment beforehand.
- **An App user sells to a buyer.** That needs onboarding and checkout for
  that seller. The ordinary shop has one configured seller. Even a customer
  deployment's seller is chosen per deployment. Never route another seller's
  sale through the workspace. Only use a separate seller capability
  if expressly available to this workspace and actor, within its stated mode.
- **Several recipients share a sale.** The shop cannot distribute commissions
  or split proceeds among them. Firecloud's own fee does not do this.
- **Collect now, release on approval or when a goal is met.** The shop cannot
  hold or conditionally release money. Delaying fulfillment or recording an
  approval does nothing to the payment.
- **Send funds between people.** Peer transfers and cashable balances are
  unsupported. A tip product pays the shop's seller. Credits for using the
  App cannot be used to send money.

Explain the specific limit even when Payments is unavailable. Enabling the
shop or setting up payouts cannot add these other capabilities. Never use a
personal login, connector, payment link, custom checkout, local ledger or
self-issued event as a substitute.

Read `get_platform_capabilities` without a topic when available. Absence of
`providers.payments` in that overview means workspace Payments is unavailable.
If it is present, check `availableTools` for this caller and read the shop
instructions offered in that workspace's skill catalog. A missing tool or
refusal can reflect this caller's access. Never infer workspace or payout
status from a local skill installation.

For a supported sale, use only the caller's permitted shop actions. Distinguish
a missing workspace capability, a permission refusal and an unverified check.
If Payments is unavailable, explain that the workspace needs access before
payout setup can help. If the caller lacks permission, name the action an
authorized builder needs to take. Never suggest sharing credentials.

When blocked, offer a catalogue with inquiries, quote requests, booking
requests or delivery review. Build the requested parts you can and test that
the request reaches its recipient. Keep it explicitly unpaid. Never show a
payment success, unlock paid access or issue a financial receipt.

## An explicitly requested simulation

Use managed test checkout for supported purchases. Only simulate a process
when the person explicitly asks for a demo. Label every screen, action,
result and handoff as simulated, with no money collected or moved. Use
fictional data and no card or bank fields. Never call providers, issue real
orders or access, trigger fulfillment, or imitate a signed payment event.

Set `"previewOnly": true` at the top level of `firecloud.json` and build a
new preview. This keeps that build out of publication. It cannot change
earlier builds. If the platform cannot enforce this restriction, leave the
simulation out and continue with the unpaid path.

Keep demo routes, identities, storage and seeds separate. After normal
authorization, require a positive preview check on the server before every
demo operation, including startup and background work. Use the injected
metadata only to restrict deployment, never to authorize a person. Browser
state, headers, hostnames and hidden controls cannot enforce this.

For example, these handlers run after access checks and input validation.
`saveInquiry` only records an unpaid request. `readExample` reads isolated
fictional data and has no effect on the order system.

```js
async function handleRequest(request, env, saveInquiry, readExample) {
  const path = new URL(request.url).pathname;
  if (path === "/api/inquiries" && request.method === "POST") {
    await saveInquiry();
    return Response.json({ status: "requested" }, { status: 201 });
  }
  if (
    path === "/api/demo" &&
    request.method === "GET" &&
    env.FIRECLOUD_RUNTIME_METADATA?.deploymentKind === "preview"
  ) {
    return Response.json(
      { simulated: true, example: await readExample() },
      { headers: { "Cache-Control": "no-store" } },
    );
  }
  return new Response(null, { status: 404 });
}
```

Test the preview and call the same routes directly with published and missing
metadata. Expect refusal before any demo read or write, even with a forged
preview header. Remove demo code, data and controls before clearing
`previewOnly`. Build again and verify the unpaid path still works.

# Add a capability to an App

Use this after `cloudflare-platform-native` named the skill for the job and before you write
the code. It holds what is true for every capability. Each skill has its own calls and
examples.

## Steps

1. Read the App's manifest (`/app/firecloud.json`, or `/app/freevibing.manifest.json` or
   `/app/bindings.json` in an earlier App), `package.json`, the Worker's entry file and its
   `Env` type.
2. Write down what the App must save, update live, call or do later.
3. Look up in `cloudflare-platform-bindings` whether the capability works in preview and when
   published.
4. Declare it in the manifest, then type it in `Env`. The type alone grants nothing, and the
   manifest is Firecloud's own, not a Wrangler configuration.
5. Build it, then follow `apps-and-websites`, resource `references/build-and-verify.md`.

## Rules

- Keep anything that matters in durable storage, never only in the Worker's memory.
- Use one Durable Object for each room, document or other thing that is changed together.
- Keep files that ship with the App apart from files made after publishing.
- Forward the signed actor headers with the helper in `cloudflare-platform-managed-service-auth`.
  Do not forward every header that starts with `x-firecloud-`.
- A use the builder pays for can serve visitors who are not signed in. Let the service's answer
  decide what to show; `cloudflare-platform-managed-services` lists the answers.

- When people run out of credits, `ai-credits-widget` has the balance, the top-up and what to
  show.

## Credentials

App code never receives an API key, password, token or other credential. That includes the
manifest, logs and what you send to a Flow. Never ask for credentials in chat.

For external HTTP APIs, check the caller’s access in `cloudflare-platform-service-bindings`
before promising setup.

Never use `secret_ref`, a function that returns the plain secret, or a general request that
adds a credential. Databases outside Firecloud and mTLS profiles are paused until a broker can
keep their credentials safe, so do not use a connection string or a certificate.

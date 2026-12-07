# Other storage choices

Use D1 for shared records and queryable data; read `references/d1-records.md`.
The choices below address different consistency or data needs. Declare the
chosen resource in the Firecloud manifest and type it in the Worker `Env`;
`cloudflare-platform-bindings` supplies the manifest contract and availability.

## Durable Object storage

Use DO storage for strongly-consistent per-entity state:

- room state
- game match state
- document/session metadata
- per-user coordinator state
- idempotency/locks for a single entity

Pattern:

```txt
one Durable Object per entity
object owns consistency boundary
object persists critical state before acknowledging it
```

An object that keeps its records in SQL tables declares them in numbered files;
read `references/storage-and-migrations.md`, "Durable Object table changes".

## KV

Use KV for low-write, eventually-consistent key/value data:

- config
- feature flags
- cached derived data
- public metadata
- lightweight session/cache values where eventual consistency is acceptable

Do not use KV for realtime coordination, locks, counters requiring strict correctness, or room membership.

## Files, jobs and retrieval

These references belong to `cloudflare-platform-data-storage`:

- Runtime uploads, generated files and exports: `references/runtime-files.md`.
  Authored files shipped with the App use `/app/public` and `assets-and-media`.
- Async jobs, retries and backpressure: `references/queues.md`.
- Custom vectors or document search and grounded answers: `references/retrieval.md`.
- Durable multi-step work: activate `cloudflare-platform-service-bindings` for
  a Firecloud Flow through `flow_binding`; raw `workflow` is refused.

D1, KV, R2, Durable Objects, Queue, Vector Index and Knowledge Index work in
Firecloud preview and publish. Browser localStorage/sessionStorage is only for
deliberately disposable preferences, not identities, shared state or records.

# Queue producers and consumers

Use Queues for asynchronous processing:

- email/send tasks
- image processing jobs
- webhook handling
- indexing work
- retries/backpressure

Avoid making users wait on long jobs in the request path when a Queue fits.
For generated apps, declare a `queue` intent binding and use its JSON-first
`send`, `sendBatch`, and `metrics` producer façade. Add `consumer` policy when
the generated Worker exports a `queue(batch, env, ctx)` handler. Firecloud owns
preview delivery, published provisioning/routing, retries, DLQ policy, Resource
health/usage/operator controls, and Queue Flow projections.

Preview Queue state is isolated by app, version, and binding. Tests may use the
platform's deterministic drain, clock, pause/resume, inspection, and reset
controls; application code sees only the portable Queue producer and consumer
contract.

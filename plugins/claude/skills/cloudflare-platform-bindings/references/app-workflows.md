# The App's own Workflows

Use an `app_workflow` binding for the App's own long work that must go on step
by step until it is done: an import that takes hours, a sequence that waits
days between steps, work that waits for a person's answer. A run survives
restarts and new versions, a finished step never runs again, and a sleep keeps
its deadline. Short retryable jobs fit a `queue`; an approved process another
owner runs fits a `flow_binding`.

Declare each Workflow with its binding name and the class in the App's code
that runs it. `limits` is optional and may only lower Firecloud's limits:
`runsAtOnce` (unfinished runs of this Workflow, at most 50,000), `stepsPerRun`
(at most 25,000, sleeps included) and `retentionDays` (how long a finished run
is kept, at most 30).

```json
{
  "bindings": [
    {
      "type": "app_workflow",
      "name": "IMPORTS",
      "className": "ImportWorkflow",
      "limits": { "runsAtOnce": 10 }
    }
  ]
}
```

Export the class from the App's main module, written as Cloudflare documents
it. `this.env` holds the App's own bindings and nothing else.

```ts
import {
  WorkflowEntrypoint,
  type WorkflowEvent,
  type WorkflowStep,
} from "cloudflare:workers";
import { NonRetryableError } from "cloudflare:workflows";

export class ImportWorkflow extends WorkflowEntrypoint<
  Env,
  { listId: string }
> {
  async run(event: WorkflowEvent<{ listId: string }>, step: WorkflowStep) {
    const ids = await step.do("read the list", async () => {
      const list = await this.env.DB.prepare(
        "SELECT id FROM items WHERE list_id = ?",
      )
        .bind(event.payload.listId)
        .all<{ id: string }>();
      if (!list.results.length)
        throw new NonRetryableError("The list is empty.");
      return list.results.map((row) => row.id);
    });
    for (const id of ids) {
      await step.do(`import ${id}`, () => importOne(this.env, id));
    }
    await step.sleep("let people look", "1 day");
    const answer = await step.waitForEvent("approval", {
      type: "approved",
      timeout: "7 days",
    });
    return { imported: ids.length, approvedBy: answer.payload };
  }
}
```

Start and control runs with the standard binding, typed `Workflow` in `Env`:
`create({ id?, params })`, `createBatch` (at most 100), `get(id)`, and on an
instance `status()`, `pause()`, `resume()`, `terminate()`, `restart()` and
`sendEvent({ type, payload })`. A create past `runsAtOnce` is refused with the
reason, not queued; a run past `stepsPerRun` ends with an error naming the
limit, even if the App catches its steps' errors. Keep step results small and serializable, and give each step a name that
stays the same for the same work, because a run replays its `run` from the top
and takes finished steps' results from its record.

Preview holds the binding but starts no runs: `create`, `createBatch` and `get`
answer "Workflows run once the App is published". Keep the work a step does in
plain functions the App's routes and tests can call directly, and prove the
Workflow itself on the published App. Deleting the App ends its runs and
removes their records.

Once published, the deployment's Background tasks list the runs still going,
and people who can change the App pause, resume or stop a run there. The App
needs no screen of its own for that.

A run done for a person shows under that person and the work's name once the
App ties a handle to it; without one it shows as an unnamed task. While the
person is still here, start the run, ask for a handle naming it (the managed
services auth guide describes handles), and hand the handle to the run:

```ts
const run = await env.IMPORTS.create({ params: { documentId } });
const answer = await env.APP_AGENT.fetch("https://agent/v1/actor-handle", {
  method: "POST",
  headers: {
    ...managedServiceHeaders(request),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    label: "Import the season",
    run: { workflow: "IMPORTS", instanceId: run.id },
  }),
});
const { handle } = await answer.json<{ handle: string }>();
await run.sendEvent({ type: "handle", payload: { handle } });

// In the run, before the steps that act for the person:
const { payload } = await step.waitForEvent("the person's handle", {
  type: "handle",
  timeout: "1 hour",
});
```

The handle lasts as long as the run. The person sees the task at
`/_firecloud/auth/work` and can stop it there, which stops the run too.

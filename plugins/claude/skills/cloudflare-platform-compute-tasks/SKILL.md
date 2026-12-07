---
name: "cloudflare-platform-compute-tasks"
description: "Generated-app sandbox_task contract for bounded CLI and script transformations."
---

# Compute Tasks

Use this for a short bounded transformation that no narrower database, storage, AI, browser, or media service owns. Load `cloudflare-platform-managed-service-auth` and `ai-credits-widget` before calls. Each `sandbox_task` binding is a paid use: see who pays in `cloudflare-platform-managed-services`.

To make a personal or app-owned Word, Excel, PowerPoint or PDF file, use the standalone `documents` binding, not this: load `cloudflare-platform-documents`. It enforces personal and app-owned scopes and also works for the App's assistant and scheduled jobs.

## Binding

```json
{
  "type": "sandbox_task",
  "name": "COMPUTE",
  "profile": "general-linux-v1",
  "network": "none",
  "grants": ["run", "read", "cancel"]
}
```

```ts
type FirecloudComputeTask = {
  capabilities(request: Request): Promise<unknown>;
  run(input: unknown, request: Request): Promise<{ job: { id: string } }>;
  get(id: string, request: Request): Promise<unknown>;
  list(request: Request): Promise<unknown>;
  logs(id: string, request: Request): Promise<unknown>;
  content(id: string, outputName: string, request: Request): Promise<Response>;
  cancel(id: string, request: Request): Promise<unknown>;
};

export interface Env {
  COMPUTE: FirecloudComputeTask;
}
```

## Contract

Use a `sandbox_task` when the App needs a short transformation that is not a
normal database, object-storage, AI, Browser, or managed-media operation. The
App receives a frozen `COMPUTE` facade, never a Sandbox/Container binding,
terminal, Docker API, service port, provider credential, or arbitrary network.
The initial `general-linux-v1` profile provides Node.js, Python,
`ffmpeg`/`ffprobe`, and file utilities with no internet or package installation.

Inspect `capabilities(request)` instead of guessing which tools are present.
Jobs are asynchronous and idempotent. Store the returned job id, poll `get`,
and read only declared outputs:

```ts
const accepted = await env.COMPUTE.run(
  {
    idempotencyKey: `frames:${videoDigest}:1-3-5`,
    task: {
      kind: "command",
      executable: "ffmpeg",
      args: [
        "-i",
        "inputs/video.mp4",
        "-vf",
        "select='eq(t,1)+eq(t,3)+eq(t,5)'",
        "-vsync",
        "0",
        "outputs/frame-%02d.png",
      ],
    },
    inputs: [
      {
        name: "video",
        path: "video.mp4",
        contentType: "video/mp4",
        dataBase64,
      },
    ],
    outputs: [
      { name: "frame-1", path: "frame-01.png", contentType: "image/png" },
      { name: "frame-3", path: "frame-02.png", contentType: "image/png" },
      { name: "frame-5", path: "frame-03.png", contentType: "image/png" },
    ],
  },
  request,
);
```

The facade uses these stable envelopes:

- `run(input, request)` returns `{ job, replayed? }`; a newly accepted job has
  HTTP-equivalent state `job.status === "accepted"`.
- `get(id, request)` and `cancel(id, request)` return `{ job }`.
- `list(request)` returns `{ jobs }`.
- `logs(id, request)` returns `{ jobId, stdout, stderr }`.
- `content(id, outputName, request)` returns a `Response` containing the
  declared Task artifact.
- A job contains `id`, `operationId`, `traceId`, `profile`, `status`, `stage`,
  byte counts, `durationMs`, timestamps, `error`, and declared `outputs`.

Facade failures throw `FirecloudComputeTaskError`. Inspect its numeric `status`
and string `code` to distinguish credits (`402`), concurrency (`429`), expired
artifacts (`410`), validation/limit failures, and unavailable service (`503`).
Never infer success from the absence of an exception: poll until `job.status` is
`succeeded`, `failed`, or `cancelled`, and require every expected output entry
before requesting its content.

For a script, use `{ kind: "script", language: "python" | "javascript",
source, args }`. Do not construct an interpolated shell command. Put user data
in declared input files or arguments, keep output paths under `outputs/`, and
declare every file that must survive. Handle `402` credits, `429` concurrency,
timeout, cancellation, failure, and expired artifacts in the UI.

Prefer a narrower managed service when it already owns the operation. Compute
Tasks are the safe long-tail escape hatch; they are not a way to bypass media
policy, call authenticated APIs, host a microservice, install dependencies, or
persist a filesystem.

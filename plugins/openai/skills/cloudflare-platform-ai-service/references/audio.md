# Music and speech generation

Read `references/media.md` for task model discovery, diagnostic handling and authenticated result retrieval. Use the AI skill's binding and auth helper.

`POST /v1/music/generate` accepts the request shape advertised by the selected
runnable model. Query `GET /v1/models?task=music-generation`, pass a returned
model id, and build the body from that entry's `invocation.inputSchema`. The
schema is generated from the active adapter's runtime type, including valid
conditional branches, required controls, limits, and descriptions for any
structured fields. Do not copy fields from another model or infer structured
controls from prompt prose.

The service validates model-specific controls before reserving credits, reserves the saved price, runs through AI Gateway, stores successful audio in platform R2, settles to provider-reported cost when available, and returns `result.url` for authenticated retrieval through the generated-app proxy pattern above.

`POST /v1/audio/speech` accepts the request shape advertised by the selected
runnable model. Query `GET /v1/models?task=text-to-speech`, pass a returned
model id, and build the body from that entry's `invocation.inputSchema`. Every
speech model takes `text`; the other controls (voice, speed, format and so on)
differ from one model to the next, and a control the chosen model lacks is
refused. Send `language` to every one of them: the language the text is written
in, as a code such as `it`, `de` or `fr-CA`. The line is then read as that
language by a voice native to it. Without it, and without a `voiceId`, a model
may read another language with a strong English accent. The service prices the
reservation from the text before the line is spoken, validates controls against
the synced provider schema, stores the provider's audio as a managed result,
and never returns the temporary provider URL.

- Query `GET /v1/models?task=music-generation` before offering music model choices; only returned models are enabled, priced, and adapter-backed. Build `POST /v1/music/generate` from the selected entry's `invocation.inputSchema`, then proxy the returned `result.url` with forwarded actor headers.
- Query `GET /v1/models?task=text-to-speech` before offering speech model choices; only returned models are enabled, priced, and adapter-backed. Build `POST /v1/audio/speech` from the selected entry's `invocation.inputSchema`, then proxy the returned `result.url` with forwarded actor headers.

# Runtime files in R2

Use R2 for **runtime assets**: blobs and files created or uploaded after the App
is previewed or published, including:

- uploads
- generated images/videos
- exports
- attachments
- user-provided files
- application-owned generated artifacts

Store metadata in D1 or DO storage when queryability matters.

Do not use an R2 binding merely to serve authored files that ship with the App.
Those are source assets under `/app/public`; the builder turns them into
immutable deployment assets and the platform serves them. Read
`assets-and-media` before asset-heavy work, and move binary source bytes through
opaque handles/raw upload sessions rather than JSON or base64 file writes.

Files that exceed current deployment policy or belong to a growing user/media
collection remain runtime assets in R2, Image Library, or Video Library. They are
not copied into an App artifact automatically.

### Media uploads in preview and published apps

Use `put(key, body, options)` for ordinary files, including large byte arrays,
Blobs, strings, and byte streams. Preview splits large bodies before they cross
its RPC boundary; published apps use native R2. A stream is read in bounded
pieces, so the app does not need its own chunking helper. `null` bodies and
object metadata also work. For a large body, conditional writes and whole-body
checksums cannot carry over to multipart; the preview reports that conflict
instead of silently dropping those options.

Use `createMultipartUpload`, `uploadPart`, `complete` and `abort` when a media
workflow needs to control or resume the pieces itself across requests. Preview
buffers at most **16 MiB per part**, so use sequential 8 MiB parts; native R2
requires equal-sized parts of at least 5 MiB except the last. Do not buffer
the whole video.

Multipart handles cross Worker RPC in preview. Await the handle's properties
and `resumeMultipartUpload`; those awaits also work with native published R2:

```ts
const upload = await env.FILES.createMultipartUpload(key, {
  httpMetadata: { contentType: "video/mp4" },
});
const uploadId = await upload.uploadId;
const logicalKey = await upload.key;
// Persist these in an owner-scoped record if the upload must survive requests.
const resumed = await env.FILES.resumeMultipartUpload(logicalKey, uploadId);
try {
  // `parts` yields bounded byte chunks, not the entire object.
  const uploaded: R2UploadedPart[] = [];
  for await (const chunk of parts) {
    uploaded.push(await resumed.uploadPart(uploaded.length + 1, chunk));
  }
  await resumed.complete(uploaded);
} catch (error) {
  await resumed.abort().catch(() => {});
  throw error;
}
```

Preview always applies the app/binding prefix to create and resume operations.
Upload identifiers cannot grant access to another binding's keys. The app must
still authorize its own users before creating, resuming or sharing an upload.
Do not expose provider upload identifiers in public share URLs. Multipart does
not add new conditional-completion options; native R2 validates the part sizes
and etags and an upload may have been aborted before a later call.

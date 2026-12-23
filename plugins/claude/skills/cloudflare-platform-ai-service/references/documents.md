# Document reading and conversion

Use the AI skill's `AI_PROXY` binding and auth helper. Choose the route for the file and result the App needs: native PDF text is free; bounded scan transcription is explicit; large/resumable PDFs use durable imports; citation-ready pages and Markdown conversion use the separate routes below. No text-generation recipe is needed for native extraction.

PDF text and bounded scan-transcription pattern:

```ts
type PdfImageTextMode = "off" | "auto" | "required";

async function readPdfText(
  request: Request,
  env: Env,
  file: Blob,
  options: { imageText?: PdfImageTextMode; modelRouteId?: string } = {},
) {
  const mode = options.imageText ?? "off";
  const query = new URLSearchParams();
  // Omitting the parameter preserves the free parser-only response exactly.
  if (mode !== "off") query.set("imageText", mode);
  if (options.modelRouteId) query.set("model", options.modelRouteId);

  const response = await env.AI_PROXY.fetch(
    `https://ai.internal/v1/pdf/text${query.size ? `?${query}` : ""}`,
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": "application/pdf",
        "X-Firecloud-File-Name": encodeURIComponent("source.pdf"),
      }),
      body: file,
    },
  );
  if (!response.ok) throw new Error("PDF text reading failed.");
  return response.json() as Promise<{
    document: {
      imageText?: {
        attemptedPages: number[];
        complete: boolean;
        completedPages: number[];
        mode: Exclude<PdfImageTextMode, "off">;
        modelRouteId: string | null;
        reason?: "unsupported_scan_layout" | "ocr_page_limit_exceeded";
        status: "not_needed" | "completed" | "unavailable";
      };
      mimeType: "application/pdf";
      name: string;
      pageCount: number;
      pages: string[];
      pageSources?: Array<"native" | "image_text" | "blank" | "unreadable">;
      readableLength: number;
    };
    modelRouteId?: string;
    payerKind?: "runtime_app_customer" | "firecloud_account";
    reservationId?: string;
    usage?: Record<string, number>;
  }>;
}
```

`POST /v1/pdf/text` accepts one raw PDF up to 15 MB and returns ordered page
text plus page count. With no `imageText` parameter (or `imageText=off`), it
uses only the native text layer, makes no model/provider call, creates no credit
reservation, and keeps scan-only pages as ordered empty strings. This is the
cheap default; do not bundle `pdf.js`, `unpdf`, or another PDF parser into each
generated App.

Use `imageText=auto` only when the product should try bounded scan
transcription. Native text is preserved and only unreadable pages are sent as
JPEGs to one platform-qualified vision model. `auto` returns the native pages
with `imageText.status = "unavailable"` and `complete = false` when page images
cannot be mapped safely. Use `imageText=required` when the action must fail
unless every page is readable; a page with nothing on it counts as read and is
marked `blank`. Both modes return `pages` and `pageSources` in PDF page order,
regardless of provider completion order.

The synchronous image path accepts at most eight unreadable pages, images no
larger than 4 MB, and images at least 400 pixels on each edge. A page that is
one large JPEG is sent as it is. On Firecloud any other scan, such as a
black-and-white office scan, is first drawn as a picture in a private renderer
that keeps nothing; a customer's own server reads only the one-JPEG layout for
now. It permits at most two page-model calls at once and 4,096 output tokens
per page, with no automatic paid retry. Pages that cannot be mapped or drawn,
and documents above the OCR-page limit, return stable `unsupported_scan_layout`
or `ocr_page_limit_exceeded` diagnostics before a model call. For book-length
and resumable PDFs, use the durable document service below instead of this
synchronous route.

`GET /v1/models` returns `documentOcrModelRouteIds` and
`defaultDocumentOcrModelRouteId`. Omit `model` to use the platform-selected
default, which Firecloud may change without an App rebuild. When the default
route is rate-limited or down, the next advertised route gets one try. To offer
a runtime override, pass exactly one advertised route ID; an unavailable
explicit route returns `400 model_not_available`, and an explicit route never
silently falls back. Do not put a
model name or route ID in the `ai_service` binding. Passing `model` while image
text is off is a caller error.

Image-text fallback uses credits, paid by whoever pays for the binding's use:
the person, or the App's builder. The service validates the PDF and page
mapping first, then reserves one conservative aggregate amount before the
first model call; a `402` (`insufficient_runtime_credits`, `use_paused` or
`daily_share_used`) therefore occurs before transcription.

Successful responses include the selected route, aggregate usage, payer,
reservation, and any billing settlement warning. A transcription failure returns
`document_ocr_failed` without a partial document. The hold is returned, except
for pages the model answered for with text past the output limit: those are
charged, and the response carries their `usage`. Tell users before the action
that unreadable page images will be sent to the selected AI model and may use
credits.

The endpoint accepts raw PDF bytes only. It does not accept remote URLs,
cross-tenant object references, provider credentials, caller prompts, or tools,
and it does not persist PDFs, images, native text, or transcriptions. Firecloud
uses a fixed non-instructional transcription prompt and treats page contents as
untrusted data.

Durable large-PDF and scan imports:

Use the same `ai_service` binding and forwarded actor headers. Discover
`GET /v1/documents/capabilities` before offering this import path. When
`available` is true, the service accepts private PDFs up to 500 MiB and 2,000
pages, including native text, mixed text/images, and rasterized scans. It uses a
platform-maintained PDFium renderer. Do not install a parser or invoke a compute
shell in each generated App. Password-protected files and pages that exceed the
reported reading bounds fail explicitly; they are never marked ready with
missing pages.

1. `POST /v1/documents` with `{ idempotencyKey, byteSize }`. Persist `job.id`
   against the App's source record before uploading. Keys are scoped to the
   verified organization, App runtime and customer. Reusing a key with different
   input size fails; deleted or expired keys cannot recreate data.
2. Upload `PUT /v1/documents/:id/parts/:number` as raw bytes. Parts are numbered
   from 1 and exactly `limits.partBytes` (8 MiB), except the final part. Compute
   the part's SHA-256 and send it as `X-Part-SHA256`. The first part must begin
   with `%PDF-`. Retrying identical bytes is safe; replacing a saved part fails.
   Forward each bounded part through an authenticated App route. Never encode a
   whole PDF as JSON or buffer the whole original in a Worker.
3. `GET /v1/documents/:id` returns uploaded part sizes and digests, progress and
   safe error codes. Resume missing parts after a connection loss, checking the
   local file's saved part digests. `POST /v1/documents/:id/complete` makes the
   original immutable and starts background reading. Completion can be replayed
   after a lost response. Incomplete uploads expire after 24 hours; completed
   originals, page images and results expire after seven days.
4. Poll progress while `status` is `reading`. Native extraction creates no AI
   credit reservations. Blank pages remain ordered blank pages. Each page gets a
   `kind` from its own contents, with no model call: `scan` when its words are in
   a picture (no native text, or images covering half the page under a short
   native header), `picture` when it has native text and also a photo, chart,
   diagram or table grid in its body, and `text` otherwise. Small logos, stamps,
   signatures, letterheads and an image repeated on most pages leave a page
   `text`. A searchable scan already carries its words, so it is a `picture`.
   Only `scan` pages are transcribed; a document without them becomes `ready`
   with no quote.
5. If `status` is `awaiting_approval`, show the number of `ocrPages` (the
   `scan` pages) and the quoted `estimatedCredits` before paid processing. On
   the user's approval, send `POST /v1/documents/:id/authorize` with the exact
   `quoteId` and a `maxCredits` ceiling at least as large as the quote. Never automatically
   authorize merely because a file was uploaded. The model is platform-selected
   and fixed for this quote; only qualified, priced routes are used. Each page
   is reserved and settled against the original verified payer, with at most one
   page call in a job and two simultaneous calls for an actor.
6. Fetch `GET /v1/documents/:id/pages?after=0` only after `status` is `ready`.
   Follow `nextCursor` until null. Responses contain at most 20 pages and 1 MiB;
   each page has `number`, `kind`, `source`, `nativeText`, `imageText`, and
   reading-order `text`. For `scan` pages, `text` is the full-page
   transcription; the untouched native layer remains in `nativeText`. For `text`
   and `picture` pages, `text` is the native layer. Do not concatenate the two
   layers: full-page OCR already includes native headings. `sha256` identifies
   the immutable original. Index output in bounded batches appropriate for the
   Knowledge binding, keeping one source in the product UI. Finish indexing
   before the document job expires.
7. `GET /v1/documents/:id/pages/:number/image` returns the page as drawn by the
   reader, `image/jpeg` bytes, for `scan` and `picture` pages once the page has
   been read, until the job expires or is deleted. It answers
   `404 document_page_image_not_found` for a `text` or blank page,
   `404 document_page_not_found` past the last page, and
   `409 document_page_not_ready` before that page is read. Forward it through an
   authenticated App route when a person or a model needs to see a chart or
   photo; never make it public.
8. For a known retryable `failed` job, `POST /v1/documents/:id/retry` resumes
   unfinished work and preserves completed pages. `needs_review` means a
   provider, reservation or refund outcome could not be confirmed. Do not
   recreate the import or retry a paid page: inspect its safe diagnostics first.
   Transcriptions that hit the output limit fail and are charged each time;
   partial text is not published.
9. `POST /v1/documents/:id/cancel` stops further page processing; an in-flight
   provider request can still settle. `DELETE /v1/documents/:id` immediately
   revokes access and schedules deletion of the original and all page artifacts.
   Background generation checks prevent cancelled or deleted work from becoming
   ready. Keep the App's own import state and user-facing retry/cancel controls.

The direct Platform MCP tools `get_app_document_job` (`appHandle`, `jobId`,
optional `after`) and `cancel_app_document_job` (`appHandle`, `jobId`) let the App
owner inspect or stop a job. Diagnostics page through at most 50 page states and
include credit totals and stable error codes; they never return document text,
images, filenames or signed headers. Customers cannot inspect another customer's
job, and owners cannot inspect a different organization's or App's job.

Document-to-Markdown conversion pattern:

```ts
async function convertDocument(request: Request, env: Env, file: Blob) {
  const response = await env.AI_PROXY.fetch("https://ai.internal/v1/markdown", {
    method: "POST",
    headers: managedServiceHeaders(request, {
      "Content-Type": file.type,
      "X-Firecloud-File-Name": encodeURIComponent("source.pdf"),
    }),
    body: file,
  });
  if (!response.ok) throw new Error("Document conversion failed.");
  return response.json() as Promise<{
    document: {
      format: "markdown";
      markdown: string;
      mimeType: string;
      name: string;
      tokens: number;
    };
    payerKind: "runtime_app_customer" | "firecloud_account";
  }>;
}
```

Document-to-pages pattern (one call, every supported format, page offsets ready to cite):

```ts
type DocumentPage = {
  ordinal: number; // 1-based position among the returned pages
  label: string; // "page 3", a sheet or heading name, "part 2", or "image"
  number?: number; // the real page number, PDFs only
  text: string;
  start: number; // text.slice(start, end) === page text
  end: number;
};

async function readDocumentPages(
  request: Request,
  env: Env,
  file: Blob,
  name: string,
  options: {
    imageText?: "off" | "auto" | "required";
    modelRouteId?: string;
  } = {},
) {
  const query = new URLSearchParams();
  // PDFs only: omit for the free text-layer path, set for the bounded scan fallback.
  if (options.imageText && options.imageText !== "off")
    query.set("imageText", options.imageText);
  if (options.modelRouteId) query.set("model", options.modelRouteId);
  const response = await env.AI_PROXY.fetch(
    `https://ai.internal/v1/document/pages${query.size ? `?${query}` : ""}`,
    {
      method: "POST",
      headers: managedServiceHeaders(request, {
        "Content-Type": file.type,
        "X-Firecloud-File-Name": encodeURIComponent(name),
      }),
      body: file,
    },
  );
  if (!response.ok) throw new Error("Document page reading failed.");
  return response.json() as Promise<{
    document: {
      format: "pages";
      kind: "pdf" | "document" | "image" | "text";
      mimeType: string;
      name: string;
      pageCount: number; // pages returned (blank pages are dropped)
      pages: DocumentPage[];
      text: string; // every page joined with one blank line
      truncated: boolean; // true past 1,000 pages
      sourcePageCount?: number; // PDFs: pages in the file
      readableLength?: number; // PDFs: characters found in the text layer
      imageText?: unknown; // PDFs with imageText: same shape as /v1/pdf/text
      pageSources?: Array<"native" | "image_text" | "blank" | "unreadable">;
      tokens?: number; // converted formats: Markdown tokens
      // What the file says about itself; absent when it says nothing. Each
      // field is present only when the file states it readably.
      metadata?: {
        title?: string;
        author?: string; // several authors are joined with "; "
        created?: string; // ISO 8601, as precise as the file: "2019", "2019-03-14T09:26:53Z"
        modified?: string; // no offset when the file gives none
      };
    };
    billing?: { status: "settlement_failed"; error: string };
    payerKind?: "runtime_app_customer" | "firecloud_account";
  }>;
}
```

`POST /v1/document/pages` takes the same body, `Content-Type` and `X-Firecloud-File-Name` rules as `/v1/markdown`, plus `text/plain` (`.txt`) and `text/markdown` (`.md`), and returns ordered pages with character offsets instead of one Markdown string. PDFs (up to 15 MB) are read from their text layer for free, one page per PDF page with its real number; `imageText=auto|required` and `model` behave exactly as on `/v1/pdf/text` and can use runtime credits. Word, Excel, OpenDocument, Numbers, CSV, HTML and XML (up to 12 MB) go through the same billed Markdown conversion as `/v1/markdown` and are split on their top-level headings, which is one page per sheet for spreadsheets; a section longer than about 3,000 characters is cut into windows under its heading. Images become one page labelled `image`. Plain text and Markdown are paged directly for free. Use it when the App needs to quote or cite a place in a document: store `pages` as they come and cite `label` plus `start`/`end`; the offsets index `text`, so a citation can be checked with a plain string comparison and no model call.

`metadata` is what the file states about itself: PDF information dictionary and XMP, `docProps/core.xml` for Word and Excel, `meta.xml` for OpenDocument. Older Excel (`.xls`, `.et`), Numbers, CSV, HTML, XML, images, plain text and Markdown return none. The saved dates are the file's claim, and a copy, export or re-save can change them: weigh `created` and `modified` against dates in the text, and never show them as the document's date on their own. Metadata that is broken is left out; the pages still come back.

`POST /v1/markdown` accepts one raw document body up to 12 MB: a PDF; a JPEG, PNG, WebP, GIF, BMP or SVG image; Word `.docx`; Excel `.xlsx`, `.xlsm`, `.xlsb`, `.xls` or `.et`; OpenDocument `.odt` or `.ods`; Apple Numbers `.numbers`; CSV; HTML; or XML. PowerPoint is not supported. Send the document's exact MIME type (for Office files the `application/vnd.openxmlformats-officedocument.…` or `application/vnd.ms-excel…` type, never `application/octet-stream`) and a URI-encoded basename whose extension matches that type in `X-Firecloud-File-Name`; a mismatch is refused before any credits are reserved. The service authenticates the runtime actor, reserves a bounded size-based credit amount, uses Cloudflare Workers AI Markdown Conversion, omits PDF metadata, settles billing, and returns rendered Markdown. Use it for document rendering and structure conversion, not as a guarantee that scan-only PDF body text will be transcribed; use the explicit `imageText` PDF modes for the bounded scan shape above. Upload the original binary to R2 before enqueueing background work; Queue and Durable Object messages should contain only an opaque job id and actor context, never the file bytes or base64.

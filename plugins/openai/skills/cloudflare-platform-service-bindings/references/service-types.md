# Managed binding types

For an older starter, save the following declarations in `src/firecloud-services.d.ts`.
Use a type-only import from `./firecloud-services` in the Worker. Declare only
the bindings the App uses in its Env and manifest. A type cannot grant access.

<!-- managed-service-types:start -->

<!-- prettier-ignore -->
```ts
// Worker bindings. Import the types you need into your own Env.
export type Caller = Request | { handle: string } | "app";
export interface FirecloudServiceError extends Error {
  name: "FirecloudServiceError";
  code?: string;
  status: number;
  body: unknown;
  retryAfter: string | null;
  response: Response;
}

type Data = Record<string, unknown>;
type Page = { cursor?: string | null; limit?: number };
type Group = { group?: string };
type Metadata = Record<string, string | boolean | number>;
type Extraction = "partial" | "complete" | "unknown";
type PageRange = { ordinal:number; label:string; number?:number; start:number; end:number };
type ImageText = { mode:"auto"|"required"; status:"not_needed"|"completed"|"unavailable"; complete:boolean; reason?:string; modelRouteId:string|null; attemptedPages:number[]; completedPages:number[] };
type DocumentKind = "pdf"|"image"|"document"|"text";
export type PageDocument = {
  format:"pages"; kind:DocumentKind; name:string; mimeType:string; text:string; sha256:string;
  pageCount:number; sourcePageCount?:number; truncated:boolean; pages:(PageRange & {text:string})[];
  pageSources?:("native"|"image_text"|"blank"|"unreadable")[]; imageText?:ImageText;
};
type JobPage = {number:number; source:"native"|"mixed"|"image_text"|"blank"; kind?:"text"|"scan"|"picture"; nativeText:string; imageText:string; text:string};
export type DocumentOutput = {outputVersion?:string; nativeOnly?:boolean; unreadScans?:number[]; sha256:string; pageCount:number; nextCursor:number|null; pages:JobPage[]};
export type KnowledgeCitation = PageRange & {source:"native"|"image_text"|"mixed"|"conversion"; kind?:JobPage["kind"]};
export type ExtractionDiagnostics = {
  kind:DocumentKind; sha256:string; pageCount:number; sourcePageCount?:number; truncated:boolean;
  unreadable:number[]; blank:number[]; pictures:number[]; transcribed:number[]; visuals:"unverified"; imageText?:ImageText;
};
export type KnowledgeIngest = {documentId?:string; idempotencyKey?:string; metadata?:Metadata} & (
  | {name:string; content:string; extraction?:"complete"|"partial"}
  | {document:PageDocument}
  | {name:string; outputs:DocumentOutput[]}
);
export type KnowledgeRead = {id:string;versionId:string} & (
  | {complete:true; offset?:never; length?:never; line?:never; find?:never}
  | {offset?:number; length?:number; find?:string; line?:never; complete?:false}
  | {line:number; length?:number; offset?:never; find?:never; complete?:false}
);
export type KnowledgeText = {
  id:string; versionId:string; name:string|null; byteSize:number; status:string;
  source:"submitted_text"; extraction:Extraction; diagnostics?:ExtractionDiagnostics; citations?:KnowledgeCitation[]; totalChars:number;
  offset:number; firstLine:number; text:string; nextOffset:number|null;
  complete:boolean; found?:boolean; nextFindOffset?:number|null;
};
export type KnowledgeItem = {
  byteSize?: number | null;
  versionId?: string;
  source?: "submitted_text";
  extraction?: Extraction;
  diagnostics?: ExtractionDiagnostics;
  id: string;
  name: string | null;
  status: "queued" | "running" | "completed" | "error";
  chunks_count: number | null;
  metadata?: Data;
};
export type KnowledgeChunk = { citations?:KnowledgeCitation[]; text: string; score: number; item: { name: string | null; key: string; id?:string; versionId?:string; byteSize?:number; extraction?:Extraction; diagnostics?:ExtractionDiagnostics } };
export type KnowledgeQuery = ({ query: string } | { messages: Data[] }) & {
  metadataEquals?: Metadata;
  ai_search_options?: { retrieval?: { max_num_results?: number; context_expansion?: 0|1|2|3; [key: string]: unknown } };
};
export type Knowledge = Fetcher & {
  query(input: KnowledgeQuery, caller: Caller, options?: Group): Promise<{ chunks: KnowledgeChunk[] }>;
  ingest(input: KnowledgeIngest, caller: Caller, options?: Group): Promise<{ item: KnowledgeItem }>;
  listItems(page: Page, caller: Caller, options?: Group): Promise<{ items: KnowledgeItem[]; cursor: string | null }>;
  readItem(input: KnowledgeRead, caller: Caller, options?: Group): Promise<KnowledgeText>;
  getItem(id: string, caller: Caller, options?: Group): Promise<{ item: KnowledgeItem }>;
  deleteItem(id: string, caller: Caller, options?: Group): Promise<{ deleted: boolean; id?: string; itemId?: string }>;
  stats(caller: Caller, options?: Group): Promise<{ stats: Data }>;
  deleteGroup(group: string, caller: Caller): Promise<{ deleted: boolean; deletedDocuments: number }>;
};

type Operation<Input, Output = Data, Actor = Caller> = (input: Input, caller: Actor) => Promise<Output>;
type TextInput = ({ prompt: string } | { messages: Data[] }) & Data & { model?: string; stream?: false; maxOutputTokens?: number };
export type ManagedAI = Fetcher & {
  documentPages: Operation<File, {document:PageDocument}>;
  models: Operation<string | undefined, Data & { models: Data[] }>;
  text: Operation<TextInput, Data & { text: string; finishReason?: string | null }>;
  decide: Operation<Data & { questions: Data }>;
  getDecision: Operation<string>;
};
export type RunHistory = {
  messages: ({ id: string; role: "user" | "assistant" | "system"; parts: Data[] } & Data)[];
  compactions: { id: string; fromMessageId: string; toMessageId: string; createdAt: string }[];
  before: string | null;
};
export type Assistant = Fetcher & {
  thinkStep: Operation<Data>;
  startRun: Operation<Data & { runId: string; prompt: string }, { run: Data; created: boolean }>;
  getRun: Operation<string, { run: Data }>;
  // Missing on an own server with an older runtime.
  getRunHistory(id: string, caller: Caller, options?: { before?: string }): Promise<RunHistory>;
  stopRun: Operation<string>;
};
export type Flow = Fetcher & {
  start: Operation<{ idempotencyKey: string; input: Data }>;
  status: Operation<string>;
  cancel: Operation<string>;
};
export type AppEvents = Fetcher & {
  emit(event: { eventName: string; externalEventId: string; payload: Data; subject?: string; correlationKey?: string }): Promise<Data>;
};
export type Notifications = Fetcher & {
  send(message: { to: string; title: string; body?: string; url?: string; badge?: number; tag?: string }): Promise<{ status: "sent" | "nobody_to_reach" | "failed"; sent: number; error?: string }>;
};
export type CallPerson = { id: string; name?: string; key?: string };
export type CallReport = { id: string; ended: boolean; invited: string[]; inCall: { person: string; joinedAt: string }[] };
export type Calls = Fetcher & {
  create(input: { people: CallPerson[] }): Promise<CallReport>;
  invite(id: string, input: { people: CallPerson[] }): Promise<CallReport>;
  remove(id: string, input: { person: string }): Promise<CallReport>;
  get(id: string): Promise<CallReport>;
  end(id: string): Promise<CallReport>;
};
type Scope = { scope: "app" | "personal" };
type ImportCaller = Exclude<Caller,"app">;
type ImportQuote = {quoteId:string; maximumCredits:number; estimatedCredits:number; sha256:string; funding:Data};
type ScanJob = {id:string; status:string; pageCount:number; ocrPages:number; preparedPages:number; expiresAt:string; scanQuote?:ImportQuote & {pages:number[];route:Data}; chargedCredits:number; limits:Data};
export type ScanImport = Fetcher & {
  capabilities(caller: ImportCaller):Promise<Data>;
  create(input:{idempotencyKey:string; byteSize:number},caller:ImportCaller):Promise<{job:ScanJob}>;
  uploadPart(id:string,number:number,part:Blob|Uint8Array,caller:ImportCaller):Promise<Data>;
  complete(id:string,caller:ImportCaller):Promise<{job:ScanJob}>;
  status(id:string,caller:ImportCaller):Promise<{job:ScanJob}>;
  nativePages(id:string,after:number,caller:ImportCaller):Promise<DocumentOutput>;
  quote(id:string,selection:{pages?:number[];model?:string},caller:ImportCaller):Promise<{job:ScanJob}>;
  authorize(id:string,approval:{quoteId:string;maxCredits:number},caller:ImportCaller):Promise<{job:ScanJob}>;
  pages(id:string,after:number,caller:ImportCaller):Promise<DocumentOutput>;
  retry(id:string,caller:ImportCaller):Promise<Data>;
  cancel(id:string,caller:ImportCaller):Promise<Data>;
  remove(id:string,caller:ImportCaller):Promise<Data>;
};
export type DocumentConversion = Fetcher & {
  quote(file:File,idempotencyKey:string,caller:ImportCaller):Promise<{quote:ImportQuote & {expiresAt:number;idempotencyKey:string;destination:string;model:null}}>;
  convert(file:File,approval:{idempotencyKey:string;quoteId:string;expiresAt:number;maxCredits:number},caller:ImportCaller):Promise<{document:PageDocument}>;
};
export type DocumentReader = Fetcher & {
  pages: Operation<File, {document:PageDocument}>;
};
export type Documents = Fetcher & {
  inspect: Operation<Scope & { path: string; sourceScope?: Scope["scope"] }, { ok: true; inspection: Data }>;
  view: Operation<Scope & { path: string; page: number; sourceScope?: Scope["scope"]; fields?: string[] }, { ok: true; view: Data }>;
  generate: Operation<Scope & { request: Data & { idempotencyKey: string; documents: Data[] } }, { ok: true; job: Data }>;
  list: Operation<Scope>;
} & Record<"get" | "retry" | "cancel" | "delete", Operation<Scope & { jobId: string }>>;
type FileCall<Input, Output> = Operation<Input, Output, Exclude<Caller, "app">>;
type Path = { path: string };
type Move = { from: string; to: string };
export type UserFiles = Fetcher & {
  readFile: FileCall<Path, string | null>;
  writeFile: FileCall<Path & { content: string; mimeType?: string }, null>;
  appendFile: FileCall<Path & { content: string; mimeType?: string }, null>;
  exists: FileCall<Path, boolean>;
  stat: FileCall<Path, Data | null>;
  lstat: FileCall<Path, Data | null>;
  mkdir: FileCall<Path & { recursive?: boolean }, null>;
  readDir: FileCall<{ dir: string; limit?: number; offset?: number }, Data[]>;
  glob: FileCall<{ pattern: string }, Data[]>;
  rm: FileCall<Path & { recursive?: boolean; force?: boolean }, null>;
  cp: FileCall<Move & { recursive?: boolean }, null>;
  mv: FileCall<Move, null>;
  usage: FileCall<Record<string, never>, { bytesUsed: number; quotaBytes: number; maxFileBytes: number }>;
  purge: FileCall<Record<string, never>, null>;
};
type RepositoryCall<Input, Output = Data> = (repository: string, input: Input, caller: Caller) => Promise<Output>;
export type VersionedContent = Fetcher & {
  listRepositories: Operation<Page>;
  save: RepositoryCall<{ draft: string; message: string; changes: Data[]; expectedHead?: string; operationId?: string }, { commit: string; draftId: string }>;
  propose: RepositoryCall<{ draft: string }, { candidate: { candidateId: string } }>;
  decide: RepositoryCall<{ candidate: string; decision: "approved" | "rejected"; note?: string }>;
  accept: RepositoryCall<{ candidate: string; operationId?: string }, { commit: string }>;
} & Record<"create" | "restore" | "tree" | "file" | "history" | "compare" | "events" | "candidates" | "drafts" | "operations" | "reconcile", RepositoryCall<Data>>;
export type Semantic = Fetcher & { models: Operation<"embeddings" | "rerank">; embeddings: Operation<Data>; rerank: Operation<Data> };
export type MediaService = Fetcher & {
  actions(caller: Caller): Promise<{ actions: Data[] }>;
  compose: Operation<Data>;
  moderate: Operation<Data>;
};
```

<!-- managed-service-types:end -->

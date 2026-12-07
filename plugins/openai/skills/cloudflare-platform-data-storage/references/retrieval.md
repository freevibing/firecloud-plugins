# Vector and document retrieval

Use Vectorize for semantic search and retrieval:

- document search
- RAG over uploaded/content data
- similarity search

Use Firecloud `vector_index` when the app owns vector production and retrieval
logic: custom embeddings, non-document vectors, explicit metadata filters,
recommendations, clustering, or precise nearest-neighbor control. Preview is
version-isolated and capped at 1,000 vectors, so it proves behavior rather than
production scale.

```json
{
  "type": "vector_index",
  "name": "SEARCH",
  "dimensions": 768,
  "metric": "cosine",
  "embeddingModel": "<enabled embeddings model id>"
}
```

Use `semantic_service` for managed embeddings/reranking; generated apps must
not call raw `env.AI`. Discover an enabled embeddings model and use its returned
id and dimensions rather than copying a model id from guidance.

## Knowledge Index (AI Search)

Use Firecloud `knowledge_index` when the intent is documents in and
search/grounded answers out. It owns built-in document storage, chunking,
indexing jobs, hybrid/vector retrieval, reranking, and grounded chat. This is
the default for handbooks, uploaded files, product documentation, support
knowledge, and other RAG-style document collections.

```json
{
  "type": "knowledge_index",
  "name": "KNOWLEDGE",
  "searchMode": "hybrid",
  "chunkSize": 512,
  "chunkOverlap": 10,
  "grants": ["ingest", "query", "chat", "delete", "inspect"]
}
```

The binding is a signed managed `Fetcher`, not a raw AI Search namespace. This
prevents generated code from enumerating or deleting other apps' instances and
enforces the declared operation grants. Ingestion is asynchronous: retain the
returned item id and poll it, or use Flow **Wait for Indexing**, before assuming
the document is searchable.

---
name: "cloudflare-platform-semantic-service"
description: "Generated-app semantic inference contract for embeddings and reranking."
---

# Semantic Inference Service

Use this when a generated app deliberately controls embeddings, reranking, vectors, filters, or retrieval logic. Load `cloudflare-platform-managed-service-auth` before calling it.

## Binding

```json
{ "type": "semantic_service", "name": "SEMANTIC" }
```

```ts
export interface Env {
  SEMANTIC: Fetcher;
}
```

## Contract

`semantic_service` exposes `GET /v1/models?task=embeddings|rerank`,
`POST /v1/embeddings`, and `POST /v1/rerank`. Pair it with `vector_index` when
the app intentionally controls vectors.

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
import type { Semantic } from "./firecloud-services";

export interface Env {
  SEMANTIC: Semantic;
}
```

## Contract

`semantic_service` exposes `GET /v1/models?task=embeddings|rerank`,
`POST /v1/embeddings`, and `POST /v1/rerank`. Use `env.SEMANTIC.models("embeddings", request)` or `env.SEMANTIC.models("rerank", request)` to find routes. Use `env.SEMANTIC.embeddings(input, request)` and `env.SEMANTIC.rerank(input, request)` for JSON calls. Pair it with `vector_index` when
the app intentionally controls vectors.

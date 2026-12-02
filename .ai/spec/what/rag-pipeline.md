# RAG Pipeline

Dual-architecture retrieval system: OKP (Red Hat product docs via the RHOKP MCP endpoint) for OCP documentation and BYOK (customer FAISS indexes) for customer-provided content.

## End-to-End Flow

### A) OKP Flow (OCP Product Docs) — Runtime Retrieval

1. The operator deploys the standalone RHOKP Deployment (`lightspeed-rhokp`) with a ClusterIP Service on HTTPS port 8443, accessible to any pod in the operator namespace (app-server, agentic sandbox). TLS is provided by OpenShift service-ca (OLS-3697).
2. The operator generates `openshift_docs_mcp` config in `olsconfig.yaml` pointing to the RHOKP MCP endpoint (`https://lightspeed-rhokp.<ns>.svc:8443/mcp`; OLS-4714).
3. At startup, the service initializes an MCP client (`MultiServerMCPClient`, server name `rhokp`) and caches the RHOKP `search` tool.
4. At query time, the `search` LangChain tool is registered. The LLM decides when to invoke it.
5. When invoked, the tool passes the query, cluster product filters (resolved from `OCP_CLUSTER_VERSION` / `OLS_ROSA_PRODUCT`), and `rows` = `max_results` to the RHOKP MCP search tool. Query embedding happens inside RHOKP — the service bundles no OKP embedding model.
6. Results are serialized as JSON passages; citations (`referenced_documents`) are extracted from `online_source_url`/`docs_url` + `title`. Failures degrade gracefully: the tool returns a structured error and the request continues.
7. The LLM grounds its answer on the returned passages.

### B) BYOK Flow (Customer Content) — Unchanged

1. Customers build FAISS indexes from Markdown using the BYOK tool image.
2. Customer RAG images are referenced in the `OLSConfig` CR (`spec.ols.rag[]`).
3. The operator mounts BYOK indexes via init containers into a shared volume.
4. At startup, the service loads BYOK FAISS indexes using `sentence-transformers/all-mpnet-base-v2`.
5. At query time, BYOK chunks are retrieved via vector similarity, truncated to fit the token budget, and merged into the prompt context as direct RAG.
6. When both OKP and BYOK are active, BYOK chunks go into prompt context first, then the LLM can additionally call the OKP tool.

## BYOK Content Prioritization

When BYOK chunks are present in the prompt context, the system adjusts prompt instructions to prioritize customer domain knowledge over OKP tool results. This prevents the LLM from reflexively preferring generic OCP documentation over organization-specific content.

### Prompt Priority Rules

When BYOK context is present:

1. **BYOK context instruction** — the generic "Use the retrieved document" instruction is replaced with a BYOK-aware variant that labels the content as domain-specific knowledge provided by the organization. The instruction tells the LLM to treat BYOK content as authoritative for topics it addresses, but to disregard it if the chunks appear unrelated to the user's query.
2. **OKP tool guidance** — the OKP supplement is replaced with a variant that positions OKP as supplementary. The "ALWAYS call this tool" directive is removed. The LLM is instructed to use the `search` tool only to fill in general OpenShift details that the domain knowledge does not cover, and never to contradict or override relevant domain knowledge.
3. **Chunk labeling** — BYOK chunks are formatted with a `"Domain Knowledge:"` prefix instead of the generic `"Document:"` prefix, reinforcing the source distinction in the prompt.

When BYOK context is **not** present (OKP-only): all prompt instructions remain unchanged from current behavior.

### Rationale

The current prompts contain two competing "ALWAYS" directives: the base instruction says to always use provided context as the primary source of truth, while the OKP tool supplement says to always call the `search` tool before answering. The OKP directive is more specific and actionable, so LLMs preferentially follow it — even when BYOK content directly answers the question with organization-specific procedures.

The qualified instruction ("if they address the user's specific question") mitigates the risk of low-relevance BYOK chunks polluting answers. FAISS retrieval always returns top-K results regardless of relevance, and the current similarity cutoff (0.3) is permissive. Rather than tuning numeric thresholds, the prompt lets the LLM judge whether the domain knowledge is relevant to the specific query.

## Integration Contracts

### OKP — RHOKP MCP Contract

| Endpoint | Method | Purpose |
|---|---|---|
| `https://lightspeed-rhokp.<ns>.svc:8443/mcp` | MCP | RHOKP `search` tool (arguments: `query`, `products`, `rows`) |

### OKP Configuration (olsconfig.yaml)

| Field | Purpose |
|---|---|
| `ols_config.openshift_docs_mcp.url` | RHOKP MCP HTTPS endpoint (operator-generated, `https://lightspeed-rhokp.<ns>.svc:8443/mcp`) |
| `ols_config.openshift_docs_mcp.max_results` | Maximum results requested per query (`rows`; default 5, range 1–20) |

### BYOK — Filesystem Paths

| Path | Producer | Consumer | Content |
|---|---|---|---|
| `/rag/vector_db/{index_name}/` | BYOK init container | service | FAISS index files (docstore, index_store, graph_store, vector_store, metadata) |
| `/app-root/embeddings_model/` | service image | service | HuggingFace-compatible model directory (all-mpnet-base-v2), symlinked into pre-populated offline HF caches |

### BYOK Configuration (olsconfig.yaml)

| Field | Purpose |
|---|---|
| `ols_config.reference_content.indexes[].product_docs_index_path` | Path to FAISS index directory |
| `ols_config.reference_content.indexes[].product_docs_index_id` | Optional ID for deserialization |
| `ols_config.reference_content.indexes[].product_docs_origin` | Human-readable label for logging |

Note: the generated `olsconfig.yaml` may also contain `ols_config.reference_content.embeddings_model_path`; the service does not read this key — the BYOK embedding model is fixed and bundled in the service image.

Note: `ols_config.reference_content` is only populated when BYOK `rag[]` entries exist in the CR. It is no longer used for OCP product docs.

### Embedding Models

| Model | Used For | Dimensionality |
|---|---|---|
| `sentence-transformers/all-mpnet-base-v2` | BYOK FAISS queries | 768 |

The BYOK model is bundled in the service image. OKP query embedding happens server-side inside RHOKP; the granite model was removed from the service image with the RHOKP MCP cutover (OLS-4714).

### Chunk Metadata

**BYOK chunks** carry metadata through the pipeline:
- `docs_url` (source URL), `title` (document title)
- HTML pipeline adds: `section_title`, `chunk_index`, `total_chunks`, `token_count`, `source_file`
- For llama-stack backends: `document_id` (for citation linking)

**OKP passages** carry:
- `text` (serialized JSON result), `title` (document title), `docs_url`/`online_source_url` (source URL)
- Citations are extracted by the service into `referenced_documents`, deduplicated by URL

## Repo Ownership

| Repo | Owns |
|---|---|
| **lightspeed-rag-content** | BYOK tool image only. Main RAG content image deprecated. |
| **lightspeed-service** | BYOK index loading, OKP docs MCP tool registration, query embedding (mpnet, BYOK only), score filtering, deduplication, readiness probe integration |
| **lightspeed-operator** | RHOKP standalone Deployment/Service, `openshift_docs_mcp` config generation, BYOK init container setup |

## Planned Changes

| Ticket | Summary |
|---|---|
| OLS-2704 | RAG as service / MCP interface |
| OCPSTRAT-1492 | Layered product knowledge (CNV, ACM, RHOSO) |
| OLS-1872 | BYOK Phase 2: one-click import from Git/Confluence |
| — | Multi-product OKP filtering (RFE pending with OKP product) |
| — | Multi-version OKP support (RFE pending with OKP product) |
| OLS-3799 | Operator: add wait-for-rhokp init container to block app-server startup until RHOKP is reachable |

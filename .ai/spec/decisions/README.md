# Architectural Decision Records

This directory holds lightweight decision records for the OLS workspace, numbered chronologically by when each decision was made.

Each file follows the naming convention `NNNN-slug.md` (e.g., `0001-langchain-llm-abstraction.md`).

## Index

### Project Founding (2023-10)

| # | Decision | Repos |
| --- | --- | --- |
| [0001](0001-langchain-llm-abstraction.md) | LangChain as unified LLM interface | service |
| [0002](0002-fastapi-single-worker.md) | FastAPI with single Uvicorn worker | service |
| [0003](0003-rag-over-fine-tuning.md) | RAG over fine-tuning for knowledge grounding | service, rag-content |

### Core Platform (2024-01 — 2024-08)

| # | Decision | Repos |
| --- | --- | --- |
| [0004](0004-operator-deployment-model.md) | Singleton CR, operator deploys all components | operator |
| [0005](0005-plugin-proxy-api-calls.md) | All API calls through console plugin proxy | console, agentic-console |
| [0006](0006-security-baseline.md) | File-path credentials, TLS 1.2+, FIPS-ready | service, operator, collector |
| [0007](0007-prebuilt-faiss-read-only.md) | Pre-built FAISS indexes, read-only at runtime | rag-content, service |
| [0008](0008-embedding-model-in-image.md) | Embedding model shipped in container image | rag-content, service |
| [0009](0009-postgresql-for-persistence.md) | PostgreSQL for cache, quota, and templog | service, operator, collector |
| [0010](0010-konflux-hermetic-builds.md) | Hermetic builds with Konflux CI | all |
| [0011](0011-multi-provider-llm-abstraction.md) | 8+ providers with self-registration | service, operator |
| [0012](0012-disconnected-operation.md) | Air-gapped deployment support | all |

### Classic OLS Maturity (2025-04 — 2026-03)

| # | Decision | Repos |
| --- | --- | --- |
| [0013](0013-mcp-for-tool-integration.md) | MCP for external tool integration | service, operator, sandbox |
| [0014](0014-sse-streaming-first.md) | SSE streaming as primary API | service, console |
| [0015](0015-token-budget-partitioning.md) | Context window partitioning with charge order | service |
| [0016](0016-mcp-app-iframe-sandboxing.md) | Sandboxed iframe with JSON-RPC 2.0 | console, service |
| [0017](0017-skills-progressive-disclosure.md) | Three-level skill loading | service |
| [0018](0018-ask-vs-troubleshooting-modes.md) | ASK vs TROUBLESHOOTING query modes | service, console |

### Agentic Launch (2026-04 — 2026-05)

| # | Decision | Repos |
| --- | --- | --- |
| [0019](0019-multi-phase-agentic-workflow.md) | Six-phase lifecycle with approval gate | agentic-operator, sandbox, agentic-console, alerts-adapter |
| [0020](0020-agentic-state-model.md) | Condition-derived phase + immutable result CRs | agentic-operator, agentic-console |
| [0021](0021-approval-gate-design.md) | Dual approval model with RBAC enforcement | agentic-operator, agentic-console |
| [0022](0022-sandbox-isolation.md) | Ephemeral pods with per-run ServiceAccount | agentic-operator, sandbox |
| [0023](0023-alerts-adapter-design.md) | Polling, stateless, create-only adapter | alerts-adapter |

### Recent Design (2026-06 — 2026-08)

| # | Decision | Repos |
| --- | --- | --- |
| [0024](0024-three-layer-product-architecture.md) | Classic / Agentic / Multicluster layer split | all |
| [0025](0025-dual-rag-architecture.md) | OKP (Solr) + BYOK (FAISS) dual systems | service, rag-content, operator |
| [0026](0026-audit-logging-design.md) | Full-fidelity OTel audit with EU AI Act compliance | service, sandbox, agentic-operator, collector |
| [0027](0027-bedrock-single-provider.md) | Single Bedrock provider with model-prefix routing | service, operator |
| [0028](0028-multicluster-architecture.md) | Hub as router + per-spoke CRs | hub, hub-ui |
| [0029](0029-cross-operator-integration.md) | ConfigMap-based inter-operator handoff | operator, agentic-operator |
| [0030](0030-observability-architecture.md) | Custom OTel Collector with per-phase traces | collector, agentic-operator, sandbox |
| [0031](0031-config-driven-reasoning.md) | Config-driven reasoning via freeform map | service, operator |
| [0032](0032-dynamic-product-filtering.md) | LLM-driven product selection for doc search | service, operator |
| [0033](0033-script-grounded-rbac.md) | RBAC derived from concrete remediation scripts | sandbox, agentic-operator |
| [0034](0034-hybrid-rag-tool-selection.md) | Dense + sparse retrieval for tool/skill filtering | service |
| [0035](0035-remove-claude-sdk.md) | Remove proprietary binary from sandbox | sandbox |
| [0036](0036-rhokp-standalone-deployment.md) | Standalone HTTPS, not sidecar | operator, service |

### Version Gating and Bundle Consolidation (2026-08 — 2026-10)

| # | Decision | Repos |
|---|---|---|
| [0037](0037-agentic-version-gating.md) | **Superseded:** agentic layer gated to OCP ≥ 5.0 via two version-split bundles | operator, agentic-operator |
| [0042](0042-unified-olm-bundle-runtime-gating.md) | One unified OLM bundle; tri-state Version-CR gate (Enabled/Disabled/Unknown) plus explicit AgenticOLSConfig creation for workflows | operator, agentic-operator |

### MCP Tool RBAC (2026-08)

| # | Decision | Repos |
|---|---|---|
| [0038](0038-mcp-tool-rbac-resolution.md) | Sandbox admission for Kubernetes-authenticated MCP tools: read-only tools are allowed; non-read-only tools require valid `_meta["openshift.io/rbac"]`; non-compliant tools are filtered before LLM exposure | agentic-sandbox |

### Timeout Enforcement (2026-08)

| # | Decision | Repos |
|---|---|---|
| [0039](0039-layered-agent-timeouts.md) | One agent budget with cooperative and hard sandbox enforcement | agentic-operator, sandbox |

### Agentic Run Termination (2026-09)

| # | Decision | Repos |
|---|---|---|
| [0040](0040-agentic-run-termination.md) | Unified hard-stop contract for per-run cancellation and global suspension | agentic-operator, agentic-console |

### Sandbox Credentials (2026-09)

| # | Decision | Repos |
|---|---|---|
| [0041](0041-sandbox-sdk-delegated-tokens.md) | SDK-delegated short-lived tokens; Azure Entra ID via built-in `AsyncAzureOpenAI`, Bedrock STS assume-role via botocore | agentic-sandbox, agentic-operator |

### Tool-Result Safety (2026-09)

| # | Decision | Repos |
|---|---|---|
| [0042](0042-llm-tool-result-inspection.md) | LLM classifier for model-visible tool results and errors | service, operator, agentic-operator, agentic-sandbox |

### Agentic Data Collection (2026-10)

| # | Decision | Repos |
|---|---|---|
| [0043](0043-agentic-data-collection-via-otel.md) | [PLANNED: OLS-4493] **Superseded** by 0052: local FileExporter trace-batch JSONL with a rotated-file Dataverse OTel consumer | operator, agentic-operator, agentic-sandbox, collector, lightspeed-core/lightspeed-to-dataverse-exporter |
| [0052](0052-in-collector-dataverse-exporter.md) | [PLANNED: OLS-4493] In-Collector `dataverse` exporter batches Agentic traces in memory and uploads them directly to ingress | operator, agentic-operator, agentic-sandbox, collector, lightspeed-core/lightspeed-to-dataverse-exporter |

### Operand Network Policies (2026-09)

| # | Decision | Repos |
|---|---|---|
| [0044](0044-operand-network-policy-scope.md) | Scoped operand egress, documented dynamic-destination exceptions, standard NetworkPolicy pending acceptance | operator, hub, agentic-operator |

### Multicluster Agent Baseline RBAC (2026-10)

| # | Decision | Repos |
|---|---|---|
| [0045](0045-multicluster-agent-baseline-rbac.md) | Configurable fleet defaults and spoke additions via seed-SA discovery; permission filtering amended by 0048 | hub, agentic-operator |
| [0048](0048-name-based-remote-reader-exceptions.md) | Retain remote reader validation with exact-name exceptions for cluster-reader and cluster-monitoring-view; local validation unchanged | hub, agentic-operator |

### On-Demand Multicluster Lifecycle (2026-10)

See also [0055: MCE-only spoke registration for Early Access](0055-mce-only-registration.md), which amends 0028 and 0046.

| # | Decision | Repos |
|---|---|---|
| [0046](0046-hubconfig-driven-multicluster-lifecycle.md) | HubConfig activates an OLS-managed hub operand; install-time RBAC, drain-before-decommission shutdown | operator, hub, agentic-operator, alerts-adapter |

### Tool-Output Redaction (2026-11)

| # | Decision | Repos |
|---|---|---|
| [0047](0047-tool-output-redaction-policy.md) | [PLANNED: OLS-3939] One policy contract with separate Classic and Agentic runtimes, sanitized UI replies and raw source audit evidence | service, console, operator, agentic-operator, agentic-sandbox, agentic-console |

### Agentic Token Usage (2026-11)

| # | Decision | Repos |
|---|---|---|
| [0049](0049-sandbox-token-usage-accounting.md) | [PLANNED: OLS-3760] Callback-based token accounting per sandbox invocation; outputTokens stays billed total, reasoning as complete-or-unset subset, tool/skill tokens from input differences | agentic-sandbox, agentic-operator |

### Unified Execution Core (2026-11)

| # | Decision | Repos |
|---|---|---|
| [0053](0053-shared-deepagents-execution-core.md) | [PLANNED: OLS-4671] One DeepAgents core library (`lightspeed-agent-core`) for chat and batch; hash-pinned sdist without a package index; sandbox implementation wins; context management delegated to DeepAgents; custom approval and turn-limit continuation middleware; hard cutover | service, agentic-sandbox, console, agent-core (new) |

### FIPS Compliance (2026-11)

| # | Decision | Repos |
|---|---|---|
| [0050](0050-native-go-fips.md) | Native Go FIPS 140-3 provider (`GOFIPS140=certified`, `//go:debug fips140=on`, ubi9-micro); byok-go keeps non-crypto CGo | operator, agentic-operator, hub, collector, alerts-adapter, rag-content |
| [0051](0051-x86-64-v2-isa-level.md) | Build-time x86-64-v2 ISA verification for all Go binaries (`check-isa-level`, `GOAMD64=v2`); replaces ld.so enforcement lost to static linking | operator, agentic-operator, hub, collector, alerts-adapter, rag-content |

### Agentic Run Namespace Scope (2026-12)

| # | Decision | Repos |
|---|---|---|
| [0054](0054-agentic-run-namespace-scope.md) | [PLANNED: OLS-5136] Reconcile AgenticRuns and related namespaced CRDs only in the operator install namespace; foreign runs stay inert and visible in the console; no admission rejection; mitigates CVE-2026-133354 | agentic-operator, operator, agentic-console |

### Model Token Limits (2026-12)

| # | Decision | Repos |
|---|---|---|
| [0056](0056-model-token-limit-overrides.md) | [PLANNED] Optional `Agent.spec.contextWindow` and `maxOutputTokens`; Classic fields unchanged; operators only translate; no defaults at any entry point; when both are given, the core sets the input limit to window − output | agentic-operator, agentic-sandbox, agent-base, service |

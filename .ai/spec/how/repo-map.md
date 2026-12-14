# Repo Map

Lookup table: concern → repo(s) → spec file(s). Use this to find where to go when updating specs or implementing a feature.

## Classic OLS — Service

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Query processing & prompt composition | lightspeed-service | `what/query-processing.md`, `how/query-pipeline.md` |
| LLM provider support (OpenAI, Azure, WatsonX, RHEL AI) | lightspeed-service | `what/llm-providers.md`, `how/llm-providers.md` |
| MCP tool integration & tool calling loop | lightspeed-service | `what/tools.md`, `how/tools.md` |
| Tool-result prompt-injection inspection | lightspeed-service | Parent `what/tool-result-inspection.md`; child `what/tools.md`, `how/tools.md` |
| Tool-output secret/PII redaction and sanitized chat SSE | lightspeed-service, lightspeed-console | [PLANNED: OLS-3939] Parent `what/tool-output-redaction.md`, `what/tool-output-redaction-chat.md`; child specs align during implementation |
| MCP apps (UI resources, tool proxy) | lightspeed-service | `what/mcp-apps.md` |
| RAG retrieval at query time | lightspeed-service | `what/rag.md` |
| OKP retrieval (Solr hybrid search) | lightspeed-service | `what/rag.md` |
| Conversation history & caching | lightspeed-service | `what/conversation-history.md`, `how/cache.md` |
| Authentication & authorization | lightspeed-service | `what/auth.md` |
| Quota management | lightspeed-service | `what/quota.md` |
| Skills (hybrid RAG matching) | lightspeed-service | `what/skills.md` |
| Agent modes (ask, troubleshooting) | lightspeed-service | `what/agent-modes.md` |
| Prompt templates | lightspeed-service | `what/prompts.md` |
| REST API endpoints | lightspeed-service | `what/api.md` |
| Observability (metrics, logging) | lightspeed-service | `what/observability.md` |
| Security (TLS, redaction, input validation) | lightspeed-service | `what/security.md` |
| Configuration model | lightspeed-service | `what/config.md`, `how/config.md` |

## Classic OLS — Operator

| Concern | Repo | Spec Files |
| --- | --- | --- |
| OLSConfig CRD & API | lightspeed-operator | `what/crd-api.md` |
| Agentic run retention setting and handoff | lightspeed-operator | [PLANNED: OLS-4280] Parent `what/terminal-run-ttl.md`; child `what/crd-api.md`, `what/agentic-sandbox-profile.md` |
| Reconciliation loop | lightspeed-operator | `what/reconciliation.md`, `how/reconciliation.md` |
| App server deployment | lightspeed-operator | `what/app-server.md` |
| Console plugin deployment | lightspeed-operator | `what/console-ui.md` |
| PostgreSQL deployment | lightspeed-operator | `what/postgres.md` |
| TLS configuration | lightspeed-operator | `what/tls.md` |
| Resource lifecycle & cleanup | lightspeed-operator | `what/resource-lifecycle.md` |
| OLM bundle composition | lightspeed-operator | `what/bundle-composition.md` |
| FBC release pipeline (adding OCP versions) | lightspeed-operator | `how/fbc-release.md` |
| Agentic alerts adapter deployment | lightspeed-operator | [PLANNED: OLS-3236] `what/reconciliation.md` |
| Agentic console plugin deployment | lightspeed-operator | [PLANNED: OLS-3236] `what/reconciliation.md` |
| Observability (ServiceMonitor, PrometheusRule) | lightspeed-operator | `what/observability.md` |
| Security (RBAC, NetworkPolicy) | lightspeed-operator | Parent `what/operand-network-policies.md`; child `what/security.md` |
| Config generation (olsconfig.yaml) | lightspeed-operator | `how/config-generation.md` |
| Deployment generation | lightspeed-operator | `how/deployment-generation.md` |
| CLI (oc-ols) | lightspeed-operator | `how/cli.md` |
| CLI binary distribution | lightspeed-operator | `how/cli-distribution.md` |

## Classic OLS — Console

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Chat UI & streaming | lightspeed-console | `AGENTS.md` (no `.ai/spec/` yet) |
| Context attachment (YAML, logs) | lightspeed-console | `AGENTS.md` |
| Conversation history UI | lightspeed-console | `AGENTS.md` |
| Tool result visualization | lightspeed-console | `AGENTS.md` |

## Classic OLS — RAG Content

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Content sources (BYOK customer Markdown) | lightspeed-rag-content | `what/content-sources.md` |
| Embedding pipeline (chunking, vectorization — BYOK only) | lightspeed-rag-content | `what/embedding-pipeline.md`, `how/plaintext-pipeline.md`, `how/html-pipeline.md` |
| BYOK (customer custom content) | lightspeed-rag-content | `what/byok.md` |
| Container image build (main image deprecated, BYOK tool image only) | lightspeed-rag-content | `what/container-build.md`, `how/container-build.md` |
| LSC library (shared utilities — BYOK scope) | lightspeed-rag-content | `how/lsc-library.md` |

## Agentic OLS — Operator

| Concern | Repo | Spec Files |
| --- | --- | --- |
| AgenticRun lifecycle (analysis → execution → verification) | lightspeed-agentic-operator | `what/run-lifecycle.md` |
| Terminal-run TTL and fixed deletion deadline | lightspeed-agentic-operator | [PLANNED: OLS-4280] Parent `what/terminal-run-ttl.md`; child `what/crd-api.md`, `what/run-lifecycle.md` |
| Per-run cancellation and global sandbox hard-stop | lightspeed-agentic-operator | [PLANNED: OLS-3298, OLS-4132] `what/crd-api.md`, `what/run-lifecycle.md`, `what/system-config.md`, `what/sandbox-execution.md`, `how/reconciler.md`, `decisions/0001-global-kill-switch-confirmation.md` |
| Approval gates & policies | lightspeed-agentic-operator | `what/approval.md` |
| Agentic CRD API (AgenticRun, Agent, LLMProvider) | lightspeed-agentic-operator | `what/crd-api.md` |
| Model token limits (`Agent.spec.contextWindow`, `maxOutputTokens`) | lightspeed-agentic-operator, lightspeed-agentic-sandbox, lightspeed-agent-base | [PLANNED] Parent `what/agentic-runs.md` (Model Token Limits), `what/unified-execution-core.md` rule 16, ADR 0056; child agentic-operator `what/crd-api.md` rule 17a, `what/sandbox-execution.md`; sandbox `what/configuration.md` rule 2a |
| Sandbox provisioning & execution | lightspeed-agentic-operator | `what/sandbox-execution.md` |
| Sandbox egress exception | lightspeed-agentic-operator | [PLANNED: OLS-4171] Parent `what/operand-network-policies.md`; child `what/sandbox-execution.md` |
| Run-level tool configuration (MCP servers, skills, required secrets) | lightspeed-agentic-operator | [PLANNED: OLS-4060] `what/crd-api.md`, `what/sandbox-execution.md`, `what/run-lifecycle.md` |
| Reconciler implementation | lightspeed-agentic-operator | `how/reconciler.md` |
| CLI (oc-agentic) | lightspeed-agentic-operator | `how/cli.md` |
| CLI binary distribution | lightspeed-agentic-operator | `how/cli-distribution.md` |
| Product data trace emission | lightspeed-agentic-operator | [PLANNED: OLS-4246] `what/data-collection.md`, `what/audit-logging.md`, `what/run-lifecycle.md` |

## Agentic OLS — Console

| Concern | Repo | Spec Files |
| --- | --- | --- |
| AgenticRun list/detail UI | lightspeed-agentic-console | `what/run-lifecycle.md` |
| Per-run Stop control and cancellation presentation | lightspeed-agentic-console | [PLANNED: OLS-3298, OLS-4134] `what/run-lifecycle.md`, `how/k8s-data-layer.md` |
| Dynamic configuration components | lightspeed-agentic-console | `what/dynamic-components.md` [PLANNED -- file does not yet exist] |
| Configuration UI (approval policies, providers, agents) | lightspeed-agentic-console | `what/configuration.md` |
| Console plugin system integration | lightspeed-agentic-console | `how/console-plugin-system.md` |
| K8s data fetching layer | lightspeed-agentic-console | `how/k8s-data-layer.md` |

## Agentic OLS — Sandbox

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Batch agent input/result contract (ConfigMap/Pod/Result CR) | lightspeed-agentic-sandbox | `what/run-api.md` |
| LLM provider contract (Claude, Gemini, OpenAI) | lightspeed-agentic-sandbox | `what/provider-contract.md` |
| LiteLLM Proxy compatibility | lightspeed-agentic-sandbox | [PLANNED: OLS-3663] Use the existing OpenAI-compatible route with a customer-managed proxy, no new provider type, and the same E2E suite in Konflux. See the [design](../../../docs/superpowers/specs/2026-11-26-ols-3663-litellm-proxy-design.md). |
| Configuration (env vars, provider selection) | lightspeed-agentic-sandbox | `what/configuration.md` |
| Tool-result prompt-injection inspection on all implemented DeepAgents routes, including the sandbox-only Azure input-filter policy | lightspeed-agentic-sandbox | Parent `what/tool-result-inspection.md` (Azure exception: rule 44a; controlled diagnostics: rules 99a, 103a); child `what/provider-contract.md`, `what/configuration.md` |
| Tool-output redaction, native-span boundary and per-reply UI signal | lightspeed-agentic-sandbox, lightspeed-agentic-operator, lightspeed-agentic-console | [PLANNED: OLS-3939] Parent `what/tool-output-redaction.md`, `what/tool-output-redaction-agentic.md`; child specs align during implementation |
| Azure OpenAI Entra ID / API-key credential resolution and shared DeepAgents integration | lightspeed-agentic-sandbox | [OLS-3050, OLS-4470, OLS-4471] `what/configuration.md` (rule 9a), `what/provider-contract.md` (native Azure integration and SDK-delegated credentials), `how/provider-architecture.md`; validation in agentic-operator `what/crd-api.md` (rule 21a); parent ADR `decisions/0041-sandbox-sdk-delegated-tokens.md` |
| AWS Bedrock static-key / STS assume-role credential resolution | lightspeed-agentic-sandbox | [OLS-4092] `what/configuration.md` (rule 9b), `what/provider-contract.md` (rule 39), `how/provider-architecture.md`; validation in agentic-operator `what/crd-api.md` (rule 21b); ADR `decisions/0041-sandbox-sdk-delegated-tokens.md`. Anthropic-on-Bedrock model path unchanged. |
| Health probes | lightspeed-agentic-sandbox | `what/health-probes.md` |
| Provider architecture (adapters) | lightspeed-agentic-sandbox | `how/provider-architecture.md` |
| Single DeepAgents harness for all implemented routes; legacy runtime adapters removed | lightspeed-agentic-sandbox | [PARTIALLY IMPLEMENTED: OLS-4434] child `what/provider-contract.md` rules 50–67, `what/configuration.md`, `how/provider-architecture.md`, `decisions/0003-single-deepagents-harness.md`; Azure API-key/Entra use the shared harness; Vertex/OpenAI is unsupported and out of scope, with required removal tracked by the parent support boundary below. Dependency cleanup and route-specific acceptance remain separate; parent `what/tool-result-inspection.md`, `what/agentic-data-collection.md` retain shared safety/evidence and telemetry compatibility authority |
| Vertex/OpenAI exclusion and required support removal | lightspeed-agentic-sandbox, lightspeed-agentic-operator | Parent [support boundary](../what/agentic-runs.md#vertexopenai-support-exclusion); [PLANNED] remove sandbox configuration/routing scaffolding and operator Vertex-specific OpenAI API/schema/validation/wiring, with negative tests. Not deferred implementation. Child sandbox `what/configuration.md`, `what/provider-contract.md`, `how/provider-architecture.md`; operator `what/crd-api.md`, `what/sandbox-execution.md`. Other Vertex and OpenAI routes remain supported. |
| Product trace instrumentation (GenAI semconv `schema_url` 1.41.0; successful raw tool results remain evidence even if inspection rejects them) | lightspeed-agentic-sandbox | [PLANNED: OLS-4246] parent [collection contract](../what/agentic-data-collection.md); `what/data-collection.md`, `what/audit-logging.md`, `what/provider-contract.md`, `what/run-api.md` |
| Token usage per sandbox invocation and AgenticRun, plus operator Prometheus export | lightspeed-agentic-sandbox, lightspeed-agentic-operator | [OLS-3661, OLS-4920, OLS-4921; PLANNED: OLS-3998] parent [token usage contract](../what/token-usage.md); sandbox measurement remains defined by `what/provider-contract.md`, `what/run-api.md`, and `how/provider-architecture.md`; operator aggregation, completeness, and metric export are defined by `what/crd-api.md`, `what/sandbox-execution.md`, and `what/system-overview.md`; ADR `decisions/0049-sandbox-token-usage-accounting.md` |

## Shared — Execution Core [PLANNED: OLS-4671]

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Shared DeepAgents execution core (agent, routing, MCP, inspection, context management, approval/turn-limit middleware, usage, tracing) | lightspeed-agent-core (new; not yet created) | Parent `what/unified-execution-core.md`; ADR `decisions/0053-shared-deepagents-execution-core.md`; planned core specs: [spec plan](../../../docs/superpowers/specs/2026-11-23-OLS-4671-agent-core-spec-plan.md) |
| Core distribution (hash-pinned GitHub release sdist, provider extras) | lightspeed-agent-core, lightspeed-service, lightspeed-agentic-sandbox | Parent `what/unified-execution-core.md` rules 8–13 |
| Chat entry point on the core, turn-limit continuation | lightspeed-service, lightspeed-console | Parent `what/unified-execution-core.md`; child service `what/execution-core.md` (plus planned markers in `what/tools.md`, `what/agent-modes.md`, `what/query-processing.md`, `what/api.md`); console via implementation story (no `.ai/spec/`) |
| Batch entry point on the core | lightspeed-agentic-sandbox | Parent `what/unified-execution-core.md`; child sandbox `what/provider-contract.md` rules 68–74, decision `0004-consume-shared-agent-core.md` |

## Agentic OLS — Alerts Adapter

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Alert polling & deduplication | lightspeed-agentic-alerts-adapter | `AGENTS.md` (no `.ai/spec/` yet) |
| AgenticRun CR creation | lightspeed-agentic-alerts-adapter | `AGENTS.md` |
| Cooldown logic | lightspeed-agentic-alerts-adapter | `AGENTS.md` |

## Multicluster OLS — Hub

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Hub operator system overview | lightspeed-hub | `what/system-overview.md` |
| SpokeCluster CR lifecycle (registration → decommission) | lightspeed-hub | `what/spoke-lifecycle.md` |
| Credential broker (secret, MCE) | lightspeed-hub | `what/spoke-lifecycle.md` |
| Adapter orchestrator (standalone adapters on hub) | lightspeed-hub | `what/system-overview.md` |
| Fleet-wide AgenticRun coordination | lightspeed-hub | `what/fleet-coordination.md` |
| Fleet-wide alert aggregation | lightspeed-hub | `what/fleet-coordination.md` |
| Spoke health monitoring | lightspeed-hub | `what/spoke-lifecycle.md` |
| Cross-repo multicluster flow | ols (parent) | `what/multicluster-ops.md` |
| HubConfig-driven activation, static hub RBAC, drain/decommission shutdown | lightspeed-operator, lightspeed-hub, lightspeed-agentic-operator, lightspeed-agentic-alerts-adapter | [PLANNED: OLS-4665] Parent `what/multicluster-ops.md`, `decisions/0046-hubconfig-driven-multicluster-lifecycle.md`; [design](../../../docs/superpowers/specs/2026-10-29-OLS-4665-on-demand-multicluster-design.md) |
| Fleet/spoke agent baseline roles, remote reader discovery and cleanup | lightspeed-hub, lightspeed-agentic-operator | [PLANNED: OLS-4632] Parent `what/multicluster-agent-rbac.md`; ADR `decisions/0045-multicluster-agent-baseline-rbac.md`; child specs to align during implementation: hub `what/system-overview.md`, `what/spoke-lifecycle.md`; agentic-operator `what/sandbox-execution.md`, `how/reconciler.md` |
| Hub alerts-adapter egress exception | lightspeed-hub | [PLANNED: OLS-4171] Parent `what/operand-network-policies.md`; child `what/system-overview.md` |

## Multicluster OLS — Hub UI

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Hub UI system overview | lightspeed-hub-ui | `what/system-overview.md` |
| Fleet dashboard (spoke health, AgenticRuns, alerts) | lightspeed-hub-ui | `what/fleet-dashboard.md` |
| Spoke management (registration, detail, decommission) | lightspeed-hub-ui | `what/spoke-management.md` |
| Fleet-wide AgenticRun views | lightspeed-hub-ui | `what/fleet-dashboard.md` |

## Multicluster OLS — OTel Collector

| Concern | Repo | Spec Files |
| --- | --- | --- |
| OTel collector system overview | lightspeed-otel-collector | `what/system-overview.md` |
| Telemetry pipeline (receivers, processors, exporters) | lightspeed-otel-collector | `what/pipeline.md` |
| Spoke-to-hub telemetry forwarding | lightspeed-otel-collector | `what/pipeline.md` |
| Cluster identity labeling | lightspeed-otel-collector | `what/pipeline.md` |
| Agentic product trace export (in-Collector rh-exporter) | lightspeed-otel-collector | [PLANNED: OLS-4493] parent [collection contract](../what/agentic-data-collection.md), [decision 0052](../decisions/0052-in-collector-rh-exporter.md); child `what/rh-exporter.md`, `what/data-collection.md`, `what/pipeline.md`. |

## Agentic OLS — Event Adapter (Prototype)

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Multi-domain event polling & AgenticRun creation (Jira New triage, GitHub PR review) | lightspeed-team-harness | `what/event-adapter.md` |
| Domain config contract (`source`, workflow mode, CI gate, concurrency) | lightspeed-team-harness | `what/event-adapter.md` |
| Triage / PR-review skill packaging (OCI) | lightspeed-team-harness | `what/event-adapter.md` |

## Tooling

| Concern | Repo | Spec Files |
| --- | --- | --- |
| Shared AI coding skills | lightspeed-team-harness | `AGENTS.md` |
| Load testing & metrics | ols-load-generator | `README.md` (no `.ai/spec/` yet) |

## Cross-Repo Features

These features span multiple repos. See the parent `what/` files for end-to-end behavior:

| Feature | Parent Spec | Repos |
| --- | --- | --- |
| Agentic run lifecycle | `what/agentic-runs.md` | alerts-adapter, team-harness event-adapter [PROTOTYPE], agentic-operator, agentic-sandbox, agentic-console |
| Agentic run termination (per-run cancellation, global hard-stop) | `what/agentic-run-termination.md` | agentic-operator, agentic-console |
| Terminal AgenticRun retention | [PLANNED: OLS-4280] `what/terminal-run-ttl.md` | operator, agentic-operator, agentic-console (deadline display) |
| Agentic security (approval auth, SA isolation, run namespace scope) | `what/agentic-security.md`; `decisions/0054-agentic-run-namespace-scope.md` | agentic-operator, agentic-console |
| MCP tool admission and RBAC metadata (`_meta` contract, pre-LLM filtering) | `what/mcp-tool-rbac.md` | agentic-sandbox, agentic-operator |
| RAG pipeline (OKP + BYOK) | `what/rag-pipeline.md` | rag-content, service, operator |
| Deployment lifecycle | `what/deployment-lifecycle.md` | operator, service, console, alerts-adapter [PLANNED: OLS-3236], agentic-console [PLANNED: OLS-3236] |
| Operand network policies | [PLANNED: OLS-4171; OLS-3943] `what/operand-network-policies.md` | operator, hub (adapter exception), agentic-operator (sandbox exception), agentic-console (request path) |
| Query pipeline | `what/query-pipeline.md` | console, service, operator, rag-content |
| Tool-result prompt-injection inspection | `what/tool-result-inspection.md` | service, operator, agentic-operator, agentic-sandbox |
| Tool-output secret/PII redaction | [PLANNED: OLS-3939] `what/tool-output-redaction.md`; [Classic chat](../what/tool-output-redaction-chat.md); [Agentic](../what/tool-output-redaction-agentic.md) | service, console, operator, agentic-operator, agentic-sandbox, agentic-console |
| Compliance audit logging | `what/audit-logging.md` | agentic-operator, agentic-sandbox, service, operator, agentic-console |
| Provider-egress TLS and CA handoff | `docs/superpowers/specs/2026-09-20-provider-egress-tls.md` | operator (`what/tls.md`), agentic-operator (`what/sandbox-execution.md`, `docs/inter-operator-handoff-design.md`), agentic-sandbox (`what/configuration.md`) |
| Temporary audit log storage | `what/templog.md` | lightspeed-otel-collector, operator, agentic-operator, agentic-sandbox |
| Agentic product data collection | [PLANNED: OLS-4493] [canonical collection contract](../what/agentic-data-collection.md) (in-Collector rh-exporter uploads directly to ingress); [decision 0052](../decisions/0052-in-collector-rh-exporter.md) | operator, agentic-operator, agentic-sandbox, otel-collector, lightspeed-core/lightspeed-to-dataverse-exporter |
| Unified execution core | [PLANNED: OLS-4671] `what/unified-execution-core.md` | agent-core (new), service, agentic-sandbox, console |
| Multicluster operations | `what/multicluster-ops.md` | hub, hub-ui, agentic-operator, alerts-adapter |
| Alerts-adapter multicluster support | `what/alerts-adapter-multicluster.md` | alerts-adapter, hub, operator |
| Multicluster testing | `what/multicluster-testing.md` | hub, agentic-operator, alerts-adapter, hub-ui |
| FIPS compliance (native Go FIPS 140-3) | `decisions/0050-native-go-fips.md` | operator, agentic-operator, hub, otel-collector, alerts-adapter, rag-content |
| x86-64-v2 ISA level guarantee for Go binaries | `decisions/0051-x86-64-v2-isa-level.md` | operator, agentic-operator, hub, otel-collector, alerts-adapter, rag-content |
| CI test tiering and Konflux/Prow ownership | [PLANNED: OLS-4853] `what/ci-test-tiering.md` | service, operator, agentic-operator, agentic-sandbox, otel-collector, openshift/release |

# OpenShift Lightspeed — Specifications

Cross-repo specifications for the OpenShift Lightspeed product. This spec layer sits above the individual repo specs and covers product-wide context: what the system is, how features flow across repos, and where to find everything.

Each child repo has its own `.ai/spec/` (or `AGENTS.md`) with repo-specific behavioral rules and implementation details. This parent spec does not duplicate that content — it provides the map between repos and the end-to-end view of cross-repo features.

## Structure

| Layer | Path | Purpose |
| --- | --- | --- |
| **what/** | `.ai/spec/what/` | Product-level behavioral rules. Cross-repo feature flows, integration contracts, repo ownership. |
| **how/** | `.ai/spec/how/` | Routing index. Concern → repo → spec file lookup table. |
| **decisions/** | `.ai/spec/decisions/` | Architectural Decision Records. Significant choices with context, alternatives, and consequences. |

## Scope

Covers the full OLS product across the 13 repositories currently cloned in this workspace. Out of scope: internal repo implementation details (covered by each repo's own `.ai/spec/`).

## Audience

AI agents. Content is optimized for precision and machine consumption.

## Quick Start

| Task | Start here |
| --- | --- |
| Understand the full product | `what/system-overview.md` |
| Find which repo owns a concern | `how/repo-map.md` |
| Understand the agentic run flow | `what/agentic-runs.md` |
| Understand terminal AgenticRun retention | `what/terminal-run-ttl.md` |
| Understand per-run cancellation and global hard-stop behavior | `what/agentic-run-termination.md` |
| Understand how RAG indexes are built and consumed | `what/rag-pipeline.md` |
| Understand how the operator deploys everything | `what/deployment-lifecycle.md` |
| Understand how a user query is processed | `what/query-pipeline.md` |
| Understand tool-result prompt-injection inspection | `what/tool-result-inspection.md` |
| Design tool-output secret/PII redaction for Classic and Agentic | [PLANNED: OLS-3939] `what/tool-output-redaction.md`; `what/tool-output-redaction-chat.md`; `what/tool-output-redaction-agentic.md` |
| Understand operand network policy scope and egress exceptions | `what/operand-network-policies.md` |
| Understand the agentic security model | `what/agentic-security.md` |
| Understand how MCP tool-call RBAC is derived | `what/mcp-tool-rbac.md` |
| Understand the compliance audit logging system | `what/audit-logging.md` |
| Understand the temporary audit log pipeline | `what/templog.md` |
| Understand Agentic product data collection | `what/agentic-data-collection.md` |
| Understand agentic token usage reporting and Prometheus export | [OLS-3760; PLANNED: OLS-3998] `what/token-usage.md` |
| Understand the shared chat/batch execution core | [PLANNED: OLS-4671] `what/unified-execution-core.md`; `decisions/0053-shared-deepagents-execution-core.md` |
| Understand multicluster operations | `what/multicluster-ops.md` |
| Design on-demand multicluster activation and shutdown | [PLANNED: OLS-4665] [HubConfig-driven lifecycle design](../../docs/superpowers/specs/2026-10-29-OLS-4665-on-demand-multicluster-design.md); `decisions/0046-hubconfig-driven-multicluster-lifecycle.md` |
| Configure multicluster agent baseline reader roles | [PLANNED: OLS-4632] `what/multicluster-agent-rbac.md` |
| Understand alerts-adapter multicluster support | `what/alerts-adapter-multicluster.md` |
| Understand how multicluster is tested | `what/multicluster-testing.md` |
| Understand the FIPS compliance model for Go components | `decisions/0050-native-go-fips.md` |
| Understand the x86-64-v2 ISA guarantee for Go binaries | `decisions/0051-x86-64-v2-isa-level.md` |
| Understand the unified configuration surface (root OLSConfig, LLMProvider, Agent, MCPServer) | [PLANNED] `what/configuration-surface.md` |
| Check cross-repo rules | `constraints.md` |
| Browse architectural decisions | `decisions/README.md` |

## Conventions

- **Rule numbering:** behavioral rules are numbered sequentially within each what/ file.
- **Planned changes:** unimplemented behavior is marked with `[PLANNED]` or `[PLANNED: TICKET-XXXX]` inline next to the rule it affects.
- **Authority:** what/ specs are authoritative for behavior. how/ specs are authoritative for implementation. When they conflict, what/ wins.
- **Child spec authority:** for repo-internal behavior, the child repo's `.ai/spec/` is authoritative. This parent spec is authoritative for cross-repo integration contracts and product-level behavior.
- **Constraints:** cross-repo constraints live in `constraints.md`. Component-specific constraints go in the relevant what/ file's Constraints section.

## Updating this spec

- **Adding a cross-repo feature:** create `what/<feature>.md` with end-to-end flow, integration contracts, and repo ownership table. Add entries to `how/repo-map.md`. Add to the quick-start table above.
- **Adding a single-repo concern:** do not add it here. Add it to the child repo's `.ai/spec/`. Update `how/repo-map.md` if the concern isn't listed yet.
- **After implementation:** remove `[PLANNED]` markers from implemented rules. Update integration contracts if APIs/CRDs changed.
- **When to create a new cross-repo what/ file:** when a feature has its own lifecycle, touches 2+ repos, and has integration contracts (CRDs, APIs, shared data) between them.
- **Recording decisions:** when a spec change introduces or changes a choice where alternatives existed (technology, pattern, protocol, security model), add or update a decision record in `decisions/`. Use the next available number. A decision record is warranted when the choice is non-obvious, constrains future work, or would be expensive to reverse. If the spec change only refines an existing decision, update the existing record rather than creating a new one.

# 0053: Shared DeepAgents Execution Core for Chat and Batch

**Status:** Proposed [PLANNED: OLS-4671]
**Applies to:** lightspeed-service, lightspeed-agentic-sandbox, lightspeed-console, new lightspeed-agent-core

## Context

Classic chat uses a custom tool-calling loop in lightspeed-service. Agentic batch uses DeepAgents in lightspeed-agentic-sandbox (sandbox ADR 0003). Both loops implement the same concerns: provider routing, MCP, inspection, wrapping, redaction, context control, usage, and tracing. As a result, fixes and features are built and validated twice. OLS-4671 asks for one DeepAgents execution core with separate entry points, preserving the chat API. Contract: [`what/unified-execution-core.md`](../what/unified-execution-core.md).

## Decision

- **Shared library, separate entry points.** A new `lightspeed-agent-core` repository provides the core as a Python library. Chat runs it in-process in lightspeed-service; batch runs it in the sandbox. There are two images. Retrieval (BYOK RAG, skill matching, tool filtering) stays in the service.
- **Distribution without a package index.** Releases attach an sdist to a GitHub release. Consumers pin it as a Hermeto-compatible HTTPS direct-URL requirement with one `--hash`. Provider integrations are optional extras.
- **Sandbox implementation wins.** Where both entry points implemented a concern, the core uses the sandbox implementation. Capabilities only one side had stay with that side and are opt-in.
- **Delegate in-run context management to DeepAgents.** Built-in eviction and summarization replace chat's in-run tool budget, truncation and offload. The separate assembled-prompt preflight check is removed. Unrecoverable context overflow is normalized whether DeepAgents or the provider detects it.
- **Keep OLS conversation history unchanged.** The service supplies its prepared history to a fresh run and continues to own history compression and persistence. Neither profile uses a DeepAgents checkpointer or writes back DeepAgents summaries.
- **Custom approval and chat continuation.** Both waits are bounded and exist only within the live request. Chat counts LangGraph steps; Continue advances the next pause threshold and resumes the same graph without resetting the counter or hard ceiling. Both decisions reuse the sandbox's progress capture. Stop makes one quota-gated final answer with tools disabled. Batch keeps automatic step-limit recovery (OLS-4998) without an interactive prompt.
- **Quota stays a soft cap.** A service-supplied gate runs before every model call; Continue grants turns, not quota.
- **Hard cutover** after a parity gate, preceded by a pure-refactor migration of the sandbox onto the core.

## Alternatives Considered

- **Chat entrypoint inside the sandbox image (one image)** — rejected. It adds retrieval dependencies and an HTTP server to every batch pod. It requires new operator topology, and it mixes a multi-user chat server with per-run shell tooling.
- **Per-turn delegation from the service to sandbox pods** — rejected because of startup latency on every chat turn.
- **Core inside the sandbox repo** — rejected in favor of neutral ownership and an independent release.
- **Pinned git dependency or git submodule** — rejected. Hermeto cannot hash-check git requirements alongside our hashed requirement files, and submodules weaken update automation.
- **Publishing to PyPI** — not required. It offers no CVE benefit, because transitive dependencies are locked by consumers either way. Its only benefit is simpler Renovate support, at the cost of public publication process.
- **LangGraph human-in-the-loop for approval** — rejected. It batches approvals per model turn (one slow approval blocks sibling calls) and needs interrupt/resume stream stitching. A throwaway benchmark showed an `InMemorySaver` retaining every step (about 53 MB for a 35-round request); that figure reflects in-memory retention of all steps, not a Postgres checkpointer. Its `when` predicate could express our gating rules, so capability was not the deciding factor.
- **Persist DeepAgents execution across requests** — rejected. The existing service history pipeline remains the source of cross-request context, without introducing a checkpoint store or retaining provider-specific execution data.
- **Provider-native compaction (Anthropic `compact_20260112`, OpenAI Responses compaction)** — not used now. It covers only some routes, bypasses the safety-wrapped summarizer, produces opaque provider-specific blocks, and is beta. A possible later optimization.
- **Keeping chat's custom budget and truncation** — rejected in favor of DeepAgents built-ins (no context management of our own).
- **A dual path behind a feature flag** — rejected in favor of a hard cutover gated on parity.

## Consequences

- One implementation and one test suite for agent behavior. The Classic loop, in-run budget code, and the service offload are deleted.
- Unrecoverable overflow returns the same error whether DeepAgents or the provider detects it. RAG chunks are no longer trimmed to a budget.
- ADR 0015's in-run partitioning is superseded for the Classic in-run loop, not for the service's history preparation. The epic's "category-based token budgeting" becomes DeepAgents threshold configuration derived from the context window.
- Some chat behavior changes, as enumerated in the contract. The audit-evidence change needs compliance sign-off.
- Context overflow is detected after the provider rejects the request. Routes whose LangChain integrations do not raise `ContextOverflowError` need a core classifier.
- A new repository needs its own CI, Konflux pipeline, release workflow, and bump automation.
- The console gains a continuation prompt, and the decision endpoint accepts `continuation_id`.
- The image-size risk mainly moves to provider extras. Estimates are roughly unchanged for both images (sandbox about 904 MB, service about 2.07 GB compressed, released amd64), subject to the measured cutover limits.

# Unified Execution Core

[PLANNED: OLS-4671] Cross-repo contract for running Classic chat and Agentic batch on one shared DeepAgents execution core with separate entry points. Design and rationale: [OLS-4671 design](../../../docs/superpowers/specs/2026-11-23-OLS-4671-unified-execution-core-design.md); decision: [ADR 0053](../decisions/0053-shared-deepagents-execution-core.md).

Nothing in this file is implemented. Every rule is [PLANNED: OLS-4671] unless marked otherwise.

## Purpose

Classic chat (lightspeed-service) runs a custom tool-calling loop. Agentic batch (lightspeed-agentic-sandbox) runs DeepAgents. Capabilities and fixes are designed, implemented and validated twice. This contract moves agent execution into one library used by both entry points and removes the Classic loop once parity is established. The chat API and experience are preserved except for the changes listed under [Intentional chat behavior changes](#intentional-chat-behavior-changes).

## Behavioral rules

### Architecture

1. Agent execution for chat and batch MUST use one Python library, `lightspeed-agent-core` (the "core"), maintained in its own repository. After cutover, no other agent loop remains in lightspeed-service or lightspeed-agentic-sandbox.
2. The core MUST NOT depend on lightspeed-service or lightspeed-agentic-sandbox and MUST NOT contain HTTP, SSE, ConfigMap, Result CR, quota, or conversation-storage logic. Both entry points depend on the core.
3. The core owns: DeepAgents agent construction and loop; provider/model routing and credential handling; the MCP client; tool-result inspection; tool-output wrapping and redaction; context management configuration (rules 15–17); the approval middleware (rules 27–28); the turn-limit middleware (rules 29–33); tool retries (rule 24); calling a caller-supplied quota gate (rule 35a); normalized events; token usage accounting; OTel GenAI tracing; reasoning configuration; structured output.
4. lightspeed-service (chat entry point) keeps: the REST/SSE API, authentication, conversation IDs, query and attachment redaction, quota, conversation history management and endpoints (rule 18a), transcript and feedback collection, BYOK RAG retrieval, hybrid-RAG skill matching, hybrid-RAG tool filtering, chat prompt composition, the pending-decision store and the decision endpoint, and mapping core events to SSE.
5. lightspeed-agentic-sandbox (batch entry point) keeps: `/input/` handling, readiness checks, batch lifecycle and deadlines, MCP tool admission (`mcp-tool-rbac.md`), Result CR publishing, and termination-log handling.
6. **Implementation-source rule.** Where chat and batch both had an implementation of the same concern before this change, the core MUST use the sandbox implementation. Where only one entry point had an implementation, that capability stays with that entry point: in the core as an opt-in capability, or in the entry point itself.
7. Every core capability that an entry point did not use before this change MUST be opt-in and disabled by default. Batch MUST NOT enable the approval middleware, the turn-limit middleware, or tool retries.

### Distribution

8. The core MUST NOT require publication to PyPI or any other package index. Each release is a Git tag with a built sdist attached to the GitHub release.
9. Consumers MUST pin the core as a pip HTTPS direct-URL requirement to that sdist with exactly one `--hash=sha256:` option, in their Hermeto-prefetched hashed requirements files. Git URL and wheel URL requirements MUST NOT be used (Hermeto cannot hash-check git requirements; wheel-URL support in the deployed Hermeto version is unverified).
10. Consumers MUST add the core's build backend and its build requirements to `.konflux/requirements-build.txt`, and their requirement generators MUST emit the direct-URL line. `pyproject.toml` (`[tool.uv.sources]`) MUST pin the same release so `uv.lock` and the Konflux inputs agree.
11. Version bumps MUST be automated (a custom Renovate rule on the GitHub releases datasource or a bump job in the core repository). Reserving the `lightspeed-agent-core` name on PyPI is optional and does not change rule 8.

### Provider routing

12. The core MUST provide one model router covering every route supported by either entry point before this change (including WatsonX, RHEL AI/vLLM and other OpenAI-compatible endpoints for chat). The service maps `olsconfig.yaml` providers to routes; the sandbox maps its environment variables to routes. Neither external configuration surface changes.
13. Provider integrations MUST be optional extras of the core. Each image installs only the extras for the routes it supports. Selecting a route whose extra is not installed MUST fail at startup with a clear error. The core MUST NOT depend on torch, FAISS, embedding models, or other retrieval dependencies.

### Agent profiles

14. **Chat profile.**
    - Tools: exactly the MCP tools the service resolves and filters for the request, plus `search_openshift_documentation` when OKP/Solr is configured, plus the DeepAgents file tools needed to read evicted results (rule 15).
    - Backend: an in-memory DeepAgents `StateBackend` scoped to the request. `execute`, `write_file` and `edit_file` MUST be excluded. Chat MUST have no shell or host filesystem access.
    - Disabled: DeepAgents subagents (`task`) and the DeepAgents skills middleware. Skills still come from service skill matching, injected into the system prompt as today.
    - Prompt: the system prompt is the one the service composes, passed through unchanged. Prior conversation messages are prepared by the service as today (rule 18a). The only additions allowed are the prompt sections required by the enabled built-in tools.

    **Batch profile.** The sandbox's DeepAgents configuration is unchanged: native tools, skills, subagents, shell backend, admitted MCP tools, and structured output.

### Context management

15. **In-run context management** MUST use DeepAgents' built-in middleware in both profiles. Large tool results are evicted by `FilesystemMiddleware`: the model receives a preview and pages through the rest with the DeepAgents file tools. `SummarizationMiddleware` manages message growth within the run, including its reactive fallback on `ContextOverflowError`. Neither the core nor the service adds independent in-run token budget partitioning, tool-output truncation, offload storage, or history compression. This does not change the service's cross-request history management (rule 18a).
16. Eviction and summarization thresholds are set by the core from the model's input limit, as the sandbox uses today. They are not user-facing.
    - **Model token limits** ([ADR 0056](../decisions/0056-model-token-limit-overrides.md)). Agent-base accepts optional `context_window` and `max_output_tokens`. It rejects output ≥ window. A configured window replaces the model profile's limit; otherwise the profile or SDK fallback applies. The effective output cap (`max_output_tokens`, otherwise the model default) is reserved from that limit once, so usable input is about window − output. With only the window set, agent-base fails the run if the model's default output cap is not smaller than the window. Summarization thresholds are fractions of the limit. [PLANNED] Tool-result inspection chunk sizes use the configured window. `max_output_tokens` replaces the route's output cap.
    - Entry points pass only explicitly configured values, never defaults. Batch maps `Agent.spec.contextWindow` and `Agent.spec.maxOutputTokens` (`agentic-runs.md`, Model Token Limits). [PLANNED] Chat maps `context_window_size` and `parameters.max_tokens_for_response` only when set in `olsconfig.yaml`; its built-in defaults stay internal to history preparation (rule 18a). Today the service still passes its defaults (128,000 and 4,096).
17. **Chat compaction events.** The service keeps its existing OLS history-compression events. For DeepAgents in-run compaction, the core MUST emit normalized start/end events from the sandbox summarizer's async `_acreate_summary` hook on the pinned DeepAgents version: emit start before invoking the summary model and end after the hook successfully returns. The service maps them to the existing `history_compression_start` (`status: started`) and `history_compression_end` (`status: completed`, `duration_ms`) stream events, with no new event type or payload fields. These events report summary generation, not whether the next agent call fits. If the hook raises, do not emit a completed event; propagate the failure for the existing chat error handling (rule 19 for unrecoverable overflow, rule 35a for quota exhaustion). Batch does not emit chat compaction events.
18. **Service removals at cutover:**
    - token-budget truncation of RAG chunks (top-k, score cutoff, multi-index merge and URL deduplication remain)
    - prompt-budget validation before the provider call
    - the tool budget, per-round cap and tiered truncation (retain any budget calculation and configuration required by existing conversation-history handling)
    - `offloaded_content.py`

    The service passes the retrieved RAG context and matched skill content to the core. For configuration compatibility, `ols_config.tool_round_cap_fraction` and `ols_config.offload_storage_path` stay accepted and validated, have no effect, and log a one-time deprecation warning when set. `ols_config.history_compression_enabled` and `llm_providers[].models[].parameters.tool_budget_ratio` remain effective for existing history preparation.
18a. **Conversation history (chat only).** The service MUST keep its existing conversation cache, APIs, recorded turn format, history budgeting, truncation and compression unchanged. For each request, it passes the history prepared by that pipeline to a fresh DeepAgents run. Neither profile uses a persisted DeepAgents thread or a checkpointer. The service does not write DeepAgents summaries, intermediate tool messages or execution state back to the conversation cache.
19. **Context overflow.** The core MUST raise one error type, `ContextWindowExceeded`, when DeepAgents rejects input that still does not fit or a provider context overflow cannot be recovered by DeepAgents. This covers LangChain `ContextOverflowError` plus a core classifier for routes whose integrations do not raise it (at least RHEL AI/vLLM and other OpenAI-compatible endpoints, WatsonX, and Vertex Model Garden). The classifier prefers structured error codes and uses documented provider message patterns only where no code exists. Classified errors MUST be raised as `ContextOverflowError` subclasses inside the run, so DeepAgents' reactive compaction fallback applies on every route; `ContextWindowExceeded` is raised to the entry point only when that fallback cannot recover. Chat MUST map `ContextWindowExceeded` to today's "Prompt is too long" response (HTTP 413 for `/v1/query`, SSE `error` for streaming, same body). Batch keeps its existing agent-failure handling.
19a. **No additional local prompt fitting.** The service does not trim RAG chunks to a token budget or perform a separate preflight size check on the assembled prompt. This does not change existing service history preparation (rule 18a). If DeepAgents cannot fit the resulting input or cannot recover from provider overflow, the request fails with rule 19's response. The parity gate measures overflow rates and evaluation impact (rule 39).

### Safety

20. Tool-result inspection MUST use the sandbox implementation in both profiles. Each model-visible result or error is inspected as DeepAgents produces it, including summarization input and reads or searches of evicted results, as in the sandbox DeepAgents rules of `tool-result-inspection.md`. A failed inspection immediately stops the whole run, even if a parallel sibling passed. No further agent or finalization call runs. Accepted results already streamed are not retracted, and pending or rejected results are not streamed. Chat emits the fixed inspection-failure message in an SSE `error` event and ends the stream (HTTP 500 for `/v1/query`). Batch writes the termination log and publishes no Result CR. The Classic all-or-nothing concurrent-round rule is superseded.
21. Inspection MUST complete before a result is evicted to the backend, so rejected content never enters the backend.
22. Rejected content MUST NOT enter model context, normalized result events, SSE, conversation history, transcripts, or Result CRs. Audit evidence follows the sandbox rule in both profiles: a successfully completed native tool span keeps its raw (redaction-sanitized) result even if inspection later rejects it. Applying this to chat requires sign-off from the compliance and data-collection owner before cutover.
23. Tool-output wrapping and redaction, the Azure classifier input-filter exception (`tool-result-inspection.md` rule 44a), classifier diagnostics, and inspection span status semantics MUST use the sandbox implementation in both profiles. `inspection.runtime` is `deepagents` for both. Classifier tokens continue to be charged to the initiating user's quota in chat and not in batch.

### Tool execution

24. **Tool retries** (chat only): the core provides opt-in retries with chat's current policy: 2 retries for transient failures, exponential backoff from a 0.2-second base (1.0 second for rate-limit errors), immediate failure for non-transient errors, and final error messages truncated to 220 characters. Batch does not enable it.
25. **Run timeout:** both profiles MUST use the sandbox cooperative agent-timeout implementation. Batch passes `LIGHTSPEED_AGENT_TIMEOUT_SECONDS` as today. Chat passes the existing `TOOL_CALL_ROUND_TIMEOUT` (300 seconds) multiplied by the effective turn limit, restarted on each Continue. The clock MUST pause while awaiting an approval or continuation decision.
26. Concurrent execution of tool calls requested in one model turn follows DeepAgents' default behavior in both profiles.

### Approval

27. Chat tool approval MUST be a custom core middleware (`ApprovalMiddleware`), not LangGraph human-in-the-loop interrupts. Before each tool call it evaluates the configured strategy (`never`, `always`, `tool_annotations` with the existing `readOnlyHint` rule). When approval is needed, it awaits a decision from an approver supplied by the service, inside that tool call. Approval executes the tool. Rejection or timeout returns today's non-retryable error to the model, unwrapped.
28. The service approver keeps the existing approval contract unchanged: the `approval_required` event, `POST /v1/tool-approvals/decision`, 404/409 semantics, the `tools_approval.approval_timeout` default of 600 seconds, and pending-state cleanup. Batch installs no approval middleware.

### Turn limit and continuation

29. **Batch** keeps the sandbox's OLS-4998 behavior: `LIGHTSPEED_AGENT_MAX_TURNS` maps to LangGraph `recursion_limit`. On step-limit exhaustion, attempt existing one-shot, tool-free structured finalization with the captured progress. A valid result keeps normal outcome handling and adds `ResultMayBeIncomplete=True` with reason `StepLimitReached`; if recovery is unavailable or fails, preserve the original step-limit error. Batch never prompts for continuation.
30. **Chat** MUST count LangGraph steps, not model calls. The existing effective limit (service `agent-modes.md` rule 12: ASK 5, TROUBLESHOOTING 35, raised by `ols_config.max_iterations`) is the size of a step block. The first pause threshold is one block. The DeepAgents `recursion_limit` remains a fixed hard ceiling, separate from the pause threshold.
31. While work remains at the pause threshold, pause the live graph at a step boundary before further work and before LangGraph exhausts its hard ceiling. A completed run returns normally. The service emits `continuation_required` (`turns_used` and `turn_limit` represent the steps used and current cumulative pause threshold) and waits for a decision via `POST /v1/tool-approvals/decision` with `continuation_id`, bounded by `tools_approval.approval_timeout`. Expiry takes the Stop path (rule 33).
31a. **Pauses are single-stream.** Approval and continuation waits exist only inside the live request. They MUST NOT survive a client disconnect or a pod restart and cannot be resumed later; a disconnect cancels the request and releases all run state. Durable pause and resume is out of scope. Remove the pending continuation entry on decision, expiry or cancellation.
31b. **Non-streaming requests.** `/v1/query` cannot prompt the user. At the turn limit it MUST take the Stop path immediately without emitting `continuation_required` or waiting.
32. **Continue** moves the next pause threshold forward by one block and resumes the same live graph in the same stream; it does not reset the graph step count or increase the hard ceiling. No new graph, tool replay, checkpoint or intermediate finalization call is used.
32a. **Shared progress capture.** Both chat decision paths reuse the sandbox's OLS-4998 progress capture for the latest usable main-agent reply and tool-call information with bounded, released tool results. Keep the capture request-scoped; rejected or pending results are not evidence. Continue keeps working with the existing live state, not a graph reconstructed from the capture. Stop uses the captured progress for finalization.
33. **Stop**, if the quota gate permits, MUST make exactly one more model call with tool calling disabled and an instruction to answer the original question from the information gathered so far and to state what is incomplete. If quota is exhausted, Stop MUST skip the call and return the existing quota error (rule 35a). Tools stay bound, and calling is disabled with the existing per-provider mechanisms (service `agent-modes.md` rule 13: provider `tool_choice="none"`, Anthropic `{"type": "none"}`, Vertex Gemini tool-free synthesis request). If the provider still returns tool calls, they MUST be ignored and the stream ends with a fixed turn-limit message. The response streams as normal `token`/`reasoning` events followed by `end`. The previous automatic final no-tool iteration at the limit is superseded by this flow.

### Events, usage and telemetry

34. The core emits normalized events. The service maps them to the existing SSE contract without changing event names, payloads, or ordering rules. The only addition is `continuation_required` (rule 31). The sandbox maps them to its existing normalized events and Result data.
35. Token usage accounting MUST use the sandbox implementation (`token-usage.md`). Chat deducts quota from the core's usage for every model call of the request: agent turns, the Stop final answer, summarization, and inspection classifier calls.
35a. **Quota enforcement (chat).** Chat keeps the existing soft-cap model (service `quota.md` rules 3–4e). The core MUST call a quota gate supplied by the service before every model call (agent turns, summarization, inspection classifier calls, the Stop final answer), and the service debits after each call rather than once per request. When the gate reports exhausted quota, the run stops with the existing quota error. Continue grants turns, not quota; when quota is exhausted the Stop final answer is skipped and the quota error is returned. Strict pre-reservation is out of scope.
36. OTel GenAI tracing and reasoning configuration MUST use the sandbox implementations. Chat exports spans only when OTLP export is configured for the service. Chat's `reasoning_config` maps onto the core's reasoning configuration. Chat keeps storing streamed reasoning in the plain-string response (`query-pipeline.md` Stage 8). Service Prometheus metrics stay in the service.

### Rollout and cutover

37. Work proceeds in this order, each step independently releasable:
    1. Create the core by moving the sandbox's agent code and tests.
    2. Switch the sandbox to the core as a pure refactor. Batch behavior and contracts are unchanged, and the existing sandbox offline and live suites pass unchanged.
    3. Add the chat-only capabilities to the core: approval, turn limit, retries, chat-only providers, the overflow classifier, and the chat profile.
    4. Cut over the service in one release: Stage 7 calls the core, and the code in rule 18 plus the Classic tool-calling loop are deleted. There is no feature flag or dual path.
38. lightspeed-console MUST ship the continuation prompt (Continue / Stop) in the same release as rule 37 step 4.
39. **Parity gate:** step 4 MUST NOT merge until all of the following pass:
    - SSE, request and REST contract tests show no change other than rule 34's addition and the `continuation_id` decision input.
    - The service e2e suite passes, and the evaluation suite score drops by no more than 5% (relative) on every supported provider route. A route without credentials or with skipped tests is unverified, not passed.
    - Approval tests cover every strategy, including reject and timeout.
    - Continuation tests cover graph-step counting, Continue resuming the same graph with a higher pause threshold and unchanged hard ceiling, Stop with final answer from captured progress, Stop fallback, timeout, `/v1/query` automatic Stop, and disconnect. Batch parity includes OLS-4998 recovery and failure outcomes.
    - Conversation tests verify existing service history preparation and persistence across turns, with no DeepAgents execution state stored.
    - Overflow rate and evaluation results are reported per route, including at least one small-context model (rule 19a).
    - Quota tests cover the gate before every model call and exhaustion mid-run and at Stop (rule 35a).
    - `ContextWindowExceeded` mapping is verified for every route, including both an irreducible-input rejection from DeepAgents and an unrecoverable provider overflow.
    - Chat-profile inspection, wrapping and redaction tests pass, including evicted and summarized content.
    - A mixed parallel-tool test verifies that one rejected result immediately stops the run, no rejected or pending result is streamed, and no further agent or finalization call runs. An accepted sibling result already streamed is not retracted.
    - Streaming tests verify that DeepAgents compaction emits start while the summary model call is pending, emits the matching duration-bearing end on success, and does not emit a completed event if the summary call fails.
    - Quota tests show usage includes classifier and summarization tokens.
    - Rules 41–42 are met.
    - Rule 22 sign-off is recorded.

    - The data-collection compatibility review is recorded if chat telemetry shape changes.
40. Rollback is to the previous service release, or independently to the previous sandbox release.

### Images

41. There MUST be two images: lightspeed-service (chat) and lightspeed-agentic-sandbox (batch). Each includes the core with only its own provider extras. The core has no image.
42. Before rule 37 step 2, a baseline MUST be recorded per supported architecture for:
    - compressed and uncompressed image size
    - sandbox pod start-to-Ready time and time to first model call
    - service startup, time-to-first-token, and end-to-end latency on the evaluation suite
    - chat per-request and steady-state memory

    Cutover limits:
    - sandbox image growth ≤ 5% and start-to-Ready growth ≤ 10%
    - service image growth ≤ 10%
    - chat p50/p95 time-to-first-token and end-to-end latency regression ≤ 10% on the same provider and model
    - chat steady-state memory regression ≤ 15%

    Exceeding a limit blocks cutover until it is mitigated or the limit is formally revised.

## Intentional chat behavior changes

These are the only chat behavior changes. Batch behavior does not change.

1. DeepAgents eviction and in-run summarization replace the tool budget, tiered truncation and service offload (rules 15–18). The service's conversation history management is unchanged (rule 18a).
2. Unrecoverable context overflow, whether detected by DeepAgents or reported by the provider, maps to the same chat response body. RAG chunks are no longer trimmed to a budget (rules 19, 19a).
3. Inspection checks each result individually instead of the whole concurrent round (rule 20).
4. Rejected results may remain in native tool span audit evidence (rule 22).
5. Sandbox-implemented diagnostics, the Azure classifier exception, span semantics, the run timeout, and usage accounting apply (rules 23, 25, 35).
6. At the turn limit the user is asked whether to continue, bounded by the approval timeout; `/v1/query` stops automatically (rules 30–33, 31a, 31b).
7. Quota is checked before every model call and debited per call (rule 35a).
8. [PLANNED] Unset `context_window_size` and `max_tokens_for_response` are no longer sent as 128,000 and 4,096; the model profile or SDK fallback applies, so responses are no longer capped at 4,096 tokens by default (rule 16).

## Integration contracts

| Producer → Consumer | Channel | Contract |
| --- | --- | --- |
| Core → service, sandbox | Python API | Agent construction from a profile (route, tools, backend, middleware options, limits, optional model token limits (rule 16), optional approver and continuation decider); async run yielding normalized events; `ContextWindowExceeded` error type |
| Core repo → consumers | GitHub release sdist | HTTPS direct-URL requirement with one `--hash=sha256:`; optional provider extras |
| Service → console | SSE | New `continuation_required` event: `continuation_id`, `turns_used`, `turn_limit`. The two step fields report native steps and the current pause threshold. Existing event names and payloads are unchanged. |
| Console → service | `POST /v1/tool-approvals/decision` | Accepts exactly one of `approval_id` or `continuation_id`. For `continuation_id`, `approved: true` is Continue and `false` is Stop. 404 when no pending entry exists, 409 when already resolved. |

| Core → service | Quota gate callback | Called before every model call; reports whether the subject has available quota (rule 35a) |

## Repo ownership

| Repo | Responsibility |
| --- | --- |
| lightspeed-agent-core (new) | Core capabilities in rules 3, 12–17, 19–27, 30–36; distribution (rules 8, 11); core CI and Konflux |
| lightspeed-service | Chat entry point (rule 4), removals (rule 18), unchanged conversation history management (rule 18a), quota gate (rule 35a), SSE mapping, approver and continuation decider, decision endpoint extension, cutover |
| lightspeed-agentic-sandbox | Batch entry point (rule 5); moving agent code to the core; consuming the core (rule 37 step 2) |
| lightspeed-console | Continuation prompt (rule 38) |
| lightspeed-agentic-operator | Optional `Agent.spec.contextWindow` and `Agent.spec.maxOutputTokens`, passed through as env vars (rule 16) |
| lightspeed-operator | No change |

Child specs: service `what/execution-core.md` (consumer rules) with `[PLANNED: OLS-4671]` markers in `what/query-processing.md`, `what/agent-modes.md`, `what/tools.md`, `what/conversation-history.md`, `what/api.md`, `what/config.md`, `what/tool-output-redaction.md` and `how/`; sandbox `what/provider-contract.md` rules 68–74, `what/system-overview.md`, `how/`, and decision `0004-consume-shared-agent-core.md`. The core repository's own specs are planned in [the core spec plan](../../../docs/superpowers/specs/2026-11-23-OLS-4671-agent-core-spec-plan.md) and are written when the repository is created.

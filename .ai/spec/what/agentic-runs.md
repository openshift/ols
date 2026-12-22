# Agentic Runs

Multi-phase AI workflows that diagnose and remediate cluster issues. An alert fires, the system analyzes it, proposes remediation options, and — with human approval — executes and verifies the fix.

## End-to-End Flow

### Phase 1: Trigger

An external event source creates an `AgenticRun` CR to initiate a workflow. Any authorized adapter, controller, CLI, or API client can create AgenticRuns — the operator reconciles them regardless of origin. Adapters are create-only — they never update or delete AgenticRuns after creation.

[PLANNED: OLS-5136] The operator reconciles only AgenticRuns in its install namespace (the OLM `OwnNamespace` namespace, `openshift-lightspeed` by default). AgenticRuns created in any other namespace are ignored and remain inert: no finalizer, status, approval, sandbox, RBAC, or Result CR. Creation in other namespaces is not rejected, and the console continues to list such runs so that administrators can see unintended creations. See `agentic-security.md` § Run Namespace Scope and `decisions/0054-agentic-run-namespace-scope.md`.

**Example — alerts-adapter (AlertManager events):**

1. The alerts-adapter polls OpenShift AlertManager for firing alerts on a configurable interval.
2. For each firing alert, the adapter computes a fingerprint (8-char prefix) and checks for an existing AgenticRun CR with a deterministic name derived from the fingerprint.
3. If no matching AgenticRun exists and the cooldown window has elapsed since the last AgenticRun for that fingerprint, the adapter creates a new `AgenticRun` CR in its own namespace (`POD_NAMESPACE`, which is the operator install namespace; `openshift-lightspeed` by default) with the alert metadata and a templated remediation request.

**Example — event-adapter (team-harness prototype; Jira + GitHub domains):**

1. The event adapter uses one image with a separate Deployment + ConfigMap per domain (`source: jira` or `source: github`). See `lightspeed-team-harness/.ai/spec/what/event-adapter.md`.
2. The Jira domain polls for issues in New and creates batch triage AgenticRuns (analysis + human-approved execution).
3. The GitHub PR-review domain polls allowlisted repos and creates one AgenticRun per `repo + pull + headSha` after CI is terminal (all checks except Tide).

**Analysis-only writeback:** Some domains (e.g. GitHub PR review) perform external side effects during analysis (such as posting a Pull Request Review with event `COMMENT`) and return `actionRequired=false`, so the run terminates in `NoActionRequired` without an execution phase. This intentionally bypasses the propose → approve → execute gate for that domain and must be documented on the adapter; it does not change the CRD.

### Phase 2: Analysis

1. The agentic-operator detects the new AgenticRun CR in its install namespace and adds a finalizer. [PLANNED: OLS-5136] AgenticRuns in other namespaces are not detected (see Phase 1).
2. The operator checks the cluster-scoped `ApprovalPolicy` (singleton named "cluster") for the analysis approval gate.
3. If approval is required, the operator waits for an `AgenticRunApproval` CR granting analysis. If automatic, it proceeds immediately.
4. The operator creates an input ConfigMap with the analysis **query** (request input), **system instructions**, output schema, context, and a pre-filled Result CR template. It then provisions a sandbox pod (bare-pod or sandbox-claim mode) with the ConfigMap mounted at `/input/`. [OLS-3066] [PLANNED: OLS-3491] System instructions are resolved from the step's `Agent` CR (`Agent.spec.instructions.analysis` when non-empty, else product built-in) and passed on the system channel via the `system-prompt` ConfigMap key; `query` carries `spec.request` only (plus existing revision suffix). [PLANNED: OLS-4060] Tool definitions come only from `AgenticRun.spec.tools` and apply to every sandbox step, so the analysis sandbox receives the same MCP servers, skills, and required secrets as execution/verification/escalation. See agentic-operator `what/crd-api.md` and `what/sandbox-execution.md`.
5. The sandbox pod runs the agent autonomously (batch execution — no HTTP). The agent executes using the configured LLM provider (Anthropic, Gemini, or OpenAI) and produces structured remediation options. Each option contains a concrete remediation script (ordered bash commands using kubectl/oc) and RBAC requirements derived from those commands. Analysis **instructions**, owned and rendered by the agentic operator, require inspecting cluster state before diagnosing and deriving RBAC by tracing every command in the script. For MCP remediation steps, those instructions also require using only sandbox-admitted tools, resolving `_meta["openshift.io/rbac"]` for admitted mutating Kubernetes tools, and never using oc-IR to bypass admission. [OLS-3066] [OLS-4059]
9a. The sandbox applies the configured inspection policy to each model-visible tool result or error on every implemented route through DeepAgents, including Vertex Gemini and Azure. The sandbox-only Azure classifier input-filter exception is defined in `tool-result-inspection.md` rule 44a; Classic behavior is unchanged.
9b. [PARTIALLY IMPLEMENTED: OLS-4434] Anthropic, Vertex/Google, native/custom OpenAI, and Azure API-key/Entra routes use one DeepAgents harness, its native tools/skills and admitted MCP tools, and its shared inspection/tool-output boundaries. The Gemini ADK and OpenAI Agents runtime adapters are removed; Vertex/OpenAI is unsupported and out of scope, not a deferred migration target; the required sandbox/operator removal is specified under Vertex/OpenAI Support Exclusion below. Supported-route credentials, batch input, and Result contracts remain unchanged; the operator's accepted Vertex model-provider combinations MUST exclude OpenAI. Dependency cleanup, route-specific live acceptance, and telemetry compatibility review remain separate gates. Behavior and offline/live evidence requirements are owned by `lightspeed-agentic-sandbox/.ai/spec/what/provider-contract.md` rules 50–67 and child decision `0003-single-deepagents-harness.md`.
6. The sandbox creates the `AnalysisResult` CR via `oc create` + `oc patch --subresource=status`, merging the agent output into the operator-provided template. The operator watches for this CR via `Owns()` and is automatically enqueued when it appears. [OLS-3066]
7. The operator reads the `AnalysisResult` CR and updates the AgenticRun conditions accordingly.
8. The analysis output includes an `actionRequired` boolean and a top-level `Diagnosis` (summary, rootCause). When `actionRequired` is false, the `Options` array may be empty (`minItems: 0`); the top-level `Diagnosis` captures the agent's explanation of why no remediation is needed.
9. When the operator stores an `AnalysisResult` with `actionRequired=false`, it sets the `Analyzed` condition to `True` with reason `NoActionRequired`. The AgenticRun auto-transitions to the `NoActionRequired` terminal phase, bypassing Proposed/Approval/Execution/Verification entirely.

### Phase 3: Approval

 1. The agentic-console displays the AgenticRun in "Proposed" phase with the analysis results.
 2. A human reviewer selects a remediation option and creates an `AgenticRunApproval` CR for execution. **Only cluster-admin users may approve runs** — see `agentic-security.md` for authorization rules and enforcement.
 3. The reviewer can optionally provide revision feedback via `spec.revisionFeedback` on the AgenticRun. Revision feedback is also supported from the `NoActionRequired` terminal phase — patching `spec.revisionFeedback` resets conditions and re-runs analysis, same as the re-analysis pattern from other phases.

### Phase 4: Execution

 1. The operator materializes RBAC (ServiceAccount, Role, RoleBinding) scoped to the approved option's requirements. The operator does not distinguish MCP-derived PolicyRules from oc-derived ones — MCP tools are admitted or filtered by the **sandbox** before LLM exposure, and the analysis agent resolves metadata for admitted mutating Kubernetes tools and reports standard `PolicyRule`s (per `mcp-tool-rbac.md`, OLS-4059); the operator materializes whatever PolicyRules appear.
 2. The operator creates an input ConfigMap with the execution **query** (approved option JSON) and **system instructions**, then provisions a sandbox pod using the same run-level `spec.tools` used by analysis. [OLS-3066] [PLANNED: OLS-3491] Execution instructions (follow script exactly; dry-run mutations) are resolved from the execution step's Agent CR and passed on the system channel.
 3. The sandbox agent executes the remediation actions by running the approved bash commands in order.
 4. The sandbox creates the `ExecutionResult` CR via `oc`, and the operator processes it upon watch notification. [OLS-3066]

### Phase 5: Verification

 1. If verification is configured, the operator checks the approval gate for verification.
 2. The operator calls the sandbox with a verification **query** (option + execution output), verification **system instructions** resolved from the verification step's Agent CR [PLANNED: OLS-3491], and the same run-level `spec.tools` used by analysis/execution. The verification instructions require retrying convergence-dependent checks (alerts, metrics, pod readiness) with appropriate wait intervals before reporting failure.
 3. On success, the operator stores the result in a `VerificationResult` CR and the AgenticRun moves to Completed.
 4. On failure, the operator stores the result in a `VerificationResult` CR and moves to the Escalation phase.

### Phase 6: Escalation

 1. If verification fails, the operator checks the approval gate for escalation.
 2. The operator calls the sandbox with an escalation **query** payload, escalation **system instructions** resolved from the escalation step's Agent CR (`Agent.spec.instructions.escalation` when non-empty, else built-in), and the same run-level `spec.tools` used by earlier steps. [PLANNED: OLS-3491] [PLANNED: OLS-4060]
 3. The result is stored in an `EscalationResult` CR and the AgenticRun moves to Escalated.

### Termination

1. [PLANNED: OLS-4132] A caller may permanently cancel any non-terminal run by setting `spec.cancelled=true`. Acceptance blocks progression and sets `Stopping=True/CancelledByUser`; confirmed hub and (for a spoke run) spoke teardown records `Failed/CancelledByUser` within ten seconds. If teardown is unconfirmed at the deadline, the run records `Failed/CancellationFailed` and `Stopping=False/TeardownFailed`, retains references, and continues cleanup. Global suspension retains the distinct `EmergencyStopped` or `EmergencyStopFailed` outcome and wins pending cancellation, including takeover of `Stopping/CancelledByUser` when no outcome is recorded; accepted `Stopping/SystemSuspended` is never converted to cancellation. See `agentic-run-termination.md`.

### Cleanup

1. On terminal phases (Completed, Failed, Denied, Escalated, EmergencyStopped, NoActionRequired) or AgenticRun deletion, the operator deletes materialized RBAC and releases sandbox pods/claims. [PLANNED: OLS-4132] Stop-triggered cleanup continues from acceptance and after either outcome until hub and applicable deterministic-name spoke workloads/access are confirmed absent, including execution Roles/RoleBindings in every namespace in the maintained `rbac-namespaces` union. The union is persisted before namespace-scoped spoke RBAC is created. While suspension is active, a deleting run with unverified spoke access retains its cleanup finalizer and `rbac-namespaces` inventory; a final `Stopping=False/TeardownFailed` outcome is reported as Unverified, not Pending, and does not by itself block `SafeToResume`. Failed outcomes and their `Failed` phase are final; later confirmed cleanup sets `Stopping=False/TeardownComplete` and clears retained references in one update without changing the failure condition. See `agentic-run-termination.md`.
 2. [PLANNED: OLS-4280] Terminal runs are automatically deleted at the fixed `status.deleteAfter` timestamp, using the shorter of the per-run requested TTL in days and the admin ceiling in days (14-day agentic-operator fallback). Preserved failed runs remain a debugging exception. See `terminal-run-ttl.md` for cross-repo precedence and handoff.

## Integration Contracts

### CRDs — `agentic.openshift.io/v1alpha1`

| CRD | Scope | Owner | Purpose |
| --- | --- | --- | --- |
| `AgenticRun` | Namespace | external adapters/clients (creates), authorized users (cancel), operator (reconciles) | Workflow state machine. Spec is immutable except revision feedback, terminal TTL, and one-way cancellation [PLANNED: OLS-4132]; status conditions determine phase. [PLANNED: OLS-4060] `spec.tools` is the only tool definition surface and applies to all steps. |
| `AgenticRunApproval` | Namespace | console (creates) | Approval decisions per stage, option selection, max attempts override. Owned by AgenticRun. |
| `ApprovalPolicy` | Cluster (singleton "cluster") | admin (creates) | Automatic/Manual gates per stage, max attempts, max concurrent runs. |
| `Agent` | Cluster | admin (creates) | LLM provider, model, per-step agent execution budgets, and maximum agent turns. |
| `LLMProvider` | Cluster | admin (creates) | Provider type, credentials secret, URL, region/project. |
| `AnalysisResult` | Namespace | sandbox (creates via `oc`), operator (reads) [OLS-3066] | Immutable analysis output. Owned by AgenticRun. |
| `ExecutionResult` | Namespace | sandbox (creates via `oc`), operator (reads) [OLS-3066] | Immutable execution output. Owned by AgenticRun. |
| `VerificationResult` | Namespace | sandbox (creates via `oc`), operator (reads) [OLS-3066] | Immutable verification output. Owned by AgenticRun. |
| `EscalationResult` | Namespace | sandbox (creates via `oc`), operator (reads) [OLS-3066] | Immutable escalation output. Owned by AgenticRun. |

[PLANNED: OLS-5136] All namespaced CRDs above (`AgenticRun`, `AgenticRunApproval`, and the four Result CRDs) are authoritative only in the operator install namespace. The operator does not watch, read, or write instances in other namespaces. See `agentic-security.md` § Run Namespace Scope.

### [OLS-3066] Batch Sandbox I/O (replaces HTTP)

The operator and sandbox communicate via Kubernetes objects, not HTTP:

| Direction | Mechanism | Content |
| --- | --- | --- |
| Operator → Sandbox (input) | ConfigMap volume mount at `/input/` | `query` (rendered prompt), `output-schema` (JSON schema), `context` (targetNamespaces, previousAttempts, approvedOption, executionResult), `result-template` (pre-filled Result CR) |
| Sandbox → Operator (output) | Result CR created via `oc create` + `oc patch --subresource=status` | Same Result CR status fields as before (options, diagnosis, actionsTaken, checks, conditions, failureReason) |
| Sandbox → Operator (errors) | `/dev/termination-log` (sandbox failures) or Result CR with `failureReason` (agent failures) | Error message string |

Context envelope in the `context` ConfigMap key varies by phase:

- Analysis: target namespaces
- Execution: approved option (diagnosis, actions, RBAC), target namespaces
- Verification: execution result, previous attempts, attempt metadata
- Escalation: full workflow history

### [PLANNED: OLS-3743] Layered Step Timeouts

Each workflow step has one administrator-configured agent execution budget on the selected `Agent`, enforced by two layers. The sandbox applies the effective budget cooperatively to the complete agent invocation and reports `AgentTimeout` through the Result CR. The operator applies a five-minute sandbox startup deadline and a hard running deadline equal to the agent budget plus one minute. Operator enforcement cleans up a sandbox that cannot cancel or publish a result. This replaces OLS-3066's original single ten-minute deadline measured from Pod creation.

Timeout fields and defaults are: analysis 600 seconds, execution 600 seconds, verification 1800 seconds, and escalation 600 seconds. The operator resolves omitted fields and sends `LIGHTSPEED_AGENT_TIMEOUT_SECONDS`; the sandbox does not own separate defaults. `chatSeconds` is removed because providers have no consistent per-turn timeout.

`Agent.spec.maxTurns` remains independent from wall-clock timeout. The operator defaults it to 200 and sends `LIGHTSPEED_AGENT_MAX_TURNS`; the sandbox maps it to each provider SDK's iteration limit. Timeout failures never retry automatically. See `decisions/0039-layered-agent-timeouts.md` for deadline clocks, status reasons, cleanup, and alternatives.

### Model Token Limits

SDKs know a model's limits only by exact name, so gateway aliases and self-hosted models get fallback values. `Agent` has two optional fields for them. See [ADR 0056](../decisions/0056-model-token-limit-overrides.md).

| Field | Meaning | Env var |
| --- | --- | --- |
| `spec.contextWindow` | Total context window, from the model card | `LIGHTSPEED_CONTEXT_WINDOW` |
| `spec.maxOutputTokens` | Maximum generated tokens per request, including reasoning tokens, from the model card | `LIGHTSPEED_MAX_OUTPUT_TOKENS` |

- Both are positive integers, independent, and have no defaults. An unset field means no env var, and the model profile or SDK fallback applies.
- When both are set, `maxOutputTokens` MUST be less than `contextWindow` (CRD CEL rule, also checked by agent-base). When only `contextWindow` is set, agent-base fails the run if the model's default output limit is not smaller than it; the admin then also sets `maxOutputTokens`.
- The operator copies values without arithmetic. The sandbox validates them and passes set values to agent-base, which reserves the output cap from the window once (`unified-execution-core.md` rule 16).
- The proposed unified configuration surface (openshift/ols#130) would move model definitions to `LLMProvider.spec.models[]`; these limits would move with them.

### Vertex/OpenAI Support Exclusion

Vertex-hosted OpenAI (`LLMProvider.spec.type=GoogleCloudVertex` with `googleCloudVertex.modelProvider=OpenAI`, or sandbox hosting `vertex` with model family `openai`) MUST NOT be supported or retained as a future migration target. This supersedes earlier wording that deferred its implementation.

[PLANNED] The following removal is required in both repositories; shared-harness migration and this specification update do not establish completed code removal:

1. **Agentic operator:** remove OpenAI from the Vertex-specific model-provider API/allowed values, validation, generated CRD schemas, provider wiring, examples, documentation, and positive support tests. Reject any existing persisted Vertex/OpenAI configuration before provisioning a sandbox. Preserve the standalone `OpenAI` and `AzureOpenAI` provider types and the Vertex `Google` and `Anthropic` choices.
2. **Sandbox:** remove Vertex/OpenAI selection, configuration/credential mapping, route scaffolding, compatibility paths, examples, documentation advertising support, and positive support tests. Retain only explicit unsupported-configuration rejection and negative coverage. Reject this combination during startup before model construction or provider network calls; do not fall back to a legacy harness or reinterpret it as native/custom OpenAI.
3. **Verification:** operator schema/validation and reconciliation tests MUST reject the combination, including already-persisted configuration; sandbox startup tests MUST reject it without constructing a model or calling a provider. Regression tests MUST preserve Vertex Gemini, Vertex Anthropic, native/custom OpenAI, and Azure OpenAI behavior.
4. **Spec ownership:** the operator's `what/crd-api.md` and `what/sandbox-execution.md`, and the sandbox's `what/configuration.md`, `what/provider-contract.md`, and `how/provider-architecture.md` MUST reflect this exclusion. No Classic OLS provider support or unrelated credential, batch, Result, safety, or telemetry contract is changed.

### Shared Data Formats

- **Alert fingerprint**: 8-char prefix for deterministic AgenticRun naming and deduplication
- **AnalysisResult schema**: includes `actionRequired` (bool) and a top-level `Diagnosis` (summary, rootCause). When `actionRequired` is false, `Options` may be empty. Each `RemediationOption` contains diagnosis, remediation plan (`plan` field), RBAC requirements, verification plan. The `RemediationPlan` struct holds description, actions, and reversibility. Each action includes `command` (exact bash command, required, 1-4096 chars), `type` (phase category: pre-check, mutation, wait, post-check), and `description`. RBAC requirements are derived from the script commands, with `get`/`list`/`watch` as minimum read verbs for every resource.
- **Phase derivation**: from status.conditions with precedence EmergencyStopped > Escalated > Denied > Verified > Executed > Analyzed (with `NoActionRequired` reason → `NoActionRequired` phase, otherwise → Proposed). [PLANNED: OLS-4132] Cancellation uses the existing `Failed` derivation with the phase-relevant condition `False/CancelledByUser` after confirmed teardown or `False/CancellationFailed` at the deadline; no `Cancelled` phase is added. Suspension records `EmergencyStopped` after confirmed teardown or `Failed/EmergencyStopFailed` at its deadline. `Stopping=True` is interim only; recorded outcomes are final.
- **LLM config env vars**: `LIGHTSPEED_PROVIDER`, `LIGHTSPEED_MODEL`, `LIGHTSPEED_PROVIDER_URL`, and region/project/api-version variants
- **LLM credential contract**: The operator mounts the whole `LLMProvider` `credentialsSecret` unconditionally — as env vars (`envFrom`) and as files at `/var/run/secrets/llm-credentials/`; the sandbox consumes whichever form its SDK needs. [OLS-3050] Azure OpenAI supports two auth modes over this one contract: **API key** (`apitoken`) or **Entra ID** service principal (`client_id` / `tenant_id` / `client_secret`). [OLS-4092] AWS Bedrock likewise supports **static IAM keys** (`aws_access_key_id` / `aws_secret_access_key`) or **STS assume-role** when an optional `role_arn` is also present. In each case the operator validates that one complete set is present and the sandbox selects the mode at startup. Short-lived access tokens are minted and refreshed by the provider SDK (Azure `azure.identity`; Bedrock `botocore` STS assume-role; Vertex google-auth), never by the sandbox — see `decisions/0041-sandbox-sdk-delegated-tokens.md`.
- **Agentic Anthropic bearer authentication**: For an Agentic `LLMProvider` using an Anthropic-compatible endpoint that requires bearer auth, set `ANTHROPIC_AUTH_TOKEN` in its credentials Secret. Also set `ANTHROPIC_API_KEY` to any non-empty value: sandbox readiness requires it, but bearer authentication uses `ANTHROPIC_AUTH_TOKEN`.
- **Agent execution limits** [PLANNED: OLS-3743]: `LIGHTSPEED_AGENT_TIMEOUT_SECONDS` and `LIGHTSPEED_AGENT_MAX_TURNS`, always resolved and set by the agentic operator
- **Run-level tools** [PLANNED: OLS-4060]: `AgenticRun.spec.tools` is the single source of MCP servers, skills, and required secrets for analysis, execution, verification, and escalation. Per-step tool definitions are removed; instructions and approval gates control step behavior, not different tool sets.

## Repo Ownership

| Repo | Owns |
| --- | --- |
| **lightspeed-agentic-alerts-adapter** | Alert polling, fingerprint-based dedup, cooldown enforcement, AgenticRun CR creation (create-only) in the operator install namespace |
| **lightspeed-agentic-operator** | AgenticRun reconciliation (install namespace only [PLANNED: OLS-5136]), approval gate enforcement, sandbox provisioning (ConfigMap input + pod creation), RBAC materialization, Result CR processing (reads CRs created by sandbox), phase derivation, finalizer cleanup [OLS-3066]; bounded per-run cancellation and global hard-stop cleanup [PLANNED: OLS-4132] |
| **lightspeed-agentic-sandbox** | Batch agent execution (reads `/input/`, runs LLM, creates Result CR via `oc`), shared DeepAgents harness with provider-specific model/auth integrations (Anthropic, Vertex Gemini, native/custom OpenAI, Azure), structured output handling, tool execution, event logging [OLS-3066] |
| **lightspeed-agentic-console** | AgenticRun list/detail UI, phase display (mirrors operator's phase derivation), approval decision UI, option selection, revision feedback, escalation display; per-run Stop control and confirmed/failed-stop presentation [PLANNED: OLS-4134] |

## Planned Changes

| Ticket | Summary |
| --- | --- |
| OLS-3066 | Decouple reconcile latency: batch sandbox model, ConfigMap input, Result CR output via `oc`, watch-driven async, per-step timeout, ≤30s reconcile SLO. Subsumes OLS-2913 step-conditions. |
| OLS-3743 | Wire Agent execution budgets and maximum turns into the batch sandbox; enforce layered agent and sandbox lifecycle deadlines. |
| OLS-3298 | Add one-way per-run cancellation with confirmed `Failed/CancelledByUser` and deadline-failed `Failed/CancellationFailed`; both use retryable hard-stop cleanup. See `agentic-run-termination.md`. |
| OLS-4018 | Make global suspension hard-stop active managed sandboxes; keep `Suspended=True/Stopping` while hub cleanup or a stop outcome is Pending, and report `AdminActivatedWithErrors` for final `TeardownFailed` outcomes at the activation deadline. `SafeToResume` independently requires confirmed hub cleanup, stop markers, readable run inventory, and no Pending run; Unverified runs may coexist with `SafeToResume=True/RunCleanupUnverified`. See `agentic-run-termination.md`. [DONE: OLS-4132] |
| OLS-4131 | Initial confirmed-teardown stopping contract. OLS-4132 extends it with a bounded failure outcome and shared spoke confirmation. See `agentic-run-termination.md` and `decisions/0040-agentic-run-termination.md`. |
| OLS-4132 | Use one source-parameterized stop path for suspension and cancellation, confirm spoke access through the run controller, and keep stop outcomes final after the ten-second deadline. See `agentic-run-termination.md`. |
| OLS-2894 | Per-run approval overrides and namespace-scoped `ApprovalPolicy` |
| OLS-2957 | Sandbox template management UX and CRD ergonomics |
| ~~OLS-3038~~ | ~~TLS verification and network policy for agent traffic~~ No longer applicable — sandbox pods have no HTTP server (OLS-3066) |
| OLS-3033 | Operator-passed `allowedTools` and `llm` aligned with `ProviderQueryOptions` |
| OLS-3050 | Azure Entra ID (service-principal) auth for Azure OpenAI in the sandbox, over the existing credential mount; closes the OLS-3049 Azure-client gap. SDK-delegated short-lived tokens — see `decisions/0041-sandbox-sdk-delegated-tokens.md`. |
| OLS-4092 | AWS Bedrock STS assume-role (optional `role_arn`) for the existing Anthropic-on-Bedrock path, over the same credential mount; credential resolution only, model path unchanged, no new dependency. SDK-delegated short-lived tokens — see `decisions/0041-sandbox-sdk-delegated-tokens.md`. |
| ~~OLS-3268~~ | ~~Analysis can signal `actionRequired=false` to auto-complete with `NoActionRequired` phase~~ [DONE: OLS-3268] |
| ~~OLS-3295~~ | ~~Rename `Proposal` → `AgenticRun`, `ProposalApproval` → `AgenticRunApproval`, `ProposalResult` → `RemediationPlan` across CRDs, API, CLI, console, and docs~~ [DONE: OLS-3295] |
| OLS-3441 | Script-grounded RBAC: analysis produces concrete bash scripts and derives RBAC from commands; execution dry-runs mutations before applying |
| OLS-4280 | Bound terminal AgenticRun retention by `OLSConfig` through the handoff ConfigMap, with a 14-day agentic-operator fallback and a fixed user-visible deadline. See `terminal-run-ttl.md`. |
| OLS-4059 | Sandbox admission for Kubernetes-authenticated MCP tools: read-only tools are allowed; non-read-only tools require valid `_meta["openshift.io/rbac"]`; non-compliant tools are filtered before LLM exposure. Operator materialization pipeline unchanged. See `mcp-tool-rbac.md`. |
| OLS-4060 | Simplify tool configuration to run-level only: MCP servers, skills, and required secrets live only in `AgenticRun.spec.tools` and are available to every sandbox step, ensuring analysis can see the MCP servers used by remediation and validation. |
| OLS-3657 | Event adapter: Jira-triggered AgenticRuns for automated bug triage (prototype in lightspeed-team-harness) |
| OLS-5136 | Reconcile only AgenticRuns and related namespaced CRDs in the operator install namespace; runs created elsewhere stay inert and visible in the console. Mitigates CVE-2026-133354 (OLMv0 role aggregation). See `agentic-security.md` § Run Namespace Scope. |

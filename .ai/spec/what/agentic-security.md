# Agentic Security Model

Security constraints for the agentic run system. Covers approval authorization, run namespace scope, cancellation authorization, execution-time permission isolation, and access revocation during termination. Cross-references `agentic-runs.md` for the overall workflow and `agentic-run-termination.md` for stop behavior. For how MCP tools are admitted and how RBAC for admitted mutating Kubernetes tools is derived before binding it to the per-run execution SA, see `mcp-tool-rbac.md` (OLS-4059).

## Multicluster Baseline RBAC [PLANNED: OLS-4632]

[Multicluster agent baseline RBAC](multicluster-agent-rbac.md) defines configurable fleet defaults and additive spoke reader roles. Every remote phase uses its own ephemeral spoke SA and dedicated reader bindings; `openshift-lightspeed-managed/lightspeed-agent` is only the discovery seed. Baseline roles remain read-only and exclude Secret/RBAC-resource access, with exceptional default cluster roles [PLANNED: OLS-4685; ADR 0048](../decisions/0048-name-based-remote-reader-exceptions.md). Exempt permissions apply in every remote phase independently of execution approval. Approved execution permissions remain separate; local reader validation is unchanged. For remote runs, that contract supersedes the historical shared analysis/verification SA and fixed reader-role descriptions below; it does not redesign local runs.

## Security Gaps Addressed

The following confirmed vulnerabilities motivate this spec:

1. **Approval privilege escalation.** Any user with `patch` permission on `agenticrunapprovals` can approve a run requesting arbitrary RBAC — including cluster-admin-level permissions — regardless of their own authorization level. No validation exists at the API server, operator, or console layer.

2. **Cross-run permission leakage.** All runs share a single `lightspeed-agent` ServiceAccount. RBAC Roles created for one run's execution are bound to this shared SA, so concurrent runs inherit each other's elevated permissions. An analysis step running concurrently with an execution step also inherits the execution's permissions via the same SA.

3. **Cross-namespace run creation through OLMv0 role aggregation (CVE-2026-133354).** OLMv0 labels the per-CRD ClusterRoles it generates for owned CRDs so that Kubernetes aggregates them into the built-in `admin`, `edit`, and `view` ClusterRoles. A user with a namespace-scoped `admin` or `edit` RoleBinding can therefore create `AgenticRun` and the other namespaced agentic CRDs in that namespace. The operator watches and reconciles AgenticRuns in all namespaces and does not check the run namespace. A run's creator controls `spec.request` and `spec.tools`: `requiredSecrets` mounts Secrets from the operator namespace, `skills[].image` selects the skills image, and `mcpServers[].url` selects arbitrary endpoints. The sandbox runs in the operator namespace with cluster-reader access. Approved execution can receive RBAC derived from creator-influenced analysis, up to the operator's own `bind`/`create` permissions on ClusterRoles and ClusterRoleBindings. Human approval is the only remaining gate. The run namespace scope rules below close this path.

## Behavioral Rules

### Approval Authorization

1. **Cluster-admin gate.** Only users bound to the `cluster-admin` ClusterRole (or `kubeadmin`) MAY approve run execution. This is enforced by Kubernetes RBAC on the `agenticrunapprovals` resource — no additional webhook or operator-side check is required.

2. **Dedicated approver ClusterRole.** The operator MUST ship a ClusterRole named `agentic-run-approver` granting `get`, `list`, `watch`, and `patch` on `agenticrunapprovals` resources in API group `agentic.openshift.io`. This ClusterRole is the sole grant of `patch agenticrunapprovals` outside the operator's own manager role.

3. **ClusterRoleBinding to cluster-admin.** The operator MUST ship a ClusterRoleBinding that binds the `agentic-run-approver` ClusterRole to the `system:cluster-admins` group (the group that `cluster-admin` ClusterRoleBinding grants). No other ClusterRoleBinding or RoleBinding MAY grant `patch agenticrunapprovals` to human actors.

4. **Operator manager role.** The operator's own `agentic-operator-manager-role` ClusterRole retains `patch agenticrunapprovals` because the operator creates and seeds the `AgenticRunApproval` CR programmatically (see `approval.md` rule 2). This is a service account, not a human actor.

5. **Console UI gate.** The agentic console plugin MUST perform a `useAccessReview` check for `patch` on `agenticrunapprovals` before rendering the Approve/Deny buttons. If the user lacks the permission, the buttons MUST be hidden or disabled with a tooltip explaining the requirement. This is cosmetic — the API server enforces the real gate — but prevents confusing 403 errors.

6. **Read access for non-admins.** Non-cluster-admin users with `get`/`list`/`watch` on `agenticruns` and `agenticrunapprovals` MAY view run status and approval state. They MUST NOT be able to modify approval decisions.

7. **Aggregated roles and the approval gate.** [PLANNED: OLS-5136] OLMv0 role aggregation (CVE-2026-133354) adds `patch agenticrunapprovals` to the built-in `admin` and `edit` ClusterRoles, which conflicts with rule 3. Under Run Namespace Scope, only `AgenticRunApproval` objects in the operator install namespace have effect, so namespace `admin`/`edit` grants in other namespaces cannot approve runs. Two exposures remain outside product code: (a) `admin`/`edit` RoleBindings in the operator install namespace, which already grant equivalent privilege through Secrets and Pods in that namespace; and (b) cluster-wide `admin`/`edit` ClusterRoleBindings, which also gain write access to the cluster-scoped `ApprovalPolicy`, `Agent`, `LLMProvider`, `AgenticOLSConfig`, and `OLSConfig`. The mitigation for both is to disable OLMv0 role aggregation on the cluster, as described in the CVE-2026-133354 security bulletin.

### Run Namespace Scope [PLANNED: OLS-5136]

The operator install namespace is the namespace where OLM installs the `lightspeed-operator` bundle (`OwnNamespace` install mode; `openshift-lightspeed` by default). The operator MUST obtain it at runtime (`--namespace` flag or `POD_NAMESPACE`) and MUST NOT hard-code it. See `decisions/0054-agentic-run-namespace-scope.md`.

1. **Reconcile scope.** The agentic operator MUST reconcile only `AgenticRun` objects in the operator install namespace.

2. **Scoped watches.** The operator's cache and watches for `AgenticRun`, `AgenticRunApproval`, `AnalysisResult`, `ExecutionResult`, `VerificationResult`, and `EscalationResult` MUST be limited to the operator install namespace. The limit MUST be per object type. Reads that RBAC cleanup and suspension cleanup require across namespaces (execution Roles and RoleBindings found by run-UID label, ClusterRoles, ClusterRoleBindings) MUST remain cluster-wide.

3. **Scoped uncached reads.** Every uncached read or list of the CRDs in rule 2 MUST be limited to the operator install namespace. This includes the global suspension run inventory and the pod-event run lookup.

4. **Inert foreign runs.** For an `AgenticRun` outside the operator install namespace, the operator MUST NOT add a finalizer, write status or annotations, create an `AgenticRunApproval` or Result CR, provision a sandbox, mount Secrets, or materialize RBAC. The operator MUST NOT write to objects in other namespaces on behalf of such a run. This includes suspension stop-acceptance markers.

5. **Suspension independence.** Runs outside the operator install namespace are not affected runs for global suspension. They MUST NOT contribute to the `Stopping` condition, Pending or Unverified run counts, unsaved stop markers, run inventory errors, or `SafeToResume`. A user who can create AgenticRuns only in other namespaces MUST NOT be able to delay activation or block resumption.

6. **Approval and result lookup.** The operator MUST read `AgenticRunApproval` and Result CRs only from the operator install namespace, on every code path. This includes agent timeout resolution.

7. **No admission rejection.** Creation of AgenticRuns and related namespaced CRDs in other namespaces is not rejected at admission. Such objects stay inert under rule 4.

8. **Console visibility.** The agentic console MUST continue to list AgenticRuns from all namespaces, so that administrators can see unintended run creations. Approval and Result objects shown for a run outside the operator install namespace are not authoritative: they can be authored by the run's creator, including `spec.approver`. Product documentation MUST describe this, and MUST state that such runs stay without status and are never processed.

9. **Runs created before this change.** An earlier operator version can have processed AgenticRuns in other namespaces. These runs can hold the `agentic.openshift.io/execution-rbac-cleanup` and `agentic.openshift.io/templog-cleanup` finalizers and can have run-labelled execution RBAC. The operator does not migrate them automatically. Release notes MUST document the manual cleanup: delete the run-labelled RBAC, then remove the finalizers.

**Required test coverage:**

- Unit: an AgenticRun outside the operator install namespace produces no reconcile request, finalizer, status write, approval, Result CR, sandbox, or RBAC.
- Unit: the suspension inventory and pod-event lookup list only the operator install namespace. Runs in other namespaces receive no stop markers and do not change `Stopping`, activation, or `SafeToResume`.
- Unit: agent timeout resolution reads `AgenticRunApproval` from the operator install namespace, not from the run namespace.
- Unit: RBAC and suspension cleanup still find run-labelled Roles and RoleBindings in target namespaces after the cache scope change.
- E2E: a user with only a namespace `edit` RoleBinding in another namespace creates an AgenticRun that uses `spec.tools.requiredSecrets`. The run stays without status, no sandbox Pod or RBAC appears, and the run is visible in the console run list.
- E2E: AgenticRuns created by the alerts adapter in the operator install namespace still complete the full workflow.

### Per-Run ServiceAccount Isolation

1. **Ephemeral execution SA.** For each run entering the execution phase, the operator MUST create a dedicated ServiceAccount named `ls-exec-{run-namespace}-{run-name}` (truncated to 63 chars) in the operator namespace. This SA MUST be used as the subject for all execution RBAC bindings (Roles, RoleBindings, ClusterRoles, ClusterRoleBindings) instead of the shared `lightspeed-agent` SA.

2. **SA name truncation.** The per-run SA name MUST be truncated to 63 characters using the existing `truncateK8sName` function to comply with Kubernetes naming constraints.

3. **Execution pod assignment.** The execution sandbox pod (bare-pod or sandbox-claim mode) MUST run as the per-run SA (`ls-exec-{run-namespace}-{run-name}`), not as `lightspeed-agent`. The operator passes this SA name to pod spec construction or template derivation.

4. **Read-only SA scope.** Analysis and verification steps use the shared `lightspeed-agent` SA. Since execution RBAC is never bound to `lightspeed-agent` (rule 7), neither step can inherit execution-level permissions from concurrent runs. The `lightspeed-agent` SA SHOULD be bound to a cluster-reader ClusterRole so that analysis and verification can query cluster state without write access.

5. **SA lifecycle — creation.** The per-run SA MUST be created before execution RBAC materialization, in the same reconcile pass as `ensureExecutionRBAC`. If creation fails, the step MUST fail with an error surfaced to run conditions.

6. **SA lifecycle — owner reference.** The per-run SA MUST NOT carry an owner reference — cross-namespace owner references are not honored by the Kubernetes garbage collector. Cleanup is instead handled by the operator's run reconciler when the run reaches a terminal phase.

7. **SA lifecycle — cleanup.** On terminal phases (Completed, Failed, Denied, Escalated, EmergencyStopped, NoActionRequired) or AgenticRun deletion, the operator MUST delete the per-run SA alongside the existing RBAC cleanup. This is defense-in-depth — explicit cleanup ensures prompt removal of credentials.

8. **Verification SA.** Verification steps use the shared `lightspeed-agent` SA (same as analysis), not the per-run execution SA. Verification is a read-only check — it confirms whether the execution's changes took effect but MUST NOT have write access. Escalation steps also use the shared `lightspeed-agent` SA since escalation generates a human-readable summary and does not modify cluster state.

9. **Shared SA retention.** The `lightspeed-agent` SA MUST still be created at operator bootstrap (sandbox-execution.md rule 38) for analysis steps and as a fallback. It MUST NOT have any execution-level Roles or ClusterRoles bound to it.

### Run Cancellation and Termination [PLANNED: OLS-3298, OLS-4018]

 1. **Cancellation authorization.** Any caller with effective Kubernetes RBAC permission to `patch` namespaced `agenticruns` MAY set the one-way `spec.cancelled=true` field. The operator MUST NOT add a cancellation-specific ClusterRole or require membership in a named group. The API server's authorization of the patch is the enforcement boundary.

 2. **Console access review.** The agentic console MUST check `patch` on `agenticruns` in the run namespace before showing or enabling `Stop run`. It MUST NOT inspect group membership or use `patch agenticrunapprovals` as a proxy. The actual patch remains independently authorized by the API server.

3. **Termination revocation.** [DONE: OLS-4132] Per-run cancellation and global suspension MUST use one run-controller stop path and revoke the targeted run's hub sandbox access and, for spoke runs, its per-step ServiceAccounts, per-run reader ClusterRoleBindings, execution Roles/RoleBindings in every namespace in the `rbac-namespaces` annotation, and execution ClusterRole/ClusterRoleBinding, all discovered by deterministic names. The operator MUST maintain `rbac-namespaces` as a union across executions and MUST NOT drop a namespace. The union MUST be persisted before any namespace-scoped spoke RBAC is created. The run controller alone performs spoke I/O and confirms every named object through authoritative `Get`; `NotFound` is removed, and every other error, including missing kubeconfig, unreachable spoke, or forbidden access, is unconfirmed. The standing spoke credential has `get`/`delete` but not `list`; no hub credential change is required. A confirmed stop records its source-specific successful outcome. An unconfirmed cancellation records `Failed/CancellationFailed` and an unconfirmed suspension records `Failed/EmergencyStopFailed` at the ten-second deadline, with `Stopping=False/TeardownFailed` and retained references. Cleanup continues after the outcome; a later confirmed pass sets `Stopping=False/TeardownComplete` and clears references in one update without changing the phase-relevant failure condition or `Failed` phase. The config controller MUST report a final `Stopping=False/TeardownFailed` outcome as Unverified, not Pending; this outcome counts as unresolved for activation but does not by itself block `SafeToResume`. `SafeToResume=True` requires confirmed hub cleanup, saved stop-acceptance markers, readable run inventory, and no Pending run; Unverified runs produce reason `RunCleanupUnverified`. The config controller MUST NOT use `RemoteExecutionEvidence` or perform spoke reads, and `AdminActivatedWithErrors` alone MUST NOT permit resumption. See `agentic-run-termination.md`.

## Repo Ownership

| Repo | Owns |
| --- | --- |
| **lightspeed-agentic-operator** | ClusterRole/ClusterRoleBinding for approver (RBAC manifests), per-run SA creation/cleanup, RBAC binding to per-run SA, `defaultSandboxSA` replacement logic; stop-time access revocation [PLANNED: OLS-3298, OLS-4018]; install-namespace-only reconciliation, scoped watches, and scoped uncached reads [PLANNED: OLS-5136] |
| **lightspeed-agentic-console** | `useAccessReview` gate on approve/deny buttons; separate `patch agenticruns` review for Stop [PLANNED: OLS-3298]; continued all-namespace run listing (no change) |
| **lightspeed-operator** | Release notes for manual cleanup of runs created before Run Namespace Scope, and the documented console limitation [PLANNED: OLS-5136] |

## Child Spec Updates Required

The following child repo specs describe behavior that this spec supersedes or augments. Each MUST be updated to reflect the new rules:

| Repo | Spec File | Update |
| --- | --- | --- |
| lightspeed-agentic-operator | `what/sandbox-execution.md` rule 21 | RBAC bindings reference per-run SA, not shared SA. Update rule 22 to reference per-run SA. Add rule for SA creation/cleanup. |
| lightspeed-agentic-operator | `what/sandbox-execution.md` rule 38 | Clarify that `lightspeed-agent` bootstrap SA is for analysis only; execution uses per-run SA. |
| lightspeed-agentic-operator | `what/approval.md` | Add rule: `patch agenticrunapprovals` is restricted to cluster-admin via dedicated ClusterRole/ClusterRoleBinding. Reference this spec. |
| lightspeed-agentic-console | `what/run-lifecycle.md` rule 15-18 | Add rule: console MUST check `useAccessReview` before showing approval UI. |
| lightspeed-agentic-operator | `what/crd-api.md`, `what/run-lifecycle.md`, `what/system-config.md`, `what/sandbox-execution.md` | Add cancellation authorization and complete stop-time RBAC revocation/retry requirements from `agentic-run-termination.md`. |
| lightspeed-agentic-console | `what/run-lifecycle.md` | Add a distinct `patch agenticruns` access review for Stop; do not reuse approval permission or inspect groups. |
| parent | `what/agentic-runs.md` Phase 3 | Add note that approval is restricted to cluster-admin and reference this spec. |
| lightspeed-agentic-operator | `what/crd-api.md`, `what/run-lifecycle.md`, `what/system-config.md`, `how/reconciler.md` | [PLANNED: OLS-5136] Add Run Namespace Scope rules 1–6 and 9: install-namespace-only reconciliation, per-object-type cache scope, scoped uncached reads (suspension inventory, pod-event lookup), inert foreign runs, suspension independence, and install-namespace approval lookup in timeout resolution. |

## Constraints

- The cluster-admin gate is binary: either you have cluster-admin or you cannot approve. Namespace-scoped approval delegation is out of scope for the current release.
- Per-run SA names must be unique across concurrent runs. Since all per-run SAs live in the single operator namespace, the naming convention MUST incorporate the run's namespace to avoid collisions when runs in different namespaces share the same name: `ls-exec-{run-namespace}-{run-name}` (truncated to 63 chars). This mirrors how execution Role names already include namespace context.
- SA token propagation to an already-running pod is not instant. The SA MUST be created and RBAC MUST be bound before the execution pod is created, not after.
- [PLANNED: OLS-5136] Every AgenticRun creator MUST create runs in the operator install namespace. The alerts adapter uses its own `POD_NAMESPACE`, which is the install namespace. The team-harness event-adapter prototype hard-codes `openshift-lightspeed`; its runs are ignored when the operator is installed in another namespace.
- [PLANNED: OLS-5136] Run Namespace Scope does not prevent creation of inert objects in other namespaces. These objects count against the creator's namespace quota only. Rejecting them at admission would need a ValidatingAdmissionPolicy that the operator creates at runtime, because OLMv0 bundles cannot ship one. This is deferred as defense in depth.
- Kubernetes RBAC grants `patch` at resource scope, not individual-field scope. A caller allowed to cancel through `patch agenticruns` can also modify other mutable AgenticRun fields. Stop-only delegation requires a separate future API design.

## Planned Changes

| Ticket | Summary |
| --- | --- |
| [DONE: OLS-3295] | Rename `Proposal` → `AgenticRun`, `ProposalApproval` → `AgenticRunApproval` across CRDs, RBAC resources, and SA naming |
| [PLANNED: OLS-3298] | Authorize per-run cancellation through effective `patch agenticruns`; add a separate console access review and revoke sandbox access until confirmed complete. |
| [PLANNED: OLS-4018] | Revoke access for every active managed sandbox during global suspension. The initial stopping window is ten seconds; final `TeardownFailed` outcomes are reported as Unverified and may produce `AdminActivatedWithErrors`. `SafeToResume=True` requires confirmed hub cleanup, saved stop-acceptance markers, readable run inventory, and no Pending affected run; Unverified runs produce reason `RunCleanupUnverified` and do not by themselves block resumption. |
| [DONE: OLS-4132] | Share one bounded stop path between suspension and cancellation, discover spoke access by deterministic names and the `rbac-namespaces` union, confirm absence through authoritative `Get` (`NotFound` = removed; any other error = unconfirmed), and derive resume safety from confirmed hub cleanup, saved markers, readable run inventory, and no Pending affected run. A final `TeardownFailed` outcome is Unverified, not Pending, and does not by itself block `SafeToResume`. |
| [PLANNED: OLS-5136] | Run Namespace Scope: reconcile only AgenticRuns and related namespaced CRDs in the operator install namespace; scope watches and uncached reads; keep foreign runs inert and out of suspension accounting; console unchanged. Mitigates CVE-2026-133354. |
| [PLANNED] | Namespace-scoped approval delegation: allow non-cluster-admins to approve runs scoped to namespaces where they have equivalent RBAC. Requires either a ValidatingAdmissionWebhook with SubjectAccessReview or a more granular ClusterRole structure. |
| [PLANNED] | Analysis cluster-reader SA: a fixed `lightspeed-analyst` ClusterRoleBinding with read-only cluster access for analysis steps that need to query cluster state directly. Separate from per-run execution SA. |

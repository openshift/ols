# Multicluster Operations

Cross-repo specification for fleet-scale agentic operations. A central hub cluster manages spoke clusters, routing alerts and agentic workflows across the fleet through a single control plane.

> **Testing:** how this feature is tested is specified separately in [multicluster-testing.md](multicluster-testing.md).
>
> **Baseline RBAC [PLANNED: OLS-4632]:** [multicluster-agent-rbac.md](multicluster-agent-rbac.md) defines fleet defaults, additive spoke reader roles, seed-SA discovery, validation, and dedicated per-step binding cleanup. It supersedes fixed-list reader selection for remote runs; approved execution RBAC is unchanged. [PLANNED: OLS-4685] Reader validation has exact-name exceptions for `cluster-reader` and `cluster-monitoring-view`.

## On-Demand Activation and Shutdown [PLANNED: OLS-4665]

The [approved discussion design](../../../docs/superpowers/specs/2026-10-29-OLS-4665-on-demand-multicluster-design.md) and [ADR 0046](../decisions/0046-hubconfig-driven-multicluster-lifecycle.md) define the planned delivery/lifecycle contract:

- The unified OLS bundle installs hub APIs and static ServiceAccount/RBAC on supported OCP 4.x and 5.x clusters, but no hub Deployment. The OLS operator deploys and lifecycle-manages the hub when the singleton HubConfig is created; no OLSConfig activation property is used.
- HubConfig activates MCE discovery only: all eligible ManagedClusters, optionally filtered by `spec.mce.selector.matchLabels`. Missing prerequisites block discovery and are retried. An empty successful inventory is healthy; a failed read never authorizes removal.
- HubConfig deletion stops new fleet work, drains existing workflows, decommissions registrations, deletes generated credentials, and removes hub runtime resources. Approval waits block drain until completed or explicitly cancelled. Individual spoke deletion also drains before credential cleanup.
- Unreachable-spoke decommissioning is best-effort only after draining, with cleanup warnings. Preserve unrelated administrator Secrets and install-time RBAC. Re-enable requires a new HubConfig; single-cluster work is unaffected.

This planned contract supersedes immediate unmanage/preserve-registration behavior on HubConfig deletion and the historical OLSConfig activation proposal. PR #120 delivered the lifecycle decision; PR #121 / [ADR 0042](../decisions/0042-unified-olm-bundle-runtime-gating.md) establishes unified packaging. Runtime capability still requires completed OCP 5.0+; workflows independently require an unsuspended AgenticOLSConfig. Unknown platform state must not become unsupported status or implicit cleanup intent.

### Shared interfaces and delivery ownership [PLANNED: OLS-4659, OLS-4660]

The HubConfig interface below is the fleet-level handoff from the hub to the OLS operator. It does not define how a run is admitted, how a spoke gate closes, or how the hub obtains durable evidence of per-run cleanup. Those are OLS-4660 S0 interfaces; adapters suppress new work and the Agentic operator owns admission and per-run cleanup evidence. A fleet acknowledgement cannot substitute for that evidence.

**HubConfig conditions (OLS-4659).** `status.conditions` is a list of Kubernetes conditions keyed by `type`. `observedGeneration` identifies the configuration evaluated, not a drain operation. Absent or stale conditions do not establish readiness or authorize teardown.

Every HubConfig status writer (including OLS availability and hub shutdown completion) must PATCH `/status` using JSON Merge Patch with `metadata.resourceVersion` from the **same snapshot used to compute the observation**. In controller-runtime: deep-copy the snapshot, change only the owned condition by type or the owned field, then call `Status().Patch` with `client.MergeFromWithOptions(base, client.MergeFromWithOptimisticLock{})`. Preserve all other conditions and fields, including `shutdownCompletion`; JSON Merge Patch replaces a changed array as a whole even when the schema declares a list-map. Skip unchanged writes. On conflict, discard the observation, read again and recompute for the current UID, generation and deletion state. Never replay an old observation with a new resourceVersion. Do not mix this protocol with server-side apply, unlocked patches or whole-status updates.

| Condition type | Sole writer | Meaning |
|---|---|---|
| `ControllerAvailable` | OLS operator (OLS-4661) | Whether the hub controller Deployment is available; report startup separately from configuration acceptance. |
| `DiscoveryReady` | Hub | True when prerequisites and inventory are readable, including zero matches. Missing APIs: False, `ConfigurationBlocked`, with the missing prerequisite and corrective action. Inventory read error: False, `InventoryReadFailed`; retry without inferring removal. |
| `FleetShutdown` | Hub | On deletion, False with `Draining` (identify admitted runs or cleanup still blocking progress), then `Decommissioning`. True when hub-side shutdown work is complete. This condition alone never authorizes runtime removal. |
| `RemoteCleanupIncomplete` | Hub | True when remote resources may remain after drain. Identify affected spokes and failures before best-effort completion. This can coexist with completed fleet shutdown; hub-side cleanup failures must still be retried. |

An active hub is ready when controller availability and discovery readiness are current and true; individual spoke health is reported on SpokeCluster. The Agentic operator is not a HubConfig status writer.

**Fleet acknowledgement and finalizer (OLS-4659/4660/4661).**

1. OLS alone adds `ols.openshift.io/hub-controller-cleanup` to `HubConfig/cluster`, before creating runtime. During deletion, keep or recreate the runtime in shutdown-only mode. Do not depend on finalizer ordering.
2. The hub alone writes the optional `status.shutdownCompletion` record. When present it requires both `uid` (nonempty string equal to `metadata.uid`) and `deletionTimestamp` (date-time equal to `metadata.deletionTimestamp`). One irreversible deletion per object UID identifies the fleet shutdown operation, not a per-spoke drain. Do not write the record on an active object.
3. Publish it only after gate closure, completion of admitted runs **and their credential-consuming cleanup**, fleet decommissioning, and all finalizer work requiring the hub process. A terminal run, an approval wait, a timeout, or failure to read inventory is not proof. Only after drain may reported incomplete remote cleanup permit best-effort completion. Preserve the acknowledgement across restarts and status updates.
4. OLS accepts the record only on the terminating object when **both** fields match. Missing, malformed, or stale evidence means retain shutdown runtime. After acceptance, do not recreate the controller: remove runtime idempotently, verify absence, then release only the OLS finalizer. Preserve static APIs/RBAC. Neither a condition nor the disappearance of the hub adapter finalizer substitutes for this record.

| Slice | Owner ticket |
|---|---|
| API/status contracts | OLS-4659 |
| Unified images / pinned hub CRDs | OLS-4429 / OLS-4430 |
| Sole install-time static permission ownership | OLS-4784 |
| Hub runtime protection, reconciliation and final removal | OLS-4661 |
| Shared tested drain/gate/acknowledgement coordination | OLS-4660 |
| Adapter/manual new-work gating | OLS-4785 |
| Individual-spoke drain/cleanup | OLS-4786 |
| Fleet decommissioning/completion | OLS-4787 |
| Hub-only / real-spoke validation | OLS-4639 / OLS-4788 |

**Execution admission [PLANNED: OLS-4660].** Submission of an AgenticRun is not admission to execute it, and admission is not human approval of a proposed action. The agentic operator must durably admit a run against a specific spoke registration before starting work. Order admission against gate closure: a racing run is either admitted and counted by drain or blocked before execution. Apply this to manual and adapter submissions; stopping adapter polling alone is insufficient. A fleet gate applies to all spoke targets; a spoke gate affects only that target, not local work.

| State at the admission boundary | Required behavior and visibility |
|---|---|
| Not admitted; spoke or fleet drain confirmed | End the run without execution. On the run, identify the target and explain that it was draining and a fresh submission is required. Do not resume on rediscovery or count this run as a blocker. Keep the explanation under normal run retention after spoke deletion. |
| Not admitted; temporary MCE read failure prevents verifying eligibility | Wait without execution and retry. Show the waiting reason on the run and inventory unavailability on the spoke, not a drain condition. Admit only after verifying eligibility of the **same registration** with the gate open. Confirmed removal or replacement ends the run without execution and requires fresh submission; a matching name is not sufficient. |
| Durably admitted before drain, even if still Pending or waiting for human approval | Permit remaining phases and credential-dependent cleanup. On the spoke, show that new work is blocked and identify the admitted runs or cleanup still holding up removal. Inventory read failure alone must not revoke their access. |

The agentic operator reports completion only when no remaining phase, workload or per-run cleanup needs spoke access. Per-run evidence must survive restarts and identify the registration incarnation and drain operation. The hub consumes that evidence before decommissioning. For fleet deletion, only the hub publishes `status.shutdownCompletion`, after all hub-dependent work is complete as specified above. OLS consumes that fleet record, not individual run evidence or `FleetShutdown=True`, to authorize runtime teardown. S0 still defines how admission, gate closure and per-run cleanup evidence are persisted; it does not redefine the HubConfig wire contract. Missing spoke Alertmanager does not start a drain.

A terminal phase alone is insufficient acknowledgement. Approval waits remain blockers without automatic cancellation or a drain deadline. Graceful drain is not global suspension; existing [cancellation/hard-stop semantics](agentic-run-termination.md) remain unchanged.

### Discovery removal and recovery [PLANNED: OLS-5023]

Confirmed selector exclusion, confirmed ManagedCluster removal, or explicit SpokeCluster deletion gates and drains the affected spoke before decommissioning. Keep credentials through admitted workflows and their cleanup. An eligible cluster may be rediscovered only after prior cleanup completes. For lasting exclusion, change the selector or inventory labels. There is no registry-mode switch (supersedes OLS-4781).

HubConfig deletion is irreversible; edits to a terminating object do not cancel shutdown. Fleet deletion removes registrations and generated credentials while preserving static permissions and workflow/result history (without changing ordinary retention policies). Re-enable needs a fresh HubConfig and new registration/discovery. GitOps must stop reapplying deleted fleet objects when disablement is intended. Report incomplete remote cleanup in logs/Warning Events before deletion; Events expire and deleted status is not a durable report.

Prerequisite OLSConfig/AgenticOLSConfig deletion (OLS-4782) and general uninstall/recovery remain separately scoped. See [ADR 0055](../decisions/0055-mce-only-registration.md).

## Repos Involved

| Repo | Role |
|---|---|
| lightspeed-operator | [PLANNED: OLS-4784, OLS-4661] unified hub assets/static RBAC; HubConfig-driven hub operand deployment and protected shutdown |
| lightspeed-hub | Hub operator: SpokeCluster CRs, credential broker, adapter orchestrator, spoke watcher |
| lightspeed-hub-ui | Hub console: fleet dashboard, spoke management, approval UI |
| lightspeed-agentic-operator | AgenticRun reconciliation, `spec.targetCluster` support, ephemeral SA lifecycle on spoke |
| lightspeed-agentic-alerts-adapter | Standalone adapter: runs on hub, polls spoke AlertManagers |

## Architecture

### Hub-Managed Mode (MVP)

The hub is both control plane and compute plane. Sandboxes run on the hub, targeting spoke clusters via remote kube-api. Spoke footprint is minimal — ephemeral SA per run only. [PLANNED] AgenticRun CRD installed on spoke for embedded adapters.

### Spoke-Local Mode [PLANNED]

The hub is control plane only. Full agentic stack deployed to spoke. Sandboxes run locally on spoke. AgenticRun CRs live on the spoke, synced to hub via mirror CRs for fleet visibility. Approval routed from hub console back to spoke.

## Deployment Modes — Summary

| Concern | Hub-Managed (MVP) | Spoke-Local [PLANNED] |
|---|---|---|
| AgenticRun CRs live on | Hub (standalone adapters); [PLANNED] + spoke (embedded adapters) | Spoke |
| Who reconciles AgenticRuns | Hub's agentic-operator | Spoke's agentic-operator |
| Sandbox runs on | Hub | Spoke |
| Sandbox reaches spoke via | Remote kube-api (ephemeral SA token) | Local kube-api |
| Standalone adapters | Run on hub, poll spoke remotely | Run on spoke, watch locally |
| Embedded adapters | [PLANNED] Create AgenticRun locally on spoke; hub watches | Create AgenticRun locally on spoke |
| LLM credentials | Hub only | Distributed to spoke |
| Fleet visibility | Direct (hub CRs) + watched (spoke CRs) | Aggregated via mirror CRs |
| Approval | Hub UI → hub AgenticRun | Hub UI → mirror CR → hub operator writes to spoke |
| Hub compute scaling | Linear with spoke count | Constant |
| Best for | ROSA, managed services, edge | Self-managed, resource-rich |

## CRDs

### New CRDs (hub.openshift.io/v1alpha1)

1. **HubConfig** — cluster-scoped singleton. Configure the optional MCE label selector; there is no `clusterRegistryMode` field. SpokeCluster is discovery-owned and has no `credentialSource` choice.
2. **SpokeCluster** — cluster-scoped, one per spoke. Manages spoke identity, credentials, connectivity, and status. See `lightspeed-hub/.ai/spec/what/spoke-lifecycle.md`.

### Modified CRDs (agentic.openshift.io/v1alpha1)

3. **AgenticRun** — new optional field `spec.targetCluster` referencing a SpokeCluster by name. When set, the agentic-operator creates an ephemeral SA on the spoke and mounts a spoke kubeconfig into the sandbox. When empty, behaves as today (local cluster).

### Planned CRDs [PLANNED]

4. **MirrorAgenticRun** (hub.openshift.io/v1alpha1) — spoke-local mode only. Lightweight copy of a spoke-side AgenticRun synced to hub for console access and approval routing.

## End-to-End Flow — Hub-Managed Mode

### Standalone Adapter Path (alerts-adapter)

1. A single alerts-adapter instance on the hub watches `SpokeCluster` CRs and polls each spoke's AlertManager via a dedicated per-spoke kubeconfig Secret (`spoke-alert-kubeconfig-{spoke-name}`), separate from the standing kubeconfig. See [alerts-adapter-multicluster.md](alerts-adapter-multicluster.md) for details.
2. Adapter creates AgenticRun CR on hub with `spec.targetCluster` set to the SpokeCluster name.
3. Hub's agentic-operator detects the new AgenticRun. Reads the standing kubeconfig Secret by naming convention: `spoke-kubeconfig-{targetCluster}`. Builds a `rest.Config` from it (transparently routes through MCE proxy if `proxy-url` is present).
4. **Analysis phase**: Agentic-operator creates a per-step SA (`ls-anl-{run-UID}`) on the spoke via remote kube-api using the standing kubeconfig. Creates dedicated reader ClusterRoleBindings for the SA, copying RoleRefs from the spoke's baseline source bindings without modifying them. Currently the source list is hardcoded to two bindings; [PLANNED: OLS-4632] discover eligible bindings to the spoke seed SA as specified in `multicluster-agent-rbac.md`. Calls TokenRequest API on the spoke for a 24h token. Creates a sandbox kubeconfig Secret on the hub (`ls-sandbox-kubeconfig-{run-name}-analysis`) with spoke API server + ephemeral token + proxy-url (if present). Mounts into sandbox pod.
5. **Approval gate**: User approves in hub console.
6. **Execution phase**: Agentic-operator creates a per-step SA (`ls-exe-{run-UID}`) on the spoke. Adds reader access (same as analysis). Additionally creates namespace-scoped Roles + RoleBindings and, when requested, a run-specific ClusterRole + ClusterRoleBinding on the spoke based on the approved option's RBAC requirements. Gets 24h token. Creates execution sandbox kubeconfig Secret. Mounts into sandbox pod.
7. **Verification phase**: Creates per-step SA (`ls-ver-{run-UID}`) with reader access only (same as analysis), with exceptional default cluster roles. Gets token, creates kubeconfig, mounts into sandbox.
8. Standard agentic lifecycle for each phase (see `agentic-runs.md`). All sandbox operations target the spoke via remote kube-api through the mounted kubeconfig.
9. On terminal phase (completed, failed, escalated): agentic-operator deletes all per-step SAs and their RoleBindings on the spoke. Deletes dedicated per-step reader ClusterRoleBindings without modifying the baseline source bindings. Deletes sandbox kubeconfig Secrets on the hub (auto-GC via owner reference to AgenticRun). Deletes sandbox pods.
10. Token TTL (24h) is the safety net if cleanup fails.

### Embedded Adapter Path [PLANNED]

1. Hub operator installs AgenticRun CRD on spoke during registration.
2. Existing spoke-side operator (CVO, ACS, CMO) detects a domain-specific event.
3. Operator creates an AgenticRun CR locally on the spoke using standard Kubernetes API. No hub awareness needed — just import the CRD types and call `Create()`.
4. Hub's agentic-operator watches AgenticRun CRs on the spoke via a dedicated watcher (Kubernetes informer on the remote cluster). Detects the new CR.
5. From here, same as standalone path steps 3–9.

## Identity Model

### Standing Kubeconfig

The hub operator creates a normalized kubeconfig Secret per spoke during registration: `spoke-kubeconfig-{spoke-name}`. This is the integration contract between the hub operator and the agentic-operator. Standalone adapters (e.g., alerts-adapter) use their own per-spoke credential Secrets — see [alerts-adapter-multicluster.md](alerts-adapter-multicluster.md).

For MCE-discovered spokes the standing kubeconfig contains the spoke API server, MCE proxy URL and hub credentials authorized for cluster-proxy. There is no administrator-supplied kubeconfig registration path.

The `proxy-url` field in the kubeconfig is handled transparently by Go's HTTP transport. Consumers call `clientcmd.RESTConfigFromKubeConfig()` and get a `rest.Config` that routes through the MCE proxy automatically — no MCE-specific code in the agentic-operator or adapters.

The standing identity is separate from the baseline seed SA. It needs authority to provision and clean up spoke resources, request SA tokens, and materialize approved execution Roles/RoleBindings and ClusterRoles/ClusterRoleBindings. [PLANNED: OLS-4632] It also needs to list/get source ClusterRoleBindings and read referenced ClusterRoles, with sufficient grant authority under Kubernetes bind/escalation prevention. This feature does not automatically widen that identity.

### Spoke-Side Reader RBAC (provisioned at registration)

During spoke registration, the hub operator creates:
- `openshift-lightspeed-managed` namespace on the spoke (separate from `openshift-lightspeed` to avoid collisions with a spoke-local OLS installation)
- `lightspeed-agent` SA in `openshift-lightspeed-managed` on the spoke
- `cluster-reader` and `cluster-monitoring-view` ClusterRoleBindings referencing `openshift-lightspeed-managed/lightspeed-agent`

These source bindings establish the reader baseline; no sandbox runs as the seed SA. The current remote path reads a hardcoded list of source bindings and creates dedicated per-step bindings copying their RoleRefs, without modifying sources. [PLANNED: OLS-4632] The hub instead reconciles bindings for the configured effective roles, and the agentic-operator discovers eligible source bindings through the exact spoke seed SA. See [the baseline RBAC contract](multicluster-agent-rbac.md). The separate namespace avoids collisions with a standalone spoke installation.

### Per-Step SAs (per-AgenticRun)

Created by the agentic-operator for each step of an AgenticRun targeting a spoke. Same naming convention and RBAC pattern as single-cluster mode, but SAs are created on the spoke via remote kube-api using the standing kubeconfig.

| Step | SA name | Access |
|---|---|---|
| Analysis | `ls-anl-{run-UID}` | Cluster-wide read (via reader ClusterRoleBindings), with exceptional default cluster roles |
| Execution | `ls-exe-{run-UID}` | Cluster-wide read + namespace-scoped write (from approved option RBAC), with exceptional default cluster roles |
| Verification | `ls-ver-{run-UID}` | Cluster-wide read (via reader ClusterRoleBindings), with exceptional default cluster roles |
| Escalation | `ls-esc-{run-UID}` | Cluster-wide read (via reader ClusterRoleBindings), with exceptional default cluster roles |

For each step, the agentic-operator:
1. Creates the per-step SA on the spoke (via standing kubeconfig)
2. Creates dedicated per-step reader ClusterRoleBindings copying the baseline source RoleRefs; [PLANNED: OLS-4632] sources are discovered and validated per spoke, not selected from the hardcoded list
3. For execution only: materializes the approved option's namespace-scoped Roles + RoleBindings and any requested cluster-scoped ClusterRole + ClusterRoleBinding
4. Calls TokenRequest API on the spoke → 24h bound token
5. Creates a sandbox kubeconfig Secret on the hub with spoke API server + proxy-url (if present) + ephemeral token
6. Mounts the sandbox kubeconfig into the sandbox pod as `KUBECONFIG`

### Sandbox Kubeconfig Secret

Per-step kubeconfig Secret created on the hub for mounting into sandbox pods:
- Name: `ls-sandbox-kubeconfig-{run-name}-{step}`
- Contains: spoke API server URL + proxy-url (copied from standing kubeconfig if present) + per-step SA token
- Owner reference to AgenticRun CR (auto-GC)
- The sandbox uses the mounted `KUBECONFIG` for spoke access. The current remote path separately uses the hub pod's ServiceAccount token for hub-side Result CR access; the spoke and hub identities are distinct

The proxy-url copy is mechanical — no conditional logic:
```go
sandboxCluster.ProxyURL = standingCluster.ProxyURL  // empty string if not MCE
```

### Cross-Cluster Cleanup

Owner references do not work across clusters. Cleanup is explicit:

1. **Labels**: All spoke-side resources labeled with `hub.openshift.io/spoke-cluster` and `hub.openshift.io/agentic-run`. On these spoke-side resources, `hub.openshift.io/spoke-cluster` holds the run's `spec.targetCluster` (SpokeCluster name, truncated to 63 characters). On hub AgenticRuns created by the alerts-adapter, the same key holds the adapter target identity (`spoke-<name>` or `local`), not the bare name; see [alerts-adapter-multicluster.md](alerts-adapter-multicluster.md) rules 19–20.
2. **Finalizer**: Finalizer on AgenticRun CR. Controller removes spoke-side resources (per-step SAs, Roles, RoleBindings) and deletes dedicated per-step reader ClusterRoleBindings before releasing the finalizer. [PLANNED: OLS-4632] Reader binding cleanup uses actual run/step ownership rather than the current source list.
3. **Token TTL**: 24h token expiry as safety net. Periodic reconciliation sweeps stale SAs.
4. **Hub-side cleanup**: Sandbox kubeconfig Secrets are auto-GC'd via owner reference to AgenticRun.

## Console Integration

The hub console is the single control plane for all modes. Console plugins can only read resources from the cluster they run on (the hub).

- **Hub-managed mode (MVP)**: AgenticRun CRs from standalone adapters live on the hub — console reads them directly. [PLANNED] AgenticRun CRs from embedded adapters live on the spoke — hub operator's spoke watcher caches status for the console.
- **Spoke-local mode [PLANNED]**: Console reads MirrorAgenticRun CRs on the hub. Approval actions on mirror CRs are propagated by the hub operator to the spoke.

## Connectivity

MVP uses direct kube-api connectivity. The admin ensures network path between hub and spoke (VPN, peering, same-VPC).

[PLANNED] Reverse tunnel via apiserver-network-proxy (ANP) for firewalled spokes. MCE cluster-proxy connectivity abstraction. Connection Factory pattern returning `rest.Config` with the right transport.

## Security Invariants

1. In hub-managed mode, LLM provider credentials never leave the hub.
2. Baseline access is read-only, with exceptional default cluster roles. Additional execution permissions come from the approved option's RBAC: namespace-scoped grants apply only in the declared namespaces, while explicitly approved cluster-scoped rules can grant cluster-wide access. [PLANNED: OLS-4632, OLS-4685] Configured baseline roles and discovered source roles follow the reader restrictions and exact-name exceptions in [multicluster-agent-rbac.md](multicluster-agent-rbac.md). Exempt-role permissions apply to every remote phase independently of execution approval.
3. Standing identity credentials (spoke kubeconfigs) are stored as K8s Secrets on the hub, encrypted at rest.
4. Hub namespace RBAC restricts which users/SAs can read spoke credential Secrets.
5. Credential Secrets are labeled for audit (`hub.openshift.io/credential-type: spoke-kubeconfig`).

## What Does NOT Change

- OLSConfig activation API and LLM provider configuration (planned multicluster activation uses HubConfig, not a new OLSConfig property)
- MCP server definitions and tool filtering
- Sandbox runtime (lightspeed-agentic-sandbox)
- Agent and LLMProvider CRDs
- ApprovalPolicy enforcement
- Single-cluster deployment mode (continues to work with no hub)

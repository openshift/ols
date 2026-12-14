# 0054: Reconcile Agentic Runs Only in the Operator Install Namespace

**Status:** Proposed
**Applies to:** lightspeed-agentic-operator, lightspeed-operator (release notes), lightspeed-agentic-console (no code change)
**Tracking:** CVE-2026-133354 (OLMv0 role aggregation); [OLS-5136](https://redhat.atlassian.net/browse/OLS-5136)

## Context

The `lightspeed-operator` bundle lists all agentic CRDs under `customresourcedefinitions.owned` in its ClusterServiceVersion. OLMv0 generates `<crd>-<version>-admin|edit|view` ClusterRoles for owned CRDs. It labels them so that Kubernetes aggregates them into the built-in `admin`, `edit`, and `view` ClusterRoles (CVE-2026-133354). As a result, a user with a namespace `admin` or `edit` RoleBinding can create `AgenticRun`, `AgenticRunApproval`, and the four Result CRDs in that namespace. This was verified on a live OCP 5.0.4 cluster running `lightspeed-operator.v2.0.2`.

The agentic operator watched and reconciled AgenticRuns in all namespaces and did not check the run namespace. A run's creator controls `spec.request` and `spec.tools`: `requiredSecrets` mounts Secrets from the operator namespace, `skills[].image` selects the skills image, and `mcpServers[].url` selects arbitrary endpoints. Sandboxes run in the operator namespace with cluster-reader access. Execution RBAC is derived from analysis output. The operator SA has unrestricted `bind` on ClusterRoles and `create` on ClusterRoleBindings, so approved execution can receive permissions up to cluster-admin. The only remaining gate was human approval.

The global suspension controller also listed AgenticRuns cluster-wide with an uncached reader. It wrote stop markers to every non-terminal run and counted them in its activation and `SafeToResume` evidence. Runs that the operator never reconciles could therefore keep suspension unresolved or delay resumption.

`OLSConfig` (chat) is cluster-scoped. A namespace RoleBinding cannot grant access to it, so chat is not exposed to namespace tenants.

## Decision

The agentic operator reconciles only AgenticRuns in its install namespace (the OLM `OwnNamespace` namespace, obtained at runtime).

1. The controller-runtime cache is limited per object type (`ByObject`) to the install namespace for `AgenticRun`, `AgenticRunApproval`, and the four Result CRDs. Cluster-wide reads that RBAC and suspension cleanup need are unchanged.
2. Uncached run lists (suspension inventory, pod-event lookup) are limited to the install namespace.
3. Runs in other namespaces stay inert. They get no finalizer, status, approval, sandbox, Secret mounts, RBAC, Result CR, or stop marker, and they do not count for suspension.
4. Creation in other namespaces is not rejected. The console continues to list runs from all namespaces, so administrators can see unintended creations.
5. The operator does not migrate runs processed by earlier versions. Release notes document manual cleanup.

Normative rules: `what/agentic-security.md` § Run Namespace Scope, `what/agentic-run-termination.md` rule 21a, and `what/agentic-runs.md` Phase 1.

## Alternatives Considered

- **ValidatingAdmissionPolicy that rejects creation outside the install namespace, plus a reconciler check** — deferred. It needs runtime creation by `lightspeed-operator`, because OLMv0 bundles cannot ship ValidatingAdmissionPolicy objects. It also needs a parameterized namespace and extra CSV permissions. It hides unintended creations from administrators. It is kept as possible future defense in depth.
- **Restrict the console to the install namespace** — rejected. Showing runs from all namespaces lets administrators see unintended creations. The console's non-authoritative display of approvals and results from other namespaces is accepted and documented.
- **Global `DefaultNamespaces` cache scope** — rejected. Suspension and RBAC cleanup list run-labelled Roles and RoleBindings across target namespaces. A global namespace limit would break those reads.
- **Automatic startup migration of existing foreign runs** — rejected for now. Few such runs are expected, and manual cleanup is simpler. It can be added later if needed.
- **Move to OLMv1 or stop listing the CRDs as owned** — out of scope for this change. It addresses aggregation for all CRDs, including cluster-scoped ones, but changes packaging and install. The customer-side mitigation remains to disable OLMv0 aggregation.

## Consequences

- A namespace tenant can no longer trigger sandboxes, Secret mounts, or execution RBAC through AgenticRuns.
- Tenant-created runs in other namespaces stay without status and are never processed. The console shows them, together with any tenant-authored approval and Result objects, which are not authoritative.
- Suspension and resumption cannot be affected by runs outside the install namespace.
- Users with cluster-wide `admin` or `edit` bindings keep write access to the cluster-scoped agentic CRDs and `OLSConfig` until OLMv0 aggregation is disabled. `admin`/`edit` RoleBindings in the install namespace keep approval rights, which that namespace already implies.
- Runs processed in other namespaces by earlier versions can keep finalizers until they are cleaned up manually.

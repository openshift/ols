# 0055: CI Change Tiering and the Konflux/Prow Ownership Boundary

**Status:** Accepted for planned implementation
**Applies to:** lightspeed-service, lightspeed-operator, lightspeed-agentic-operator, lightspeed-agentic-sandbox, lightspeed-otel-collector, openshift/release
**Tracking:** OLS-4853

## Context

Every OLS pull request is tested by two systems. Konflux builds the hermetic release artifact, runs supply-chain checks, and provisions clusters for IntegrationTestScenario pipelines. Prow builds images again through ci-operator and runs its own unit, integration, scan, and cluster end-to-end jobs. For `lightspeed-service` the overlap is exact: Konflux and Prow both provision a cluster at OpenShift 4.22 and invoke `tests/scripts/test-e2e-cluster.sh` against the same commit.

Konflux also provisions clusters for push snapshots, not only pull requests, and most build PipelineRuns have no path predicate at all — `lightspeed-service` rebuilds and rescans for a documentation-only change. Dependency-bump pull requests, which change what is installed but not first-party source, receive the same cluster-provisioning treatment as a feature change.

Konflux offers four gating levers and only one can see file paths. `spec.contexts` selects on event type and component, and its entries combine disjunctively. The `test.appstudio.openshift.io/optional` label controls whether a result blocks, not whether it runs. A snapshot can be labelled to force a scenario, but that requires tenant-namespace access. Only Tekton `when` expressions inside the pipeline can act on the contents of a diff.

## Decision

Draw the boundary at the cluster: Konflux owns the built artifact and everything needing a provisioned cluster; Prow owns container-only checks and everything needing managed secrets or a version matrix. Retire from Prow the two `images` presubmits and the service `e2e-ols-cluster` presubmit, which now duplicate Konflux work that already exists at the same version. Retain the `images:` stanzas, the `ols` namespace promotion, and `ci-index-lightspeed-bundle-test`, because the operator imports the promoted service image into its bundle.

Classify every pull request into three tiers — documentation-only, build-only, full — and implement both the tier gate and a push-exclusion gate in a single Tekton task, `ci-scope-detector`, run first in every cluster-provisioning pipeline. Classify build-only purely from the diff: if every changed file matches a narrow per-repository build-inputs allowlist, skip cluster provisioning. Fail classification toward the full tier on any error.

Express push exclusion as event type `notin ["push"]` rather than `in ["pull_request"]`, and implement it in-pipeline rather than through `spec.contexts`.

Leave every IntegrationTestScenario optional. This change alters what runs, not what blocks.

The normative rules, allowlists, ownership, and tests are in `../what/ci-test-tiering.md`.

## Alternatives Considered

### Gate event type through `spec.contexts` instead of in-pipeline

Rejected. Scenarios already use `component_<name>` to distinguish bundle installs from direct installs, and contexts combine disjunctively. Adding `pull_request` to such a scenario makes it run for that component **or** for any pull request, widening the trigger. A `component_<name>` context already implies both event types and cannot be narrowed.

### Classify build-only from a commit trailer emitted by tooling

Rejected. A trailer such as `CI-Scope: build-only` would make the reduced tier a deliberate opt-in and would be visible in review. But the bump workflows that would emit it are personal tooling rather than a repository-hosted skill, so no repository can depend on the trailer appearing, and a trailer anyone may type by hand adds ceremony without adding a guarantee. The path allowlist alone is author-independent and works for hand-edited and automated bumps equally.

### Classify build-only from bot authorship

Rejected for the same reason, and because it would exclude the bump workflow actually in use, which commits under a human identity.

### Provide a label or comment override for misclassification

Rejected. An override requires the detector to make authenticated GitHub calls from inside Tekton, which is the cost the diff-only design avoids. Keeping allowlists narrow — no Containerfile, no Makefile, no first-party source — makes misclassification rare enough that editing the pull request is an acceptable remedy.

### Host one shared `ci-scope-detector` resolved by all repositories

Rejected. A single copy would prevent drift, but it would make four repositories across two product lines depend on a fifth for their CI, and an edit would change every repository's behaviour at once. Per-repository copies are constrained to be byte-identical except for the `allowlist` default, which makes drift detectable by diffing.

### Retire Prow's remaining cluster end-to-end jobs now

Deferred. The operator's Konflux scenarios cover OpenShift 4.16 through 4.20 while its Prow presubmit covers 4.21, so retiring that job would remove coverage rather than relocate it. It is retired once an IntegrationTestScenario covers the same version. The service has no such gap and is retired by this change.

### Promote scenarios to blocking merge checks

Deferred. Making advisory scenarios blocking changes the merge gate for every contributor and should follow evidence about their flake rate, not accompany a change to what runs.

## Consequences

- A dependency-bump pull request builds and scans its artifact without provisioning a cluster, in all five repositories.
- Push snapshots stop provisioning clusters; they continue to build and scan.
- Two always-run image builds and one cluster end-to-end job disappear from every relevant Prow pull request.
- The merge gate is unchanged: Konflux scenarios remain advisory and the surviving Prow jobs keep their current blocking status.
- Five copies of one Tekton task must be kept identical; the constraint is enforced by review and by diffing, not by tooling.
- A base-image or Makefile change is deliberately excluded from the reduced tier and still provisions a cluster.
- Allowlists become specification-governed: widening one is a spec change, not a repository-local edit.

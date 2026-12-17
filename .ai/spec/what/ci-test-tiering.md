# CI Test Tiering and Konflux/Prow Ownership [PLANNED: OLS-4853]

Cross-repository contract for which CI system runs which tests, and how much testing a pull request receives based on what it changes. OLS runs two CI systems against every pull request: Konflux (Tekton, via Pipelines as Code) builds the release artifact and runs cluster end-to-end tests; Prow (`openshift/release`, via ci-operator) runs container checks and the secret-bearing job matrix. Several checks currently run in both. This document defines the ownership boundary, the per-pull-request change tiers, and the mechanism that applies them. See [decision 0055](../decisions/0055-ci-change-tiering.md).

Applies to the five repositories whose IntegrationTestScenarios are version-controlled: `lightspeed-service`, `lightspeed-operator`, `lightspeed-agentic-operator`, `lightspeed-agentic-sandbox`, `lightspeed-otel-collector`.

The tiers named here — `docs-only`, `build-only`, `full` — classify a **change**, and are distinct from the T1/T2 **job** tiers in `multicluster-testing.md`, which classify Prow jobs as path-scoped presubmit or periodic. The two taxonomies are independent and neither constrains the other.

## Behavioral Rules

### Ownership boundary

1. Konflux owns the released artifact and every test that requires a provisioned cluster: the hermetic multi-architecture build, the supply-chain checks (`sast-snyk-check`, `sast-shell-check`, `sast-unicode-check`, `clamav-scan`), Enterprise Contract, and all IntegrationTestScenario end-to-end, upgrade, and integration pipelines.
2. Prow owns every check that runs in a container without a cluster — unit tests, lint and `verify`, code generation, and the container-only `integration` job — and every job that requires managed secrets or an OpenShift version matrix, including LightSpeed evaluation (`ols-lseval-presubmit`), FIPS image scans, TLS scans, the `security` workflow, and all periodics. These have no Konflux equivalent and MUST NOT be migrated by this change.
3. The same check MUST NOT run in both systems against the same commit. Two checks that inspect different properties are not the same check: Prow's FIPS and TLS scans examine the built image for cryptographic compliance, while Konflux's `clamav-scan` and `sast-*` tasks examine it for malware and source defects, so both are retained under rule 2. Where this rule and an existing job genuinely conflict, the job is retired from Prow, not from Konflux, because Konflux results carry release provenance.

### Pull-request-only cluster tests

4. Every IntegrationTestScenario pipeline that provisions a cluster MUST skip provisioning when the snapshot's event type is `push`. Push snapshots build and scan the artifact; they do not consume cluster capacity.
5. The guard MUST be expressed as the event type being `notin ["push"]`, and MUST NOT be expressed as the event type being `in ["pull_request"]`. Comment-triggered reruns carry neither `push` nor `pull_request` as their event type, and an `in` form silently blocks every `/retest`.
6. Event-type gating MUST be implemented inside the pipeline and MUST NOT be implemented by adding a `pull_request` entry to a scenario's `spec.contexts`. Contexts combine disjunctively: a scenario already scoped to `component_<name>` that also lists `pull_request` runs for that component **or** for any pull request, which widens its trigger rather than narrowing it.

### Change tiers

7. Every pull request resolves to exactly one of three tiers, evaluated independently in each repository against that repository's own diff.
8. **`docs-only`.** No build and no tests. Enforced by a `pathChanged()` CEL expression on the build PipelineRun's `pipelinesascode.tekton.dev/on-cel-expression` annotation. Repositories whose build PipelineRuns have no path predicate MUST gain one. The predicate MUST suppress the build only when every changed file is documentation or repository metadata — `docs/**`, `*.md`, `.github/**`, `OWNERS`, `LICENSE`, `.gitignore`, `.dockerignore` — mirroring the `skip_if_only_changed` sets already used by the corresponding Prow jobs so the two systems agree on what a documentation-only change is.
9. **`build-only`.** The hermetic build, the supply-chain checks, and Enterprise Contract run. Every IntegrationTestScenario for the repository skips cluster provisioning and the tests that depend on it. A pull request is `build-only` when every changed file matches that repository's build-inputs allowlist (rule 14).
10. **`full`.** Build, supply-chain checks, Enterprise Contract, and all matching IntegrationTestScenarios run as today. `full` is the default.
11. Tier classification MUST fail toward `full`. Any error — an unparseable snapshot, a failed clone, an unreachable target branch — resolves to `full` and the cluster tests run. Classification MUST NOT fail toward skipping.
12. There is no author-facing override. A pull request that needs the full suite but classifies as `build-only` is corrected by changing its content, not by a label, comment, or commit trailer. Allowlists are therefore kept narrow enough that this situation is rare.
13. Tier selection MUST NOT depend on the pull request author, on bot identity, or on any signal produced by tooling outside these repositories. The diff is the only input.

### Build-inputs allowlists

14. Each repository defines a build-inputs allowlist: files that change the built artifact's dependencies without changing first-party source. A diff confined to these files is `build-only`.

| Repository | Allowlist |
| --- | --- |
| `lightspeed-service` | `.konflux/requirements*.txt`, `.konflux/rpms.in.yaml`, `uv.lock`, `pyproject.toml` |
| `lightspeed-agentic-sandbox` | `.konflux/requirements*.txt`, `.konflux/rpms.in.yaml`, `uv.lock`, `pyproject.toml` |
| `lightspeed-operator` | `go.mod`, `go.sum`, `vendor/**` |
| `lightspeed-agentic-operator` | `go.mod`, `go.sum`, `vendor/**` |
| `lightspeed-otel-collector` | `builder-config.yaml`, `**/go.mod`, `**/go.sum` |

15. An allowlist MUST NOT include a Containerfile, Dockerfile, Makefile, any first-party source path, or any file that pins a base image — including `.konflux/build.args`, which sets `BUILDER_BASE_IMAGE` and `RUNTIME_BASE_IMAGE`. A base-image bump replaces the runtime beneath the application and receives `full`, even though it is a version bump.
16. Adding a path to an allowlist is a change to this specification, not a repository-local decision.

### The scope detector

17. Each repository in scope carries a Tekton task named `ci-scope-detector` at `.tekton/integration-tests/tasks/ci-scope-detector.yaml`. Every cluster-provisioning pipeline in that repository runs it as its first task.
18. The task accepts `SNAPSHOT` (the JSON already passed to every scenario), `target-branch` (default `main`), and `allowlist` (newline-separated path patterns, defaulted per repository from rule 14).
19. The task emits three results: `tier` (`docs-only`, `build-only`, or `full`), `run-cluster-tests` (`true` or `false`), and `reason` (free text).
20. The task resolves the component's source URL and revision from `SNAPSHOT`, clones at that revision, fetches `target-branch`, and lists the files changed since the merge base. It performs no authenticated API calls and requires no token.
21. Cluster provisioning carries a single `when` expression keyed on `run-cluster-tests`. Dependent tasks skip transitively. `finally` tasks MUST tolerate a run in which no cluster was provisioned.
22. A scenario whose cluster tests were skipped reports Success. The computed tier and the reason are written to the detector's task log. No pull request comment is posted and no additional check appears.
23. Copies of `ci-scope-detector` MUST be byte-identical across repositories except for the default value of the `allowlist` parameter. Any other divergence is a defect, detectable by diffing the files.
24. Pipelines resolve their own repository's copy of the task at `main`.

### Prow retirements

25. `pull-ci-openshift-lightspeed-service-main-images` and `pull-ci-openshift-lightspeed-operator-main-images` are retired. Both are redundant: Konflux builds a hermetic multi-architecture image on every pull request, and the surviving `fips-image-scan-*` jobs declare `SCAN_IMAGE` dependencies that cause ci-operator to build the images they need.
26. `pull-ci-openshift-lightspeed-service-main-e2e-ols-cluster` is retired. The Konflux scenario `lightspeed-service-e2e-tests` provisions a cluster at the same OpenShift version (4.22) and invokes the same harness (`tests/scripts/test-e2e-cluster.sh`) against the same commit.
27. The `images:` stanzas in both ci-operator configurations, the postsubmit promotion to the `ols` namespace, and `pull-ci-openshift-lightspeed-operator-main-ci-index-lightspeed-bundle-test` are retained. `openshift-lightspeed-operator-main.yaml` imports `lightspeed-service-api` from namespace `ols` as a base image and substitutes it into the operator bundle; removing the promotion chain breaks operator CI.
28. `pull-ci-openshift-lightspeed-operator-main-bundle-e2e-4-21` is retired once an IntegrationTestScenario provides operator bundle end-to-end coverage at the OpenShift version that job covers. Until then it is retained.
29. Konflux IntegrationTestScenarios keep `test.appstudio.openshift.io/optional: "true"`. This change does not alter which checks block a merge.

## Verification

- A pull request whose diff is confined to a repository's allowlist MUST build and scan the artifact and MUST NOT provision a cluster, in each of the five repositories.
- A pull request that touches one allowlist file and one first-party source file MUST provision a cluster.
- A push to `main` MUST build and scan and MUST NOT provision a cluster.
- A `/retest` comment on an open pull request MUST provision a cluster and run the scenario to completion, confirming that the `notin ["push"]` form does not block comment-triggered reruns.
- A malformed `SNAPSHOT` and an unreachable target branch MUST each resolve to `full` and provision a cluster.
- Diffing `ci-scope-detector.yaml` across the five repositories MUST show differences only in the `allowlist` parameter default.
- After the retirements, an operator pull request MUST still resolve `lightspeed-service-api` from the `ols` namespace and build its bundle, and `fips-image-scan-service` and `fips-image-scan-operator` MUST still obtain their scan images.

## Repository Ownership

| Repository | Responsibility |
| --- | --- |
| `lightspeed-service` | `ci-scope-detector` copy; `pathChanged()` predicate on its build PipelineRun, which currently has none; event-type and tier gating in `lightspeed-service-e2e-test-pipeline.yaml`. |
| `lightspeed-operator` | `ci-scope-detector` copy; gating in the operator end-to-end, upgrade, and service-integration pipelines; retains the shared `ols-e2e-task`, `ols-installer`, and log-export StepAction that other repositories resolve. |
| `lightspeed-agentic-operator` | `ci-scope-detector` copy; gating in the agentic operator and product end-to-end pipelines. |
| `lightspeed-agentic-sandbox` | `ci-scope-detector` copy; gating in the sandbox integration pipeline. |
| `lightspeed-otel-collector` | `ci-scope-detector` copy; gating in the collector end-to-end pipeline. |
| `openshift/release` | Retirement of the two `images` presubmits and the service `e2e-ols-cluster` presubmit; retention of the `images:` stanzas, the `ols` promotion, and `ci-index-lightspeed-bundle-test`. |

## Out of Scope

- `lightspeed-console` and `lightspeed-agentic-console`. Their end-to-end pipelines are version-controlled but their IntegrationTestScenarios exist only in the `crt-nshift-lightspeed-tenant` namespace, so gating them requires tenant edits rather than pull requests.
- Promoting any IntegrationTestScenario to a blocking merge check.
- Migrating LightSpeed evaluation, FIPS and TLS scans, the `security` workflow, or any periodic to Konflux.
- Provisioning model-provider credentials as Konflux tenant secrets.
- Baseline or post-change measurement of pipeline duration and cluster hours.

## Child Specs

- `lightspeed-service/.tekton/integration-tests/README.md` — service end-to-end scenario wiring, required secrets, and offline checks.

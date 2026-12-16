# Multicluster Testing

Cross-repo specification for the **multicluster test suite** — the tests that
validate hub-managed fleet operations across `lightspeed-hub`,
`lightspeed-agentic-operator`, `lightspeed-agentic-alerts-adapter`, and
`lightspeed-hub-ui`.

This suite is **separate** from each repo's existing `product-e2e`
(`lightspeed-agentic-operator/.ai/spec/what/product-e2e-testing.md`). It exists
because multicluster behavior spans repos and clusters, and most of its risk —
cross-cluster RBAC, remote kube-api, ephemeral SA lifecycle, cleanup,
spoke-failure tolerance — is not covered by any single-repo test.

Behavioral rules for the feature under test live in
[multicluster-ops.md](multicluster-ops.md),
[lightspeed-hub/.ai/spec/what/spoke-lifecycle.md](../../../lightspeed-hub/.ai/spec/what/spoke-lifecycle.md),
and
[lightspeed-hub/.ai/spec/what/fleet-coordination.md](../../../lightspeed-hub/.ai/spec/what/fleet-coordination.md).
This document specifies **how those rules are tested**, not the rules
themselves.

> **Status:** This document describes planned cross-repo test coverage, not an implementation inventory. Hub and remote-run code already exist; individual suites may have landed independently. OLS-4632 coverage below is planned and does not assert that the feature or its tests have been implemented.

## Early Access evidence [PLANNED: OLS-5023, OLS-4820]

Use real ACM with hub self-management disabled and the hub re-imported as `hub-self`. Require a passing spoke alert → hub AgenticRun → hub-hosted workflow targeting `hub-self` through discovered credentials. This is sufficient workflow evidence for EA, not proof of independent networking or failure isolation. The broader T1/T2 topologies below are not additional EA gates. Replace or retire Secret-mode fixtures; no test-only registration backend. See [ADR 0055](../decisions/0055-mce-only-registration.md).

## Installed lifecycle delivery split [PLANNED: OLS-4639, OLS-4788]

OLS-4639 verifies installed-bundle/hub-only behavior: one unified asset/image set, no CSV/idle hub Deployment, supported permission-only ServiceAccount packaging and sole OLM ownership, pinned CRD/RBAC sync, disconnected mirroring/overrides, staged inactivity, HubConfig startup recovery/readiness, image rollouts/self-healing, concurrent condition writers, deletion during startup/restart/upgrade, and final runtime removal with static permissions retained. Verify completed-version tri-state safety and independent AgenticOLSConfig opt-in; Unknown is not unsupported or implicit cleanup intent. A non-OpenShift kind fixture does not prove real ClusterVersion/OLM behavior.

OLS-4788 verifies real-spoke lifecycle: fleet/individual/discovery-removal gates against adapter/manual races; admitted workflows finishing remaining phases; named approval-wait blockers; explicit cancellation's confirmed teardown; credentials surviving credential-consuming cleanup; reachable-spoke deprovisioning and post-drain unreachable-spoke warnings; retryable hub-side failures; restart/stale-ack rejection; fresh re-enable/GitOps effects; unaffected spoke/local isolation. Test confirmed selector exclusion and inventory deletion separately from transient inventory failure; exercise rediscovery only after previous cleanup. MCE discovery/default-all/selector tests require actual supported MCE integration, not assumed support on main.

OLS-4660 integration fixtures round-trip the shared reviewed state and test admitted/new-run boundaries, identity/freshness, condition ownership, cleanup completion and restart-safe acknowledgement. Use the [HubConfig fleet contract](multicluster-ops.md#shared-interfaces-and-delivery-ownership-planned-ols-4659-ols-4660) for condition writers, acknowledgement and finalizer ordering. Validate the separate run/spoke evidence against S0–S4 delivery; do not invent per-run wire fields. Hub-only/fake-client tests do not replace remote drain/cleanup evidence. Prerequisite deletion (OLS-4782) is outside current-phase acceptance.

**OLS-4660 acceptance cases:**
- Race gate closure against manual and adapter submissions. Verify each run either starts as an admitted drain blocker or ends without starting; no uncounted execution. Include two Pending runs on opposite sides of admission and an admitted run awaiting approval.
- Verify the blocked run retains its target, reason and fresh-submission guidance after spoke deletion. Spoke status lists only actual blockers (including pending cleanup), not rejected runs. A terminal phase without completed cleanup does not release credentials.
- Fail an inventory read: verify waiting status on the run, inventory-unavailable status on the spoke, no execution or teardown. Recover the same eligible registration and allow admission; instead confirm removal or substitute a same-name/new-UID registration and require fresh submission.
- Restart controllers during drain and replay stale completion after same-name re-creation. Stale per-run evidence cannot release spoke credentials. An absent fleet record, a mismatched `uid` or `deletionTimestamp`, or `FleetShutdown=True` alone cannot authorize runtime removal. With a matching `status.shutdownCompletion` on the terminating HubConfig, verify OLS removes runtime before releasing `ols.openshift.io/hub-controller-cleanup`. Individual drain must not stop local or other-spoke work.

### HubConfig platform-state acceptance matrix (OLS-4659)

**Planned operator tests, not passing hub tests.** `lightspeed-operator` owns the platform decision and [OLS-4661](https://redhat.atlassian.net/browse/OLS-4661) owns every test below. OLS-4659 records the handoff; do not add a ClusterVersion gate to `lightspeed-hub`. OLS-4639 verifies the installed bundle separately. Use the **completed** OCP version: 5.0+ is supported for hub runtime, 4.x is unsupported for hub runtime (not for installing the APIs), and an unreadable ClusterVersion or no completed version is Unknown.

| HubConfig/cluster | Platform | Expected operator observation | Test owner |
|---|---|---|---|
| Absent | Supported | From an idle install, no hub runtime is created; staged registrations do not activate it. | OLS-4661 |
| Absent | Unsupported | No runtime is created; installation-owned CRDs and RBAC remain. | OLS-4661 |
| Absent | Unknown | Remain idle. Recovery of the version read alone still does not request activation. | OLS-4661 |
| Active | Supported | Persist OLS lifecycle protection before starting runtime. Report controller availability separately from hub-owned discovery readiness. | OLS-4661 |
| Active | Unsupported | Do not start normal runtime. If reporting the platform block, distinguish a known unsupported version from a lookup failure. | OLS-4661 |
| Active | Unknown | Do not start new runtime or tear down existing runtime. Preserve lifecycle protection; retry the platform check, then activate or resume normal reconciliation on the **same** object if supported. | OLS-4661 |
| Terminating | Supported | No new enrollment. For a protected shutdown, retain/recreate the controller until current fleet completion; remove runtime before releasing the OLS finalizer. | OLS-4661 |
| Terminating | Unsupported | Do not start normal runtime. A known unsupported version is not completion evidence: if already protected, do not bypass shutdown or release the finalizer without the contracted acknowledgement. | OLS-4661 |
| Terminating | Unknown | Deletion is explicit, but the failed lookup is not permission to tear down. With protection and no matching acknowledgement, retain shutdown runtime and the finalizer; retry without reenrolling. | OLS-4661 |

**Retry and teardown assertions:** Inject a transient ClusterVersion read failure after a supported reconcile, with a real runtime object and OLS finalizer in the fixture. For active and terminating objects assert **no runtime delete, no finalizer removal and no unsupported-version report** from Unknown. Restore a completed version without editing or recreating HubConfig and verify reconciliation resumes. For the terminating case keep the acknowledgement absent or stale through recovery, then supply a matching record: only that record on the terminating object permits runtime removal, followed by finalizer release. Unknown alone never requests shutdown. For an initially empty version history, also exercise first activation when a completed version becomes available.

**Independent workflow opt-in:** In the active/supported case, exercise absent, suspended, and unsuspended `AgenticOLSConfig`. Hub activation does not imply workflow opt-in; only the unsuspended opt-in satisfies the independent workflow gate. Conversely, workflow opt-in never overrides an absent/terminating HubConfig or unsupported/unknown platform for new fleet work.

## Design

Both tiers run against **real clusters** — cross-cluster RBAC, remote kube-api,
ephemeral SA lifecycle, cleanup, and spoke-failure tolerance all require a real
kubelet and a real second apiserver, which an in-process fake (envtest) cannot
provide. kind is cheap enough (~2–4 min setup/teardown for a hub + a couple of
spokes) to gate PRs, so there is no separate envtest tier — the single kind tier
covers the reconcile logic an envtest tier would have covered *and* the real
cross-cluster behavior on top.

The one axis that separates the tiers is the **LLM**: mock agent server vs. real
provider (the same split as agentic-operator `test-e2e` vs. `product-e2e`). The
key insight is that **most multicluster risk is LLM-independent** — cross-cluster
RBAC, remote kube-api, ephemeral SA creation/cleanup, and spoke-failure
tolerance are all exercised with the mock agent, at no LLM cost. Real LLM only
buys end-to-end behavioral fidelity, so it appears in the top tier alone.

## Tiers

| Tier | Spokes | LLM | Gate |
|---|---|---|---|
| **T1 — multicluster-e2e** | kind: 1 hub + N kind spokes | mock agent | per-PR when risk paths change, blocking when it runs |
| **T2 — multicluster-product-e2e** | self-managed hub + HyperShift hosted spokes | real provider | periodic |

## Coverage

### T1 — multicluster-e2e

Real cross-cluster coverage without LLM cost. One kind cluster is the hub;
N kind clusters are spokes, each with its own apiserver. The hub reaches spokes
over real remote kube-api. Owned primarily by `lightspeed-hub` and
`lightspeed-agentic-operator`.

**Reconcile / lifecycle:**

- **SpokeCluster reconcile**: registration drives `Connected` / `AdaptersReady`
  conditions; re-reconcile is idempotent (spoke-lifecycle rules 7, 8, 21).
- **Discovery validation (OLS-4637):** use MCE fixtures for eligible and ineligible ManagedClusters. Verify discovery ownership and current eligibility before credential reads; report manual name collisions without adopting the registration. No HubConfig means inactive.
- **Decommission best-effort after drain**: unreachable-spoke remote cleanup may complete with logs/Warning Events before CR deletion only after workflows and credential-consuming cleanup drain. Hub-side failures retry. Event retention/deleted status is not a permanent cleanup report.

**Real cross-cluster behavior:**

- **Real cross-cluster identity**: hub creates an ephemeral SA on a *separate*
  kind apiserver, obtains a 24h bound token via the TokenRequest API, and a
  sandbox pod on the hub targets the spoke using that token (multicluster-ops
  flow steps 4–6, Identity Model).
- **RBAC scoping**: distinguish cluster-wide baseline reads, with exceptional default cluster roles, from approved execution grants. With a restricted baseline, namespace-scoped execution writes succeed only in the namespaces declared by the approved option; cluster-scoped writes require explicitly approved cluster-scoped RBAC (security invariant 2). Exempt-role permissions are independently available in every phase; tests modifying default roles must use isolated clusters.
- **Configurable baseline [PLANNED: OLS-4632]**: cover fleet defaults, explicit empty/replacement lists, additive spoke roles, administrator-created seed bindings, and per-spoke isolation. Inspect a test custom resource with an added reader role; verify every phase receives baseline reads, with exceptional default cluster roles, and only execution receives generated approved grants. Test missing/unsafe non-exempt roles, discovery/authorization failures, no eligible roles, configuration changes without restart, concurrent runs, partial setup, and restart/configuration-independent cleanup without modifying source bindings. [PLANNED: OLS-4685] Verify the two exact-name exceptions, modified exempt roles, missing exempt roles, unsafe custom fleet defaults/copies/near-matches, and unchanged local validation. Detailed requirements: [multicluster-agent-rbac.md](multicluster-agent-rbac.md).
- **Full AgenticRun lifecycle with mock agent** against a real spoke reaches
  `Completed`.
- **Fleet visibility tolerates failure**: with one spoke's apiserver stopped,
  AgenticRuns targeting the other spokes still list and reconcile
  (fleet-coordination rule 6; spoke-lifecycle rule 15).
- **Cross-cluster cleanup**: finalizer removes spoke-side resources before
  release; resources carry `hub.openshift.io/spoke-cluster` and
  `hub.openshift.io/agentic-run` labels; the periodic stale-SA sweep runs
  (multicluster-ops "Cross-Cluster Cleanup").
- **alerts-adapter**: polls a spoke's mock AlertManager over remote kube-api and
  creates an AgenticRun with the correct `spec.targetCluster`
  (fleet-coordination rules 1, 9).

### T2 — multicluster-product-e2e

Full-fidelity fleet on real clusters with a real provider. Everything T1
asserts, plus:

- **Real troubleshooting run**: an AgenticRun against a real hosted spoke
  completes the full phase lifecycle (Pending → Analyzing → Proposed →
  Executing → Verifying → Completed) with a real provider. Reuses the
  agentic-operator phase-transition assertions from `product-e2e-testing.md`.
- **Multi-spoke fleet**: with 2+ hosted spokes, runs targeting different spokes
  complete independently.
- **Custom resource reads [PLANNED: OLS-4632]**: verify PerformanceProfile/Tuned inspection with administrator-installed eligible reader roles on an OpenShift-capable tier, and confirm the additions do not leak to another spoke.
- **Real ROSA-HCP identity path** end-to-end (hub on the management cluster,
  spokes as hosted clusters).
- **hub-ui** (T2; optionally T1 against a mock backend): the fleet dashboard
  renders spoke health with an unreachable spoke visually distinguished
  (fleet-dashboard rule 1; hub-ui system-overview rule 7); an approval action on
  a fleet AgenticRun drives it to execution (fleet-coordination rule 7).

### Out of Scope

Matching the existing product-e2e boundary:

- Sandbox output quality — `lightspeed-agentic-sandbox`'s responsibility via LLM
  judge.
- Behavioral correctness of proposed fixes.
- Spoke-local mode, embedded adapters, and MirrorAgenticRun CRs — all `[PLANNED]`
  in multicluster-ops. Future tiers, not covered here.

## Mechanics

Follows the agentic-operator convention: build-tag-gated Go tests, `make`
targets, one behavioral spec.

### Ownership

| Repo | T1 | T2 |
|---|---|---|
| `lightspeed-hub` | primary (SpokeCluster, broker, discovery, fleet, cross-cluster) | primary |
| `lightspeed-agentic-operator` | `targetCluster`, ephemeral SA, cleanup, sandbox wiring | yes (reuses phase-transition asserts) |
| `lightspeed-agentic-alerts-adapter` | remote poll → AgenticRun | — |
| `lightspeed-hub-ui` | optional (mock backend) | yes (Cypress against real hub) |

### Build Tags

New tags, distinct from the existing `e2e` / `product_e2e` tags:

```go
//go:build mc_e2e           // T1
//go:build mc_product_e2e   // T2
```

### Make Targets

Added to `lightspeed-hub` and `lightspeed-agentic-operator`; `lightspeed-hub-ui`
uses its JS test runner.

```bash
make mc-e2e            # T1: brings up kind hub + spokes, mock agent
make mc-product-e2e    # T2: expects hub + spoke kubeconfigs in env, real credentials
```

### Cluster Access Contract

Tests never provision clusters. CI hands them kubeconfigs; the test binary is
identical across T1 and T2 — only the source of the kubeconfigs differs.

- `MC_HUB_KUBECONFIG` — admin kubeconfig to the hub (management) cluster.
- `MC_SPOKE_KUBECONFIGS` — comma-separated paths to N spoke kubeconfigs. Test
  setup registers each as a SpokeCluster CR.
- T2 additionally consumes the existing `E2E_PROVIDER`, `E2E_MODEL`,
  `E2E_PROVIDER_KEY_PATH` variables.

For T1, `hack/mc-kind-up.sh` creates the kind topology and writes these
variables. For T2, CI populates them from the HyperShift steps (see below).

## CI Wiring

Each tier maps to a Prow job in `openshift/release`. The release-repo YAML
itself is authored when the code exists and lives in that repo; this section
records the target job shapes and the step-registry prior art to reuse.

### Gating Summary

| Tier | When it runs | Blocks merge? |
|---|---|---|
| T1 | per-PR, only when changed paths touch cross-cluster risk areas (`run_if_changed`) | yes, when it runs |
| T2 | periodic (nightly / weekly) | no (firewatch → Jira) |

> **Coverage gap, accepted:** a PR that touches no T1 risk path gets no
> multicluster CI at all. Reconcile-logic changes outside the risk paths rely on
> the periodic T2 tier as the safety net. This is the deliberate trade for
> dropping a separate always-on envtest tier — kept simple because the risk
> paths below cover the code that can actually break cross-cluster behavior.

### T1 — path-scoped presubmit

Single container/VM, no cloud profile. `make mc-e2e` brings up the kind hub +
N kind spokes via `hack/mc-kind-up.sh`, runs the `mc_e2e` suite with the mock
agent, and tears kind down. Prior art: `ocm/e2e/kind` workflow in
`openshift/release` (OCM is a hub / managed-cluster product using kind the same
way).

**T1 MUST run per-PR and block merge when a PR changes cross-cluster reconcile,
credential-broker, ephemeral-SA/cleanup, remote-client, or the `mc_e2e`
harness/tests. It MAY be skipped otherwise** (Prow `run_if_changed`). Risk
paths per repo:

- `lightspeed-hub`: credential broker, SpokeCluster controller, fleet
  coordination, cross-cluster / remote-client code, and the `mc_e2e` tests.
- `lightspeed-agentic-operator`: `targetCluster` reconcile, ephemeral-SA and
  cross-cluster-cleanup code, sandbox wiring, and the `mc_e2e` tests.
- `lightspeed-agentic-alerts-adapter`: remote-poll / AgenticRun-creation code.
- Always: any change to the `mc_e2e`-tagged tests or `hack/mc-kind-up.sh`.

The exact `run_if_changed` regex lives in `openshift/release`.

### T2 — periodic

Self-managed hub + HyperShift hosted spokes. Reuses existing HyperShift
step-registry chains:

```
pre:
  - <ipi-aws install>                    # provision the hub (management) cluster
  - ref:   hypershift-install            #   install HyperShift on it (self-managed webhooks)
  - chain: hypershift-aws-create-guests  #   create N hosted spokes (HYPERSHIFT_NODE_COUNT per guest)
  - <deploy hub stack on mgmt>           #   OLS step: install hub + agentic-operator, register SpokeClusters
test:
  - ref:   <ols-mc-product-e2e>          # make mc-product-e2e
                                         #   MC_HUB_KUBECONFIG + MC_SPOKE_KUBECONFIGS + E2E_PROVIDER*
post:
  - chain: hypershift-aws-destroy-guests
  - <destroy hub cluster>
```

The shared Test-Platform HyperShift management cluster
(`hypershift-hostedcluster-workflow`) is **not** suitable as the hub: installing
cluster-scoped SpokeCluster CRDs, webhooks, and the hub operator would mutate
infrastructure other jobs share. T2 therefore provisions its own management
cluster and installs HyperShift on it (`setup-root-management-cluster` /
`hypershift-install` prior art), so the hub is fully owned.

Provider credentials use the existing e2e credential mount. hub-ui T2 Cypress
runs as an additional test step against the deployed hub console. Failures use
the standard periodic firewatch reporting (as other OLS e2e jobs do) so
fleet-test failures raise Jira automatically.

## Constraints

- T1 requires a container/VM able to run nested kind clusters; no cloud
  credentials.
- T2 requires cloud credentials (hub provisioning + HyperShift) and real LLM
  provider credentials.
- The `mc_e2e` and `mc_product_e2e` test binaries MUST behave identically given
  the same `MC_HUB_KUBECONFIG` / `MC_SPOKE_KUBECONFIGS` — provisioning is the
  only difference between T1 and T2.
- Kubeconfig-registered SpokeCluster setup MUST be idempotent (re-running setup
  must converge).

## Future Work

- `[PLANNED]` Spoke-local mode tiers: MirrorAgenticRun sync and approval routing
  (multicluster-ops "Spoke-Local Mode").
- `[PLANNED]` Embedded adapter tiers: hub watches AgenticRun CRs created on the
  spoke (multicluster-ops "Embedded Adapter Path").
- `[PLANNED]` Fleet-wide alert deduplication tests (fleet-coordination rule 11).

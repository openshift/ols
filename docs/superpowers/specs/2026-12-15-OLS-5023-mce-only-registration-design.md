# OLS-5023: MCE-only spoke registration for Early Access

**Status:** Approved design; not a claim of implementation or release readiness.
**Decision:** [ADR 0055](../../../.ai/spec/decisions/0055-mce-only-registration.md).

## What a customer installs and configures

The unified OLS bundle supplies the hub APIs, static permissions and images, without an idle hub deployment. On a supported platform the OLS operator starts the hub operand on creation of the singleton `HubConfig/cluster`. Configuration unification is deferred: there is no OLSConfig activation switch. Keep the existing platform gate and separate AgenticOLSConfig workflow opt-in.

For the first public version, ACM supplies MCE inventory. Without a selector, discovery considers all eligible ManagedClusters now and in future; `spec.mce.selector.matchLabels` limits that set. Exclude the hub self-import and terminating clusters. Creating HubConfig without a selector therefore opts into the whole eligible fleet, not an empty initial selection.

Remove the Secret registration backend before EA: no `HubConfig.spec.clusterRegistryMode`, per-spoke `spec.credentialSource`, source-kubeconfig input, defaulting to a mode, or mode-switch logic. There is no published customer deployment to migrate. Do not retain a fallback or test-only backend. Generated standing, adapter and per-run credential Secrets remain: these are outputs for authorized workloads, not inventory inputs.

## Discovery, access and status

Only hub-discovered registrations are managed. The ownership label is not proof of credential eligibility: verify the registration corresponds to the same eligible ManagedCluster before obtaining credentials. Do not adopt a manual registration or read credentials for it. Surface a blocking name collision to administrators rather than only logging it. Use controller checks and bounded RBAC, not a registration webhook (OLS-4637).

Accept HubConfig even if required MCE APIs or services are not ready. Report the missing prerequisite and retry; discovery starts automatically when available. Distinguish a successful list with zero matches (healthy empty inventory) from a failed read (inventory unknown). An outage or permission error is never evidence that existing registrations should be removed.

## One removal policy

Confirmed selector exclusion, confirmed ManagedCluster removal, and explicit SpokeCluster deletion all close admission of new spoke work and polling **only for that spoke**. Keep the access and controllers required for admitted workflows, including approval waits, until their credential-consuming cleanup finishes. Do not cancel them automatically. Then deprovision OLS-owned spoke resources, report unreachable remote cleanup before finalizing, remove generated hub credentials and finish local decommissioning. Retry hub-side cleanup failures; never delete the ACM ManagedCluster as part of OLS cleanup.

Deleting SpokeCluster is not permanent exclusion. If eligibility persists or returns, rediscover only after prior cleanup finishes; stale cleanup must not affect a new registration. For durable exclusion, change the selector or the inventory labels. HubConfig deletion still drains the fleet and removes hub runtime as defined by [ADR 0046](../../../.ai/spec/decisions/0046-hubconfig-driven-multicluster-lifecycle.md).

## Acceptance and coordination

* **API and operator (OLS-4659, OLS-4430):** remove mode and credential-source choices from the generated CRDs, pinned bundle copies and examples. Show activation with and without a selector; demonstrate blocked → ready without recreating HubConfig.
* **Hub and consumers (OLS-4637, OLS-4660, OLS-4786):** update hub system-overview, spoke-lifecycle and fleet-coordination, plus operator/adapter drain specs. Replace mode-mismatch cases with discovery eligibility, collision and removal cases. Exercise loss of inventory, confirmed exclusion/deletion, unaffected spokes, restart and rediscovery after cleanup. OLS-4781's mode-switch work is obsolete, not a substitute for per-spoke drain.
* **Tests (OLS-4820, OLS-4788):** replace or retire Secret-registration fixtures. Fast tests can supply MCE inventory fixtures through the production discovery path. For the EA gate, use real ACM with hub self-management disabled and re-import that cluster as an ordinary ManagedCluster named `hub-self`. Through normal discovery, credentials and RBAC, verify a spoke alert causes the alerts adapter to create an AgenticRun on the hub and that its hub-hosted workflow targets `hub-self`. Do not count an interim manually installed hub as proof of bundle delivery (OLS-4639).
* The passing same-cluster scenario is sufficient multicluster workflow evidence for EA; an independent spoke is not a release gate. It does not validate cross-cluster networking or failure isolation. Do not confuse the release evidence requirement with making every Konflux run blocking.
* **Scope:** alerts only; no update adapter, dedicated console UI or OCP MCP integration required for EA. No migration tooling or replacement configuration API.

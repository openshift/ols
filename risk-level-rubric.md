# Risk Level Rubric

## Risk Levels

| Level | Customer Impact | Required Human Review | Automation |
|-------|----------------|------------------------|------------|
| Risk 0 | No customer-visible change | None — no human involvement at any step | Fully automated: the agent runs the change end to end and merges it, preapproved task types only |
| Risk 1 | Very little impact if change goes wrong | Zero humans required; a spot-check is optional | None |
| Risk 2 | Medium impact if change causes problems | One human required: the assigned engineer | None |
| Risk 3 | Major impact — risk of losing customers if a bug is introduced | The assigned engineer plus at least one more human | None |

## Preapproved Task Types (Risk 0)

A change qualifies for Risk 0 only if its type appears on this list.
The list is the team's decision, reviewed as it grows:

- Dependency version bump, no breaking API changes
- CVE fix where the version bump is the only change

**Appearing on this list is necessary, not sufficient.** A change that
touches auth, RBAC, credential handling, or cluster state is never Risk
0, whatever task type it nominally belongs to. Classify it on what it
touches, which sends it to Risk 3 at decision tree step 1. Bumping an
auth or credential-handling library is a Risk 3 change that happens to
be a version bump, not a Risk 0 bump that happens to touch auth.

Autonomous merge also stops and escalates to a human on CI failure,
when the executing agent is unsure, or when more than three autonomous
merges land in 24 hours.

## Classification Examples

| Change Type | Risk Level |
|-------------|------------|
| Dependency version bump | 0 |
| CVE fix, version bump only | 0 |
| Dependency or CVE bump of an auth, RBAC, or credential-handling library | 3 |
| Doc/comment updates, test-only changes | 1 |
| Localization/translation updates | 1 |
| Metadata-only changes (CSV version, labels) | 1 |
| Internal refactor with no API or behavior change | 2 |
| New component or adapter (non-critical path) | 2 |
| Pipeline or calculation logic changes | 2 |
| Telemetry addition — new emission logic, internal-only signals (e.g. metrics that do not ride the audit pipeline) | 2 |
| Telemetry addition — mechanical (extra attribute on an internal-only emission) | 1 |
| Telemetry that reaches the audit record (spans, span events, attribute changes on audited emissions) — audit logging is the customer's log, for them to audit | 3 |
| API contract changes (endpoints, schemas, CRDs — spec fields) | 3 |
| Additive CRD status/condition changes (no spec field changes) | 2 |
| Authentication/authorization/RBAC changes | 3 |
| Transport security and security-posture changes (TLS versions, ciphers, certificates) | 3 |
| User-facing UI flow changes | 3 |
| Data export schema or credential handling changes | 3 |
| Changes that mutate cluster state | 3 |

## Decision Tree

1. **Does the change touch an external contract?** (API endpoints, CRD spec fields, auth/RBAC, data export formats, credential handling)
   - Yes → **Risk 3**
   - Exception: additive CRD status/condition changes (no spec field changes) → **Risk 2** — status subresources are operator-managed, not user-facing input

2. **Does the change affect user-visible behavior?** (UI flows, new or changed user-facing error messages, cluster state mutations, transport security posture)
   - Yes → **Risk 3**

3. **Does the change alter internal logic?** (refactors, new non-critical-path components, pipeline/calculation changes)
   - Yes → **Risk 2**

4. **Is the change mechanical or cosmetic?** (dep bumps, doc/comment edits, test-only, metadata, localization)
   - Yes, and the task type is preapproved → **Risk 0**
   - Yes, otherwise → **Risk 1**
   - A mechanical change that touches auth, RBAC, credential handling, or cluster state already exited at step 1 as **Risk 3**. Being mechanical does not bring it back.

5. **When in doubt**, bias UP — a Risk 2 that should have been Risk 3 causes more damage than a Risk 3 that could have been Risk 2.

## Edge Cases

- **Unclear impact:** If the classification turns on a fact the ticket text cannot answer — does the data reach the customer? does this message or payload already exist? — search the related `.ai/spec/` specs by topic (not by a path the ticket cites) and read what bears on the question. Skip the spec pass when a rubric row matches the change unambiguously. If the specs do not answer it, bias UP and note the uncertainty in the assessment.
- **Cross-repo changes:** If the change spans multiple repos, treat each repo's portion independently but note the cross-repo dependency — this often pushes toward Risk 3.
- **CVE fixes:** Dep bumps for CVEs are Risk 0 if the bump is the only change and the dependency is not auth, RBAC, or credential-handling related — a CVE in an auth library is Risk 3 like any other auth change. If a code fix accompanies the bump, the change is no longer a preapproved task type: assess the code fix separately and classify it on its own.
- **Spikes / investigations:** Risk 1 — no production code changes result from the spike itself.
- **Feature flags:** Gating a code change behind a flag is Risk 2 (the flag mechanism itself). An optional, default-unset CRD spec field or API parameter is not a flag — it is still a contract change, Risk 3 at step 1. Removing a flag to expose a feature is Risk 3 (user-visible behavior change).
- **Cluster state:** A cluster state mutation is a persistent, cluster-visible change outside the component's own resources — RBAC, security policies, credentials, shared namespaces or resources. Routine reconciliation of a component's own managed objects (its Deployments, ServiceMonitors, config) is not a cluster state mutation.
- **Error messages:** Routing more failure paths into an existing, already-user-facing message is an internal logic change (step 3), not a user-visible behavior change. New, changed, or removed messages are step 2.
- **Telemetry and audit logging:** Audit logging is the customer's log, for the customer to audit. The observability signal and the audit compliance record derive from the same source spans, so any span or span-event addition — or attribute change — lands in the customer-readable audit record whenever audit is enabled. Classify those as data export: Risk 3 at step 1. Telemetry that stays internal (metrics that do not ride the audit pipeline) follows the table rows: new emission logic Risk 2, mechanical additions Risk 1.

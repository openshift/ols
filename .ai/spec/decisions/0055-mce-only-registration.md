# 0055: MCE-only spoke registration for Early Access

**Status:** Accepted design (OLS-5023); implementation required before EA.
**Amends:** [0028](0028-multicluster-architecture.md) and [0046](0046-hubconfig-driven-multicluster-lifecycle.md).

## Decision

Use ACM/MCE as the only inventory for multicluster OLS. Remove Secret registration and its API selectors before the first public release. Keep the separate HubConfig and optional discovery filter. Do not remove credential Secrets generated for discovered spokes.

## Rationale and consequences

The product has not shipped; there is no customer migration obligation. Keeping a deprecated backend or an MCE-only mode field would add unsupported configuration and duplicate tests. Missing MCE prerequisites block discovery, not HubConfig creation. An inventory outage is not evidence of removal. Confirmed ineligibility or removal drains the affected spoke before cleanup; deleting its OLS registration alone does not permanently exclude an eligible cluster.

The [approved design](../../../docs/superpowers/specs/2026-12-15-OLS-5023-mce-only-registration-design.md) specifies the API, status, drain policy, test replacement and EA acceptance boundary.

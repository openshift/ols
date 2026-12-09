# PQC TLS / ML-KEM Validation [PLANNED: OLS-4170]

OpenShift Lightspeed must validate that its inbound TLS endpoints use ML-KEM-capable TLS key exchange by default when the underlying platform/runtime supports it. This specification defines the product-wide OLS-4170 validation contract; endpoint implementation details remain in child repo specs.

## Scope

This spec covers inbound TLS endpoints served by OLS-managed operator and operand pods in the `openshift-lightspeed` namespace, plus operator endpoints installed by the OLM bundle. It does not cover outbound-only client connections except where an outbound client is needed to validate an inbound endpoint.

## Behavioral Rules

### Endpoint inventory

1. [PLANNED: OLS-4170] OLS targets ML-KEM validation support no later than the first OLS release after OCP 5.0 GA, subject to the runtime dependencies and FIPS limitation in this spec.
2. [PLANNED: OLS-4170] The OLS-4170 validation inventory MUST include every current inbound TLS endpoint exposed by OLS-managed components. The inventory is authoritative for validation planning, even when a Jira ticket or older design names a legacy port.
3. [PLANNED: OLS-4170] The Classic app-server endpoint (`lightspeed-service-api`, Python FastAPI/Uvicorn) MUST be validated on its HTTPS API surface, including `/v1/query`, `/v1/mcp-apps/*`, health endpoints, and metrics where exposed on the same TLS listener.
4. [PLANNED: OLS-4170] The lightspeed-operator manager process MUST be validated for all inbound TLS surfaces it serves, including its metrics endpoint and webhook server when the installed bundle enables one.
5. [PLANNED: OLS-4170] The namespace-level OLS scan MUST include the standalone OpenShift MCP server Service when it is deployed in `openshift-lightspeed`, because the scan target is namespace-scoped. Endpoint-specific ML-KEM validation for the OpenShift MCP server binary is owned by the OpenShift MCP team, not OLS. OLS evidence for this endpoint is limited to namespace scan coverage and deployed Service/port metadata.
6. [PLANNED: OLS-4170] The standalone RHOKP endpoint (`lightspeed-rhokp`) MUST be validated on its HTTPS Service endpoint when OKP is enabled.
7. [PLANNED: OLS-4170] PostgreSQL cache TLS MUST be validated on the operator-managed PostgreSQL Service endpoint.
8. [PLANNED: OLS-4170] The Classic console plugin and Agentic console plugin HTTPS Services MUST be validated when those operands are deployed.
9. [PLANNED: OLS-4170] The operator-managed agentic alerts adapter HTTPS investigation API MUST be included in the namespace-level scan when the opt-in adapter operand is deployed in `openshift-lightspeed`.
10. [PLANNED: OLS-4170] The OTel Collector inbound TLS endpoints MUST be validated for OTLP, admin, and metrics listeners that are exposed by the operator-managed Collector Service.
11. [PLANNED: OLS-4170] Outbound-only processes, including Dataverse exporters and provider-egress clients, are out of scope for the inbound ML-KEM endpoint scan. Their TLS behavior remains governed by their own egress TLS specs.

### Runtime dependency contract

12. [PLANNED: OLS-4170] OLS MUST NOT claim ML-KEM support for an endpoint solely because the endpoint uses service-ca certificates. ML-KEM support is a TLS key-exchange capability of the serving runtime and cryptographic library, not of the certificate issuer.
13. [PLANNED: OLS-4170] Python/Uvicorn endpoints derive ML-KEM support from the Python `ssl` module and the OpenSSL version supplied by the UBI base image. If the base image OpenSSL does not support ML-KEM, OLS MUST track that as a platform/base-image dependency rather than adding an application-level workaround.
14. [PLANNED: OLS-4170] Go endpoints derive ML-KEM support from the Go toolchain/runtime used to build the serving binary. OLS release validation MUST confirm the required Go version for native ML-KEM on TLS 1.3 before claiming support for Go-served endpoints; OLS-4170 currently tracks Go 1.27 as the validation target for Go-served endpoints.
15. [PLANNED: OLS-4170] Nginx/httpd/PostgreSQL/Collector endpoints derive ML-KEM support from the TLS library packaged in their shipped images. Validation MUST record the image/runtime dependency for each endpoint class.
16. [PLANNED: OLS-4170] TLS security profile handling remains unchanged. OLS continues to honor the configured OpenShift TLS profile and minimum TLS version. ML-KEM validation MUST verify behavior under the supported profile set without introducing a new CRD field or user-facing toggle.

### FIPS interaction

17. [PLANNED: OLS-4170] OLS MUST document that PQC ML-KEM and FIPS are mutually exclusive until the UBI/OpenSSL stack used by OLS supports both together, currently expected with UBI 10. OLS continues to support FIPS-capable operation today; ML-KEM validation MUST NOT weaken FIPS behavior.
18. [PLANNED: OLS-4170] Validation evidence MUST identify whether each scan ran in FIPS or non-FIPS mode. A non-FIPS ML-KEM pass does not prove FIPS compatibility, and a FIPS run that lacks ML-KEM must not be treated as an OLS regression while the mutual exclusion remains true.

### Validation and CI

19. [PLANNED: OLS-4170] OLS MUST keep the existing `lightspeed-service` local `make tls-scan` Prow coverage for the FastAPI/Uvicorn endpoint. That job starts the service locally and scans `localhost:8443`; it is service endpoint coverage, not deployed-cluster namespace coverage.
20. [PLANNED: OLS-4170] OLS MUST add a dedicated cluster-deployed namespace-scan gate for Services in `openshift-lightspeed`, preferably as a Konflux integration test associated with the OLS bundle component. This gate MUST install the bundle under test, deploy the scan target operands through an `OLSConfig` test profile, and run `tls-scanner` with `PQC_CHECK=true` against the deployed namespace Services.
21. [PLANNED: OLS-4170] The deployed namespace scanner configuration MUST discover or target all in-scope Services present in the test profile. The gate MUST NOT be bundled into the existing operator `bundle-e2e` job; it is a separate PQC/TLS validation gate so failures and artifacts are isolated from functional e2e failures.
22. [PLANNED: OLS-4170] Optional, transient, or feature-gated endpoints MUST be covered by enabling them in a dedicated scan profile when feasible. When a profile omits an optional endpoint, validation artifacts MUST record the omission and the reason.
23. [PLANNED: OLS-4170] CI gating MUST prevent regressions once the required platform/runtime support is available. Until all runtime dependencies support ML-KEM, CI may record dependency gaps as expected failures only when tied to explicit tracked dependencies.
24. [PLANNED: OLS-4170] Validation artifacts MUST include the endpoint name, namespace, Service/port, serving component/image or runtime class, TLS profile mode, FIPS mode, scanner command/configuration, enabled profile, and pass/fail/omitted result.

## Integration Contracts

### TLS Scanner

| Contract | Requirement |
| --- | --- |
| Tool | `tls-scanner` with `PQC_CHECK=true` |
| Scope | Existing local service scan plus a dedicated cluster-deployed namespace scan for `openshift-lightspeed`; targeted profiles cover feature-gated/transient endpoints when feasible |
| Evidence | Endpoint inventory, runtime/image class, TLS profile, FIPS mode, enabled profile, and pass/fail/omitted result |
| Regression gate | Existing service Prow `tls-scan` for local FastAPI/Uvicorn coverage; preferred deployed namespace gate is a Konflux integration test associated with the bundle component |

### Runtime Responsibility

| Endpoint class | Runtime dependency | Owner |
| --- | --- | --- |
| Python FastAPI/Uvicorn app-server | UBI OpenSSL via Python `ssl` | `lightspeed-service`, image/base dependency tracked through release validation |
| Go operator/adapter/hub-style binaries | Go toolchain TLS implementation | Owning Go repo release pipeline |
| OpenShift MCP server binary | Go toolchain TLS implementation | OpenShift MCP owning team; OLS records namespace scan coverage only when the Service is deployed by OLS |
| nginx/httpd/PostgreSQL/Collector endpoints | TLS library in shipped image | Owning image/component repo and operator image pinning |
| OpenShift service-ca certificates | Certificate issuance and rotation only | OpenShift service-ca; not sufficient for ML-KEM by itself |

## Endpoint and Runtime Ownership

The table below identifies who owns endpoint/runtime behavior and validation evidence. It does not mean every listed repository has a child spec update in this PR. This PR updates the parent contract plus the child specs that already define the directly affected TLS/security contract. Additional child-spec updates are required only when implementation work changes those repositories.

| Repository / owner | Responsibility |
| --- | --- |
| `ols` | Product-wide endpoint inventory, namespace-scan contract, and FIPS/PQC mutual-exclusion statement. |
| `lightspeed-operator` | Deploys most in-scope operands; wires TLS certificates, Service ports, and ServiceMonitors. The preferred deployed namespace scan is a dedicated Konflux integration test associated with the bundle component, not an extra assertion inside `bundle-e2e`. For the OpenShift MCP server, OLS owns deployment and namespace-scan inclusion only; endpoint-specific binary validation remains with the OpenShift MCP team. |
| `lightspeed-service` | Serves the Python/FastAPI HTTPS API and documents Python/OpenSSL dependency for ML-KEM. |
| OpenShift MCP team | Owns endpoint-specific ML-KEM validation for the OpenShift MCP server binary. OLS records namespace-scan coverage only when OLS deploys the Service in `openshift-lightspeed`. |
| `lightspeed-agentic-alerts-adapter` | Owns the adapter binary/runtime behavior for the operator-managed investigation API. OLS namespace scans include the deployed Service when the opt-in operand is enabled. |
| `lightspeed-agentic-console` | Owns static plugin image behavior. OLS namespace scans include the HTTPS Service when the operator deploys the operand. |
| `lightspeed-otel-collector` | Owns Collector image/runtime behavior for Collector inbound TLS endpoints. OLS namespace scans include the operator-managed Collector Service endpoints. |
| `lightspeed-hub` | Owns hub-managed inbound TLS endpoints separately if deployed outside the local `openshift-lightspeed` namespace scan. |

## Out of Scope

- Adding a new CRD field, feature gate, or administrator toggle for ML-KEM.
- Replacing service-ca or changing certificate issuance semantics.
- Changing outbound provider-egress TLS behavior.
- Claiming FIPS + ML-KEM compatibility before the base runtime supports both together.

## Child Specs

- `lightspeed-operator/.ai/spec/what/tls.md` — operator-owned endpoint certificate sources, TLS profiles, and OLS-4170 validation handoff.
- `lightspeed-operator/.ai/spec/what/security.md` — fixed security posture and FIPS/PQC interaction for operator-managed operands.
- `lightspeed-service/.ai/spec/what/security.md` — Python/FastAPI endpoint TLS and OpenSSL runtime dependency.

# OLS-4973: Configure Prometheus and Alertmanager endpoints for the OpenShift MCP server

Feature: [OLS-4973](https://redhat.atlassian.net/browse/OLS-4973)
Design date: 2026-12-01
Readiness: ready for implementation; no target release set

## Problem

On an ACM hub, OpenShift Lightspeed administrators need to query fleet metrics
and alerts from ACM Observability rather than the hub's local monitoring stack.
The managed OpenShift MCP server currently points to the in-cluster Thanos
Querier and Alertmanager. Editing its ConfigMap is not a persistent solution:
the operator restores the generated configuration on reconciliation.

The ConfigMap is `openshift-mcp-server-config` in `openshift-lightspeed`.
OLS-4973 calls it `openshift-mcp-config`; this spec uses the resource's actual
name. The OBSDA-1446 Tech Preview, “User-Initiated Troubleshooting Integration
with ACM,” depends on this feature.

## Configuration contract

Add two independently optional, typed fields under
`spec.ols.mcpKubeServerConfig` in OLSConfig. Each accepts only an HTTPS URL
and changes one setting in the MCP server's `observability/metrics` toolset.

| OLSConfig field | MCP setting | Effective URL when the field is absent |
| --- | --- | --- |
| `prometheusURL` | `prometheus_url` | `https://thanos-querier.openshift-monitoring.svc.cluster.local:9091` |
| `alertmanagerURL` | `alertmanager_url` | `https://alertmanager-main.openshift-monitoring.svc.cluster.local:9094` |

OLSConfig remains the source of truth; the operator continues to own the
entire ConfigMap. Setting or removing one field must not change the other
endpoint. Removing a field restores its default on the next reconciliation.
Existing OLSConfig resources need no migration. With neither field set, the
generated TOML and MCP rollout behavior remain unchanged.

At design time, `spec.ols.mcpKubeServerConfig` exposes only `timeout`.
The `ocpmcp` package generates the current TOML in
`internal/controller/ocpmcp/assets.go`; `reconcileConfigMap` restores its
`Data` when it differs. Endpoint changes use the existing rollout behavior:
the MCP Deployment tracks the ConfigMap resource version.

The settings apply to the shared MCP server, whether it is called by the
classic app-server or by an agentic sandbox using the MCP Service URL from
the handoff ConfigMap. They do not change the alerts adapter's Alertmanager
endpoint; that is a separate concern tracked by OLS-5008.

## ACM hub configuration and authorization

Product documentation must show how to set either or both fields and
recommend these HTTPS in-cluster Service URLs for ACM Observability:

| Field | Recommended value on the ACM hub |
| --- | --- |
| `prometheusURL` | `https://rbac-query-proxy.open-cluster-management-observability.svc:8443` |
| `alertmanagerURL` | `https://alertmanager.open-cluster-management-observability.svc:9095` |

The MCP server forwards the caller's bearer token to the selected endpoint
using the existing `auth_mode = header`. Documentation must therefore tell
administrators to select destinations they trust to receive user credentials.
A valid HTTPS certificate alone does not establish that a destination should
receive those credentials.

Both ACM Services use service-CA certificates. Their OAuth proxies check the
caller's permission to `get` `namespaces` through a SubjectAccessReview.
After that check, the two endpoints differ:

- **Metrics:** `rbac-query-proxy` scopes PromQL `query` and `match[]` selectors
  to the caller's permitted managed clusters and namespaces before forwarding
  requests to the Observatorium API.
- **Alerts:** authorized Alertmanager callers can see fleet-wide alerts.
  This is accepted behavior; OLS does not add per-cluster alert filtering.

Changing the destination grants no new permissions to the caller or the MCP
ServiceAccount. TLS verification continues to use the system CAs, the
REST-config CA, and the projected service CA at
`/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt`. The toolset
rejects `insecure` and has no per-backend CA setting.

## Decision and alternatives

Use typed OLSConfig fields because administrators need to change two
destinations, not take ownership of the rest of the MCP configuration.

| Alternative | Benefit | Why it was not selected |
| --- | --- | --- |
| Accept user-supplied TOML or a ConfigMap override | Additional settings could be exposed without changing the CRD. | Merging requires conflict rules; replacing the config transfers responsibility for unrelated settings to the administrator. |
| Allow administrators to disable ConfigMap reconciliation | Manual edits could persist without adding fields. | Administrators would have to maintain the entire ConfigMap, including defaults that change on upgrade. |

With typed fields, unrelated defaults remain operator-managed. Exposing
another setting requires a separate API change. Automatic ACM detection,
custom CA configuration, changes to `auth_mode` or guardrails, and changes
to the traces or incidents toolsets are out of scope. Pinned toolsets and
existing Secret/RBAC access restrictions remain unchanged.

## Acceptance and validation

1. With neither override set, the generated TOML matches the current output
   and no override-related rollout occurs.
2. With only `prometheusURL`, only `prometheus_url` changes. With only
   `alertmanagerURL`, only `alertmanager_url` changes. With both set, both
   configured values take effect. Removing either restores only its default.
3. Configured values remain effective after operator reconciliation, an
   operator restart, and an MCP server restart.
4. Non-HTTPS values are rejected. A destination certificate outside the
   existing trust pools fails TLS verification; the caller's token is not
   sent over an unverified connection.
5. On a hub with ACM MultiClusterObservability installed, an authorized
   caller can query metrics and alerts from the configured ACM endpoints.
   A caller denied by the destination does not gain access through MCP.
6. Product documentation includes the recommended Service URLs, the behavior
   of omitted fields, and the caller-token trust requirement.

**Validation performed:** the team tested a basic ACM scenario. It did not
validate every `observability/metrics` operation individually. The criteria
above describe expected behavior, not a claim that every check has passed.

Related operator specs: `lightspeed-operator/.ai/spec/what/ocpmcp.md`
(operand behavior) and `lightspeed-operator/.ai/spec/what/crd-api.md`
(OLSConfig API).

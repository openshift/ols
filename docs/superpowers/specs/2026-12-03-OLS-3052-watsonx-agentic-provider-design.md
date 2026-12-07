# OLS-3052: Deployable Watsonx provider support for Agentic

**Status:** Approved

**Tracking:** [OLS-3052](https://redhat.atlassian.net/browse/OLS-3052)

## Goal

Add deployable IBM Cloud watsonx.ai support to Agentic OLS. A cluster administrator configures a Watsonx `LLMProvider`, an `Agent` selects a model, the agentic operator passes generic provider settings and mounted credentials to each sandbox step, and the sandbox runs the model through the existing DeepAgents harness.

This design replaces the ticket's obsolete sandbox-only variable names. The supported operator-to-sandbox contract uses `LIGHTSPEED_PROVIDER`, `LIGHTSPEED_MODEL`, `LIGHTSPEED_PROVIDER_PROJECT`, and `LIGHTSPEED_PROVIDER_URL`.

## Scope

In scope:

- IBM Cloud watsonx.ai API-key authentication.
- A new `Watsonx` branch in the Agentic `LLMProvider` API.
- Operator credential validation and generic sandbox handoff.
- A native `ChatWatsonx` model integration injected into the existing DeepAgents provider.
- Existing DeepAgents tools, skills, MCP admission, safety controls, structured output, telemetry, and Result CR behavior.
- Offline contract coverage, hermetic packaging, and live provider acceptance.

Out of scope:

- Bearer/access-token authentication and token refresh.
- watsonx software or on-premises credential modes.
- A model allowlist or a provider capability-probe request.
- A separate Watsonx `AgentProvider` or independent agent loop.
- Changes to Classic OLS Watsonx behavior.

## Architecture

### Agentic operator API

Add `Watsonx` to `LLMProvider.spec.type` and add the matching `spec.watsonx` branch:

```yaml
apiVersion: agentic.openshift.io/v1alpha1
kind: LLMProvider
metadata:
  name: watsonx
spec:
  type: Watsonx
  watsonx:
    credentialsSecret:
      name: watsonx-credentials
    projectID: 11111111-2222-3333-4444-555555555555
    url: https://us-south.ml.cloud.ibm.com
```

`credentialsSecret` and `projectID` are required. `url` is optional and, when configured, must be a valid HTTPS URL; the operator API rejects non-HTTPS Watsonx overrides without changing URL validation for other provider branches. When omitted, the sandbox uses `https://us-south.ml.cloud.ibm.com`, matching Classic OLS.

The referenced Secret lives in the operator namespace and contains a non-empty `apitoken` key:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: watsonx-credentials
  namespace: openshift-lightspeed
stringData:
  apitoken: <ibm-cloud-api-key>
```

CEL preserves the exactly-one-provider-branch invariant. Dependency resolution validates that `apitoken` exists and is non-empty before launching a sandbox.

### Operator-to-sandbox handoff

For Watsonx, the operator sets:

| Variable | Value |
| --- | --- |
| `LIGHTSPEED_PROVIDER` | `watsonx` |
| `LIGHTSPEED_MODEL` | `Agent.spec.model`, unchanged |
| `LIGHTSPEED_PROVIDER_PROJECT` | `LLMProvider.spec.watsonx.projectID` |
| `LIGHTSPEED_PROVIDER_URL` | `LLMProvider.spec.watsonx.url`, only when configured |

The operator continues to mount the complete credential Secret through `envFrom` and read-only at `/var/run/secrets/llm-credentials/`. It does not create `WATSONX_API_KEY`, `WATSONX_PROJECT_ID`, or `WATSONX_URL` variables.

### Sandbox configuration and routing

`resolve_model_family()` recognizes `LIGHTSPEED_PROVIDER=watsonx` and returns a typed Watsonx family containing:

- the exact configured model;
- hosting identity `watsonx`;
- project ID;
- the effective provider URL;
- a hidden API-key credential source resolved from `/var/run/secrets/llm-credentials/apitoken`, with a non-empty `apitoken` environment value accepted as the equivalent `envFrom` source.

The effective URL is `LIGHTSPEED_PROVIDER_URL`, then the Watsonx default. Configuration resolution does not construct a client, acquire a token, perform network I/O, mutate SDK-specific environment variables, or fall back to another provider.

Readiness independently validates the model, project ID, effective HTTPS URL, and API-key presence before MCP discovery and provider construction, retaining HTTPS validation as a backstop to operator admission. It performs no endpoint or authentication probe.

### Native model integration

Add a narrow model constructor using `langchain_ibm.ChatWatsonx`. It receives the model, URL, project ID, API key, reasoning settings, and shared runtime TLS behavior as explicit typed inputs. Optional IBM SDK imports remain lazy.

The model constructor is carried by a Watsonx `ResolvedModelRoute` and injected into the existing `DeepAgentsProvider`. DeepAgents remains the only `AgentProvider`; it owns the agent loop, shell/filesystem tools, skills, admitted MCP tools, tool-result inspection and wrapping, structured-output shaping, event mapping, token accounting, telemetry, and resource cleanup.

There is no Watsonx-to-OpenAI compatibility translation and no runtime fallback.

## Runtime behavior

### Model capability

Any syntactically valid `Agent.spec.model` is accepted. OLS does not maintain a Watsonx model allowlist and does not make a preflight capability request. A model that cannot satisfy required tool calling or structured output fails during the normal provider invocation with a controlled agent failure.

### Tools and streaming

The shared harness uses `ChatWatsonx.bind_tools()` for DeepAgents built-ins and admitted MCP tools. The integration preserves actual tool-call IDs, response model, finish reason, and usage metadata exposed by the SDK. Watsonx `reasoning` or `reasoning_content`, when present, is normalized into the standard reasoning content blocks consumed as `thinking_delta` events. Missing values are not fabricated.

### Reasoning

`Agent.spec.reasoningConfig` applies only to the main Watsonx model. The model integration passes supported Watsonx chat reasoning parameters, including `reasoning_effort` and `include_reasoning`, without a sandbox-owned allowlist. The IBM integration or API rejects unsupported keys or values. Classifier and shaping models receive no reasoning configuration.

### Structured output

Watsonx uses the shared two-phase structured-output flow:

1. Run the agent with tools and no response schema.
2. Construct a fresh Watsonx model through the same resolved route, without tools or reasoning.
3. Bind the original JSON Schema through `ChatWatsonx.with_structured_output(method="json_schema", include_raw=True)`.
4. Reject parsing errors, missing parsed output, and values that fail local validation against the original schema.

The route uses raw JSON Schema so Watsonx does not inherit the Anthropic Pydantic conversion subset. Unsupported provider/model schema features fail rather than being silently weakened or repaired.

### Tool-result inspection

The isolated classifier uses the same Watsonx route, endpoint, project, and credential without the main agent's tools, history, system prompt, or reasoning. Its schema adds the Watsonx-specific `oneOf` consistency constraint already used by Classic OLS, while retaining the shared decision model and fail-closed semantics. Inspection still occurs after output limits/offload and before wrapping or normalized-result release.

### Telemetry and results

Model-hosting telemetry uses `gen_ai.provider.name=ibm.watsonx.ai`; `deepagents` remains the harness identity. Existing invocation/generation ancestry, content gates, native tool evidence, normalized events, usage aggregation, and Result CR fields remain unchanged.

Failure behavior:

- Invalid configuration or missing credentials fails sandbox readiness before provider construction.
- Authentication, endpoint, model-capability, and malformed-output failures create the existing controlled failed Result CR.
- A tool-result safety rejection retains the existing nonzero sandbox exit, exact safe termination marker, and no Result CR.
- Cancellation and shared SDK retry policy remain unchanged.

## Packaging

Add `langchain-ibm` and its required `ibm-watsonx-ai` dependency under a Watsonx provider extra included by the shipped `all` image profile. Regenerate the local lock, Konflux hashed runtime/bootstrap/build requirements, and Tekton package lists together. Release images remain hermetic and must not download provider packages at runtime.

OLS-4671 targets a later release. It must move this Watsonx model integration and provider extra into the shared execution core without changing the Agentic CRD, generic environment handoff, credential Secret, readiness, or batch behavior. Watsonx is a batch-supported route after OLS-3052, not a chat-only extra.

## Verification

### Agentic operator

- CRD tests accept `type: Watsonx` only with `spec.watsonx` and preserve mutual exclusion.
- API tests require `credentialsSecret` and `projectID`, accept an optional HTTPS URL, and reject an explicit `http://` Watsonx override while leaving other providers' URL validation unchanged.
- Dependency-resolution tests accept a non-empty `apitoken` and reject missing or empty values.
- PodSpec tests verify the exact generic variables, unchanged credential mounts, and absence of `WATSONX_*` variables.
- Generated manifests/deepcopy code, API lint, and unit tests pass.

### Agentic sandbox

- Configuration/readiness tests cover the default and custom URL, missing model/project/key, whitespace-only credentials, hidden credential representations, and no network I/O.
- Routing tests prove the typed Watsonx route and absence of fallback.
- Model tests exercise the real `langchain-ibm` integration with scripted or mocked external transport: async streaming, tool calls/IDs, usage, reasoning normalization, structured output, authentication errors, and cleanup.
- Shared-harness tests cover skills, shell/filesystem tools, admitted MCP tools, inspection-before-wrapping, malicious-result termination, schema validation, telemetry, and token accounting.
- Dependency and hermetic build verification includes the Watsonx packages on every supported architecture.

### Live acceptance

A release-candidate sandbox image must run the existing batch E2E feature set against at least one named, tool-capable IBM Cloud Watsonx model. `ibm/granite-4-h-small` is an initial candidate, not an allowlist. The retained report records the candidate image digest, endpoint origin, model ID/version, API-key auth mode, tool/skill/MCP execution, structured output, safety inspection, usage, and evaluation outcomes without credentials or provider payloads.

A skipped route, unavailable credentials, unavailable endpoint, or unsupported test case is unverified rather than passing. Live evidence is required before claiming Watsonx agentic support.

## Rollout and rollback

The Watsonx-aware agentic operator CRD/controller and Watsonx-capable sandbox image ship as one compatible release. Existing provider resources and behavior are unchanged.

Rollback uses the prior compatible operator and sandbox release after Watsonx `LLMProvider` resources are removed or no longer selected by Agents. There is no feature flag, in-process dual implementation, or fallback route.

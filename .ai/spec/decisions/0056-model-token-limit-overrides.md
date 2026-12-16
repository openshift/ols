# 0056: Optional Model Token Limits Without Defaults

**Status:** Proposed
**Applies to:** lightspeed-agentic-operator, lightspeed-agentic-sandbox, lightspeed-agent-base, lightspeed-service

## Context

SDKs look up a model's token limits by exact name in LangChain's profile tables. Unknown names, such as gateway aliases, LiteLLM routes or self-hosted models, get fallback values. For example, Anthropic routes cap output at 4096 tokens. The core accepts `max_input_tokens` and `max_output_tokens` overrides (lightspeed-agent-base#28), which take precedence over the profile, but Agentic has no admin setting for them. Classic has per-model `contextWindowSize` and `parameters.maxTokensForResponse`. The service fills in defaults of 128,000 and 4,096.

- **Current constraint:** Agentic chooses the model on `Agent` (`spec.model`). `LLMProvider` holds only the connection.
- **Future unification:** the proposed unified configuration surface (openshift/ols#130, unmerged) moves model definitions to `LLMProvider.spec.models[]` for both modes.

## Decision

1. **Agentic:** two optional `Agent` fields, `spec.contextWindow` (total context window) and `spec.maxOutputTokens` (maximum generated tokens per request, including reasoning tokens). Admins copy both from the model card.
2. **Classic:** the existing fields and names are unchanged.
3. **Operators only translate.** The agentic operator copies each set field into `LIGHTSPEED_CONTEXT_WINDOW` or `LIGHTSPEED_MAX_OUTPUT_TOKENS`. The classic operator keeps writing `olsconfig.yaml`, which already omits unset fields. The sandbox and the service pass configured values to the core.
4. **No defaults anywhere.** An unset value passes no override, so the model profile or SDK fallback applies. The fields are independent. For Classic, from the OLS-4671 cutover, the service passes only explicitly configured values and keeps its built-in defaults for its own history preparation.
5. **The core owns the rules.** `AgentExecutor(context_window=..., max_output_tokens=...)` rejects output ≥ window. When both values are given, the core sets the input limit to window − output. The agentic CRD also enforces output < window.

   | Configured | Input limit | Output cap |
   | --- | --- | --- |
   | neither | profile or fallback | profile or fallback |
   | window only | window | profile or fallback |
   | output only | profile or fallback | output |
   | both | window − output | output |

**Note:** summarization thresholds and other uses of the input limit, such as tool-result inspection chunk sizes, are set by the core and are not user-facing.

## Alternatives Considered

- **Fields on `LLMProvider` now:** there are no model definitions there yet, so one value would apply to every model.
- **`maxInputTokens`:** admins know the context window, not an input limit.
- **`maxTokensForResponse` for Agentic:** "max output" is the provider term and makes clear that reasoning tokens count.
- **Defaults:** an override beats the profile, so a default would replace the correct limits of every recognized model.

## Consequences

- Admins of recognized models set nothing.
- The core renames `max_input_tokens` to `context_window` before its next release; the parameter has no production callers yet. Tool-result inspection uses the effective input limit instead of its 100k fallback.
- Classic after cutover: unset values are no longer sent as 128,000 and 4,096. This is an intentional chat behavior change. The service records which values were configured before applying its defaults.
- **Unification:** when model definitions move to `LLMProvider.spec.models[]`, these limits move with them and the `Agent` fields are deprecated. The unified surface should use one output name for both modes and keep the no-defaults rule.
- Values aren't checked against the model's real limits.

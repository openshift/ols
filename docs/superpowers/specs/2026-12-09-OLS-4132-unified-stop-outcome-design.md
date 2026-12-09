# OLS-4132: One Stop Outcome for Per-Run and Global Stops — Design

Status: Draft for review
Jira: OLS-4132 (operator and parent spec), OLS-4134 (console)
Supersedes parts of: `docs/superpowers/specs/2026-11-09-OLS-4132-per-run-cancellation-design.md`, `.ai/spec/what/agentic-run-termination.md`, `.ai/spec/decisions/0040-agentic-run-termination.md`

## Intent

A user can stop one `AgenticRun` (`spec.cancelled=true`), and an administrator can stop all runs (`AgenticOLSConfig.spec.suspended=true`). The current per-run design gives these two stops different results. A user stop ends as `Failed` with the cause "Stopped by user". A global stop ends as `EmergencyStopped`.

The product owner wants one stop with two triggers. A stopped run must look and behave the same, whoever stopped it. The operator must hold no code path that depends on who stopped the run. The console must show one stopped state. Consumers such as the alerts adapter must see no difference.

## Goals

- A confirmed stop from either trigger derives phase `EmergencyStopped`.
- A stop that misses its 10-second deadline derives the same `Failed` result from either trigger.
- The pending `Stopping` condition carries the same reason from either trigger.
- The operator removes every branch that depends on the stop source.
- The console removes every user-stop-specific label and helper.

## Non-Goals

- No change to `spec.cancelled`: field, CEL one-way rule, and RBAC stay as specified.
- No change to the global trigger's own scope:
  - Admission blocking.
  - The sweep of active managed sandboxes, including those of finished and orphaned runs.
  - `Suspended` activation outcomes, `SafeToResume`, and the resumption admission check.
- No change to the hard-stop cleanup mechanics:
  - Hub `CleanupSuspension`.
  - Spoke deterministic-name confirmation.
  - `rbac-namespaces` write-ahead inventory.
  - Degraded finalizer release.
  - Cleanup retries.
- No change to the alerts adapter, hub, hub UI, or sandbox repos.
- No new phase, condition type, or API field.

## Anti-Goals

- A status field, reason, label, or message that tells a user stop from a global stop. The Kubernetes audit log records who patched `spec.cancelled` or `spec.suspended`. That is the only record of the trigger.
- Alerts adapter code that treats a user-stopped run differently from a kill-switch run.

## Decided Behavior

### Run status

| Moment | Condition writes (one status update each) | Derived phase |
|---|---|---|
| Stop accepted | `Stopping=True`, reason `StopRequested`, `lastTransitionTime` = stop start | Unchanged; the run is non-terminal |
| Cleanup confirmed within the deadline | `EmergencyStopped=True`, reason `Stopped`, message `Run stopped; sandbox cleanup confirmed`; `Stopping=False/TeardownComplete`; all `status.steps.*.sandbox` references cleared | `EmergencyStopped` |
| Deadline reached, cleanup unconfirmed | Phase-relevant condition `False/EmergencyStopFailed` with the cleanup diagnostics as message; `Stopping=False/TeardownFailed` with the same diagnostics; unconfirmed references retained | `Failed` |
| Later pass confirms cleanup after a failure | `Stopping=False/TeardownComplete`; references cleared; failure condition and phase unchanged | `Failed` |

The phase-relevant condition mapping stays as it is today:

| Phase at acceptance | Condition |
|---|---|
| `Pending`, `Analyzing` | `Analyzed` |
| `Proposed`, `Executing` | `Executed` |
| `Verifying` | `Verified` |
| `Escalating` | `Escalated` |

### Stop start and deadline

- The deadline is 10 seconds after the accepted `Stopping=True/StopRequested` condition's `lastTransitionTime`, for both triggers.
- A per-run trigger stamps the acceptance time, truncated to seconds, as the transition time. This is current behavior.
- A global trigger stamps the persisted suspension activation time. This is current behavior.
- Once accepted, the transition time never changes. A second trigger arriving while a stop is pending does nothing to the run status. Its deadline stays the first one.

### Removed from the operator

- Reasons `CancelledByUser`, `CancellationFailed`, and `SystemSuspended` on `AgenticRun` conditions. `SystemSuspended` on `AgenticOLSConfig` is a different constant and stays unchanged.
- Messages `Run stopped by user`, `Stop accepted by user cancellation`, `Stop accepted by global system suspension`, and `Terminated by system kill switch (AgenticOLSConfig.spec.suspended=true)`.
- The `stopSource` type and every branch on it:
  - `acceptedStopSource` source detection.
  - Suspension takeover of a pending user stop: `takingOverCancellation` in `handleRunStop` and `persistStopAcceptance`.
  - Source checks in `degradableSpokeStopFailure`.
  - The deletion-path suspension lookup made only to allow that takeover.
- `HasAcceptedSuspension`. The config controller's stop-marker check uses `HasAcceptedStop` instead.
- Trigger-specific text in `stopCleanupMessage`. Its prefix and fallback become neutral: `Stop cleanup unconfirmed: …` and `Stop cleanup remained unconfirmed`.
- The source-specific branches in `terminalReason`. For a stopped run, the terminal audit event's `reason` attribute is the condition reason: `Stopped` for a confirmed stop and `EmergencyStopFailed` for a deadline failure. Today one branch returns the reason and the other returns the message. Without this change, the field would be empty.

### Kept in the operator

- Trigger detection. The reconciler starts the shared stop path when `spec.cancelled=true` on a non-terminal run, or when a current suspension activation exists. Global suspension is still evaluated first, because only it supplies the activation time used as the stop start.
- The global sweep's handling of runs already finished before activation. This includes the auxiliary `Stopping` marker written when a finished run still holds an active sandbox. Only the global trigger reaches finished runs, and that is trigger scope, not a stop outcome. A user `spec.cancelled=true` on a finished run still leaves its outcome unchanged.
- Outcome finality, race protection, cleanup retries, sandbox-reference progress, and the Resolved/Pending/Unverified classification. These already read only `Stopping`, `EmergencyStopped`, and reference state.

### Console (PR #375)

- One stopped state. A confirmed stop shows the `Emergency stopped` phase badge in list and detail views.
- A failed stop shows `Failed` with the `EmergencyStopFailed` condition message, as global failures do today.
- `Sandbox shutdown in progress` depends only on run status, never on `spec.cancelled`. The detail view shows it when sandbox references remain and the run has a `Stopping` condition. A kill-switch failed stop therefore gains the alert it lacks today.
- The pending-stop state comes only from `Stopping=True`. `isRunStopPending` stops reading `spec.cancelled`. After a successful patch, the console waits for the operator's `Stopping` condition, as parent rule 29 already requires.
- The `Emergency stopped` timeline event keeps the condition message as its description. That message is now `Run stopped; sandbox cleanup confirmed` for both triggers.
- While `Stopping=True`, the console shows `Stopping` instead of the derived phase. This is unchanged.
- Remove `Stopped by user`, `Stop failed`, `isCancelledByUser`, `isCancellationFailed`, and their i18n strings and tests.
- The Stop control, access review, confirmation, partial-change warning, and JSON Patch stay unchanged.

### Alerts adapter

No code or spec change. A still-firing alert whose run ended `EmergencyStopped` gets a `-retry-N` replacement after `postRunDelay`. This now applies to user-stopped runs too. The product owner accepts it: the adapter must treat both triggers the same.

## Approaches Considered

| Approach | Trade-off | Decision |
|---|---|---|
| A. Same phase, reason keeps the source (`EmergencyStopped=True/CancelledByUser` versus `SystemSuspended`) | Small operator diff. The status still records the trigger, and the source-specific code stays. | Rejected. It keeps a user-versus-global difference in status and code. |
| B. Fully identical status and one source-free stop path | Larger operator refactor. It removes the takeover logic, renames the global reason that `main` writes today, and changes adapter behavior for user stops. | **Chosen.** It matches the goal of one stop with two triggers. |
| C. Adapter reads `spec.cancelled` to skip replacements | Keeps today's "no replacement after a user stop" behavior. | Rejected. The adapter must treat both triggers the same. |

## Constraints

- No current consumer reads the reason values. The hub, hub UI, alerts adapter, sandbox, and console read only the `EmergencyStopped` condition type or the derived phase. A search confirmed this on 2026-12-08.
- `SystemSuspended` and `EmergencyStopFailed` already exist on operator `main` (OLS-4133). `CancelledByUser` and `CancellationFailed` exist only in PR #588.
- The `Stopping` condition and the `EmergencyStopped` condition type already exist in `api/v1alpha1`. No CRD schema change is needed.
- The parent spec (`ols`) is merged with `[PLANNED: OLS-4132]` rules that describe the two outcomes. It must change in the same delivery as #588 and #375.

## Affected Work

| Repo | Vehicle | Changes |
|---|---|---|
| `ols` | Spec PR | `what/agentic-run-termination.md`: rules 6, 7, 10, 11, 12, 14, 14a, 19, 19a, 23, 30, 31; Integration Contracts; Outcome Precedence; child-spec table; required tests. `decisions/0040-agentic-run-termination.md`: add a revision that supersedes the source-specific outcomes and the takeover. `how/repo-map.md` only if a row names the old reasons. |
| `lightspeed-agentic-operator` | PR #588 | Code, tests, and specs listed above, including the audit tests for the terminal `reason`. Specs: `what/crd-api.md` 6f, `what/run-lifecycle.md` (including the terminal-reason text), `what/data-collection.md` rules 11–12, `what/system-config.md`, `what/sandbox-execution.md`, `how/reconciler.md`, ADR `0002-per-run-cancellation-shared-stop.md`. Also the README if it describes the stop reasons. |
| `lightspeed-agentic-console` | PR #375 | Code and tests listed above. Specs: `what/run-lifecycle.md` rules 6a, 6c, 6d, and 19-series failure-cause text; `how/k8s-data-layer.md`; `ARCHITECTURE.md` state diagram ("Stop or kill switch"). The PR description must change. |

## Left to the Builder

- Exact Go structure after removing `stopSource`, for example one `handleRunStop(ctx, run, start)`.
- Which existing tests to delete versus rewrite. Tests that pin source-specific reasons, messages, or takeover go. Required coverage: both triggers produce identical status at acceptance, confirmation, deadline failure, and late confirmation. A second trigger during a pending stop leaves the reason and transition time unchanged.
- Console copy for the failed-stop cause. Use the condition message, as the current global failure path does.

## Builder Calls Made by the Designer

- Reason names `StopRequested` (pending) and `Stopped` (confirmed), and the message `Run stopped; sandbox cleanup confirmed`.
- The pending message: `Stop requested; workflow blocked and sandbox teardown started`.
- The deadline failure message is the cleanup diagnostics (`stopCleanupMessage`, with neutral text) for both triggers. The current global message, "see suspension diagnostics", is dropped, because diagnostics on the run serve both triggers.
- The terminal audit `reason` for a stopped run is the condition reason (`Stopped` or `EmergencyStopFailed`).
- The console's shutdown alert and pending state read only run status: `Stopping` plus sandbox references, not `spec.cancelled`.
- The `Emergency stopped` timeline event shows the new neutral condition message.
- No upgrade compatibility for in-flight legacy reasons. The agentic API is `v1alpha1`, and a stop lasts 10 seconds. A run caught mid-stop with `Stopping=True/SystemSuspended` across an operator upgrade is accepted again as `StopRequested`, and its stop start is the same persisted activation time. `CancelledByUser` and `CancellationFailed` were never released. Finished runs need nothing, because finality reads `Stopping=False/*`, `EmergencyStopped=True`, or `EmergencyStopFailed`, not the old reasons.

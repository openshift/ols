# OLS-5047: Feature and console upgrade regression checks

## Intent

Release validation must detect user-visible and functional regressions when upgrading from the immediately preceding released OLS bundle to a candidate. An upgrade that succeeds at the OLM/operator level is not enough: representative configured features and console journeys must work after the upgrade. Scope this design to upgrade regression testing in OLS-5047; daily bundle cadence, versioning, runbook migration, and release-testing skill evaluation are separate workstreams.

## Upstream baseline

In `lightspeed-operator` upstream `main`, `.tekton/integration-tests/pipelines/lightspeed-operator-upgrade-e2e-test-pipeline.yaml` provisions an ephemeral cluster, installs a catalog predecessor selected as the penultimate semver bundle, and upgrades to a snapshot bundle. Its scenario bindings live in `.tekton/integration-tests/integration-test-scenarios/konflux-integration-test-scenarios.yaml`. The existing tests do not constitute a complete check of configured features or UI offerings. In `lightspeed-console` upstream `main`, `.tekton/integration-tests/lightspeed-console-pre-commit.yaml` provisions an ephemeral cluster and `tests/` uses Playwright with screenshots, traces, video, and JUnit output. Console global setup can install a bundle/candidate image; an upgrade job must instead preserve a preinstalled predecessor and its configuration. See that repo's `tests/README.md`, `tests/support/global-setup.ts`, and `playwright.config.ts`.

The unified bundle and per-OCP-version catalog contract remains governed by `lightspeed-operator/.ai/spec/what/bundle-composition.md` and `.ai/spec/how/fbc-release.md`. This design does not replace their planned real-cluster migration and retirement gates or treat a successful test on one version as proof of all supported versions.

## Approaches

1. **Two independent upgrade jobs with shared inputs (chosen).** A feature job checks configured cluster and service functionality; a separate console job uses the console repo's Playwright suite to check selected UI journeys. Each provisions its own ephemeral cluster and reports its own outcome. This costs extra infrastructure but isolates failures and lets one job finish even if the other fails.
2. **One job with feature and browser stages.** This would reuse a cluster but can suppress browser evidence after an earlier failure and conflates ownership of console and operator test code.

## Upgrade contract

For each supported OCP release under validation, both jobs accept a source release bundle and candidate bundle, pinned to immutable digests. Resolve the source as the **immediately preceding released** bundle for that catalog/channel, not an arbitrary old version or simply the second-newest file unless that file is demonstrably the immediately preceding release. If a predecessor is unavailable or either digest cannot be resolved, fail as an unavailable test, not a pass. Record the catalog/channel, OCP version, source and candidate versions/digests, source commit/snapshot when available, and the feature inventory version in the results. Do not substitute a locally generated candidate for the published release artifact without labeling the test as pre-release validation.

Each job performs the following independently:

1. Provision a compatible ephemeral OpenShift cluster; install the pinned predecessor bundle through the intended OLM/catalog path. Record installed CSV/bundle identity and verify the old controllers and operands reach readiness.
2. Deploy the selected pre-upgrade feature configuration and seed the minimal fixtures needed for the checks. Record the effective configuration and readiness. This is a required setup proof, not a broad pre-upgrade browser regression run. Failure to provision, configure, or establish readiness fails the job as setup failure.
3. Upgrade **in place** to the pinned candidate using the supported release path. Verify the installed bundle identity changed to the candidate, all required controllers and configured operands are ready, and the fixture/configuration survived. Never tear down the predecessor and install the candidate afresh as a fallback.
4. Run post-upgrade checks. The feature job asserts the behavior of the seeded service/cluster features. The console job launches Playwright against the upgraded plugin and exercises a small, named set of representative user journeys. Tests must assert meaningful behavior, not merely that an element rendered or a pod is Running. Console setup must reuse the preinstalled upgraded environment without overwriting it, and must verify the candidate console image/digest under test.
5. Publish separate pass/fail outcomes and actionable evidence: setup and upgrade stage, identities/digests, checked feature or journey, assertion failure, logs/run URLs, and UI screenshots/traces/video/JUnit artifacts where applicable. Cleanup must not erase evidence before collection. A feature-job failure must not prevent the console job from running and reporting its own outcome.

The manifest of selected configurations and UI journeys is a versioned, reviewable test input owned with the relevant test code. It must identify each feature, required credentials/fixtures, assertion, and supported OCP versions; exclude unsupported combinations explicitly. A missing or empty required manifest fails validation. Changes to the inventory are reviewed as coverage changes, not silently inferred from available tests. Existing console Playwright tooling and tagging should be reused; its ordinary fresh-install global setup must be bypassed or adapted for the upgrade flow rather than rerunning it unchanged.

## Release gating and failure semantics

Report both job outcomes for every selected source/target/OCP tuple. Until the jobs are validated against real candidates and run reliably, surface them as release evidence rather than silently declaring a new blocking policy; release owners must approve the required-check list and supported matrix before making either job a merge/promotion gate. An unavailable cluster, missing artifact, skipped required check, failed setup, or incomplete evidence is **not** a green upgrade result. A test failure identifies whether the break occurred during predecessor setup, upgrade, post-upgrade feature assertions, or console assertions. Do not conceal a failed upgrade by retrying from a fresh install. Keep rollback/downgrade claims out of scope; predecessor-to-candidate success does not validate reverse migration.

## Validation of the tests

Exercise a known-good immediate-predecessor upgrade for at least one supported OCP target and confirm that both jobs report the correct identities and post-upgrade evidence. Introduce a controlled broken feature path and a controlled broken UI journey and show that the corresponding job fails with actionable evidence while the other still reports independently. Test missing predecessor/candidate digest, unsupported OCP tuple, fixture setup failure, incomplete upgrade, wrong plugin image, and artifact upload failure. Expand to all supported target versions only after the manifest and environment requirements have been confirmed against live Konflux/catalog configuration.

## Non-goals

This design does not require an all-pairs historical upgrade matrix, pre-upgrade browser journey duplication, production-cluster testing, a new console test framework, or replacing existing operator upgrade tests. It supplements—not claims completion of—the unified-bundle cutover gates in the operator specs. No implementation files, pipelines, or test code are changed by this design.

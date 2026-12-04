# Android CI

NEXORA's Android CI gates debug APK assembly, lint, JVM unit tests, and API 35 instrumentation.

## Emulator acceleration policy

The emulator job runs on Ubuntu 24.04 and attempts to enable access to `/dev/kvm`. Hosted-runner access can vary even when the device node exists and its visible mode looks permissive.

- KVM setup is best-effort and diagnostic; it no longer stops the build/lint/JVM-test job solely because KVM access is unavailable.
- `reactivecircus/android-emulator-runner@v2` uses `disable-linux-hw-accel: auto`. Its current upstream implementation checks read/write access to `/dev/kvm` and disables Linux hardware acceleration when the check fails.
- When KVM is accessible, the emulator may use hardware acceleration. When it is not, the action attempts software acceleration. Software emulation can be substantially slower and may still fail or exceed boot/test time limits; this fallback is not a guarantee.
- The emulator boot timeout is 900 seconds for the slower fallback case.

## CI gates

1. `./gradlew :app:assembleDebug`
2. `./gradlew :app:lintDebug`
3. `./gradlew :app:testDebugUnitTest`
4. KVM diagnostics and emulator startup using the action's auto acceleration policy.
5. `./gradlew :app:connectedDebugAndroidTest` on API 35.

Instrumentation is still a required validation gate. A KVM warning does not count as a passing test; only a successful exact-head Actions run with the instrumentation job completed counts.

## Troubleshooting

- If the emulator fails to boot under software acceleration, inspect the emulator runner logs and timeout. Do not claim instrumentation passed.
- A missing or inaccessible `/dev/kvm` is a runner capability limitation, not proof of an app source failure.
- CI/emulator success does not replace live Gemma inference, offline-after-download, or physical Pixel 6 validation.
- The CI workflow does not download or install Gemma model weights and does not use any external inference server.


## Android Emulator 37.3+ software-acceleration opt-in

The emulator runner's `disable-linux-hw-accel: auto` checks whether the runner process can read and write `/dev/kvm`. When unavailable, it selects `-accel off`. A recent report from another Android CI consumer identifies that Android Emulator 37.3.10.0 rejects `-accel off` unless `ANDROID_I_WANT_MY_TCG=yes` is present. NEXORA therefore runs `.github/scripts/set-emulator-tcg-opt-in.sh` immediately before the emulator action; it exports that variable only when the KVM character device is missing or inaccessible.

The helper is covered by `.github/scripts/test-emulator-tcg-opt-in.sh`, which tests both an accessible character-device decision and a missing-device decision. This is a shell policy test, not proof that the emulator successfully boots under TCG. The latest exact-head run #174 used Android Emulator 37.3.10.0 with KVM available, so it validates the hardware-accelerated path only. A no-KVM TCG emulator boot remains a separate gate.

References:
- [ReactiveCircus emulator runner implementation](https://github.com/ReactiveCircus/android-emulator-runner/blob/main/src/main.ts) — `auto` checks read/write access to `/dev/kvm`.
- [ExecuTorch CI change for Emulator 37.3.10.0](https://github.com/pytorch/executorch/commit/a73bcb5ada28292a72e29517aeb83bd0b2396296) — documents the TCG opt-in required when `-accel off` is selected.


## Verified no-KVM TCG fallback (2026-11-29)

Exact-head run [#176](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46063894301) on commit `8c9907d5c4dfcd7702066c99bd5eba14c2fd04f5` temporarily made `/dev/kvm` inaccessible on the ephemeral GitHub runner. The workflow exercised the TCG opt-in, booted Android Emulator 37.3.10.0 under software acceleration, and passed all 12 API 35 instrumentation tests. Debug APK assembly, Android lint, JVM tests, KVM diagnostics, the forced-unavailable step, helper-policy tests, and TCG opt-in also passed. This confirms the CI fallback, not physical Pixel 6 behavior or local Gemma inference.


## Forced TCG regression runs are manual-only

Normal push and pull-request runs must not deliberately make `/dev/kvm` inaccessible. The emulator runner's `disable-linux-hw-accel: auto` setting should retain hardware acceleration when KVM is available and select software acceleration only when the runner cannot access KVM. The TCG opt-in helper remains immediately before emulator startup so genuinely unavailable KVM is handled automatically.

To repeat the forced no-KVM regression test, manually dispatch the Android CI workflow on the feature branch and set the boolean input `force_tcg=true`. The guarded step temporarily removes KVM access only on that disposable GitHub-hosted job. The default is `false`; push and pull-request events never enter the forced simulation step.

Runs [#176](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46063894301) and [#178](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46188056189) passed the forced no-KVM path and all 12 API 35 instrumentation tests. Run #174 separately validated the KVM/hardware-accelerated path. These are CI emulator results, not physical Pixel 6 or Gemma inference verification.


## Merge checkpoint — 2026-12-01

PR [#15](https://github.com/abdulraheemnohri/NEXORA-AI/pull/15) is merged as [`705def5`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/705def5d31941520047543f2bf95b9a5887cb6bc). Exact-head run [#180](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46305914958) passed the normal KVM-capable path, shell policy checks, and all configured API 35 instrumentation. Forced no-KVM TCG boot remains a manual regression test; run #176 previously passed it. Post-merge main CI [#46511376395](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46511376395) completed successfully, including APK assembly, lint, JVM tests, KVM/TCG policy checks, emulator boot, and API 35 instrumentation.


## PR #14 branch CI port — 2026-12-02

The Knowledge Vault PR branch `feat/local-knowledge-ingestion` (`7789b9ec`) now has the main KVM/TCG-resilient workflow and both helper scripts ported from main commit `705def5`. The helper policy was locally exercised with an accessible character device and a missing KVM path; both decisions passed. This does not validate Android Emulator boot or instrumentation on the PR branch. No exact-head Actions run was observed for the new PR #14 head, so keep it draft. The branch is 61 commits ahead and 1 behind main and GitHub reports mergeable=false; no history rewrite or merge was attempted.


## Engineering checkpoint — 2026-12-03

The Android CI fallback documentation was reconciled and merged through PR #16 as `780eed40722c92833d1a3900409af735b645fc93`. Its exact-head Actions run #187 passed; main post-merge run #181 passed all configured jobs. The Knowledge Vault branch still requires its own exact-head validation after the KVM/TCG helper port. No physical Pixel 6 inference or offline verification is claimed.


## Knowledge Vault branch revalidation — 2026-12-05

Main head 780eed40722c92833d1a3900409af735b645fc93 passed exact-head Android CI run [#188](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46962161002).

PR [#14](https://github.com/abdulraheemnohri/NEXORA-AI/pull/14) currently points to 58c15aef30ebfdbbb0d8a17344b4b4b2ae4b5cee. Its workflow and both KVM/TCG helper files have the same blob SHAs as main at this audit. The helper policy was run locally from a temporary copy of the fetched source: accessible character device left the TCG variable unset; missing device set ANDROID_I_WANT_MY_TCG=yes. Both shell syntax checks and the policy test passed.

No Actions run was returned for the exact current PR #14 head. Keep the PR draft until its current head passes APK assembly, lint, JVM tests, emulator boot, and API 35 instrumentation. The PR base is behind current main and GitHub reports mergeable=false; resolve conflicts without force-push or loss of unique commits. This checkpoint is not a physical Pixel 6 or Gemma inference result.


### Contents-API commit trigger limitation — 2026-12-05
The December 5 documentation commits were created via the connected GitHub Contents API. No Actions run appeared for the resulting PR head in the workflow-run lookup. The available GitHub actions expose GET and rerun operations but not workflow_dispatch, so a new exact-head workflow cannot be started from this session. Do not treat prior run #172 or the local shell test as validation of the current PR head.

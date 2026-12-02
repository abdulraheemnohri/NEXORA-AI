# Daily Development Progress

## 2026-11-05 — Build-readiness and persistence audit

### Repository checkpoint
- Audited the latest main commit: 08f2ff440cb6cb6340cd8b12978819cc2a2925a7.
- Confirmed source wiring for the Compose chat screen, Android ViewModel, SQLite repository, Gemma model downloader, and LiteRT-LM CPU adapter.
- Confirmed the Android CI workflow exists and targets Gradle 8.13 with JDK 17.
- Queried the latest commit's combined status; GitHub returned no status entries. This is not evidence of a successful build.

### Added
- Unit tests for local stored-message field preservation, accepted role values, unsupported-role rejection, and the 100,000-character storage boundary.

### Still unverified
- Android compilation and unit-test execution.
- Gradle wrapper generation and repository inclusion.
- LiteRT-LM API compatibility at compile time.
- Gemma download, checksum verification, and actual inference on Pixel 6.
- Runtime sampling configuration: GenerationRequest.maxOutputTokens is currently not applied by the LiteRT-LM adapter.
- Chat history restoration and conversation-context replay after process restart.

### Next engineering gate
Run the Android CI workflow and resolve compiler/test failures before expanding the autonomous agent surface. Do not label the app production-ready until the build, model inference, offline behavior, and Pixel 6 memory/thermal behavior are verified.
## 2026-11-06 — LiteRT-LM generation control

### Added
- Connected `GenerationRequest.maxOutputTokens` to LiteRT-LM `sendMessageAsync(..., maxOutputToken = ...)` using the documented Kotlin API.
- Added request validation to keep the output budget within 1–4096 tokens; the app default remains 512.
- Added unit tests for the default, a configured budget, and invalid bounds.
- Updated LiteRT-LM integration notes and roadmap.

### Verification
- API signature cross-checked against current Google AI Edge LiteRT-LM Kotlin API documentation.
- GitHub combined status must still be checked; no successful Android build or test run is claimed.

## 2026-11-06 — Main-branch CI remediation

### Repository checkpoint
- Rechecked repository metadata, default branch, branch list, recent commits, open issues, open pull requests, and recent Actions runs before editing.
- `main` was at `7d384b6d6e3f9c242685bd84d01dd0bfebfbc7c3`; the only open PR was draft #1 (`feature/chat-history-replay`). No standalone open issues were found.
- Main CI run [#52](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42178155981) failed in `Build debug APK`. Its logs identify `app/build.gradle.kts:22` using the deprecated `kotlinOptions { jvmTarget = "17" }` DSL, rejected by Kotlin Gradle Plugin 2.3.21.

### Delivered on `fix/main-ci-kotlin-compiler-options`
- Migrated the app JVM target to the typed `kotlin.compilerOptions.jvmTarget = JvmTarget.fromTarget("17")` DSL.
- Updated the LiteRT-LM streaming adapter to read message output with `Message.toString()`, not `message.text`. Google's LiteRT-LM v0.18.1 `Message` API exposes `toString()`; its documented Flow API returns `Flow<Message>`.
- Updated Android CI to use JDK 21 for the LiteRT-LM dependency's JVM test runtime, while keeping app bytecode at Java 17.
- Added Android lint to CI.
- Updated README, ROADMAP, and architecture documentation with the actual failure, the remediation, and unverified release gates.

### Files changed
- `app/build.gradle.kts`
- `app/src/main/java/com/nexora/ai/ai/LiteRtLocalModelRuntime.kt`
- `.github/workflows/android-ci.yml`
- `README.md`
- `ROADMAP.md`
- `docs/ARCHITECTURE.md`
- `docs/DAILY_PROGRESS.md`

### Verification
- Inspected the full failing job log for Actions run #52; confirmed the Kotlin DSL failure at line 22.
- Cross-checked the pinned LiteRT-LM v0.18.1 API against Google's upstream `Message.kt` and `Conversation.kt` source and official Android getting-started documentation.
- No local Gradle build, lint, or unit tests were run in this environment.
- The new branch changes have not yet been run by GitHub Actions at the time of this log entry.
- No real Gemma inference, offline-after-download, or physical Pixel 6 verification was performed.

### Commit / PR
- Branch: `fix/main-ci-kotlin-compiler-options`.
- Commits are visible in [the branch history](https://github.com/abdulraheemnohri/NEXORA-AI/commits/fix/main-ci-kotlin-compiler-options).
- Opened draft PR [#2](https://github.com/abdulraheemnohri/NEXORA-AI/pull/2) from `fix/main-ci-kotlin-compiler-options` to `main` (head `bcb70b3fa75a9533a5d7e890a5636e1da9b62ff4`).
- GitHub Actions run [#53](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42178675905) was queued for this PR head when checked. No build/lint/test result is available yet.

### Next priority
- Open and run CI for this focused repair. Fix any next compiler or test failure from its actual logs.
- Keep PR #1 separate until its history/persistence changes can be rebased or reconciled safely against current main.
- After a green CI baseline, add Android instrumentation coverage for SQLite restore/delete lifecycle, then verify actual Gemma inference and Pixel 6 performance.


## 2026-11-06 — Google AI Edge integration and second CI repair

### CI diagnosis
- Inspected PR #2 Actions run [#54](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42178699161) and downloaded the failed build job log.
- Gradle setup and Android resource processing completed. Kotlin compilation then failed on two source errors:
  - `LocalChatDatabase.kt`: SQLite bind arguments inferred an intersection type; changed the argument array to `arrayOf<Any>(...)`.
  - `NexoraHome.kt`: an explicit import attempted to access Compose's internal `weight` extension; removed the import and retained scope-resolved `weight` calls.
- Because compilation failed, lint and unit-test steps were skipped. This is not a successful CI run.

### Google AI Edge upstream audit
- Inspected the LiteRT repository and its official sample agent-skill catalog.
- Read the official Android LiteRT-LM skill, Compiled Model app scaffolding guidance, and on-device verification guidance.
- Confirmed the intended split: LiteRT-LM serves `.litertlm` LLMs; the LiteRT Compiled Model API is for separate non-LLM tasks. The official app scaffolding guidance explicitly keeps LLM inference on the LiteRT-LM Engine.
- Recorded lifecycle requirements for non-LLM task adapters: serial background dispatcher, deterministic model/buffer cleanup, model-specific preprocessing, reference-output parity, accelerator-residency inspection, and end-to-end readback timing.
- The official Google Tensor NPU skill describes Pixel 10 / Pixel 11 targets; NEXORA therefore does not claim Pixel 6 NPU support. Pixel 6 CPU remains the baseline.
- No new ML dependency or unverified ASR/vision model was added. A feature is not real until a licensed artifact, input/output contract, reference test, and Pixel 6 verification exist.

### Changes on `fix/main-ci-kotlin-compiler-options`
- Fixed both Kotlin compile errors found by run #54.
- Added `docs/GOOGLE_AI_EDGE_INTEGRATION.md` with workload-to-runtime mapping, Pixel 6 accelerator policy, upstream references, and release gates.
- Updated README, ROADMAP, and architecture docs to keep LiteRT-LM and Compiled Model API paths separate and define future ASR, vision, and embedding integration requirements.

### Verification
- Run #54 failed at Kotlin compilation before lint and unit tests.
- Fixes and documentation have been pushed to the same PR branch; the resulting Actions run is pending.
- No local Gradle build/lint/unit tests were run in this environment.
- No optional non-LLM model was downloaded or integrated.
- No real Gemma inference, offline-after-download, accelerator residency, or Pixel 6 performance measurement was performed.

### Next priority
- Verify the next CI run on the latest PR head. Fix subsequent failures only from actual logs.
- Once build passes, execute lint and JVM tests, then add SQLite instrumentation coverage.
- Select the first non-LLM task only after comparing official LiteRT sample models and licenses against Pixel 6 resource limits.

- Added a GitHub Actions concurrency group keyed to workflow plus PR number/ref, with superseded runs cancelled automatically. This prevents one CI run per intermediate file commit from competing for resources; the newest PR head remains the authoritative verification target.

## 2026-11-07 — Merge Android CI and LiteRT-LM compatibility baseline

### Repository checkpoint
- Rechecked repository metadata, default branch, branches, open pull requests/issues, recent main commits, and Actions runs.
- `main` advanced from `7d384b6d6e3f9c242685bd84d01dd0bfebfbc7c3` to merge commit [143a8a6](https://github.com/abdulraheemnohri/NEXORA-AI/commit/143a8a6586c44ecfe4a1da7907a34c07e9264d3b).
- PR [#2](https://github.com/abdulraheemnohri/NEXORA-AI/pull/2) was reviewed, marked ready, and squash-merged after its exact head passed CI.
- PR #1 remains a draft. After the merge, its branch is 42 commits ahead and 9 behind `main`, and GitHub reports it as not mergeable. It is intentionally not merged or force-updated.

### Delivered
- Merged typed Kotlin compiler options for Kotlin 2.3.21 while keeping Android bytecode at JVM 17.
- Merged JDK 21 CI runtime configuration for the pinned LiteRT-LM dependency.
- Merged the LiteRT-LM streaming fix using `Message.toString()`.
- Merged Android lint into the CI workflow and Google AI Edge guidance that keeps LiteRT-LM and non-LLM Compiled Model API workloads separate.
- Confirmed the pinned LiteRT-LM v0.18.1 `Message.toString()` implementation returns `contents.toString()`; it is text extraction, not an assumed `Message.text` property.

### Files included in merged PR #2
- `.github/workflows/android-ci.yml`
- `app/build.gradle.kts`
- `app/src/main/java/com/nexora/ai/ai/LiteRtLocalModelRuntime.kt`
- `app/src/main/java/com/nexora/ai/data/LocalChatDatabase.kt`
- `app/src/main/java/com/nexora/ai/ui/NexoraHome.kt`
- `README.md`, `ROADMAP.md`
- `docs/ARCHITECTURE.md`, `docs/GOOGLE_AI_EDGE_INTEGRATION.md`, `docs/DAILY_PROGRESS.md`

### Verification
- GitHub Actions run [#62](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42179552385) on PR head `3f69ed7f9fcf03e7e3b3a469fe169b98232197fd`: **debug APK assembly passed, Android lint passed, JVM unit tests passed**.
- Post-merge main workflow [#63](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42286720414) was triggered on merge commit `143a8a6586c44ecfe4a1da7907a34c07e9264d3b`; it was still in progress at this log checkpoint.
- No local Gradle build was run: this environment has no project Gradle wrapper or installed Gradle/Android SDK.
- No real Gemma download, inference, offline-after-download, instrumentation, or physical Pixel 6 memory/thermal verification was performed.
- Reviewed the merged diff for secrets, model weights, mock inference, unsafe tool execution, and misleading device claims. No model weights or secrets were added; automatic LiteRT-LM tool calling remains disabled; Pixel 6 accelerator/performance claims remain explicitly unverified.

### Commit / PR
- Merge commit: [143a8a6586c44ecfe4a1da7907a34c07e9264d3b](https://github.com/abdulraheemnohri/NEXORA-AI/commit/143a8a6586c44ecfe4a1da7907a34c07e9264d3b)
- Merged PR: [#2](https://github.com/abdulraheemnohri/NEXORA-AI/pull/2)
- Follow-up documentation commit: pending.

### Next priority
- Reconcile PR #1 conversation-history and generation-settings changes against the new `main` without force-pushing or overwriting its existing branch.
- Resolve overlap in the LiteRT-LM runtime, Compose UI, Gradle configuration, and CI workflow on a fresh feature branch; then rerun build, lint, and tests.
- Keep the Gradle wrapper, Android instrumentation, real model inference, and Pixel 6 validation as explicit release gates.


## 2026-11-07 — LiteRT-LM native callback lifecycle hardening

### Repository checkpoint
- Rechecked repository metadata, main, all branch heads, open issues, open PRs, recent commits, and recent Actions runs before editing.
- Main was at 3e95c9d; no standalone open issues were returned. Draft PR [#1](https://github.com/abdulraheemnohri/NEXORA-AI/pull/1) remains open on feature/chat-history-replay. The branch is 42 commits ahead and 10 behind main and compares as diverged; it was not force-updated or merged.
- PR [#2](https://github.com/abdulraheemnohri/NEXORA-AI/pull/2) is merged. PR-head run [#62](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42179552385) and post-merge main run [#64](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42287012972) both passed debug APK assembly, Android lint, and JVM unit tests.

### Delivered on fix/litertlm-native-callback-lifecycle
- Replaced the LiteRT-LM Flow overload with the pinned v0.18.1 callback overload and an app-owned callbackFlow bridge.
- Added a native completion gate. If a collector is cancelled, the UI stops receiving chunks, but the coroutine waits non-cancellably for onDone / onError before releasing the generation mutex. This prevents the runtime from reusing a conversation or unloading the engine while the native request is still active.
- Moved generation and conversation creation off the main thread with flowOn(Dispatchers.IO).
- Explicitly set automaticToolCalling = false for every created conversation.
- Added a JVM regression test proving cancellation cleanup remains blocked until the native completion signal arrives.
- Corrected LiteRT-LM documentation that still referenced the nonexistent Message.text property and the built-in Flow overload.

### Files changed
- app/src/main/java/com/nexora/ai/ai/LiteRtLocalModelRuntime.kt
- app/src/test/java/com/nexora/ai/ai/NativeInferenceCompletionTest.kt
- README.md
- ROADMAP.md
- docs/ARCHITECTURE.md
- docs/LITERT_LM_INTEGRATION.md
- docs/DAILY_PROGRESS.md

### API and source verification
- Inspected Google LiteRT-LM v0.18.1 Conversation.kt, Engine.kt, Message.kt, and native runtime/conversation/conversation.h.
- Confirmed the callback overload accepts MessageCallback and maxOutputToken; the pinned Message.toString() returns contents.toString().
- Confirmed the v0.18.1 Flow overload has an empty awaitClose {} block (also tracked in upstream [issue #2718](https://github.com/google-ai-edge/LiteRT-LM/issues/2718)).
- Confirmed the pinned native Conversation::CancelProcess() documentation warns that the session is poisoned and cannot safely be reused. The implementation therefore drains to callback completion rather than invoking native cancellation.
- These are source/API checks, not physical-device inference evidence.

### Verification actually run
- Pre-change baseline: main Actions run [#64](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42287012972) passed debug APK assembly, Android lint, and JVM unit tests.
- No local Gradle command was run: the repository has no Gradle wrapper and this execution environment has no installed Gradle or Android SDK.
- Final PR-head run [#66](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42291399653) passed debug APK assembly, Android lint, and JVM unit tests, including the new cancellation-gate regression test.
- No Gemma download, real inference, offline verification, Android instrumentation, or physical Pixel 6 validation was run.

### Review and safety
- No new dependency, model weights, secrets, cloud inference, or external service was added.
- Native cancellation is not advertised as supported; cancellation only stops downstream delivery and waits for native completion.
- Automatic tool calling is explicitly disabled; no tool side effects were introduced.
- No performance, RAM, thermal, or device-success claims were added.

### Commit / PR
- Feature branch: fix/litertlm-native-callback-lifecycle.
- Source commit: [7ff0a34](https://github.com/abdulraheemnohri/NEXORA-AI/commit/7ff0a34c10804b24bd5dc83d66c21ffec6ad3c3b).
- Documentation commits: [767826f](https://github.com/abdulraheemnohri/NEXORA-AI/commit/767826f0085930d932410652a53f2c2f8840795d) and [b016134](https://github.com/abdulraheemnohri/NEXORA-AI/commit/b016134aad097fb0b2adacedbafbc0180d2d8729).
- Draft PR: [#3 — Harden LiteRT-LM callback cancellation and lifecycle](https://github.com/abdulraheemnohri/NEXORA-AI/pull/3).
- Initial run [#65](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42291255324) built the source commit successfully but was superseded during lint by the documentation update. Final-head run [#66](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42291399653) on b016134 completed successfully: debug APK assembly, Android lint, and JVM unit tests all passed.

### Blockers
- Gradle wrapper and local Android SDK/build environment remain absent.
- Real Gemma inference and Pixel 6 measurements require the physical target device and the pinned model artifact.
- PR #1 needs conflict-safe reconciliation; its existing branch was left untouched.

### Next priority
- Verify this callback-lifecycle change with branch CI.
- Reconcile PR #1 history/persistence work onto a fresh branch from current main, preserving its existing branch and resolving overlapping runtime/UI changes deliberately.
- Then add Android instrumentation for local database and model-runtime lifecycle before attempting real Pixel 6 inference.


## 2026-11-08 — Reproducible Gradle 8.13 wrapper

### Repository checkpoint
- Rechecked repository metadata, current `main`, branches, open issues, pull requests, recent commits, and Actions runs.
- Main was at `b399c6a9c370a8dea98f2475f9ee021164c14d19`; no standalone open issues were returned. Main run [#68](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42385336171) passed debug APK assembly, Android lint, and JVM unit tests.
- LiteRT-LM lifecycle PR [#3](https://github.com/abdulraheemnohri/NEXORA-AI/pull/3) is merged. Conversation-history PR [#4](https://github.com/abdulraheemnohri/NEXORA-AI/pull/4) remains draft; run [#76](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42411286786) passed its configured checks, but Android instrumentation and device verification remain outstanding. Original PR #1 was left untouched.

### Delivered on `build/gradle-wrapper-8.13`
- Added the official Gradle 8.13 wrapper JAR and generated POSIX/Windows launch scripts from the Gradle `v8.13.0` source tag.
- Pinned the official Gradle 8.13 binary distribution SHA-256 and enabled distribution URL validation.
- Switched Android CI to run `./gradlew` for debug APK assembly, lint, and JVM unit tests; CI validates the wrapper JAR before executing it.
- Added Windows 10/11, Linux, macOS, and Android Studio build instructions.
- Updated README, roadmap, architecture, and this engineering log.

### Files changed
- `gradle/wrapper/gradle-wrapper.jar`
- `gradle/wrapper/gradle-wrapper.properties`
- `gradlew`
- `gradlew.bat`
- `.github/workflows/android-ci.yml`
- `docs/BUILDING.md`
- `README.md`
- `ROADMAP.md`
- `docs/ARCHITECTURE.md`
- `docs/DAILY_PROGRESS.md`

### Verification actually run
- Initial wrapper CI run [#77](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412128803) correctly validated the wrapper JAR, then failed because the properties file had an extra escape in `distributionUrl`. The failure was diagnosed from the actual Gradle wrapper exception and fixed in commit [`6ef64a9`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/6ef64a9af7ab8551f625f363532033944de9de45).
- Corrected wrapper CI run [#78](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412178384) passed debug APK assembly, Android lint, and JVM unit tests. The setup action reported the wrapper JAR SHA-256 as `81a82aaea5abcc8ff68b3dfcb58b3c3c429378efd98e7433460610fecd7ae45f`, matching Gradle's official checksum reference.
- The successful wrapper-based build proves the wrapper could download and launch the pinned distribution; no local Gradle invocation was possible because this environment has no installed Gradle or Android SDK.
- No model weights, secrets, cloud AI APIs, Firebase, Docker, alternate inference engines, or inference code were added. No Gemma download, real inference, offline-after-download, Android instrumentation, or physical Pixel 6 verification was run.

### Commit / PR
- Initial wrapper commit: [`6170ef1`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/6170ef14804faffba7afa0270ec4656533cbe3ef).
- URL-escape correction: [`6ef64a9`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/6ef64a9af7ab8551f625f363532033944de9de45).
- Draft PR: [#5 — Add verified Gradle 8.13 wrapper and reproducible build entrypoints](https://github.com/abdulraheemnohri/NEXORA-AI/pull/5). Run [#78](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412178384) passed on source head `6ef64a9`; final PR-head run [#79](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412356371) also passed wrapper validation, debug APK assembly, Android lint, and JVM unit tests on `3205976`.

### Next priority
- Complete and review PR #5, then reconcile the conversation-history work from PR #4 against the wrapper-enabled main without force-pushing either existing branch.
- Add Android instrumentation for database restore/order/cascade deletion and lifecycle behavior before claiming full conversation-history validation.
- After those gates, verify actual Gemma 4 E2B download, loading, multi-turn inference, offline behavior, and Pixel 6 memory/thermal performance on the physical device.


## 2026-11-08 — Gradle wrapper merged and repository status reconciled

### Repository checkpoint
- Re-inspected main, all branch heads, open issues, recent commits, open PRs, and available Actions/CI results before this update.
- Main advanced from `b399c6a9c370a8dea98f2475f9ee021164c14d19` to merge commit [`0afe596`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/0afe596566fb878e32f6aba4cc57aed687ffbf3f) through PR [#5](https://github.com/abdulraheemnohri/NEXORA-AI/pull/5).
- No standalone open issues were returned. Open PRs #1 and #4 remain; #5 is merged.
- PR #4's prior head is `16bce03e3b5889b6fa39812a1ef66e4893c0cd56`. After the wrapper merge it is 31 commits ahead / 1 behind and GitHub reports it as not mergeable. This is a reconciliation blocker, not permission to force-push.
- Original PR #1 remains 42 commits ahead / 12 behind and is preserved. All existing branches were retained.

### Delivered
- Completed the Gradle 8.13 wrapper increment in PR #5 and squash-merged it into main.
- The wrapper pins the official Gradle 8.13 distribution checksum; CI validates the official wrapper JAR and invokes the checked-in wrapper for APK assembly, Android lint, and JVM unit tests.
- Windows 10/11, Linux, macOS, and Android Studio build instructions are included in `docs/BUILDING.md`.
- Updated this status record and aligned README/Roadmap with the merged state and next integration blocker.

### Files delivered by merged PR #5
- `.github/workflows/android-ci.yml`
- `gradle/wrapper/gradle-wrapper.jar`
- `gradle/wrapper/gradle-wrapper.properties`
- `gradlew`
- `gradlew.bat`
- `docs/BUILDING.md`
- `README.md`
- `ROADMAP.md`
- `docs/ARCHITECTURE.md`
- `docs/DAILY_PROGRESS.md`

### Verification actually run
- Latest exact PR-head Actions run [#80](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412475976) on `17cea7617a7c55cebf8f812be624b588dada3efd` completed successfully: wrapper validation, debug APK assembly, Android lint, and JVM unit tests all passed.
- Earlier wrapper runs #78 and #79 also passed; run #77 exposed the malformed distribution URL and the correction was verified by later runs.
- Post-merge combined status lookup for `0afe596` returned no status entries, and no PR-triggered workflow run was returned for the merge commit. This report therefore claims the exact PR-head CI pass, not an independently verified post-merge main CI pass.
- No local Gradle build/lint/test commands were run because this environment has no local Gradle installation or Android SDK.
- No Gemma model download/load/inference, offline-after-download test, Android instrumentation, or physical Pixel 6 memory/thermal validation was performed.

### Review and safety
- Reviewed the wrapper/CI/documentation scope. No application inference engine, model weights, secrets, permissions, cloud AI dependency, Firebase, Docker, Ollama, llama.cpp, or external inference server was added.
- Wrapper JAR and distribution checksums are recorded in the build documentation.
- PR #5 was marked ready after its exact head passed CI and was squash-merged; no force-push or branch deletion was performed.
- The merged wrapper branch is retained rather than deleting any branch during this run.

### Commit / PR
- Merge commit: [`0afe596566fb878e32f6aba4cc57aed687ffbf3f`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/0afe596566fb878e32f6aba4cc57aed687ffbf3f).
- Merged PR: [#5 — Add verified Gradle 8.13 wrapper and reproducible build entrypoints](https://github.com/abdulraheemnohri/NEXORA-AI/pull/5).
- Documentation reconciliation branch: `docs/record-gradle-wrapper-merge` (this update).

### Blockers and next priority
- Port the conversation-history/replay implementation from PR #4 onto a fresh branch based on current main, preserving both PR #4 and original PR #1.
- Add Android instrumentation for SQLite conversation restore, ordering, cascade deletion, and native-session lifecycle before claiming full history validation.
- Then verify actual Gemma 4 E2B inference, offline operation, and Pixel 6 resource behavior on the physical device.


## 2026-11-08 — Wrapper-main conversation history port and SQLite instrumentation

### Repository checkpoint
- Re-inspected the current `main`, branch heads, open issues, open PRs, recent commits, and available Actions results before editing.
- Main is based on merge commit `da096a0a1e86ff6c5a810aa56000ee8145bad0cd` (PR #6). PR #6's exact head run [#82](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42413003504) passed wrapper validation, debug APK assembly, Android lint, and JVM unit tests.
- PR #4's previous head `16bce03e3b5889b6fa39812a1ef66e4893c0cd56` was 31 commits ahead / 2 behind after PR #6 and was not mergeable. Original PR #1 remains 42 ahead / 12 behind. Neither existing branch was changed or deleted.

### Delivered on `integration/chat-history-wrapper-main`
- Ported the local conversation history and generation settings source from the existing integration branch onto a fresh branch created directly from the wrapper-enabled main.
- Preserved the callback-safe LiteRT-LM adapter, explicit `automaticToolCalling = false`, 16-message / 12,000-character replay bounds, and two-session LRU cache.
- Added AndroidX instrumentation dependencies and emulator CI execution using the Android Emulator Runner.
- Added `LocalChatDatabaseInstrumentedTest` for database reopen persistence, chronological message ordering, recent-conversation ordering, and SQLite foreign-key cascade deletion.
- Updated README, ROADMAP, architecture, LiteRT-LM integration, local data safety, and this daily progress record.

### Files changed
- `app/src/main/java/com/nexora/ai/ai/LocalModelRuntime.kt`
- `app/src/main/java/com/nexora/ai/ai/ConversationHistoryPolicy.kt`
- `app/src/main/java/com/nexora/ai/ai/GenerationSettings.kt`
- `app/src/main/java/com/nexora/ai/ai/LiteRtLocalModelRuntime.kt`
- `app/src/main/java/com/nexora/ai/data/ChatRepository.kt`
- `app/src/main/java/com/nexora/ai/data/LocalChatDatabase.kt`
- `app/src/main/java/com/nexora/ai/ui/NexoraViewModel.kt`
- `app/src/main/java/com/nexora/ai/ui/NexoraHome.kt`
- `app/src/test/java/com/nexora/ai/ai/ConversationHistoryPolicyTest.kt`
- `app/src/test/java/com/nexora/ai/ai/GenerationSettingsTest.kt`
- `app/src/androidTest/java/com/nexora/ai/data/LocalChatDatabaseInstrumentedTest.kt`
- `app/build.gradle.kts`, `.github/workflows/android-ci.yml`
- `README.md`, `ROADMAP.md`, `docs/ARCHITECTURE.md`, `docs/LITERT_LM_INTEGRATION.md`, `docs/LOCAL_DATA_AND_AGENT_SAFETY.md`, `docs/DAILY_PROGRESS.md`

### Verification actually run
- Inspected the ported Kotlin source, SQLite schema, foreign-key configuration, runtime replay path, and CI workflow.
- Existing PR #4 exact head run [#76](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42411286786) passed debug APK assembly, Android lint, and JVM unit tests on the previous main base. It does not validate this wrapper-main port or the new instrumentation tests.
- Opened draft PR [#7](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7) from `integration/chat-history-wrapper-main`.
- Initial exact-head run #84 was cancelled after a documentation-only follow-up commit. Run #85 was subsequently cancelled when the final progress-record update superseded its head; run #87 was queued on an intermediate documentation head and is also superseded by this final documentation-only update.
- The final PR head triggers a fresh workflow with the emulator instrumentation step. No build, lint, JVM test, or emulator instrumentation pass is claimed until that exact-head run completes.
- No local Gradle command was run in this environment. No Gemma inference, offline-after-download, or physical Pixel 6 verification was performed.

### Safety and constraints
- No model weights, secrets, new inference engines, cloud AI APIs, Firebase, Docker, Ollama, llama.cpp, or external Python inference service were added.
- No new Android permissions were added. SQLite remains app-private. Destructive conversation deletion still requires explicit confirmation.
- No PR #1 or PR #4 branch was force-pushed, overwritten, or deleted.

### Commit / PR
- Base: `da096a0a1e86ff6c5a810aa56000ee8145bad0cd`.
- Branch: `integration/chat-history-wrapper-main`.
- Pull request: [#7 — Restore local conversations and add SQLite instrumentation](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7), draft; exact-head run #84 pending.

### Blockers and next priority
- Wait for the exact new PR-head CI, including the emulator job. Fix only failures reproduced by the actual logs.
- If emulator CI passes, review and merge the wrapper-main history port; keep the original PR #1 and PR #4 branches as preserved history until no unique work remains.
- Then validate real Gemma multi-turn replay, offline operation, callback drain, and Pixel 6 memory/thermal behavior on physical hardware.


## 2026-11-09 — Repair Android emulator CI prerequisites

### Repository checkpoint
- Re-inspected the current default branch, open issues, recent commits, every branch head, open pull requests, and the latest GitHub Actions runs before editing.
- main is da096a0a1e86ff6c5a810aa56000ee8145bad0cd (PR #6 merge). Main workflow run [#83](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42477322655) completed successfully.
- No standalone open issues were returned. Open PRs: [#7](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7) (draft), [#4](https://github.com/abdulraheemnohri/NEXORA-AI/pull/4), and [#1](https://github.com/abdulraheemnohri/NEXORA-AI/pull/1).
- PR #7 branch integration/chat-history-wrapper-main was at 005e100eb4c232517ca0c93fa757053c6bb4b390 (28 commits ahead / 0 behind main). PR #4 branch integration/local-conversation-history was 31 ahead / 2 behind; PR #1 branch feature/chat-history-replay was 42 ahead / 13 behind.
- Other branch heads were also checked: build/gradle-wrapper-8.13 (4 ahead / 2 behind), docs/record-gradle-wrapper-merge (3 ahead / 1 behind), fix/litertlm-native-callback-lifecycle (4 ahead / 3 behind), and fix/main-ci-kotlin-compiler-options (17 ahead / 5 behind). Every non-main branch has unique commits; all were preserved.

### CI diagnosis
- PR #7 exact-head Actions run [#88](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42477644347) completed with failure.
- Debug APK assembly, Android lint, and JVM unit tests all passed. The Android instrumentation test command never ran because the API 35 emulator remained ADB-offline and the emulator runner timed out after 600 seconds.
- The actual log reports that the runner user did not have permission to use /dev/kvm; the emulator therefore started without hardware acceleration. This is an emulator-host configuration failure, not a failing SQLite assertion.
- The Android Emulator Runner upstream README documents the KVM udev permission rule for Ubuntu runners: https://github.com/ReactiveCircus/android-emulator-runner#running-hardware-accelerated-emulators-on-linux-runners.

### Delivered on integration/chat-history-wrapper-main
- Added an explicit KVM udev rule and reload/trigger sequence before starting the API 35 emulator.
- Added read/write/existence preflight checks for /dev/kvm so missing host acceleration is reported immediately.
- Set disable-linux-hw-accel: false and an explicit 600-second emulator boot timeout; the job no longer silently accepts the extremely slow software-emulation fallback.
- Updated README, roadmap, build instructions, and this engineering log to distinguish the failed emulator startup from test execution.

### Files changed
- .github/workflows/android-ci.yml
- README.md
- ROADMAP.md
- docs/BUILDING.md
- docs/DAILY_PROGRESS.md

### Verification actually run
- Inspected the exact PR #7 workflow, emulator job log, and Android instrumentation source. The instrumentation source contains real Android-context SQLite reopen, ordering, recent-conversation ordering, and cascade-delete tests.
- Run #88 verified APK assembly, lint, and JVM unit tests; it did not execute Android instrumentation.
- The KVM workflow correction is committed to the existing PR #7 branch in this increment; its new exact-head Actions result is not yet available at the time of this record. No instrumentation pass is claimed.
- No local Gradle build/lint/test was run in this automation environment. No real Gemma download/load/inference, offline-after-download, or physical Pixel 6 verification was performed.

### Safety and preservation
- No model weights, secrets, dependencies, Android permissions, inference engines, cloud AI APIs, Firebase, Docker, or external inference services were added.
- No branch was force-pushed, overwritten, or deleted. PR #1 and PR #4 remain untouched.

### Commit / PR
- Updated branch: integration/chat-history-wrapper-main.
- Pull request: [#7 — Restore local conversations and add SQLite instrumentation](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7).
- CI fix commit: [35f5412](https://github.com/abdulraheemnohri/NEXORA-AI/commit/35f54127a16ad2c9df140ce29c95f80cef92d3f5). Exact-head Actions run [#89](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42522773908) was still in progress when this progress record was corrected; this documentation-only follow-up triggers a fresh final-head run, so no instrumentation pass is claimed until that run completes.

### Blockers and next priority
- Wait for the new exact-head CI run. Confirm the KVM preflight succeeds, the emulator reaches sys.boot_completed=1, and all SQLite instrumentation tests actually execute and pass.
- If the runner still lacks KVM, do not increase the timeout or claim the tests passed; select a runner with documented virtualization support after inspecting the next failure.
- After required CI passes, review the PR #7 diff and merge only after conflict checks. Then validate real Gemma multi-turn replay, offline behavior, and Pixel 6 memory/thermal behavior on physical hardware.

## 2026-11-10 — Merge local conversation history and stabilize Android emulator CI

### Repository checkpoint
- Re-inspected the default branch, standalone open issues, recent commits, every branch head, open pull requests, and the latest Actions runs before edits.
- Current `main`: [`651a129`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/651a129ad0b0a9537e5e56decbd8fdf791ac932c), merge of PR #8. PR #7 is also merged as [`9729bcf`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/9729bcf9b03cf4da0aa96a20accb3dad1b9440c8).
- No standalone open issues. Open PRs are #1 and #4; both remain draft and untouched.
- Inspected all nine branch heads. PR #1 and #4 branches still contain unique, diverged commits and remain preserved. The merged PR #7 and #8 branches are no longer ahead of main, but were retained because no branch-delete action is available through the connected GitHub operations.

### Delivered
- Merged PR #7: local conversation history picker and startup restoration; up to 500 stored messages; bounded 16-message / 12,000-character transcript replay via pinned LiteRT-LM v0.18.1; two-entry native conversation LRU; local output-token settings (256 / 512 / 1,024 / 2,048); confirmation-gated deletion with SQLite cascade and cached-session cleanup.
- Reviewed the PR #7 source, SQLite schema, replay policy, Compose settings/history UI, tests, Android manifest, and dependency changes. No new Android permissions, model weights, secrets, or inference engines were introduced.
- Diagnosed post-merge main run #91: APK assembly, lint, and JVM unit tests passed, but the KVM preflight failed twice because the Ubuntu 26.04 hosted runner did not expose `/dev/kvm`; emulator instrumentation was skipped.
- Merged PR #8: pinned the workflow to stable Ubuntu 24.04 and added explicit character-device and read/write checks with clear KVM failure diagnostics. Hardware acceleration remains required; no silent software fallback is accepted.

### Verification actually run
- PR #7 exact-head Actions run [#90](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42522885207): debug APK assembly, Android lint, JVM unit tests, KVM preflight, emulator boot, and all three API 35 SQLite instrumentation tests passed.
- PR #8 exact-head Actions run [#92](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42691929272): debug APK assembly, lint, JVM unit tests, KVM preflight, emulator boot, and all three SQLite instrumentation tests passed on Ubuntu 24.04.
- Post-merge main run [#94](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42692535230) completed successfully on Ubuntu 24.04. Debug APK assembly, lint, JVM unit tests, KVM preflight, emulator boot, and all three API 35 SQLite instrumentation tests passed.
- No local Gradle build was run in this automation environment. No Gemma model download, native inference, offline-after-download, callback cancellation test, or physical Pixel 6 test was performed.

### Files changed in the documentation follow-up
- `README.md`
- `ROADMAP.md`
- `docs/DAILY_PROGRESS.md`
- `docs/BUILDING.md`
- `docs/LITERT_LM_INTEGRATION.md`
- `docs/LOCAL_DATA_AND_AGENT_SAFETY.md`

### Safety and preservation
- Runtime remains native Kotlin + Jetpack Compose with Google's LiteRT-LM v0.18.1 only for Gemma inference. No Ollama, llama.cpp, Python inference server, mandatory cloud AI API, Firebase, or Docker was introduced.
- No model weights, secrets, or new Android permissions were added. App backup remains disabled; conversation storage remains app-private; deletion requires explicit confirmation.
- No force-push or branch deletion was performed. PR #1 and #4 branches remain preserved. Merged PR #7 and #8 branches remain present because branch deletion is not exposed.

### Commit / PR
- PR #7: [conversation history and SQLite instrumentation](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7), merged as `9729bcf`.
- PR #8: [stable Ubuntu 24.04 Android CI runner](https://github.com/abdulraheemnohri/NEXORA-AI/pull/8), merged as `651a129`.
- This documentation follow-up is on `docs/record-2026-11-10-engineering`; its PR is created after the files are committed.

### Blockers and next priority
- Next product priority is physical Pixel 6 validation of real Gemma 4 E2B load, multi-turn replay, offline behavior, cancellation/drain, peak RAM, sustained CPU, and thermal behavior. Emulator CI is not a substitute for target-device verification.


## 2026-11-10 — Harden Gemma artifact finalization and add downloader instrumentation

### Repository checkpoint
- Re-inspected `main`, open issues, recent commits, open PRs, every branch head, and relevant Actions evidence before this increment.
- Current `main` at the start of this increment was PR #9 merge `2bfaae7e18e70a37255cfd0e442c132252a053e8`. PR #9 documentation-only exact-head run [#96](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42693283140) passed APK assembly, lint, JVM tests, KVM preflight, emulator boot, and the three existing SQLite instrumentation tests.
- PRs #1 and #4 remain open and contain unique diverged commits. No standalone open issues were returned. All branches were retained.

### Delivered on `test/gemma-model-downloader-integrity`
- Refactored the pinned Gemma downloader to accept an internal immutable artifact specification and injectable `HttpURLConnection` factory so the Android test suite can exercise real file/hash logic without downloading model weights or mocking inference.
- Enforced HTTPS on the final connection URL after redirect handling.
- Require successful deletion of invalid existing model files and stale partial files before beginning a new transfer.
- Keep exact byte-count and SHA-256 validation, `fsync` before publication, and use `Files.move(..., ATOMIC_MOVE, REPLACE_EXISTING)` to expose only a verified artifact.
- Added six API 35 instrumentation cases: verified install/progress, checksum mismatch, truncated transfer with unknown content length, oversized transfer with unknown content length, corrupt-existing-file replacement, and HTTPS downgrade rejection.
- Updated README, roadmap, model setup, build instructions, and this progress record. Corrected stale model setup notes about transcript replay and output-token limits.

### Files changed
- `app/src/main/java/com/nexora/ai/ai/Gemma4E2BModelDownloader.kt`
- `app/src/androidTest/java/com/nexora/ai/ai/Gemma4E2BModelDownloaderInstrumentedTest.kt`
- `README.md`, `ROADMAP.md`, `docs/MODEL_SETUP.md`, `docs/BUILDING.md`, `docs/DAILY_PROGRESS.md`

### Verification actually run
- Source and test changes were inspected; no local Gradle build was available/run in this environment.
- Existing post-merge main run [#94](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42692535230) passed the prior three SQLite instrumentation tests, but predates this downloader change.
- Exact PR-head Actions run [#97](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42806338931) passed debug APK assembly, Android lint, JVM unit tests, KVM preflight, emulator boot, and all nine combined instrumentation tests (three SQLite + six downloader cases). The run log confirms `Starting 9 tests` / `Finished 9 tests` and `BUILD SUCCESSFUL`.
- This progress-record update is documentation-only and will trigger a fresh exact-head workflow; run #97 validates source head `c4c645b68e8c539f654534b13313d05034ff7b78`, not the follow-up documentation commit.
- No live 2.58 GB download, real LiteRT-LM/Gemma inference, offline-after-download test, or physical Pixel 6 verification was performed.

### Safety and constraints
- The production URL, revision, expected bytes, and SHA-256 remain unchanged. No model weights or secrets were added.
- The production connection still uses standard Android/JVM HTTPS `HttpURLConnection`; the injected connection factory is internal and used only by tests.
- No new permissions, cloud services, Firebase, Docker, Ollama, llama.cpp, or external Python inference server were introduced.
- No force-push, branch deletion, or modification of PR #1/#4 was performed.

### Commit / PR
- Base: `2bfaae7e18e70a37255cfd0e442c132252a053e8` (PR #9 merge).
- Branch: `test/gemma-model-downloader-integrity`.
- Pull request: [#10 — Harden Gemma download integrity and add instrumentation](https://github.com/abdulraheemnohri/NEXORA-AI/pull/10), draft.
- Exact source-head CI: [run #97](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42806338931), passed all configured jobs.

### Blockers and next priority
- Confirm the new documentation-only exact-head workflow remains green, then review PR #10's final diff and merge only after the required checks pass.
- Next product gate remains physical Pixel 6 verification of the real 2.58 GB model transfer, LiteRT-LM engine initialization, multi-turn inference, offline operation, callback drain, and memory/thermal behavior. Emulator fixtures are not a substitute for device validation.


## 2026-11-11 — Permissioned local conversation search

### Repository checkpoint
- Re-inspected repository metadata, current `main`, standalone open issues, open pull requests, recent commits, all branch heads, the main tree, and recent GitHub Actions before editing.
- `main` was `ece0de6d18cb25901eb3d842283474030335181d`; main Actions run [#100](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42809688030) completed successfully, including debug APK assembly, Android lint, JVM unit tests, KVM preflight, emulator boot, and Android instrumentation.
- No standalone open issues were returned. Draft PRs [#1](https://github.com/abdulraheemnohri/NEXORA-AI/pull/1) and [#4](https://github.com/abdulraheemnohri/NEXORA-AI/pull/4) remain open, have no review submissions or inline threads, and are based on older main commits. Their branches contain unique work and were not modified. Twelve branch heads were inspected; none were deleted.
- PRs #9 and #10 are merged. No force-push was performed.

### Delivered on `feat/permissioned-local-search`
- Added a central `AgentToolExecutor` that resolves only registered tools and re-evaluates the existing risk policy immediately before invoking a handler.
- Added one-use approval grants bound to the exact invocation object; grants cannot authorize a different request or be replayed after use.
- Added a real local read-only capability: user-enabled search over saved conversation user/assistant message bodies. System-role messages are excluded. The scan is capped at the latest 2,000 messages and first 12,000 characters per message. It is disabled by default and is manually invoked from a Compose Tools dialog.
- Added query bounds (2–128 characters), a 20-result tool limit, a scan cap of the most recent 2,000 user/assistant messages and first 12,000 characters per message, bounded excerpts, parameterized SQL, and IO-dispatched repository access.
- Added a persistent local setting for enabling/disabling this capability. Disabling it clears the displayed query and results.
- LiteRT-LM automatic tool calling remains disabled. Model output is not converted into tool invocations. No external, destructive, or local-write handler was registered.

### Files changed
- `app/src/main/java/com/nexora/ai/agent/AgentToolExecutor.kt`
- `app/src/main/java/com/nexora/ai/agent/SearchSavedConversationsTool.kt`
- `app/src/main/java/com/nexora/ai/data/LocalChatDatabase.kt`
- `app/src/main/java/com/nexora/ai/data/ChatRepository.kt`
- `app/src/main/java/com/nexora/ai/ui/NexoraViewModel.kt`
- `app/src/main/java/com/nexora/ai/ui/NexoraHome.kt`
- `app/src/test/java/com/nexora/ai/agent/AgentToolExecutorTest.kt`
- `app/src/androidTest/java/com/nexora/ai/data/LocalChatDatabaseInstrumentedTest.kt`
- `README.md`, `ROADMAP.md`
- `docs/ARCHITECTURE.md`, `docs/LOCAL_DATA_AND_AGENT_SAFETY.md`, `docs/DAILY_PROGRESS.md`

### Verification
- Added five JVM tests for disabled-tool denial, read-only execution, destructive approval, exact-invocation binding/one-shot use, and duplicate registration rejection.
- Added three API 35 instrumentation tests for recent-match ordering/result limits, literal SQL wildcard handling, and exclusion of system-role messages.
- No local Gradle build, lint, or tests were run in this environment. Main run #100 is a pre-change baseline, not validation of this branch. Run [#106](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42901017050) for the immediately previous head `ef2ccbacb0433039f582af303db9452600579dae` was superseded and cancelled by a documentation follow-up. Current branch head `a6fe013bd2843b2ec1c782fd27c259c68b79f750` has exact-head run [#107](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42901116868); at last inspection the debug APK build step was in progress and lint, JVM tests, KVM preflight, and instrumentation were still pending. This entry's documentation-only follow-up will trigger a fresh exact-head run; no final CI result is claimed.
- No real Gemma inference, offline-after-download, or physical Pixel 6 verification was performed.

### Review and safety
- No new dependency, model weights, secrets, Android permissions, cloud AI, Firebase, Docker, Ollama, llama.cpp, or external inference server was added.
- The database schema remains version 1; the search query is additive and does not migrate or rewrite user data.
- Search is keyword substring matching, not semantic retrieval. SQLite built-in `lower()` is ASCII case-folding; exact-case non-ASCII substring matching remains available.
- External/destructive/local-write handlers remain unregistered. No automatic or model-originated tool execution is enabled.

### Commit / PR
- Branch: [feat/permissioned-local-search](https://github.com/abdulraheemnohri/NEXORA-AI/tree/feat/permissioned-local-search).
- Initial implementation commit: [b91be17936e039234457c2af75f76e530b74194e](https://github.com/abdulraheemnohri/NEXORA-AI/commit/b91be17936e039234457c2af75f76e530b74194e).
- Safety and documentation follow-ups: [64bd548](https://github.com/abdulraheemnohri/NEXORA-AI/commit/64bd5485263b2df2f19d96040af44987703650dd), [0f68cf5](https://github.com/abdulraheemnohri/NEXORA-AI/commit/0f68cf508f3b6444c4c06634d4839d8eaee9c4a9), and bounded-workload hardening [ef2ccba](https://github.com/abdulraheemnohri/NEXORA-AI/commit/ef2ccbacb0433039f582af303db9452600579dae).
- Draft PR: [#11](https://github.com/abdulraheemnohri/NEXORA-AI/pull/11). Exact-head CI status is checked separately below.

### Next priority
- Review the exact-head CI results and fix any compile, lint, JVM, or emulator instrumentation failures from their logs.
- Add a concrete user-reviewed side-effect tool only after a separate approval UI and exact-argument confirmation tests exist.
- Continue the physical Pixel 6 gates for live Gemma download/load/inference, offline operation, memory, latency, and thermal behavior.


## 2026-11-26 — Android CI KVM fallback and runner diagnostics

### Repository audit
- Re-inspected current main, recent commits, standalone open issues, open PRs, all branch heads, and recent Actions before editing.
- Main remains `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`; no standalone open issues were returned.
- Open PRs: #1, #4, #12, #13, and #14. PR #1/#4 remain divergent and preserved. PR #12 and #13 are drafts; PR #14 is a draft and mergeable, but its exact-head run #172 failed at KVM preflight after APK assembly, lint, and JVM tests passed. No PR was merged or branch deleted.
- PR #6 and #7 are merged; PR #7's current state is closed/merged, so the supplied open-PR checkpoint is outdated.
- Enumerated all 16 branch heads; no force-push or branch deletion occurred.

### Delivered on `fix/android-ci-kvm-fallback`
- KVM setup now logs device presence and access without making a runner KVM permission failure a hard job failure.
- When `/dev/kvm` exists, the step applies a best-effort permission update and prints diagnostics; absent/inaccessible KVM emits a warning.
- `reactivecircus/android-emulator-runner@v2` is configured with `disable-linux-hw-accel: auto`, so the action's own access check chooses hardware acceleration when accessible and software acceleration otherwise.
- The emulator boot timeout is raised to 900 seconds to allow a slower software-accelerated boot.
- Added `docs/ANDROID_CI.md` explaining the gate, fallback, and troubleshooting.
- Corrected the README's stale PR #11 status and linked Android CI documentation.
- Updated the roadmap to mark this CI fallback proposal as pending validation.

### Files
- `.github/workflows/android-ci.yml`
- `README.md`
- `ROADMAP.md`
- `docs/ANDROID_CI.md`
- `docs/DAILY_PROGRESS.md`

### Verification and blockers
- Source audit: completed. The official ReactiveCircus action source confirms `disable-linux-hw-accel: auto` performs a read/write access check on `/dev/kvm` and selects software acceleration when that check fails.
- Run #172: debug APK assembly, Android lint, and JVM tests passed; KVM preflight failed despite `/dev/kvm` showing mode `0666`; instrumentation was skipped. This failure is the reason for the increment.
- Main run #109 remains failed with its build job reported queued; no application compilation failure was established.
- No local Gradle/Android SDK build was run in this environment. The new workflow change is not yet CI-verified; PR #15 is the validation gate.
- No app source, dependency, permission, model artifact, or inference runtime changed. No secret-like content was added.

### Commit / PR
- Base: `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`.
- Branch: `fix/android-ci-kvm-fallback`.
- Draft PR #15: created for review and exact-head CI. Do not merge until the CI fallback and API 35 instrumentation pass.

### Next priority
- Complete PR #15 exact-head CI and confirm API 35 instrumentation can boot using KVM or software fallback.
- Once PR #15 is merged, rerun exact-head CI for PR #14 and review its overlap with PR #12/#13 before integration.
- Physical Pixel 6 Gemma download/load/inference, offline behavior, RAM, latency, and thermal validation remain release gates.


## 2026-11-27 — Android CI fallback verified

### Repository checkpoint
- Re-inspected main, recent commits, open issues, open PRs, branch enumeration, and latest Actions before this merge decision.
- Main remained at `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`; no standalone open issues were returned. The main commit list returned no newer main commit than November 11.
- Open PRs at the checkpoint: #1, #4, #12, #13, #14, and #15. PR #1 and #4 remain divergent and preserved; #12, #13, and #14 remain draft workstreams. PR #6 and #7 are merged. All 16 branch names were enumerated; this connector exposes branch names but not the raw ref SHA for non-PR branches.
- PR #15 was mergeable against main and had no review submissions or inline review threads. The diff was reviewed: workflow fallback plus README, ROADMAP, daily-progress, and CI documentation; no app source, dependencies, permissions, model artifacts, secrets, or inference runtime changes.

### Verification
- Exact-head GitHub Actions run [#173](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45699655051) completed successfully on head `194196c8d42da48e36c1edf45596f6226824678e`.
- Debug APK assembly, Android lint, JVM unit tests, KVM diagnostics, emulator boot, and API 35 instrumentation all passed.
- The logs confirmed `/dev/kvm` was accessible and `disable-linux-hw-accel: auto` selected hardware acceleration (the emulator action reported hardware acceleration not disabled).
- Instrumentation log: `Starting 12 tests` and `Finished 12 tests`; Gradle reported `BUILD SUCCESSFUL`.
- This is CI emulator verification, not physical Pixel 6 testing. No local Gradle build was performed in this environment.
- Previous run [#172](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45480889644) on PR #14 failed at its hard KVM preflight after APK, lint, and JVM tests passed. Run #173 validates the fallback workflow branch; it does not validate PR #14's current head.

### Decision
- PR #15's exact-head CI and conflict review are complete; it is ready for merge.
- No force-push or branch deletion occurred. PR #1 and #4 remain preserved.
- Real Gemma download/load/inference, offline operation, and physical Pixel 6 RAM/latency/thermal verification remain release gates.


## 2026-11-28 — Android Emulator 37.3+ TCG fallback hardening

### Repository audit
- Re-inspected repository metadata, current main, open standalone issues, recent commits, open PRs, every branch ref SHA, and exact-head Actions before editing.
- Main remains `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`; no standalone open issues were returned.
- Open PRs: #1, #4, #12, #13, #14, and #15. PR #1 and #4 remain open and their divergent branches are preserved. PR #6 and #7 are merged; the supplied checkpoint that PR #7 is open is stale.
- Enumerated all 17 branch heads and retrieved each exact ref SHA. No branch was deleted and no force-push was used.
- PR #15 head before this increment was `ab973b6bce1164e11f7acb06612a8bf42c7756e2`; it was mergeable, had no review submissions or inline review threads, and exact-head run #174 was successful.
- Main branch protection could not be read because the GitHub App integration returned HTTP 403 for the protection endpoint. The branch listing reports `protected: false` for main; no protection assumptions are made.

### New finding
- Inspected exact-head run [#174](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45892179396) logs. It ran Android Emulator `37.3.10.0`, found `/dev/kvm` readable/writable, selected hardware acceleration, booted, and completed all 12 API 35 instrumentation tests.
- Important correction: run #174 did **not** exercise the no-KVM software fallback because KVM was available.
- The ReactiveCircus action source confirms `disable-linux-hw-accel: auto` selects `-accel off` when KVM is inaccessible. A recent ExecuTorch CI change reports that Emulator 37.3.10.0 rejects `-accel off` unless `ANDROID_I_WANT_MY_TCG=yes` is set. References: [action source](https://github.com/ReactiveCircus/android-emulator-runner/blob/main/src/main.ts) and [ExecuTorch CI fix](https://github.com/pytorch/executorch/commit/a73bcb5ada28292a72e29517aeb83bd0b2396296).

### Delivered on `fix/android-ci-kvm-fallback`
- Added `.github/scripts/set-emulator-tcg-opt-in.sh`. It exports `ANDROID_I_WANT_MY_TCG=yes` to `GITHUB_ENV` only when the KVM character device is missing or unreadable/unwritable.
- Added `.github/scripts/test-emulator-tcg-opt-in.sh` to exercise both the accessible-character-device and missing-device decisions.
- Added udev settle before the KVM permission check and wired the policy test/helper into Android CI before emulator startup.
- Updated README, ROADMAP, and Android CI documentation to distinguish a passing KVM-enabled run from an unverified no-KVM TCG boot.
- Local shell verification: helper policy tests passed using `/dev/null` as an accessible character device and a missing path as the no-KVM case. This does not simulate an actual emulator boot.

### Files
- `.github/workflows/android-ci.yml`
- `.github/scripts/set-emulator-tcg-opt-in.sh` (new)
- `.github/scripts/test-emulator-tcg-opt-in.sh` (new)
- `README.md`
- `ROADMAP.md`
- `docs/ANDROID_CI.md`
- `docs/DAILY_PROGRESS.md`

### Verification and limitations
- Previous exact-head run [#174](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45892179396) passed debug APK assembly, Android lint, JVM tests, KVM diagnostics, emulator boot, and 12 API 35 instrumentation tests. It used KVM hardware acceleration.
- Local helper tests passed. No Gradle build was run locally; the current source changes are awaiting exact-head CI.
- No no-KVM TCG emulator boot is claimed. The next CI run must exercise the new helper and the regular hardware-available path; a separate forced-TCG run is still needed to verify actual software boot.
- No app source, dependencies, Android permissions, model weights, LiteRT-LM integration, or cloud services were changed. No secrets were introduced.
- No real Gemma inference, offline-after-download, or physical Pixel 6 verification was performed.
- PR #15 remains draft and unmerged pending exact-head CI and a no-KVM TCG boot verification. PR #1 and #4 remain preserved.

### Commit / PR
- PR: [#15](https://github.com/abdulraheemnohri/NEXORA-AI/pull/15).
- Existing branch: `fix/android-ci-kvm-fallback`.
- This commit is appended with a non-force fast-forward update guarded by the previously inspected head SHA.

### Next priority
- Verify an actual Android Emulator 37.3.10.0 TCG boot when KVM is inaccessible, with `ANDROID_I_WANT_MY_TCG=yes`, then rerun exact-head CI.
- Only then consider PR #15 ready to merge.
- After CI stabilization, rerun PR #14 against the updated workflow and coordinate PR #12/#13/#14 overlap before any integration.
- Physical Pixel 6 Gemma download/load/inference, offline operation, RAM, latency, and thermal verification remain release gates.


## 2026-11-29 — Forced no-KVM Android Emulator TCG fallback verified

### Repository audit
- Re-inspected repository metadata, main, recent commits, standalone open issues, open PRs, branch search pagination, PR heads/diffs, reviews, and latest relevant Actions.
- Main remains `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`. No standalone open issues were returned. Recent main history was inspected; the latest main commit remains the November 11 permissioned local-search commit.
- Open PRs are #1, #4, #12, #13, #14, and #15. PR #1 and #4 remain open with divergent work and are preserved. PR #6 and #7 are merged; PR #7 is not open as the supplied checkpoint says.
- Enumerated 17 branch names; the second branch-search page was empty. The connector did not expose raw SHAs for unrelated branch heads. PR #15 head and its exact commit SHA were inspected directly.
- PR #15 head `8c9907d5c4dfcd7702066c99bd5eba14c2fd04f5` is 5 commits ahead of main, zero behind, and mergeable. No review submissions or inline threads were returned. Its seven-file diff was inspected; no application source, dependencies, permissions, model weights, secrets, or inference runtime changes are present.

### Finding and delivery
- Earlier run #174 passed the hardware-accelerated emulator path but did not exercise TCG because KVM was accessible.
- The PR's forced-fallback test temporarily made `/dev/kvm` inaccessible on the ephemeral GitHub runner, then set the Android Emulator 37.3+ TCG opt-in.
- Shell-policy tests passed for both accessible-device and missing-device decisions.
- This increment's validation target is actual software-emulator startup, not just the helper's decision logic.

### Exact-head CI verification
- Run [#176](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46063894301) completed successfully on `8c9907d5c4dfcd7702066c99bd5eba14c2fd04f5`.
- Debug APK assembly: passed.
- Android lint: passed.
- JVM unit tests: passed.
- KVM diagnostics: passed.
- Forced KVM-unavailable step: passed.
- TCG environment-policy test and opt-in: passed.
- Android Emulator 37.3.10.0 boot and API 35 instrumentation: passed; all 12 tests completed.
- This is hosted CI emulator verification, not physical Pixel 6 or Gemma inference validation. No local Gradle build was performed in this environment.

### Documentation and files
- Updated `README.md`, `ROADMAP.md`, `docs/ANDROID_CI.md`, and `docs/DAILY_PROGRESS.md` to record the actual forced-TCG result, replacing the prior pending status.
- CI helper/workflow files remain: `.github/scripts/set-emulator-tcg-opt-in.sh`, `.github/scripts/test-emulator-tcg-opt-in.sh`, and `.github/workflows/android-ci.yml`.

### Commit / PR
- PR [#15](https://github.com/abdulraheemnohri/NEXORA-AI/pull/15), branch `fix/android-ci-kvm-fallback`; source commits [cd7d1bb](https://github.com/abdulraheemnohri/NEXORA-AI/commit/cd7d1bb729b564c5f1b91be3ce2f4c0a2d7ab3e6) and [8c9907d](https://github.com/abdulraheemnohri/NEXORA-AI/commit/8c9907d5c4dfcd7702066c99bd5eba14c2fd04f5).
- The documentation follow-up is being committed on the same focused branch. Its new exact-head CI is the merge gate; PR #15 remains draft until that head validates.

### Security, limitations, and next priority
- No application dependencies, permissions, model artifacts, secrets, or external inference services were added. No force-push, merge, or branch deletion occurred.
- The temporary KVM permission change is confined to the disposable GitHub-hosted runner.
- Real Gemma download/load/inference, offline-after-download, and physical Pixel 6 memory/latency/thermal verification remain release gates.
- Next priority: finish exact-head validation for the documentation follow-up, merge PR #15 only after successful checks and conflict review, then revalidate PR #14 and coordinate the overlapping PR #12/#13/#14 integration.


## 2026-11-30 — Keep forced TCG validation out of normal Android CI

### Repository audit
- Re-read repository metadata, current main, recent commits, standalone open issues, all Git branch refs, open PRs, changed-file lists, PR #15 diff/reviews, and the latest exact-head Actions run before editing.
- Main remains `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`. The main branch endpoint reports `protected: false` and protection disabled; required branch-protection checks are not assumed.
- No standalone open issues were returned.
- Open PRs: #1, #4, #12, #13, #14, and #15. PR #6 and #7 are closed/merged; the supplied checkpoint describing #7 as open is stale.
- Retrieved all 17 `refs/heads/*` names and exact SHAs. PR #1 and #4 remain open, divergent, and preserved. No branch was deleted.
- PR #15 prior head `0bc64698c3852551c22978a00c388ee900d70d99` was 9 commits ahead of main, 0 behind, and GitHub reported it mergeable. It had no submitted reviews or inline review threads.
- PR #12, #13, and #14 have overlapping changes in `NexoraHome.kt`, `NexoraViewModel.kt`, and shared documentation; they remain separate drafts pending coordinated integration.

### Verification checkpoint
- Exact-head Actions run [#178](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46188056189) completed successfully on prior PR #15 head `0bc64698c3852551c22978a00c388ee900d70d99`.
- Debug APK assembly, Android lint, JVM unit tests, KVM diagnostics, forced KVM-unavailable simulation, TCG policy/opt-in, Android Emulator startup, and API 35 instrumentation all passed. The instrumentation suite completed 12 tests.
- Earlier run [#174](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45892179396) validated the hardware-accelerated path; runs #176 and #178 validated forced no-KVM TCG.
- The current execution environment has no checked-out Android SDK/Gradle workspace; no local Gradle build is claimed. The CI evidence above is GitHub-hosted emulator verification, not physical Pixel 6 verification.

### Finding
- Reviewing the full PR #15 workflow diff revealed that the step named "Temporarily simulate unavailable KVM" ran unconditionally for every push/PR workflow. It applied `chmod 0000 /dev/kvm` even when hardware acceleration was available. This made the regular workflow deliberately force the slower TCG path, undermining the purpose of `disable-linux-hw-accel: auto` and increasing CI duration/flakiness.
- The forced no-KVM exercise is valuable regression coverage, but it must not be the default path for every normal CI run.

### Delivered on `fix/android-ci-kvm-fallback`
- Added a boolean `workflow_dispatch` input `force_tcg`, defaulting to `false`.
- Guarded the temporary `chmod 0000 /dev/kvm` step so it runs only for an explicit manual dispatch with `force_tcg=true`.
- Normal push/PR runs now retain KVM availability after best-effort setup. The emulator runner's `auto` mode can use hardware acceleration when accessible; if KVM is genuinely unavailable, the TCG helper still opts in automatically.
- Updated README, ROADMAP, and Android CI documentation to distinguish routine acceleration behavior from the manual forced-TCG regression path.

### Files changed
- `.github/workflows/android-ci.yml`
- `README.md`
- `ROADMAP.md`
- `docs/ANDROID_CI.md`
- `docs/DAILY_PROGRESS.md`

### Security and scope
- No Android app source, runtime dependency, Android permission, model artifact, network endpoint, or inference behavior changed.
- The KVM permission mutation remains limited to an explicitly requested manual run on an ephemeral GitHub-hosted runner.
- No secrets were added. No force-push, merge, or branch deletion occurred.

### Commit / PR and validation
- PR: [#15](https://github.com/abdulraheemnohri/NEXORA-AI/pull/15), branch `fix/android-ci-kvm-fallback`.
- Prior head [`0bc6469`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/0bc64698c3852551c22978a00c388ee900d70d99) passed exact-head run [#178](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46188056189). Follow-up commit [`a0ce53d`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/a0ce53dd191b40025c70f21f6488f56e86966145) makes forced TCG validation manual-only; its exact-head Actions run is pending.
- No local APK, lint, or Gradle test was run in this execution environment.

### Next priority
- Wait for exact-head CI on the guarded workflow change; verify normal PR mode does not execute the forced-KVM step and still completes API 35 instrumentation.
- Keep PR #15 draft until that run passes, then review conflicts and merge without rewriting history.
- Next product release gate remains real Gemma 4 E2B LiteRT-LM download/load/inference, offline behavior, and RAM/latency/thermal measurements on the physical 6 GB Pixel 6.


## 2026-12-01 — Merge validated KVM/TCG fallback

### Repository audit
- Inspected `main`, recent commits, open standalone issues, open PRs, all 17 branch heads with SHAs, and the latest relevant Actions runs before editing.
- Main before integration: `abd66700dd6f7e6f119d84c6cd612aff4c40b71b`; open standalone issues: none.
- Open PRs at audit: #1, #4, #12, #13, #14, and #15. PR #1 and #4 remain preserved. PR #6 and #7 are merged; PR #7 is not open.
- PR #15 head `e33bc59281d6b9a0af2d578c750e38f6ca205fb9` was mergeable, with no review submissions or inline threads. Exact-head run #180 passed.

### Delivered and merged
- Merged PR [#15](https://github.com/abdulraheemnohri/NEXORA-AI/pull/15) by squash as [`705def5`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/705def5d31941520047543f2bf95b9a5887cb6bc).
- KVM setup is best-effort, hardware acceleration remains automatic for normal runs, and the Android Emulator 37.3+ TCG opt-in is enabled only when KVM is unavailable.
- Forced no-KVM TCG regression is manual-only via `workflow_dispatch` input `force_tcg=true`; regular PR/push events do not chmod KVM to `0000`.
- The forced no-KVM run #176 previously booted Android Emulator 37.3.10.0 under TCG and passed all 12 API 35 instrumentation tests. Run #180 on the final PR head also passed APK assembly, lint, JVM tests, KVM checks, and instrumentation.

### Main and verification status
- Main now points to `705def5`.
- Post-merge main run [#46511376395](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46511376395) completed successfully; APK assembly, Android lint, JVM tests, KVM/TCG policy, emulator boot, and API 35 instrumentation passed.
- No local Gradle build was run. The passed build, lint, JVM, and instrumentation checks are GitHub Actions results.
- No real Gemma inference, offline-after-download, or physical Pixel 6 verification is claimed.
- No application code, model weights, Android permissions, dependencies, secrets, or external inference services were introduced by this CI increment.
- PR #15's feature branch remains because branch deletion is not exposed by the available GitHub connector. It is merged and has no unique unmerged work; cleanup was not attempted.

### Next priority
- Reconcile integration and CI for PRs #12 (approved local notes), #13 (MAS-X foundation), and #14 (knowledge vault), avoiding overlapping Compose/ViewModel and documentation changes.
- Then prioritize physical Pixel 6 Gemma 4 E2B download/load/inference, offline behavior, and RAM/latency/thermal measurements.


## 2026-12-02 — Repository audit and CI documentation reconciliation

### Repository audit
- Current main: `705def5d31941520047543f2bf95b9a5887cb6bc`; recent main commit history and current README/ROADMAP/CI/progress were inspected.
- Open standalone issues: none.
- Open PRs: #1, #4, #12, #13, #14, and #16. PR #1 and #4 remain draft and preserved. PR #15 is merged; PR #6 and #7 are merged.
- All 18 branch refs and their exact head SHAs were retrieved from the GitHub branches endpoint. Main is reported unprotected. No branch was deleted or rewritten.
- Branch heads (short): build/gradle-wrapper-8.13 `17cea761`; docs/ci-fallback-merge-2026-12-01 `0735dfd4`; docs/record-2026-11-10-engineering `f4a6e401`; docs/record-gradle-wrapper-merge `f8fae1c1`; feat/approved-local-notes `46a95f30`; feat/local-knowledge-ingestion `695df343`; feat/local-knowledge-vault `ece0de6d`; feat/masx-core-foundation `f9b5ce9f`; feat/permissioned-local-search `6547f56d`; feature/chat-history-replay `6f1397d0`; fix/android-ci-kvm-fallback `e33bc592`; fix/android-ci-stable-ubuntu-runner `1be94f32`; fix/litertlm-native-callback-lifecycle `43df68b7`; fix/main-ci-kotlin-compiler-options `3f69ed7f`; integration/chat-history-wrapper-main `a7d0eff3`; integration/local-conversation-history `16bce03e`; main `705def5d`; test/gemma-model-downloader-integrity `575b0c83`.

### CI verification
- Main post-merge run [#181](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46511376395) completed successfully: debug APK, lint, JVM tests, KVM/TCG checks, emulator boot, and API 35 instrumentation passed.
- Documentation PR [#16](https://github.com/abdulraheemnohri/NEXORA-AI/pull/16) exact-head run [#182](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46511564951) passed all configured jobs. The four-file documentation diff was reviewed; no review threads were present and GitHub reported the PR mergeable.
- PR #12 exact-head run #112 was cancelled; PR #13 exact-head run #143 passed; PR #14 exact-head run #172 failed at its old hard KVM preflight after APK assembly, lint, and JVM tests passed. PR #14 is 58 commits ahead and 1 behind main; it remains unmerged and mergeable=false.
- PR #16 docs were corrected to reflect the successful post-merge main run #181 instead of saying it was in progress. Exact-head CI for this documentation correction is required before merge.

### Scope and limitations
- Documentation only; no Android application source, runtime dependency, permission, model artifact, inference runtime, or cloud service was changed.
- No local Gradle build was run. CI results are GitHub Actions, not physical Pixel 6 verification.
- Real Gemma inference, offline-after-download, and Pixel 6 RAM/latency/thermal measurements remain unverified.
- Branch deletion is not exposed by the available connector; merged PR #15 branch cleanup was not attempted.

### Next priority
- Revalidate PR #14's Knowledge Vault source and instrumentation on the current KVM/TCG-resilient CI workflow without rewriting its branch or losing unique commits; then review integration conflicts against main.
- Continue coordinated integration planning for PR #12 and #13 and keep PR #1/#4 preserved.
- Physical Pixel 6 Gemma 4 E2B LiteRT-LM inference and offline/performance verification remain release gates.


### Follow-up: PR #14 CI fallback port (2026-12-02)
- Ported main's KVM/TCG-resilient workflow and the two helper scripts onto `feat/local-knowledge-ingestion`, preserving the existing Knowledge Vault commits. Source head: `7789b9ec5c36288f207979c4191fa18dfa3deea4`.
- Local shell policy test passed for accessible character-device and missing-KVM decisions. This is helper-level validation only; it is not emulator boot or instrumentation.
- GitHub Actions did not expose a new exact-head run for PR #14 after the port. The branch remains draft, 61 commits ahead/1 behind main, and mergeable=false. No merge or force-push was attempted.
- PR #14's body records the port, local test, and CI limitation. Next action is to obtain exact-head CI and then review merge conflicts before integration.

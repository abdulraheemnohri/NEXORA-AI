# NEXORA AI

**Think Locally. Learn Continuously. Act Intelligently.**

NEXORA AI is a native Android, local-first assistant built with Kotlin and Jetpack Compose. Its first model target is Gemma 4 E2B IT through Google's LiteRT-LM Android runtime.

## Current implementation

- Kotlin Android app foundation and dark Jetpack Compose chat UI.
- ViewModel orchestration for model installation, loading, streaming generation, and chat state.
- Local SQLite conversation history with startup restoration, a 100-conversation history picker, chronological loading of up to 500 messages, and confirmation-gated deletion.
- Bounded multi-turn replay through LiteRT-LM v0.18.1: up to 16 recent user/assistant messages and 12,000 characters, with a two-entry native-session LRU. The character budget is not a tokenizer-aware context guarantee.
- Locally persisted generation settings for 256 / 512 / 1,024 / 2,048 maximum output tokens (default 512).
- API 35 Android emulator instrumentation for SQLite reopen persistence, ordering, recent-conversation ordering, and foreign-key cascade deletion.
- Risk-based agent tool approval policy and a central `AgentToolExecutor` with one-shot, invocation-bound approval grants for future external/destructive handlers.
- User-enabled, manually invoked read-only search across locally stored user/assistant message text (system messages are excluded); disabled by default, bounded to the most recent 2,000 messages, the first 12,000 characters per message, and 20 results, and never passed to the model as an automatic tool call.
- Pinned LiteRT-LM Android dependency and Kotlin/Android toolchain.
- LiteRT-LM CPU runtime adapter using the pinned callback API, streamed generation events, and per-request output-token limits.
- Native callback completion gate: cancelling a collector stops UI delivery but keeps the generation lock until LiteRT-LM reports a terminal callback, preventing premature conversation reuse or unload.
- Automatic LiteRT-LM tool calling is explicitly disabled; no model-generated app side effect is registered.
- LiteRT-LM callback lifecycle hardening is merged in [PR #3](https://github.com/abdulraheemnohri/NEXORA-AI/pull/3) as `b399c6a`; main run [#68](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42385336171) passed debug APK assembly, Android lint, and JVM unit tests. Device inference and cancellation behavior remain unverified.
- Gemma 4 E2B downloader with app-private storage, free-space checks, pinned model revision, HTTPS redirect enforcement, exact byte-count and SHA-256 verification, and atomic finalization.
- New API 35 instrumentation coverage exercises downloader success, checksum rejection, truncated/oversized responses, corrupt-file replacement, and HTTPS downgrade rejection using small deterministic fixtures; this does not substitute for a live 2.58 GB download.
- Verified Gradle 8.13 wrapper with official distribution SHA-256 pin, merged in [PR #5](https://github.com/abdulraheemnohri/NEXORA-AI/pull/5) as [`0afe596`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/0afe596566fb878e32f6aba4cc57aed687ffbf3f). Latest PR-head run [#80](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42412475976) passed wrapper validation, debug APK assembly, Android lint, and JVM unit tests on the exact reviewed head.
- GitHub Actions workflow for debug APK assembly, Android lint, JVM unit tests, and API 35 emulator instrumentation. The emulator job is pinned to the stable Ubuntu 24.04 image and fails fast with explicit KVM diagnostics.


## Local knowledge vault (initial ingestion)

- Import UTF-8 TXT, Markdown (.md / .markdown), and JSON files through Android's system document picker.
- Each file is limited to 512 KiB and 450,000 UTF-16 code units (Kotlin String.length units); the app-private vault is capped at 50 documents and 8 MiB of source bytes.
- Documents are split into overlapping 2,000-UTF-16-code-unit chunks (200-unit target overlap, at most 256 chunks per document). `java.text.BreakIterator` character boundaries keep recognized combining sequences, regional-indicator flags, emoji modifier sequences, and emoji ZWJ sequences intact at chunk and overlap edges. If one cluster itself exceeds the 2,000-unit hard cap, the importer falls back to a code-point-safe boundary; that pathological cluster may be split, but a valid surrogate pair is never split. Chunks are indexed in a separate nexora_knowledge.db SQLite database.
- SHA-256 duplicate detection, transactional document/chunk writes, and parameterized local keyword search (2–128 character query, 20 results maximum) are implemented. Search applies Unicode NFKC normalization and locale-independent lowercase while returning excerpts from unchanged source text; it remains bounded keyword matching, not semantic retrieval.
- An explicit-confirmation “Delete all” action removes every local vault record and cascades to indexed chunks; original source files are never changed.
- The chat composer and ViewModel share a pure Kotlin availability policy; editing and sending are disabled while a knowledge import, search, per-document deletion, or vault clear is active.
- A running import can be cancelled from the vault. Cancellation is checked between bounded stream reads, chunk boundaries, and SQLite chunk inserts; cancellation inside the database transaction rolls back the document and any inserted chunks. The vault is refreshed after cancellation because a cancellation racing the final commit may still observe a completed atomic transaction. A provider blocked inside one synchronous stream read cannot be interrupted until that read returns.
- The selected URI is read once; NEXORA does not retain URI permissions. HTTP URIs are rejected. Cloud-backed Android providers may fetch their source before returning a content URI, so choose a file already downloaded to this device for offline import. The original file is not changed or deleted.
- JSON is indexed as raw UTF-8 text, not parsed into structured records. Documents are never inserted into Gemma prompts automatically. A user may explicitly select up to three search excerpts for the next reply; the composer shows the selected source names, the excerpts are added once as bounded JSON-escaped untrusted reference data, and the selection is cleared when sending. After that grounded turn, the cached native conversation session is discarded so the next turn replays only the durable chat transcript, without the raw excerpts. No model-generated tool is registered. Search remains keyword retrieval, not semantic retrieval or RAG.
- PDF extraction, OCR, semantic embeddings, and prompt-grounded retrieval remain unimplemented. Deleting a vault record is not a claim of secure flash erasure.
- Verification checkpoint (2026-11-24): application-source head [`6945d86`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/6945d86f67d28ef57e05cee43921e1a6ed06b325) passed exact-head Actions run [#165](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45257693789), including all 18 API 35 instrumentation tests. Documentation head [`751b6dd`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/751b6dd53097a091218b16dc845f93824ca5d5cd) subsequently passed exact-head run [#167](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/45260085730), including instrumentation. The new grapheme-aware source increment is recorded in [`ef255a3`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/ef255a371dc3d0bdf6dd8a38378383e3d2eb0248); a Kotlin 1.9.0 compile and nine-case smoke harness passed locally, but this increment still requires its own exact-head APK/lint/JVM/KVM/API 35 CI. Real Gemma inference, offline-after-download behavior, and physical Pixel 6 performance remain unverified. Keep PR #14 draft until the latest exact-head workflow passes.

## Google AI Edge stack

NEXORA follows Google's separate runtime paths by workload:

- **LiteRT-LM:** Gemma `.litertlm` chat and text generation. This remains the primary LLM runtime.
- **LiteRT Compiled Model API:** planned for verified non-LLM tasks such as speech recognition, image processing, and embeddings when a suitable model artifact is selected.
- **LiteRT samples and agent skills:** used as the implementation and validation reference for Android runtime lifecycle, model delivery, accelerator verification, and performance measurements.

The Compiled Model API is not a replacement for LiteRT-LM. No legacy TensorFlow Lite `Interpreter` API, Ollama, llama.cpp, external Python inference server, cloud AI API, Firebase, or Docker is part of the NEXORA runtime design. Pixel 6 CPU inference remains the baseline; accelerator use must be verified on the actual device before being advertised.

See [Google AI Edge integration](docs/GOOGLE_AI_EDGE_INTEGRATION.md) for the runtime map, device policy, and implementation gates.

## Honest project status

PR #2 merged the Android CI and LiteRT-LM compatibility fixes into `main`; PR #3 added the native callback completion gate; PR #5 merged the verified Gradle 8.13 wrapper. Their historical build results are recorded in [daily progress](docs/DAILY_PROGRESS.md).

PR [#7](https://github.com/abdulraheemnohri/NEXORA-AI/pull/7) merged on 2026-11-09 as [`9729bcf`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/9729bcf9b03cf4da0aa96a20accb3dad1b9440c8). It adds persistent conversation browsing/restoration, bounded LiteRT-LM multi-turn replay, local generation settings, confirmation-gated deletion, and SQLite instrumentation. Its exact-head Actions run [#90](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42522885207) passed debug APK assembly, Android lint, JVM unit tests, KVM preflight, and all three API 35 SQLite instrumentation tests.

PR [#8](https://github.com/abdulraheemnohri/NEXORA-AI/pull/8) merged on 2026-11-09 as [`651a129`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/651a129ad0b0a9537e5e56decbd8fdf791ac932c). It pins Android CI to stable Ubuntu 24.04 and adds explicit diagnostics when `/dev/kvm` is absent or inaccessible. Its exact-head run [#92](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42691929272) passed APK assembly, lint, JVM tests, KVM preflight, and all three emulator instrumentation tests. The post-merge main run [#94](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42692535230) also completed successfully: debug APK assembly, lint, JVM tests, KVM preflight, emulator boot, and all three API 35 SQLite instrumentation tests passed.

Main run [#91](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42691148102) passed APK assembly, lint, and JVM tests but failed the KVM preflight twice because that hosted runner did not expose `/dev/kvm`; instrumentation was skipped. This was a runner-capability failure, not a Kotlin or SQLite test failure. The Ubuntu 24.04 pin then passed on PR #8.

Original PRs [#1](https://github.com/abdulraheemnohri/NEXORA-AI/pull/1) and [#4](https://github.com/abdulraheemnohri/NEXORA-AI/pull/4) remain open and their diverged branches are preserved. The merged PR #7 and #8 branches are also retained; no force-push or branch deletion was performed. Real Gemma download/loading/inference, offline-after-download behavior, callback-drain behavior on device, and physical Pixel 6 memory/thermal validation remain separate release gates. PR [#9](https://github.com/abdulraheemnohri/NEXORA-AI/pull/9) merged on 2026-11-10 as [2bfaae7](https://github.com/abdulraheemnohri/NEXORA-AI/commit/2bfaae7e18e70a37255cfd0e442c132252a053e8); its exact-head run [#96](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42693283140) passed build, lint, JVM tests, KVM preflight, and all three existing SQLite instrumentation tests. CI success does not prove device inference.

## Requirements

- JDK 21 for the current CI/test toolchain; app bytecode target remains Java 17.
- Android SDK 35
- Android Gradle Plugin 8.13.2
- Gradle 8.13
- Kotlin 2.3.21
- Android minSdk 26

Open the project in Android Studio. The checked-in Gradle Wrapper pins Gradle 8.13 and verifies the official distribution checksum before use. See [Building NEXORA](docs/BUILDING.md) for Windows, Linux, and Android Studio setup.

## Model

See [Model Setup](docs/MODEL_SETUP.md). The pinned model artifact is approximately 2.58 GB and is downloaded separately from the APK into app-private storage. It is not committed to Git.

## Documentation

- [Building NEXORA](docs/BUILDING.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Google AI Edge integration](docs/GOOGLE_AI_EDGE_INTEGRATION.md)
- [Model setup](docs/MODEL_SETUP.md)
- [LiteRT-LM integration](docs/LITERT_LM_INTEGRATION.md)
- [Local data and agent safety](docs/LOCAL_DATA_AND_AGENT_SAFETY.md)
- [Security](docs/SECURITY.md)
- [Roadmap](ROADMAP.md)
- [Daily progress](docs/DAILY_PROGRESS.md)

## Licensing

Project source licensing must be finalized before public release. Gemma model terms and LiteRT-LM library licensing are separate and remain governed by their respective owners.


PR [#10](https://github.com/abdulraheemnohri/NEXORA-AI/pull/10) adds downloader integrity hardening and six API 35 instrumentation tests. Exact-head run [#97](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/42806338931) passed debug APK assembly, lint, JVM tests, KVM preflight, emulator boot, and all nine combined SQLite/downloader instrumentation tests. The six downloader cases use small in-memory fixtures; they do not verify a live 2.58 GB transfer or Gemma inference.


PR [#11](https://github.com/abdulraheemnohri/NEXORA-AI/pull/11) is open as a draft for the permissioned local conversation-search increment. Its exact-head CI and review are release gates; this does not enable model-generated tool calls or establish physical Pixel 6 verification.


## Engineering checkpoint — 2026-12-03

The Android CI fallback documentation was reconciled and merged through PR #16 as `780eed40722c92833d1a3900409af735b645fc93`. Its exact-head Actions run #187 passed; main post-merge run #181 passed all configured jobs. The Knowledge Vault branch still requires its own exact-head validation after the KVM/TCG helper port. No physical Pixel 6 inference or offline verification is claimed.


## Engineering checkpoint — 2026-12-05

Main remains at 780eed40722c92833d1a3900409af735b645fc93; its exact-head Android CI run [#188](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46962161002) completed successfully, including APK assembly, lint, JVM tests, KVM/TCG policy, emulator boot, and API 35 instrumentation.

The Knowledge Vault draft PR [#14](https://github.com/abdulraheemnohri/NEXORA-AI/pull/14) is currently at 58c15aef30ebfdbbb0d8a17344b4b4b2ae4b5cee. The KVM/TCG-resilient workflow and helper scripts are byte-identical to main at the inspected file blobs. A local shell policy test passed for accessible and missing KVM cases. No exact-head Actions run was returned for the current PR head, so this is not emulator or instrumentation verification.

PR #14 remains draft and GitHub reports it unmergeable; its base SHA predates current main. Preserve its unique commits and resolve the divergence through a reviewed, non-force integration path. Physical Pixel 6 inference, offline operation, and performance remain unverified.


### Post-update state — 2026-12-05
The audit documentation was committed to the existing Knowledge Vault branch through normal contents commits. After those commits, the branch head was 07f1afab3655a9f412311308ce82e2c7a0cf6d98, 69 commits ahead and 2 behind main. The current PR head is the later documentation-reconciliation commit; exact-head CI is still not observed. GitHub Actions did not create a run for the contents-API commits in this connected session, so the PR's full Android validation remains blocked pending a workflow run.

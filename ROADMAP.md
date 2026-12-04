# NEXORA AI Roadmap

| Area | Status | Exit criteria |
|---|---|---|
| Android Gradle/Compose foundation | PR #7 conversation history, PR #8 stable Ubuntu 24.04/KVM CI, and PR #9 documentation reconciliation merged. Exact-head runs #90, #92, and #96 passed; post-merge main run #94 passed all configured jobs. | Keep main CI green and Windows/Android Studio wrapper builds reproducible |
| LiteRT-LM adapter | CPU adapter uses pinned v0.18.1 callback API; callback completion gate and explicit tool-call disablement merged in PR #3; main run #68 passed; real inference unverified | Real Gemma output is verified on Pixel 6 |
| Model download and integrity | Revision-pinned app-private downloader enforces HTTPS after redirects, exact byte count, SHA-256, and atomic finalization. Six deterministic downloader instrumentation tests passed on API 35 in exact PR-head run #97. The fixtures do not test the live CDN transfer; Pixel 6 storage behavior remains unverified. | Live 2.58 GB download, cancellation, checksum, storage, and retry behavior pass on Pixel 6 |
| Chat and streaming | Compose UI and ViewModel connected to runtime API; end-to-end unverified | Compose chat receives and renders real local tokens |
| Local conversation storage | Implemented and merged in PR #7: 100-conversation history picker, up to 500 persisted messages, bounded 16-message / 12,000-character replay, two-session LRU, local generation settings, and confirmation-gated deletion. Three SQLite instrumentation tests passed on API 35 emulator in runs #90 and #92. | Verify native multi-turn replay and deletion/session cleanup on physical Pixel 6 |
| Google AI Edge integration | LiteRT-LM is primary LLM path; Compiled Model API capability boundary and verification plan documented | First non-LLM model selected, licensed, compiled, parity-checked, and measured on Pixel 6 |
| Speech recognition | Not implemented; candidate LiteRT Compiled Model API task | Model input/output contract, mic permission flow, offline recognition, and Pixel 6 results verified |
| Vision | Not implemented; candidate LiteRT Compiled Model API task | Model and preprocessing verified against fixed reference inputs on Pixel 6 |
| Embeddings and retrieval | Not implemented; candidate local non-LLM model task | Embedding quality and retrieval evaluation pass on local corpus |
| Accelerator strategy | CPU is baseline; Pixel 6 GPU path unverified; Google Tensor NPU path not enabled | Runtime residency and correctness recorded on target device; no silent fallback claims |
| Agent tool permission system | Partial: central executor, one-shot invocation-bound approval grants, and a real user-enabled local read-only conversation search are implemented. Search is manually invoked; no model-generated tool calls or external/destructive handlers are registered. | Add a review/approval UI for a concrete side-effect tool and verify that approval is bound to its exact arguments and cannot be replayed |
| Memory and retrieval | Pending; keyword search is not semantic memory or embeddings | Select a licensed local embedding model and evaluate retrieval quality on a private local corpus |
| Knowledge ingestion | Bounded TXT/Markdown/JSON vault, explicit one-turn grounding, confirmation-gated deletion, Unicode-normalized keyword search, and grapheme-aware bounded chunking are implemented on PR #14. The 2026-11-25 follow-up adds user-cancellable import with cooperative checks during stream reads/chunking and transaction-safe rollback during SQLite chunk insertion. Source/test head `e8baa9f` builds, passes Android lint, and passes JVM tests in exact-head run #171 attempts 1 and 2; KVM preflight failed on both attempts because the runner process could not access `/dev/kvm` despite mode `0666`, so API 35 instrumentation was skipped. Attempt 3 was superseded by this documentation follow-up; the new exact-head workflow is the final gate. PDF extraction, OCR, semantic embeddings, and automatic RAG remain pending. | Select a maintained, license-compatible PDF parser compatible with minSdk 26; add malformed/encrypted/empty/page-limit/resource-bound tests; evaluate language-specific retrieval; validate memory and latency on Pixel 6 |
| Agent planner | Pending | Plan, approval, and cancellation tests |
| Skills laboratory | Pending | Schema validation and rollback |
| Evolution engine | Pending | Evaluation, regression and rollback |
| Pixel 6 performance | Pending | Physical-device RAM, speed and thermal report |

## Release gates

1. Verify the real 2.58 GB Gemma 4 E2B download, final HTTPS redirect, checksum, and storage behavior on a physical Pixel 6; no mock inference.
2. Verify real LiteRT-LM model load and multi-turn inference on the physical Pixel 6.
3. Verify offline operation after the model is downloaded.
4. Verify native callback drain, collector cancellation, session cleanup, and transcript replay on the physical device.
5. Measure Pixel 6 peak memory, sustained CPU, latency, and thermal behavior over long sessions.
6. Complete security review and tests before registering any agent tool; every destructive or external side effect must require explicit user approval.
7. Any Compiled Model API feature must pass source parity, task-level correctness, accelerator residency, and lifecycle/memory checks before UI release.


## CI / integration checkpoint — 2026-12-03

PR #16 documentation update merged into main as [`780eed4`](https://github.com/abdulraheemnohri/NEXORA-AI/commit/780eed40722c92833d1a3900409af735b645fc93) after exact-head run [#187](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46738419717) passed. Main's last completed CI [#181](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46511376395) passed on prior main head 705def5; post-merge CI for 780eed4 remains to be observed.

PR #14's KVM/TCG helper port is present at inspected head 7789b9ec, but no exact-head workflow was returned for that commit. The branch remains draft and mergeable=false; earlier KVM-preflight failures predate the fallback port. Next gate is exact-head emulator/instrumentation CI, then a conflict-reviewed non-force integration with current main. Physical Pixel 6 Gemma inference/offline/performance remains unverified.


## Knowledge Vault integration gate — 2026-12-05

The bounded local vault and explicit one-turn grounding implementation remains on draft PR [#14](https://github.com/abdulraheemnohri/NEXORA-AI/pull/14), head 58c15aef30ebfdbbb0d8a17344b4b4b2ae4b5cee.

- Main 780eed4 exact-head Android CI run [#188](https://github.com/abdulraheemnohri/NEXORA-AI/actions/runs/46962161002) passed all configured checks.
- The PR's workflow and KVM/TCG helper blobs match main at the inspected revisions.
- Local helper-policy test passed; no exact-head PR #14 emulator/instrumentation run was returned.
- GitHub reports the PR unmergeable and its base SHA is older than current main. Do not merge or rewrite its unique commits until conflict review and exact-head CI are complete.
- Physical Pixel 6 Gemma inference/offline/performance verification remains a release gate.


### Post-update state — 2026-12-05
The Knowledge Vault branch now contains the December 5 documentation update. At the pre-reconciliation checkpoint it was 69 commits ahead and 2 behind main; the latest branch head is the documentation-only follow-up commit. No exact-head Actions run has been observed for these contents-API commits, so the branch remains unvalidated for merge.

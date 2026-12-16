# NQ-RETRY-01

Claude A · 16 December 2026 · [D-NQ-144–145](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

## Implement the first executable increment

Product baseline 4ca6728cdd969244af12cd89c250b0352c14114c (verified merge of PR #105). Use immutable Git objects for that exact SHA. A local main may still be older. Never move it or inspect other active worktrees. If necessary fetch only the product main without tags and resolve the exact object. Do not substitute a newer revision.

Read docs/TESTING-POLICY.md and the following inputs under C:\AI-Development-Team\reports\TRUSTED-CLI\ Verify the hashes before editing.

- NQ-RETRY-01-PLAN.md — ec16bdad32bd3a686110f1bea580045a0c02dcfe0e161967e956727882cadaec
- PS-1-POST-MERGE-VERIFY-01-CODEX.md — 9927158854725ecf0986bd5dc8522384f4da45134830ca432af2bc888508909b
- Review the FIX-05 result and independent review, plus TB-E4-ARCH-01. Use D-NQ-94–98, 103, 106–111, 118–124 and 130–137. E4 FIX-04 remains under review. Do not import its implementation.

Create a new dedicated worktree C:\AI-Development-Team-nq-retry01 and branch feat/nq-retry-01 from the exact baseline after checking for collisions. Never reuse an unrelated directory. Implement actual Rust code and tests in an isolated test-only target under trust-broker/tests/nq_retry_model/. Use the existing toolchain and dependencies. No changes to production code, existing tests, Cargo manifests or lockfiles. If Cargo cannot discover the isolated target, use an isolated rustc test build and report the limitation.

## Contract and acceptance

1. Map R-1 through R-5 to frozen product code and each plan row. Implement ClaudeWindowsX64_AB with distinct measurement IDs. PreVersion is single-shot, distinct from A-1 even with identical argv. Only A-1, A-2 and B-1 are conditionally retryable. Preserve single-attempt rules for other valid measurements and reject unknowns before creation. Codex is deferred.
2. One budget owner, at most three total attempts per eligible process-creating measurement. Model a synthetic trusted authority separately from caller and provider. Require both independently evidenced transient infrastructure failure and confirmed absence of process creation. No caller assertion, Inconclusive, provider output, exit code, timeout or unknown result alone can mint permission. Demonstrate the empty production cause list admits no retries.
3. Issue a single-use permit tied to session, generation, measurement, previous attempt and approved context. Exercise consumption, replay, invalidation, wrong context, revocation, pending changes, exclusion loss and restart. Preserve independent continuity and ProcessUnknown obligations. Never reconstruct lost history by assumption.
4. Implement a private in-memory journal and versioned final projection. Preserve earlier observations after refusal. Use synthetic evidence only, no persistent keys, real receipts or durable journal. Replay traces independently to verify permitted transitions, budget, outcome and counters. Cover every acceptance row in the plan with exact expectations, including pre-API versus API failures, interruptions, no fourth attempt and independent budgets.
5. For D-NQ-123 provide a decision table for retention, key protection, recovery evidence and preserving FIX-05 assertions during later migration. Describe integration points, including removal of the product's blanket Inconclusive retry. No production switch, test isolation changes or new production authority in this increment.

## Validation and handoff

Run only targeted isolated FAST offline and locked, using a separate target directory. Coordinate Cargo with other sessions and avoid any FULL. No product INTEGRATION. Preserve RED/GREEN where meaningful. For new behavior with no executable baseline use explicit failing controls and mutation tests on disposable copies. Distinguish observed failures from simulated conditions. Record command exits, omissions, exact counters and untouched paths. Commit only the new test target locally.

Write NQ-RETRY-01-RESULT.md, .sha256, NQ-RETRY-01-REVIEW-HANDOFF.md and evidence/nq-retry-01/ under C:\AI-Development-Team\reports\TRUSTED-CLI\ Keep sanitized and private manifests separate and verify both. Include the local commit SHA and exact base.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this assignment revision. Consult pinned ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53 and Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f. For orchestration or diagnostics consult AionCore 503a87199eb978790ca77675b39c84b241535bf3. Record relevant file paths and lines, source versus documentation, adopted patterns, adaptations and rejected assumptions. No executing external code or copying implementations. Report unavailable inputs honestly.

Report in Polish. Preserve historical reports and private evidence. No publication, push, PR, merge, changes to other worktrees, Git settings, roadmap, ACLs, credentials or installed software. No native app or provider execution, Stage C, MXC, elevation, services, IPC experiments or TPM operations. FULL is not authorized. B3.1 and production retry remain open. AUTH-NQ-A–H stay closed. NQ-2/3 integration remains on hold. Report BLOCKED for any indispensable missing input or conflict.

Stop at READY FOR INDEPENDENT NQ-RETRY-01 SYNTHETIC REVIEW.

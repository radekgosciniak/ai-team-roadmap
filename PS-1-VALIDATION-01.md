# PS-1-VALIDATION-01

Claude A · 15 December 2026 · [D-NQ-125–129](PKG-Q-NATIVE-DECISIONS-2026-12-14.md). Report in Polish.

## Scope and preflight

Validate [Draft PR #105](https://github.com/radekgosciniak/AI-Development-Team/pull/105) without changing the product. Read docs/TESTING-POLICY.md and the local PS-1-PUBLISH-01, PKG-Q-PUBLISH-01, PKG-Q-NATIVE-01-FIX-01 and FIX-05 results and relevant evidence. Check report hashes. PS-1-PUBLISH-01-RESULT.md SHA-256 is eb229b6cb93d8d17873a6c3c5f70c317b1e30c6852405cfc2f040dd79a09aa3c.

- Verify clean C:\AI-Development-Team-nq1, feat/nq-1-qualification-session and remote PR head e0577a7c2ed8d1b8f1f5a3462da1fd1e06a3a88d, open Draft to main c9734394e77b4dbe634c3bd3e302b0bf58f40f82. Stop on mismatch. Use read-only Git and GitHub checks.
- Confirm existing dependencies, build inputs, available disk, writable isolated fixtures and prerequisites before consuming the single FULL. No installs, downloads, provider probes or environment dumps.
- Check for concurrent runs. Never duplicate a running FULL. Preserve evidence of any existing run and report its revision. Wait for other Cargo activity including Codex B's isolated E4 FAST before starting FULL. Never stop other processes. If unable to establish safe scheduling, report the blocker.

## Tests

1. Run fresh local TypeScript type checking without emit and the same relevant synthetic Node UI suites as NQ-1-FIX-01. Use the recorded commands and existing dependencies. Compare individual failure signatures against the historical 147 passed, 20 failed, 8 skipped. Identify any coverage differences.
2. Run separately from UI. Set up a child-only environment with System32 first on PATH, retaining required build tools. Verify Windows timeout resolution. Provide an existing fresh isolated AGCAT_TEST_ROOT and a new empty short CC_RECOVERY_TEST_BASE compatible with MAX_PATH. Never reuse RT13 evidence. Unset CC_TRUSTED_CLI_LOCAL, CLAUDE_CONFIG_DIR and CODEX_HOME. Exclude real profiles, secrets, fault injection and inherited collector settings. No new PKI or collector setup.
3. From ui/src-tauri run exactly once `cargo test --lib -- --test-threads=1`. No TEST-INFRA runner, automatic retry or second FULL. Wait for completion. Preserve the actual exit even on failure or interruption.
4. Compare with PKG-Q-PUBLISH-01 on d6d0c51 (same tree as main, 1205 passed, 33 failed, 9 ignored, exit 101). List all 36 recovery cases separately from W6 requiring the RT13 plan. Compare 31 tc1 PKI failures and tc4 timeout separately. Confirm prerequisites in this run before attributing causes. Compare with FIX-05 integration where applicable. Keep failures visible. Distinguish new, changed, unresolved and unmeasured outcomes. No additional product suites.

## Evidence and stop

Recheck HEAD, worktree and PR. Record exact commands, exits, timing, totals, skipped tests, failure comparisons and missing evidence. Separate reused FAST and INTEGRATION evidence from new results. Apply D-NQ-74 and D-NQ-90. Keep raw logs private with a separate manifest. Write sanitized PS-1-VALIDATION-01-RESULT.md, its .sha256 and evidence/ps-1-validation-01/ with verified SHA256SUMS.txt under C:\AI-Development-Team\reports\TRUSTED-CLI\.

No source, test, policy, permissions, Git ref, roadmap or PR edits. No commits, push, merge, native app, qualification, real providers, Stage C or MXC. B3.1 and production NQ-RETRY-01 remain open. AUTH-NQ-A–H closed. NQ-2/3 integration on hold.

Stop at READY FOR INDEPENDENT PS-1 VALIDATION REVIEW or BLOCKED with evidence and the exact blocker. No merge authorization.

# TB-E4-SYN-01-FIX-04

Claude C · 16 December 2026 · [D-NQ-130–137](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

## Inputs and boundaries

Verify C:\AI-Development-Team-tb-e4-syn01, feat/tb-e4-syn-01, HEAD 0c6d6ac with code commit 871083e. Preserve existing private files. Read TB-E4-ARCH-01, FIX-03 RESULT, handoff, evidence and C:\AI-Development-Team\reports\TRUSTED-CLI\TB-E4-SYN-01-FIX-03-INDEPENDENT-DELTA-REVIEW-CODEX.md. Verify review SHA-256 9ab7b77d99e8ed5ec52f868b274a845b8bcaf3edb39db941632f25543db8cc83 and both evidence manifests. Limit code changes to trust-broker/tests/e4_syn_model/. No production integration, new dependencies, real IPC, service, fencing or P10 work.

## Close U1–U3

1. Reproduce z_restart_closed. After restart(false), preserve the first closure reason and independently enforce unknown history at new_session, begin and creation. No new creation or resume. Cumulative count stays unknown. Test open and previously closed sessions, restart(true) afterwards, fresh consent and resolution of unrelated obligations. Reject forged NewSession traces.
2. Reproduce z_fake_restart. Require a real matching restart, correct epoch, attempt identity and interrupted phase before accepting AttemptOutcomeUnknown. Reject missing, wrong-attempt, wrong-epoch and repeated exceptions. Require exactly one termination for each outstanding Job on ordinary closure. Preserve both valid event orders. A genuine interrupted attempt retains uncertainty and blocks progress without inventing a termination.
3. Reproduce z_resume, z_wrong_cause and z_generation. Derive outstanding obligations independently from observed events and enforce them at every relevant transition, including resume and successful settlement. Match resolution to the original cause, kind, ordering and revalidation facts. Preserve independent ProcessUnknown and continuity resolution in both orders. Check permit generation against reconstructed session and measurement at issue and use. Record missing observations where needed for the validator to check these claims independently. Disclose counters that remain model-supplied.

## Validation

Run only isolated offline locked FAST e4_syn_model with a separate target directory. Avoid overlap with a host FULL. No INTEGRATION or FULL. Keep all 44 tests and their guarantees. Reproduce all five named probes on disposable baseline and candidate copies with valid controls. Separate executable model defects from forged-trace acceptance. Repeat the 65 mutation controls, add targeted model and validator mutations and justify survivors. Assess X1 separately under valid initial conditions and the test-only constructor. Reconcile all changed counters and script exits, including the previous t33 exception. Do not weaken assertions or modify historical evidence.

Use reports/TRUSTED-CLI/ in the assigned worktree and evidence/tb-e4-syn-01-fix-04/. Keep code and sanitized reports in separate local commits. Verify the shareable manifest from a clean archive.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this assignment revision. Consult pinned ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53 and Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f. Use read-only references. Record exact revisions, paths, applicable patterns, adaptations and rejected assumptions. Do not copy or execute external code. Report any unavailable source honestly.

Keep changes local on the assigned branch. Preserve prior reports and private logs. No other worktree inspection, dependency changes, installs, changes to Git configuration or permissions, push, PR, merge, roadmap edits, product suites, native app, provider execution, Stage C, MXC or TPM. B3.1 remains open. AUTH-NQ-A–H remain closed. NQ-2/3 integration remains on hold. Report in Polish.

Record full revisions, diff scope, exact commands, exits, failures, omissions and limitations. Produce RESULT.md with .sha256 and REVIEW-HANDOFF.md prefixed by the task ID and a hyphen. Verify SHA256SUMS.txt for shareable evidence. Keep private raw logs and their separate manifest outside Git. Exclude personal identifiers and local profile paths from shareable files. On mismatch or unresolved blocker, preserve the candidate and report BLOCKED with evidence.

Stop at READY FOR INDEPENDENT TB-E4-SYN-01-FIX-04 DELTA REVIEW.

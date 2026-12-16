# PS-1-MERGE-01

Claude A · 16 December 2026 · [D-NQ-138–143](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

[PR #105](https://github.com/radekgosciniak/AI-Development-Team/pull/105) in radekgosciniak/AI-Development-Team

- Base main B = c9734394e77b4dbe634c3bd3e302b0bf58f40f82
- Head feat/nq-1-qualification-session H = e0577a7c2ed8d1b8f1f5a3462da1fd1e06a3a88d
- B is an ancestor of H. B..H contains 14 linear commits, 34 changed files under ui/, +5767/−107.
- Reports directory is C:\AI-Development-Team\reports\TRUSTED-CLI\.

## Validation evidence

Verify the following SHA-256 values against the local files and sidecars before any PR change.

- PS-1-VALIDATION-01-RESULT.md — 58dba4519628dbdddcad2ee7a186d7a2b1e0b62344bd135c5ee15ab1bbb0280b
- PS-1-VALIDATION-01-INDEPENDENT-REVIEW.md — cd6744c80b761167f3fcb78f1dfc7d137a7908f7c3d2176ceb357035160b9bca

The operator accepts the independent regression comparison. FULL exit 101 with 1271 passed, 32 failed, 9 ignored. Recovery 36/36 passed. tc1 lacked test PKI and W6 lacked a collector plan. tc4 passed. All 65 added tests passed. TypeScript exit 0. Node UI exit 1 with 147 passed, 20 historical failures, 8 skipped. Keep those outcomes visible. No further FULL authorized.

## Execute once

1. Confirm the private repository, open Draft, exact refs and inventory above, auto-merge off, and clean C:\AI-Development-Team-nq1 at H. Check branch rules, reviews, checks and mergeability. Check whether automatic branch deletion is enabled. Preserve the source branch. Stop for drift, conflict, failed or pending required gates, incompatible deletion policy or missing permissions. Report unavailable metadata honestly. Never bypass repository controls.
2. Mark only #105 ready for review. Re-read PR state, both remote refs and required gates immediately before merge. If conditions change, stop and report the exact state. No admin override, auto-merge, squash, rebase or force operation.
3. Use the GitHub merge method with the full expected head SHA H enforced by the API. Do not delete the branch or update local branches. On an ambiguous response, inspect the remote state before any further action. Never issue a blind second merge.
4. Read the actual GitHub merge SHA M from the merged PR. Check the ordered parents of M are exactly B then H. Compare Git tree IDs for M and H and require an empty diff. Verify ancestry, all 14 original commits plus one merge in B..M, and the exact B..M file inventory and totals. Check the remote source branch remains at H. Verify remote main points to M or document any later advancement separately with ancestry evidence. Distinguish missing access from a failed check. Confirm the local candidate is preserved. If any postcondition fails, report the observed state and stop without reverting or repairing it.

## Handoff

Write PS-1-MERGE-01-RESULT.md, its .sha256 and sanitized evidence/ps-1-merge-01/ with verified SHA256SUMS.txt under the reports directory. Include full SHAs, tree IDs, observed checks, commands and exit codes. Keep personal data and raw logs private. No pushes, unrelated PR changes or edits to product files.

No test reruns, builds, dependency installation, native qualification, providers, Stage C, MXC, service operations, permission changes or roadmap edits. Preserve all worktrees, private logs and prior evidence. B3.1 and production NQ-RETRY-01 remain open. AUTH-NQ-A–H stay closed. NQ-2/3 integration stays on hold. Report in Polish.

Stop at READY FOR INDEPENDENT PS-1 POST-MERGE VERIFICATION only after confirming the merge and all required postconditions. Otherwise report BLOCKED with the exact operation completed and outstanding checks.

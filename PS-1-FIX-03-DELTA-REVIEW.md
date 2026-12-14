# PS-1 / NQ-1-FIX-03 · Codex B independent delta review

Review only the local nq1 candidate on feat/nq-1-qualification-session. Compare 81d924fe6cb193a1601c530d5abc3948ed2ebac5 through 5004bd81c2984bd38fb65d6a0a8e7a4715feee32 to 4630440c9bfd314f8a6b619a222c78fe68ef5824. Preserve candidate and worktrees. No Git writes or configuration changes.

Read the [decision register](PKG-Q-NATIVE-DECISIONS-2026-12-14.md), [PS-1 assignment](NQ-1-PS-1-HANDOFFS.md), local TRUSTED-CLI NQ-1-B3-ARCH-01 independent review §5, FIX-02 independent delta review, PKG-Q-NATIVE-01-FIX-03 RESULT, REVIEW-HANDOFF and supplied evidence. Consult the [external map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) for cited design patterns. Later PS-2 proposals are context only.

Verify Git ancestry, diff, test changes, report SHA-256 and 16 evidence hashes. Use static review and existing synthetic evidence. Compare both INTEGRATION failure lists. Separate final FAST results from earlier iterations. Report missing evidence and access limitations. Do not infer recovery coverage from older runs.

Give a separate verdict for each of the six §5 cases. Check positive controls, indistinguishable histories, issuer authority, exact inventory, final launch decision and evidence compatibility. In particular:

- Resolve the §5 case 5 discrepancy. In fix03_08 revocation after verification can still allow the current creation. Determine whether the synthetic model demonstrates zero further creation after a failed final decision, and whether deferral to PS-3 is justified. Separate model obligations from future cross-process enforcement. Do not silently waive the criterion.
- Assess session-only generation binding, aliases, hard links and alternate data streams against approved scope. Separate current defects from dependencies for real custody and UI work.
- Check production refusal, test-only trust boundaries, consent and retry behavior, prior negatives and changes to existing test fixtures. Check how fix03_09 demonstrates historical MAC verification and current refusal independently of field comparison. Distinguish evidence of actual historical records from synthetic substitutions.

No implementation edits, builds, test runs, FULL, TEST-INFRA runner, native probes, elevation, ACL changes, providers, credentials, Stage C, MXC, other sessions, publication or roadmap changes. Write only local reports/TRUSTED-CLI/PKG-Q-NATIVE-01-FIX-03-INDEPENDENT-DELTA-REVIEW-CODEX.md and its checksum. If unavailable, return the report directly. Summarize in Polish with concrete file references, verdict by case and the smallest required correction. Stop after review. B3.1 remains open even on synthetic PASS. No NQ-2/3 integration or execution approval follows.

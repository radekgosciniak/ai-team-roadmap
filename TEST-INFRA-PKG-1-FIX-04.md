# Claude B · TEST-INFRA-PKG-1-FIX-04

Implement [D-TI-55–62](TEST-INFRA-01-DECISIONS.md) on existing AI-Development-Team-testinfra, feat/test-infra-pkg1, clean 8a9d0f7ce4b00b587ee3c2a7a5d8708c6331cf18. Scope tools/testinfra/ only plus new local reports. No further policy edits. Read FIX-03 RESULT §11 and both independent reports in main reports/TEST-INFRA. Verify the checksums.

- TEST-INFRA-PKG-1-FIX-03-INDEPENDENT-DELTA-REVIEW-CODEX.md · 8caa82d323520701bb8c5db83e710fce9838ea51bc95d1694dbd894b9c33e2f3
- TEST-INFRA-PKG-1-FIX-03-INDEPENDENT-DELTA-REVIEW-CLAUDE-C.md · 480410dca030449b4d4c83633bc9cfcc01ce5d3a1e6a37210b7d188f34f94d0a

Use the union of reproduced findings. Codex A completed its review. Claude C's clean cases do not invalidate distinct Codex probes.

1. Build the state/outcome table first. Cover every contradiction in Codex §§4–6 and Claude C P2-1, including blocked_prerequisite versus ready with legitimate lock.state=not_acquired, write_probe_failed versus writeProbes both ways and invalid types, orphan env-fingerprint, launch/capture and final status. Validate meaningful consistency even when hashes match. Test before readback, between readback and sealing, and with an independently regenerated valid manifest. Run separate verify after fault removal. Preserve valid evidence for blocked and failed commands, empty logs and success.
2. Cover transient stat ENOENT after commit with successful content reads, missing files and persistent uncertainty. Keep diagnostics distinct, prior commit semantics, exact exit codes and observed child outcomes.
3. Replace name-only privacy exceptions with explicit roles and paths. Reproduce the nested dynamic sessionLabel collision in writeProbes detail. Include the same spelling in a genuine fixed role as a control. Enumerate permitted constants and filenames by position. Exclude composite and dynamic values. Prove rejection before persistence and safe warnings even for failure markers and late diagnostics. Preserve original private raw logs.
4. Preserve all 147 tests unchanged. If a prior expectation conflicts with D-TI-60, document the exact conflict and stop before weakening it. Extend both fault and privacy coverage. Map every finding to RED/GREEN, exact run/verify outcomes and remaining limits. Report CIM and Git ownership separately. Triage other P3s without broadening the package.

Synthetic Node standard library only. No npm, cargo, rust groups, collector or PKI. Use ECC evidence ordering and AionCore diagnostic categories where applicable.

Use the [external adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Cite applicable pinned revisions, source paths and adaptation limits. No external code imports or dependencies. Preserve private logs and existing evidence. Local commits only. No other worktree inspection or edits, Git configuration changes, elevation, ACL changes, services, native app, provider execution, credentials, TPM, product suites, FULL, push, PR, merge or roadmap edits. Verify the starting revision and stop on unrelated changes or an actual blocker. Record exact exits, base and candidate IDs, diff and behavioral RED/GREEN evidence on isolated copies, including positive controls. Verify checksums. Report in Polish.

Deliver TEST-INFRA-PKG-1-FIX-04-RESULT.md, checksum, REVIEW-HANDOFF and evidence/test-infra-pkg-1-fix-04/ with SHA256SUMS.txt under main reports/TEST-INFRA. Stop at READY FOR INDEPENDENT TEST-INFRA-PKG-1-FIX-04 DELTA REVIEW. No publication or adoption.
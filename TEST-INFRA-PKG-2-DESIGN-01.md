# TEST-INFRA-PKG-2-DESIGN-01

Claude B · 16 December 2026 · [D-TI-85](TEST-INFRA-01-DECISIONS.md)

Product baseline 4ca6728cdd969244af12cd89c250b0352c14114c (verified merge of PR #105). Use immutable Git objects for that exact SHA. A local main may still be older. Never move it or inspect other active worktrees. Do not substitute a newer revision.

Read-only analysis and report writing only. Use local frozen Git objects and existing reports. No fetch into the product repository, worktree creation, edits to source or tests, commits, builds, scripts, fixtures or test execution. If local main is stale, use the merge SHA directly.

Read TEST-INFRA-PKG-2-PLAN-01.md under C:\AI-Development-Team\reports\TEST-INFRA\ and verify SHA-256 31accb2b4dfe8a97f594f17d96e38da0312dd5dfa769a6e184356d15c0b353f6. Read TEST-INFRA-01 documents and FIX-06 RESULT and handoff. Distinguish merged product main from the provisional runner at frozen 318fdce11099f312a36f011f9f653ee0a224c1a0. Use only Git objects for the runner. Do not assume it passed independent review or integrate it.

## Deliver an implementation-ready specification

- Trace D-TI-70–76 and 84–85 to modules, interfaces and acceptance tests. Specify Node 24 standard library boundaries, group IDs, levels, areas, prerequisite codes, fixture roles and command selection. Separate arguments from execution authority. No arbitrary commands or shell.
- Specify versioned group/run manifests, receipt and derivative report. Include field types, required and prohibited combinations, examples and migration from PKG1-MIN/3. Freeze group definitions for historical verification. Address unknown versions, removed groups and incompatible environments.
- Define byte capture, privacy, seal and independent verify ordering. Preserve original exit codes and observations subject to prior privacy decisions. Distinguish integrity from authenticity. Include missing, empty, partial, substituted and unmeasured logs, ambiguous commit and late diagnostics.
- Define libtest and TAP v1 parsing and classification with realistic synthetic examples on paper. Cover malformed, duplicate, skipped, ignored, incomplete, unmeasured, silently bypassed and conflicting results. Explain what cannot be inferred. No automatic FAIL to PASS conversion or known failure promotion. Keep the 36 recovery cases distinguishable from W6.
- Give a state matrix, negative and positive acceptance cases, failure injection points, migration and rollback plan, exact file impact, package ordering and unresolved decisions with recommendations. Explain what changes if FIX-06 fails. Prepare comparison fields only. PKG-3 management, Python, W6 execution, FULL, retention automation and UI implementation are excluded.

Write TEST-INFRA-PKG-2-DESIGN-01.md and TEST-INFRA-PKG-2-DESIGN-01-DECISIONS.md under C:\AI-Development-Team\reports\TEST-INFRA\ with a verified TEST-INFRA-PKG-2-DESIGN-01.sha256 covering both. No runnable deliverables.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this assignment revision. Consult pinned ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53 and Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f. For orchestration or diagnostics consult AionCore 503a87199eb978790ca77675b39c84b241535bf3. Record relevant file paths and lines, source versus documentation, adopted patterns, adaptations and rejected assumptions. No executing external code or copying implementations. Report unavailable inputs honestly.

Report in Polish. Preserve historical reports and private evidence. No publication, push, PR, merge, changes to other worktrees, Git settings, roadmap, ACLs, credentials or installed software. No native app or provider execution, Stage C, MXC, elevation, services, IPC experiments or TPM operations. FULL is not authorized. B3.1 and production retry remain open. AUTH-NQ-A–H stay closed. NQ-2/3 integration remains on hold. Report BLOCKED for any indispensable missing input or conflict.

Stop at READY FOR TEST-INFRA-PKG-2 TECHNICAL DESIGN DECISIONS.

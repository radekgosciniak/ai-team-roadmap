# PS-3-ARCH-01

Claude C · 16 December 2026 · [D-NQ-146](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

Product baseline 4ca6728cdd969244af12cd89c250b0352c14114c (verified merge of PR #105). Use immutable Git objects for that exact SHA. A local main may still be older. Never move it or inspect other active worktrees. Do not substitute a newer revision.

Read-only analysis and report writing only. Use local frozen Git objects and existing reports. No fetch into the product repository, worktree creation, edits to source or tests, commits, builds, scripts, fixtures or test execution. If local main is stale, use the merge SHA directly.

Read the B1 architecture and independent review, PS-2-ARCH-01 and decisions, PS-2-FEASIBILITY-01, TB-E4-ARCH-01, NQ-RETRY-01-PLAN, PS-1 FIX-04/05 and post-merge reports under C:\AI-Development-Team\reports\TRUSTED-CLI\ Verify available hashes. TB-E4-ARCH-01.md SHA-256 3da3f3211af3873985109017ecd278c64a7eea5dace3314115198e37712f8a4f. Reference the submitted E4 FIX-04 via frozen Git objects at 77ec19a only. Treat it as provisional. Do not inspect running review sessions.

## Design PS-3 lifecycle and synchronization

1. Map existing PS-1 checks and missing guarantees to PS-2 trusted creation, PS-3 lifecycle, B2/E4 enforcement and future PS-4 UI. Preserve U1–U3. Identify who can issue, stage, publish, activate, supersede, revoke and retire each object, and the authority behind each operation.
2. Define installation, version, inventory, receipt, generation, qualification, consent and retry identifiers. Bind them through approval, admission, creation and resume. Distinguish installation revocation, qualification revocation, consent withdrawal and cancellation. Cover reinstallation, previous versions, key rotation and rollback. Respect D-NQ-51 retention. No deletion authorized.
3. Specify state transitions, invariants, linearization points and synchronization for publication, pending changes, commit, revocation and creation/resume. Include simultaneous callers, retry, lost exclusion, live and suspended Jobs and durable failure. Provide timelines and expected C/S/W/T counts for each ordering.
4. Describe failure handling for service crash, restart, partial writes, stale executors, unknown process outcome and lost history. Separate continuity and ProcessUnknown recovery. Compare conditional TPM continuity and external registry fallback. Make offline behavior and unresolved assumptions explicit. Describe P10 fencing and suspended Job timeout as future decisions only.
5. Deliver a traceability matrix for B3.1, interfaces and evidence contracts, synthetic validation matrix, independent review gates, minimal implementation increments and open decisions. Identify what the model can prove and what still requires separately authorized native evidence. Avoid treating the current custody-only service as an E4 enforcer.

Write PS-3-ARCH-01.md and PS-3-ARCH-01-DECISIONS.md under C:\AI-Development-Team\reports\TRUSTED-CLI\ with a verified PS-3-ARCH-01.sha256 covering both. No runnable deliverables.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this assignment revision. Consult pinned ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53 and Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f. For orchestration or diagnostics consult AionCore 503a87199eb978790ca77675b39c84b241535bf3. Record relevant file paths and lines, source versus documentation, adopted patterns, adaptations and rejected assumptions. No executing external code or copying implementations. Report unavailable inputs honestly.

Report in Polish. Preserve historical reports and private evidence. No publication, push, PR, merge, changes to other worktrees, Git settings, roadmap, ACLs, credentials or installed software. No native app or provider execution, Stage C, MXC, elevation, services, IPC experiments or TPM operations. FULL is not authorized. B3.1 and production retry remain open. AUTH-NQ-A–H stay closed. NQ-2/3 integration remains on hold. Report BLOCKED for any indispensable missing input or conflict.

Stop at READY FOR PS-3 ARCHITECTURE DECISIONS.

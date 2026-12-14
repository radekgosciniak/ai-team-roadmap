# NQ-1 · parallel assignments · 14 December 2026

## Claude A

Implement PS-1 / NQ-1-FIX-03, the synthetic verifier for protected provider storage. Work only in the existing nq1 worktree on feat/nq-1-qualification-session. Confirm clean starting HEAD 81d924fe6cb193a1601c530d5abc3948ed2ebac5. Stop on mismatch or overlapping edits. Use local commits only.

Read the roadmap [decisions](PKG-Q-NATIVE-DECISIONS-2026-12-14.md) through D-NQ-55, local TRUSTED-CLI reports NQ-1-B3-ARCH-01 including its decision register and checksums, and the FIX-02 independent delta review. Consult the [external adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Explain which pinned patterns you used or rejected, including Agenting OS reported versus verified state, ECC evidence ordering and AionCore diagnostics. Distinguish source evidence from documentation. No imports or new dependencies.

Implement the smallest fail-closed read-only verifier and its qualification launch and retry integration. Define the trusted receipt contract and store layout, bind the protected origin, installation identity, complete directory and file inventory, current policy and existing launch checks. Treat current ACLs alone as insufficient. Preserve B1 IPC, B2 account purpose, B4 environment evidence, consent and recovery. Keep synthetic trust inputs test-only. No production trust may arise from caller claims, fixture flags or a locally supplied receipt. If authentic origin cannot yet be established, production must refuse. Cover D-NQ-40 harness digest and document PK-1 / PK-3 implications. Defer real update probes, UI and installer work.

Demonstrate RED/GREEN with synthetic fixtures, including an initially writable then restricted directory model, unchanged current permissions with missing trusted history, invalid or mismatched receipts, changed membership or identities, retry drift and a valid synthetic control. Demonstrate denial before child creation. Do not modify real ACLs. Explicitly label simulations. Run targeted FAST and related synthetic INTEGRATION under existing policy, without the blocked TEST-INFRA runner. Preserve failure signatures, exit codes, hashes, patch inventory and test changes. Never weaken assertions. Report unresolved conditions separately.

No PS-2, elevation, UAC, actual store, permission changes, installs, downloads, credentials, native application, providers, Stage C, MXC, FULL, NQ-2/3 integration, other worktrees, roadmap edits, push, PR or merge. AUTH-NQ-A–H closed. Stop if scope expansion is needed.

Write local TRUSTED-CLI reports PKG-Q-NATIVE-01-FIX-03-RESULT.md, its SHA-256, REVIEW-HANDOFF and a separate hashed evidence directory. Keep raw logs private. Stop at READY FOR INDEPENDENT PS-1 DELTA REVIEW or state a concrete blocker. Do not claim B3.1 closure.

## Codex

Perform NQ-1-B3-ARCH-01-INDEPENDENT-REVIEW-CODEX as a static architecture review of B1. Work independently of Claude A. Read only frozen product Git objects at 81d924fe6cb193a1601c530d5abc3948ed2ebac5 and the existing reports. Never inspect the active nq1 worktree or in-progress PS-1 changes. Record access limitations without changing Git settings.

Verify the six NQ-1-B3-ARCH-01 report hashes. Read the FIX-02 independent delta review, relevant specifications, [decisions](PKG-Q-NATIVE-DECISIONS-2026-12-14.md) through D-NQ-55 and the [external adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Distinguish pinned source evidence from analogies. Cite authoritative documentation for platform assumptions and identify unverified claims.

Assess whether B1 can satisfy B3.1 under unchanged U1–U3. Trace trusted creation, protected provenance and issuer authority, previously granted rights, identity and membership through launch and retry, version changes, interruption, restoration, removal and requalification. Distinguish the integrity of Command Center and the helper from that of the package. Evaluate the developer bootstrap gap, vendor verification, update controls and open licensing questions. Do not assume subscription use is authorized.

Deliver a matrix of guarantees, required evidence, responsible package and stop conditions. Separate what PS-1 can prove synthetically from PS-2/3 and later native obligations. Specify minimal PS-1 acceptance tests, blockers and recommendations. Give an architecture-only verdict. This is separate from the future implementation delta review and cannot close B3.1.

No code changes, Git writes, builds, tests, native probes, UAC, ACL changes, downloads of provider artifacts, account access, other sessions, publication or roadmap changes. Write only the local TRUSTED-CLI report NQ-1-B3-ARCH-01-INDEPENDENT-REVIEW-CODEX.md and its checksum. If report storage is unavailable, return the report directly. Stop after reporting.

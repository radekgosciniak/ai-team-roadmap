# PS3-SYN-01

Claude A · Isolated synthetic lifecycle model · [Operator decision](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

Use product base `cc3c8f69122a4ac8964511333cf02845ca6dcfe2` in a dedicated local worktree and branch. Read [PS3-0b](PS3-0b.md), its decision annex and `PS3-0b-CONTRACT-REVIEW-01.md` under `C:\AI-Development-Team\reports\TRUSTED-CLI\`, SHA-256 `6bc93d58d18c9fda7e1fa7f3ad7abe49768a45dbf934c88f650e488f37b0f6af`. Consult frozen PS-1, PS-2 and TB-E4 architecture references. Claude C owns E4 FIX-05. Do not edit or inspect that active worktree.

## Scope and acceptance

1. Implement a small deterministic test-only lifecycle model for the anchor, restrictive queue, publication, activation, revocation and continuity. Use the reviewed Q-1–Q-10 design direction and state its conditional assumptions. Separate installation identity, store sequence and broker journal sequence. Scope broker reconciliation and hold states to the synthetic model.
2. Count actual modeled creation entries C, successful creations S, resumes W and confirmed stops T separately from authorization and durable-intent events. The accepted strict model requires ΔC=0 after an effective revocation, and no new resume of the revoked installation. Define the confirmation and effect events precisely. Compare H on identical timing scenarios, including RC-1. An H trace with an API entry after effective revocation is a recorded failure of the strict criterion even when no work resumes. Do not redefine C or effective revocation to pass this case.
3. Translate applicable PA-01–PA-38 into deterministic tests with expected timelines and C/S/W/T. Mark out-of-scope cases and reasons. Include valid controls, partial writes, restart, unknown state and observational limits. Derive and verify legal transitions from the synthetic trace. Keep PS3-SYN-02 and integration with E4 deferred. Treat timing claims and platform guarantees as unmeasured.
4. Use only a new test target and an isolated offline locked FAST build. Preserve existing source, tests, manifests and other worktrees. Local commit only. Provide a report in Polish, SHA-256, sanitized evidence and reviewer handoff. No production changes, native calls, provider execution, service, TPM, P10, FULL, push, PR or merge.

## External references

Use the [pinned repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Consult ECC for evidence and lifecycle patterns, Agenting OS for unknown-state semantics and AionCore for diagnostics where relevant. Identify precise revisions, example files and what applies or does not apply. Reference only. No copying or running external code.

Stop at READY FOR INDEPENDENT PS3-SYN-01 REVIEW or BLOCKED with evidence.

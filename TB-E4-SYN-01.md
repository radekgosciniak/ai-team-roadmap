# Codex A · TB-E4-SYN-01

Implement only the first deterministic model in §6 of local reports/TRUSTED-CLI/TB-E4-ARCH-01.md. Verify SHA-256 3da3f3211af3873985109017ecd278c64a7eea5dace3314115198e37712f8a4f. Read [D-NQ-76–83](PKG-Q-NATIVE-DECISIONS-2026-12-14.md). Consult the [external map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) and cite relevant pinned ECC and Agenting OS source paths, patterns and limits. No external code adoption.

Create a new dedicated local worktree AI-Development-Team-tb-e4-syn01 and branch feat/tb-e4-syn-01 at verified main c9734394e77b4dbe634c3bd3e302b0bf58f40f82. Check for collisions and stop on unexpected base or occupied target. Never reset, switch or clean another worktree. Do not inspect active PS-1 or TEST-INFRA changes. Use synthetic PS-1 inputs. Isolate additions to test-only model and tests under trust-broker/. Do not modify production behavior, existing assertions, custody-only, BrokerInfo, runtime configuration or dependency files.

Model one active fictional Claude session and one attempt in flight. Represent consent, PS-1 state, generation, continuity, exclusion and the PS-3 event order in memory. All creation, resume, stop and release actions are counters or simulated events. No provider, real child creation, real IPC, OS handles, installed broker or hardware. Preserve default denial.

Use the §4 table as the oracle. Measure authorization, verification, creation entry, successful creation and resume independently. Check positive version and permitted retry. Inject changes after measurement, before creation, and between creation and resume.

- Effective revocation, pending publication, cancellation or loss of exclusion before creation means zero additional calls and persistent denial. Demonstrate first version and retry separately. Keep the prior attempt in cumulative counts.
- Creation before revocation but revocation before resume means one creation entry, zero resumes and simulated termination. After resume stop the simulated job and refuse further attempts.
- Distinguish API failure from no call. Include unknown freshness, duplicate requests and exhausted budget. Use explicit event order without sleeps. Do not claim real service recovery, concurrency, U2 isolation or TPM proof.

Run only targeted isolated synthetic model tests. Do not use the TEST-INFRA runner, run existing product suites or launch the service. Document the minimal command, expected and actual counters, positive and negative controls and unresolved native obligations. No real PS-2/3 work or changes to FIX-04.

Use local commits only. No push, PR, merge, roadmap edits, product suites, FULL, native app, provider execution, credentials, elevation, service or TPM operations, ACL or Git configuration changes. Do not edit other worktrees. No new dependencies. Preserve private logs locally and record exact exit codes, revision IDs, diff inventory and checksums. Report in Polish. Stop on a concrete blocker without expanding scope.

Deliver local reports/TRUSTED-CLI/TB-E4-SYN-01-RESULT.md, its .sha256, TB-E4-SYN-01-REVIEW-HANDOFF.md and evidence/tb-e4-syn-01/ with verified SHA256SUMS.txt. Stop at READY FOR INDEPENDENT TB-E4-SYN-01 REVIEW. Another session must review the model. B3.1 remains open and AUTH-NQ-A–H closed.

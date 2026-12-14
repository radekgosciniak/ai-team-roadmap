# PKG-Q • 14 December 2026

**PR #104 merged. Independent post-merge verification passed. Functional MVP remains open.**

This checkpoint supersedes the [13 December snapshot](CURRENT-STATUS-2026-12-13-MVP-RECONCILIATION.md) for PKG-Q. Earlier evidence and all other acceptance decisions stand.

## Release record

[PR #104](https://github.com/radekgosciniak/AI-Development-Team/pull/104) merged as [c973439](https://github.com/radekgosciniak/AI-Development-Team/commit/c9734394e77b4dbe634c3bd3e302b0bf58f40f82). Claude reported the following after merge.

- First parent `3acc17f72f1d7cf7e8fba646d98a5d274611f404`, second parent `d6d0c51a0622ad0b3b1b716b2cef03ac4d309d74`.
- Candidate and merge have identical trees. The change from the first parent covers 14 candidate commits plus the merge, 62 files, 4,036 insertions and 764 deletions.
- [PR #103](https://github.com/radekgosciniak/AI-Development-Team/pull/103) closed unmerged at `8c3c1fd`. Its branch was retained. #104 includes selected corrections and excludes automatic approval without evidence, weaker Git containment and the identifier change.

## Approved decisions

| Decisions | Outcome |
|---|---|
| D-PKGQ-14–18 | FIX-02 bound evidence to the installation, enforced record continuity in preflight, aligned UI expiry at 60,000 ms and enforced chronological measurements. Bounded delta review passed with two follow-ups. |
| D-PKGQ-19–25 | Accepted the delta and independent Git evidence, retained both follow-ups, published the reviewed candidate separately and authorized FULL. |
| D-PKGQ-26–32 | Accepted the documented test limitations for this merge, closed #103, merged #104, synchronized local main and recorded the checkpoint and backlog. |

## Test evidence

FULL on `d6d0c51` exited 101 after 1,270 s. **1,205 passed, 33 failed, 9 ignored.** No new regression was identified in the publication report. FAST and INTEGRATION evidence was reused from the same commit.

- 31 TC1 tests lacked synthetic PKI. One W6 test requires the RT13 collector. These 32 outcomes remain unverified in their required environments.
- TC4 passed in a separate diagnostic with Windows System32 ahead of GNU timeout on PATH. The original FULL failure remains in the count.
- The other 36 recovery tests passed with a short isolated fixture root.

## Independent verification

**PKG-Q-POST-MERGE-VERIFY-01 • PASS.** Codex confirmed the ordered parents, matching trees, history and file counts, both PR dispositions and all evidence hashes. All four worktree branches and HEADs matched. Ownership restrictions limited independent status checks in three linked worktrees. No regression suites were rerun.

## Decision update

The owner approved [the native qualification decisions](PKG-Q-NATIVE-DECISIONS-2026-12-14.md) after this checkpoint. Start with NQ-1. All real execution approvals remain closed.

## Next steps at the time of merge

1. Prepare a native qualification design for operator review. Address Stage C (D-S0-3), B-3, Codex B-2 and A-4/A-5, MXC revalidation and representative package timing. Consult the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md).
2. Native qualification, provider execution and real-agent E2E require separate authorization. PKG-Q and SQLite class D feed PKG-W → PKG-A → PKG-F → PKG-U → real-agent E2E → MVP acceptance → Verstano pilot.

## Open backlog

| ID | Acceptance target |
|---|---|
| PKG-Q-NB-01 | Case-only repinning of the same object on a case-insensitive volume preserves qualification. Distinct installations stay separate. |
| PKG-Q-NB-02 | Document precisely when redirected paths are refused. Claim no prior target access only if verified. |
| TEST-INFRA-01 | Prepare and validate isolated AGCAT1 and short recovery roots, Windows timeout resolution, synthetic PKI and the RT13 harness. Report missing prerequisites and preserve original results. |

# CURRENT STATUS — 2026-12-13 — Functional MVP reconciliation

> For PKG-Q, see the [14 December merge checkpoint](CURRENT-STATUS-2026-12-14-PKG-Q-MERGE.md). The status below records the earlier decision history.

**Status:** implementation roadmap approved; Functional MVP **NOT ACCEPTED**.  
**Supersedes as current snapshot:** [2026-11-30 blockers cleared](CURRENT-STATUS-2026-11-30-BLOCKERS-CLEARED.md). Historical acceptance records remain unchanged.  
**Basis:** Claude's static-only `MVP-RECONCILIATION-01` and operator decisions D-MVP-21–28. No new builds, tests, native runs or independent reviews were performed for this roadmap update.

## 1. Verified baseline and caveats

- Application `main` at reconciliation: `3acc17f72f1d7cf7e8fba646d98a5d274611f404` (December 13 observation).
- PR [#103](https://github.com/radekgosciniak/AI-Development-Team/pull/103) OPEN, HEAD `8c3c1fd90712f55f750254ff4a46c22e97ca5801`; **do not merge before correction and independent review**.
- PR #83–#102 include packaging, SQLite broker/harness, E7, single-click Run, account onboarding, SEC-WEBVIEW2 and F-002 review sessions.
- Merged code is not necessarily independently or formally accepted. The historical findings in PR83/P7A-2B remain recorded, even where an implementer reported bounded PASS.
- `C:\AI-Development-Team-main` was on the PR103 branch during reconnaissance; the primary `C:\AI-Development-Team` had unrelated untracked/dirty contents. This update did not touch either worktree.

## 2. Concrete MVP gaps (static inspection; test confirmation outstanding)

1. **ACL mismatch on main:** `qualification_approve`, `qualification_run`, `execution_simplified_run`, `review_session` registered but not granted. PR103 contains a proposed fix.
2. **F-002 is not real independent review:** renderer starts the task's same bound agent twice with the same prompt. No validated verdict, captured candidate revision or operator acceptance.
3. **Executor is read-only/fixture-only:** no authorized isolated write mode, no candidate commit, no stored bounded final agent report.
4. **P7A-1 + P7A-2B SQLite not connected** to the active execution workflow; F-002 currently uses a separate JSON session ledger and React phase.
5. **Qualification and admission gaps:** Stage C not enforced; Codex confidentiality attribute wrong; PR103 auto-qualifier fabricates passing stages and Final records without actual evidence/approval; changed app identifier would move app-data paths; Git Job fence becomes fail-open. The main identity gate is still 60 seconds despite PR102's 10-minute setting elsewhere.
6. **Outstanding acceptance:** independent P7A-2B class D, PR83 P0–P9/P2 dispositions, 06c/row14 procedural evidence, C-ROW14-1/2, SEC-WEBVIEW2 native §6, K3 and separate formal K4–K6. Preserve prior limited acceptance, do not silently waive or re-run without justification.

## 3. Operator decisions — APPROVED 2026-12-13

| ID | Decision |
|---|---|
| D-MVP-21 | Preserve genuine Stage C qualification and fail-closed admission. Real Stage C execution requires separate authorization. No fabricated Final record. |
| D-MVP-22 | Authorize design/implementation of isolated write-capable disposable worktrees; **not** unrestricted write or real agent execution. |
| D-MVP-23 | Authorize a bounded final agent report (proposed maximum 64 KiB), with run attribution, SHA-256, retention and access controls. No raw stdout/full transcript. |
| D-MVP-24 | Retain effective **60-second** identity freshness and automate probe during normal start. |
| D-MVP-25 | Split PR103 into independently reviewable Q1/Q2/Q3 corrections; keep legitimate ACL/RecordSource/approveStart/TS changes, restore canonical app identifier and Git containment. |
| D-MVP-26 | Preserve historical evidence/statuses and record unresolved acceptance dispositions; no blanket waiver and no automatic rollback of merged PRs. |
| D-MVP-27 | P7A-1 reducer + P7A-2B SQLite become the **single authoritative workflow state** through PKG-F; no parallel broker. |
| **D-MVP-28** | **Task-first UX / Minimum Interaction:** select project → enter task → Start → implementation, tests, review and bounded correction handled automatically → inspect and explicitly accept result. Project-level defaults; mandatory native consent and security requirements remain. |

## 4. Critical path — FUNCTIONAL MVP

1. **PKG-Q — ACTIVE / ASSIGNED:** fix PR103's qualification, ACL, admission, app identifier and Git fence; tests and independent review. Claude tasked with `PKG-Q-01`, outcome pending. In parallel prepare Codex independent P7A-2B class D.
2. **PKG-W — TODO:** isolated worktree write-capable execution with effective isolation and specific operator authorizations for real runs.
3. **PKG-A — TODO:** capture backend-created candidate commit, exact SHA/diff and bounded final agent report.
4. **PKG-F — TODO:** connect execution to P7A reducer + SQLite; distinct implementer/reviewer, schema-validated verdict, durable rounds, failure/restart safety, operator decision.
5. **PKG-U — TODO:** simple task-first GUI, acceptance criteria, project defaults and status/result view. Avoid manual prompt/report transfer.
6. **PKG-E2E — TODO:** independently reviewed and separately authorized real-agent test on disposable `slugify-kata`, including correction loop and N1–N5.
7. **MVP acceptance — TODO:** required review, evidence, consented FULL as applicable, notices and explicit operator approval.
8. **Verstano pilot — TODO:** only after MVP acceptance and its own scope approval.

**Out of MVP:** optional long-term agent memory, broad provider expansion, dynamic model routing, advanced cost optimization, autonomous scheduling, full live streaming or UI redesign. These are not a reason to weaken mandatory qualification and containment.

## 5. Next coordination step

Claude: `PKG-Q-01` implementation, local candidate and report only; no push/merge/native/real agents/FULL.  
Codex: STOP until a separately scoped independent review/class D task.  
Roadmap coordinator: review implementation report, preserve existing evidence and keep the Master Roadmap current.

References: `MVP-RECONCILIATION-01-RESULT.md`, `MVP-RECONCILIATION-01-ROADMAP-DELTA.md`, `PR103-FOCUSED-INDEPENDENT-REVIEW-HANDOFF.md` in the operator's `C:\AI-Development-Team\reports\TRUSTED-CLI\` directory. These were local reports at reconciliation, not represented here as published artifacts.

## 6. PKG-Q-01 implementation checkpoint — D-PKGQ-01–06 approved

Implementer reports READY FOR INDEPENDENT PKG-Q REVIEW, local candidate `c0de93c` on `3acc17f`, branch `feat/pkg-q-01-qualification-admission-repair`, worktree `C:\AI-Development-Team-pkgq01`. No publication or merge. Q1–Q3 implemented; real Stage C remains separately authorized and outstanding. Reported tests: 17 new PASS, executor 30/30, UI 140 PASS/19 FAIL (also observed on base), Trusted CLI 32 FAIL (classification outstanding), FULL NOT RUN. Evidence not independently verified yet.

- D-PKGQ-01: retain identity probe version range ≥2.1.322, without granting admission.
- D-PKGQ-02: authorize focused exact-inventory ACL test correction by implementer, not count-only adjustment.
- D-PKGQ-03: preserve comparative UI failure evidence; unrelated backlog excluded.
- D-PKGQ-04: classify Trusted CLI failures without unsupported baseline claims or bypasses.
- D-PKGQ-05: preserve candidate and perform one bounded independent review.
- D-PKGQ-06: genuine Stage C mandatory; native/real-provider execution separately authorized.

Current next step supersedes section 5: Codex independent PKG-Q review; Claude STOP. SQLite class D remains separate. No formal acceptance or merge authorization.

## 7. Independent PKG-Q review — BLOCKED; D-PKGQ-07–13 approved

Codex reviewed readable worktree source and supplied evidence. Three HIGH findings (qualification evidence, context integrity, protected-record atomicity), two MEDIUM findings (verification side effects, outdated UX copy), plus R-09 record binding, E-03 expiry boundary and exact ACL test correction. All 25 evidence hashes verified; 19 UI failures matched baseline; 31 missing PKI prerequisites; one TC4 failure unresolved. Git ownership restriction prevented independent revision/ancestry/diff verification. No bypass authorized.

Operator approved D-PKGQ-07–13: accept findings, consolidate fixes, authorize affected test corrections, include R-09/E-03/ACL, preserve valid evidence, retain Git verification gap, and perform one bounded delta review. Claude START PKG-Q-FIX-01; Codex STOP. Publication/merge remain blocked; Stage C, native runs, FULL and real providers remain separately authorized. No Functional MVP acceptance.

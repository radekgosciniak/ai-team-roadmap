# TEST-INFRA-01 • Approved decisions for PKG-1

**PKG-1 FIX-07 passed independent re-review at fb844b4.** D-TI-84 and D-TI-92 closed for this candidate. [PR #106](https://github.com/radekgosciniak/AI-Development-Team/pull/106) merged at `cc3c8f6`. [P0–P2 pilot passed independent review with seven matching pairs](CURRENT-STATUS-2026-12-17.md). The dependency audit is complete. Vite 7.3.5 is already present on main and unchanged by PR #106. [The operator authorized a standard merge commit](TEST-INFRA-PKG-1-MERGE-01.md). Independent post-merge verification passed. [Evidence summary](CURRENT-STATUS-2026-12-17.md). [Separate Vite update can begin](NEXT-WORK-2026-12-17.md). P3, PKG-2 integration and runner FULL remain on hold.

| ID | Decision |
|---|---|
| D-TI-01 | Option C. Use Node.js 24 and its standard library under `tools/testinfra/`. Leave Rust consumption and GUI integration for later packages. |
| D-TI-05 | Option C. Configurable local base via `CC_TESTINFRA_FIXTURE_ROOT`. Prefer `C:\CCT` on the workstation. If no explicit base is configured, a validated local temporary directory may serve as fallback. Report the selection. Never elevate or relax permissions. |
| D-TI-06 | Configurable defaults of 20 GiB free on relevant volumes and 120 characters reserved for relative paths. Prefer a base prefix of at most 12 characters before adding the run ID. Validate actual projected paths per selected group, including nested fixture names. A longer prefix alone does not disqualify a safe fallback. Review thresholds after five measured runs. |
| D-TI-18 | Authorize additive local PKG-1 implementation in a separate worktree. Validate with lightweight synthetic runner tests only while Claude A works. |
| D-TI-19 | Add only a usage paragraph to `docs/TESTING-POLICY.md`. Preserve existing policy, suites and acceptance criteria. |
| D-TI-20 | `check` is read-only. Report planned provisioning separately from measured readiness. Defer write probes to `run` after provisioning and before the test process. |
| D-TI-21 | FULL requires explicit owner authorization and host-wide exclusion across worktrees. Never auto-start FULL. No FULL is authorized here. |
| D-TI-22 | Record a minimal allowlisted environment fingerprint. Exclude secrets, full environment dumps and sensitive command values from evidence. Preserve original exit codes. Keep raw logs private. |
| D-TI-23 | No automatic removal of historical fixtures, evidence or stale locks. List stale runs without taking them over. |
| D-TI-24 | Accept only reviewed test command definitions and validated arguments. Unknown commands fail closed. No general shell or arbitrary command execution from a UI. |
| D-TI-25 | Track separate read-only diagnosis of two Python suites and five reportedly missing readonly_snapshot modules. No Python repair in PKG-1. |

## Minimum delivery

1. Read-only ordered prerequisite checks with stable PRQ codes. Report unsupported and unmeasured conditions explicitly.
2. Fresh per-run roots for TEMP/TMP, AGCAT1 and recovery fixtures. Use existing fixture contracts, System32 tool resolution and a controlled child environment. Keep the RT13 collector case separate.
3. Launch only approved commands. Preserve exit codes, stdout and stderr. Record sanitized command metadata, an environment fingerprint and SHA256SUMS in the existing ignored evidence area.
4. Verify isolation, failure propagation, path budgets, read-only checks and lock contention using lightweight synthetic cases. Exercise FULL refusal and lock logic without starting FULL.
5. Produce a local review handoff. No publication, merge, CI, application changes or provider execution. [Reference map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) informs diagnostic categories and evidence ordering.

## Independent review and approved corrections

Codex reproduced three defects on `eecfdbd502596be73d4f052dc0758740329fff81`. All 36 evidence hashes and the result checksum matched. The independent self-test run returned 38 passes and two environment-dependent failures involving CIM access and Git repository identity. Track these separately from the three blockers. No product suites ran.

| ID | Owner decision |
|---|---|
| D-TI-26 | Claude B owns one local correction package for B1–B3. Limit execution to isolated, lightweight synthetic validation. |
| D-TI-27 | Keep the child process outcome, runner outcome and evidence completeness independent. Preserve a completed child result on every later error path. |
| D-TI-28 | Check required artifacts and stream completion for the actual outcome. Matching checksums alone cannot establish completeness. |
| D-TI-29 | Generate internal session identifiers. Check sensitive structured metadata before any persistence. Reject unsafe labels without echoing them. Surface publication blocks in the CLI. |
| D-TI-30 | Read-only checks must avoid runner-owned changes. Document incidental operating-system cache behavior separately. |
| D-TI-31 | Per-user exclusion is conditionally acceptable only while FULL stays disabled. Require host-wide exclusion and explicit authorization before activation. |
| D-TI-32 | Review a profile isolation design before ordinary use with profile-sensitive product suites. Redirected profile paths alone do not guarantee filesystem isolation. |
| D-TI-33 | Defer retention and formal evidence schemas to later decisions. Keep existing evidence and fixtures intact. |
| D-TI-34 | Codex independently reviews B1–B3 and direct regressions after FIX-01. No automatic publication or adoption. |

### Required synthetic evidence

- **B1.** A completed child exits with 7. A subsequent owner-record write fails. The process record retains 7 and captured logs. The runner reports a separate error and exits nonzero. Verify any resulting checksums independently of completeness.
- **B2.** Check both log destinations before launch. Handle failures during writes and finalization. Retain available bytes and any observed process result. Failed capture means incomplete evidence and a nonzero runner outcome. A successful child with empty output must remain distinguishable from a missing stream.
- **B3.** A harmless canary in a valid session label must never reach owner metadata, structured evidence, diagnostics or command summaries. Check early failure paths and serialized representations using synthetic inputs only.

## 15 December 2026 · D-TI-44–54

| Decision | Approved scope |
|---|---|
| D-TI-44 | Authorize [FIX-03](TEST-INFRA-PKG-1-FIX-03.md) on local 9a66879. Synthetic Node tests only. |
| D-TI-45 | Preserve an observed child result across synchronous stream shutdown errors. Record runner and capture failures separately. |
| D-TI-46 | Parse every required JSON record and validate types, state-dependent requirements, outcome consistency and actual log lengths. |
| D-TI-47 | Define one authoritative commit point. Reconcile ambiguous completion against visible validated evidence. A failure marker alone is insufficient. |
| D-TI-48 | Finish outcome-changing checks before commit. Report later diagnostic failures separately. Unknown commitment cannot be reported as verified success. |
| D-TI-49 | Isolate each CLI invocation's diagnostics, output routing and privacy context, including overlapping calls in one process. |
| D-TI-50 | Fixed public schema keys may retain their literal name on collision only with explicit reporting and blocked publication. Reject colliding dynamic keys before persistence. No blanket key exemption. |
| D-TI-51 | Apply privacy checks to every write including failure markers. Withhold publication on late or unassessed data and emit safe, consistent warnings. |
| D-TI-52 | If privacy prevents disclosing the observed result, retain the real result internally and use an explicit withheld status in evidence. Never fabricate a replacement number or imply no launch. Fail closed on the conflict. |
| D-TI-53 | Approve the limited D-TI-30 wording below in docs/TESTING-POLICY.md. No other policy edits. |
| D-TI-54 | Extend the fault matrix, preserve prior tests and require independent delta review before any publication or adoption decision. |

Approved wording for check

> Polecenie check nie tworzy ani nie modyfikuje plików zarządzanych przez runner. System operacyjny i narzędzia pomocnicze mogą niezależnie aktualizować swoje pamięci podręczne.

## 15 December 2026 · D-TI-55–62

| Decision | Approved scope |
|---|---|
| D-TI-55 | Authorize [FIX-04](TEST-INFRA-PKG-1-FIX-04.md) at 8a9d0f7 using both independent reviews. Synthetic Node only. |
| D-TI-56 | Define the valid state and outcome matrix for each supported run path, including pre-launch refusals and captured command failure. |
| D-TI-57 | Check required and forbidden records and their meaning in both directions. Validate the bytes covered by the manifest independently of earlier readback. |
| D-TI-58 | Reconcile transient postcommit ENOENT separately from confirmed loss. Report unresolved evidence as unverified, never successful. |
| D-TI-59 | Classify fields by artifact, exact structural position and role. A matching name alone cannot exempt dynamic data. |
| D-TI-60 | Extend D-TI-50 only to explicitly enumerated fixed control values at their defined positions and exact constant filenames. On collision require explicit safe diagnostics and blocked publication. Exclude dynamic data and arbitrary composite strings. |
| D-TI-61 | Include every late write, marker and diagnostic in the privacy decision. Never claim clean publication on unknown state. |
| D-TI-62 | Preserve all 147 existing tests and assertions. Add negative controls and independent verification, then require a separate delta review. |

## 15 December 2026 · D-TI-63–69

| Decision | Approved scope |
|---|---|
| D-TI-63 | Authorize the bounded PKG-1 FIX-05 correction at 49060d2. Synthetic Node only. |
| D-TI-64 | Cover all remaining contradictory records in the FIX-04 independent review, including correctly regenerated manifests. |
| D-TI-65 | Compute SHA-256 from the original bytes during capture for each stream independently. |
| D-TI-66 | Before manifest commitment compare the actual log bytes with the captured digests. Refuse equal-length substitutions. |
| D-TI-67 | Reconcile ambiguous rename plus transient manifest ENOENT independently of marker availability. Preserve child outcome and distinguish uncertainty from confirmed loss. |
| D-TI-68 | Preserve all 189 existing tests and assertions. Keep D-TI-60 limited to enumerated roles, including the accepted exact guard filename values. |
| D-TI-69 | Extend fault combinations and require independent delta review before any publication or adoption decision. |

Static PKG-2 scoping is approved. No PKG-2 implementation, schema release or other deferred decision is implied.

## 15 December 2026 · D-TI-70–77

| Decision | Approved PKG-2 scope |
|---|---|
| D-TI-70 | Extend PKG-1 with Node 24 and its standard library. |
| D-TI-71 | Include group and run manifests, integrity receipt and derivative report. |
| D-TI-72 | Classification v1 for libtest and TAP only. |
| D-TI-73 | Keep original exit codes and observations. Detect silent skips, unmet prerequisites and incomplete evidence. |
| D-TI-74 | Never automatically convert FAIL to PASS. |
| D-TI-75 | Prepare data for baselines and known failures. Defer management to PKG-3. |
| D-TI-76 | Exclude automatic retention, Python, W6 and FULL from the first scope. Preserve the existing evidence. |
| D-TI-77 | Require a positive independent FIX-05 review before integration. No PKG-2 execution assignment or product adoption is implied. |

## 16 December 2026 · D-TI-78–84

| ID | Decision |
|---|---|
| D-TI-78 | Authorize [FIX-06](TEST-INFRA-PKG-1-FIX-06.md) on local 05ef033. Limit implementation to tools/testinfra/ and synthetic Node tests. |
| D-TI-79 | Validate exact probe and root names, string types, cardinality and uniqueness. Compare elements directly without concatenation or coercion. |
| D-TI-80 | Require every expected captured log at seal time, including empty logs. Reject missing or substituted bytes before manifest publication. |
| D-TI-81 | Accept Q-1 through Q-3. Correct the unknown group description in the new report. Preserve EMANIFEST_BINDING and the valid not_acquired / free race. |
| D-TI-82 | Preserve all 243 existing tests and assertions unchanged. |
| D-TI-83 | Require targeted RED/GREEN evidence and a boundary matrix with independent verification after fault injection ends. |
| D-TI-84 | Require positive independent FIX-06 review covering the remaining FIX-05 findings before publication, adoption or PKG-2 integration. This is the follow-up gate to D-TI-77. No automatic release. |

## 16 December 2026 · Technical design

| ID | Assignment scope |
|---|---|
| D-TI-85 | Claude B prepares [TEST-INFRA-PKG-2-DESIGN-01](TEST-INFRA-PKG-2-DESIGN-01.md) under D-TI-70–76 and D-TI-84. Static design only. FIX-06 is a provisional reference. No implementation or adoption. |

## 16 December 2026 · D-TI-86–92

| ID | Decision |
|---|---|
| D-TI-86 | Authorize a bounded PKG-1 FIX-07 on 318fdce11099f312a36f011f9f653ee0a224c1a0 for Claude B after the [independent matrix](TEST-INFRA-PKG-1-STATE-MATRIX-01.md) and a separate implementation handoff. Synthetic Node only. |
| D-TI-87 | Once write_probe has been reached, require the exact valid root set for the selected group, including when a probe throws. Preserve legitimate early refusals. |
| D-TI-88 | Distinguish a thrown probe, a completed negative probe and a later owner-state write failure. Validate stage, roots and probe results together. |
| D-TI-89 | Codex A maps all PKG-1 lifecycle states, allowed combinations, contradictions and observable boundaries before implementation. Assess V-1–V-3 statically as separate questions. |
| D-TI-90 | During FIX-07 generate deterministic synthetic contradictions, recompute manifests independently, then verify after removing injections. Include legal controls and exact expected outcomes. |
| D-TI-91 | Preserve all 286 existing tests and the closed B and C guarantees. No blanket weakening of checks or PKG-2 features. |
| D-TI-92 | Require a positive independent FIX-07 review covering the FIX-06 HOLD before publication planning, adoption preparation or integration. D-TI-84 remains unsatisfied pending that review. |

[PKG-2 design](TEST-INFRA-PKG-2-DESIGN-01-INDEPENDENT-REVIEW.md) receives an independent static review by Claude C. No PKG-2 implementation authorization.

## 16 December 2026 · PKG-2 design correction

| ID | Decision |
|---|---|
| D-TI-93 | Authorize Claude B to prepare [TEST-INFRA-PKG-2-DESIGN-FIX-01](TEST-INFRA-PKG-2-DESIGN-FIX-01.md) after the E4 validator analysis. Address all three P1 and nine P2 findings, V-1–V-4 and the 15 pending operator decisions on paper. No implementation or change to the FIX-07 handoff and review requirements. |

## FIX-07 acceptance and Draft PR authorization

| ID | Decision |
|---|---|
| D-TI-94 | Accept the independent D-TI-90 re-review for `fb844b40baddfe2e172990a1df4654c28125a997`. Close D-TI-84 and D-TI-92 for that exact candidate. Re-review SHA-256 `5632a43d2e171795d82d7d1483691a304812fd2b38d1e25dcf44f937ed225e9b`. |
| D-TI-95 | Authorize Claude B to push only `fb844b40baddfe2e172990a1df4654c28125a997` on `feat/test-infra-pkg1` and open one Draft PR to `main` in the private product repository after refreshing the remote base and confirming no drift. Follow [the publication assignment](TEST-INFRA-PKG-1-PUBLICATION-01.md). Pilot, merge and PKG-2 implementation require separate authorization. |

## Controlled PKG-1 pilot

| ID | Decision |
|---|---|
| D-TI-96 | Authorize Claude B to execute [P0–P2](TEST-INFRA-PKG-1-PILOT-01.md) on `fb844b40baddfe2e172990a1df4654c28125a997` with [PR #106](https://github.com/radekgosciniak/AI-Development-Team/pull/106) remaining Draft. Require paired direct and runner runs, independently verifiable evidence and at least five measured pairs. P3 rust.recovery, FULL, merge and PKG-2 remain outside this authorization. |

| D-TI-97 | Authorize [P2 resumption](TEST-INFRA-PKG-1-PILOT-01-P2-RESUME.md) on `fb844b40baddfe2e172990a1df4654c28125a997`. Allow one `npm ci` using the existing lockfile and one `npm run build` in the candidate worktree's UI to provide node_modules and dist. Complete only cases 4–7. Retain the three measured P1 pairs and D-TI-96 criteria. |

| D-TI-98 | Accept the independent P0–P2 pilot verdict and authorize [merge of PR #106](TEST-INFRA-PKG-1-MERGE-01.md) only from `fb844b40baddfe2e172990a1df4654c28125a997` into `4ca6728cdd969244af12cd89c250b0352c14114c` with an ordinary two-parent merge commit. The Vite update remains separate. |

| D-TI-99 | Authorize re-pinning the five SHA-256 expectations in the F1.1 guard tests for the Vite 7.3.8 candidate: `package.json` and `package-lock.json` in both guards, plus the cascading pin of `tests/command-center-foundation.test.mjs` in the contracts test. Only expected hash literals change; assertion logic stays unchanged. |

| D-TI-100 | Accept the Claude subagent review of UI-VITE-UPDATE-01 (PASS WITH NOTES, SHA-256 `f9fbf0f3f705e9168d2c71bcee51d33fe0a4f332818dfc052b9342ec69b71d5c`) and merge on FAST UI without FULL. Done: [PR #107](https://github.com/radekgosciniak/AI-Development-Team/pull/107), merge `264a571a0c9c1e064f8e7ac1be73ab1676315831`, tree equal to the reviewed candidate `f5bdcbd0`. Post-merge verification by a Claude subagent PASS (`4ed5cea125e5b76c581e36247662b459a1cbf687b96dfdd22597df60ce828522`). esbuild 0.27.7 (low, dev server only) remains open. |

## Deferred decisions

D-TI-02–04 and D-TI-07–17 remain open only where not resolved by the later scope decisions. PKG-1 does not authorize PKG-2+, a formal schema release, automatic failure reclassification, baseline management, PKI generation, a collector run, retention cleanup or GUI work. The original FULL approval requirement remains in force. Until the authorization mechanism is settled, keep FULL disabled in the runner if authorization cannot be established.

PKG-1–3 are recommended before NQ-3 validation. Their completion is not a prerequisite for NQ-2 or NQ-3. NQ integration remains subject to D-NQ-37.

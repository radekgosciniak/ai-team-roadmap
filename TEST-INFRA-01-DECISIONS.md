# TEST-INFRA-01 • Approved decisions for PKG-1

**PKG-1 remains blocked after independent review of FIX-01 at 8604d02.** All five original reproductions passed. Additional failures affect child exit preservation, evidence completeness and privacy. Independent synthetic tests passed 66/68 with CIM and Git ownership limitations. [FIX-02 independent review](TEST-INFRA-PKG-1-FIX-02-REVIEW.md) for local 9a66879 was handed to Codex B on 15 December. Awaiting verdict. Submitted synthetic logs show 104/104. The operator has not accepted key-collision risk or the proposed policy text. Publication, adoption and FULL remain on hold. [NQ-1 installation analysis](PKG-Q-NATIVE-DECISIONS-2026-12-14.md) proceeds independently. This register records the owner's decisions after the static plan. It supersedes conflicting PKG-1 proposals in the local planning reports.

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

## Deferred decisions

D-TI-02–04 and D-TI-07–17 remain undecided. PKG-1 does not authorize PKG-2+, a formal schema release, automatic failure reclassification, baseline management, PKI generation, a collector run, retention cleanup or GUI work. The original FULL approval requirement remains in force. Until the authorization mechanism is settled, keep FULL disabled in the runner if authorization cannot be established.

PKG-1–3 are recommended before NQ-3 validation. Their completion is not a prerequisite for NQ-2 or NQ-3. NQ integration remains subject to D-NQ-37.

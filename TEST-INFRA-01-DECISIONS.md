# TEST-INFRA-01 • Approved decisions for PKG-1

**Claude B may implement PKG-1 in a dedicated local worktree.** Claude A retains ownership of [NQ-1-FIX-02 and recovery diagnostics](PKG-Q-NATIVE-DECISIONS-2026-12-14.md). The two workstreams are independent. This register records the owner's decisions after the static plan. It supersedes conflicting PKG-1 proposals in the local planning reports.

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

## Deferred decisions

D-TI-02–04 and D-TI-07–17 remain undecided. PKG-1 does not authorize PKG-2+, a formal schema release, automatic failure reclassification, baseline management, PKI generation, a collector run, retention cleanup or GUI work. The original FULL approval requirement remains in force. Until the authorization mechanism is settled, keep FULL disabled in the runner if authorization cannot be established.

PKG-1–3 are recommended before NQ-3 validation. Their completion is not a prerequisite for NQ-2 or NQ-3. NQ integration remains subject to D-NQ-37.

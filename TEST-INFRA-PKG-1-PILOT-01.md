# TEST-INFRA-PKG-1-PILOT-01

Claude B · [D-TI-96](TEST-INFRA-01-DECISIONS.md)

[Draft PR #106](https://github.com/radekgosciniak/AI-Development-Team/pull/106) head `fb844b40baddfe2e172990a1df4654c28125a997`, base `4ca6728cdd969244af12cd89c250b0352c14114c`.
Worktree `C:\AI-Development-Team-testinfra`. Read §6 of `TEST-INFRA-PKG-1-PUBLICATION-PREP-01.md` and the publication RESULT under `C:\AI-Development-Team\reports\TEST-INFRA\`. Verify the report hashes `e0a5dc35f2ceac57a67e9cbd80e85266995bf700bcc3a111c8e4ba7569a45ca3` and `d8fdf526ca5e5701ab534a4f1d5ab7b23fcedd52de8bd743ef1c63b57f61f6e3`, respectively.

## P0–P2

- P0. Read-only preflight. Confirm the exact approved refs, clean worktree, PR open as Draft, required tools and fixtures available, and FULL disabled. Record group and readiness checks. Coordinate P2 to avoid other Cargo activity.
- P1. Run the existing `synthetic.pass`, `synthetic.fail` and `synthetic.env` groups.
- P2. Run `node.files` for `project-defaults.test.mjs` and `shell-behavior.test.mjs` separately. Run `rust.module` separately for `project_defaults` and `asset_pack`, exactly one module per invocation. Use existing tools and build inputs. If prerequisites are missing, report the gap. This pilot does not authorize installation or unrelated builds.

For each of the seven planned measured cases, pair the runner invocation with a direct equivalent command on the same tree. Match executable, arguments, working directory, relevant environment and fixture conditions. Record deviations explicitly. Keep the two outputs distinct. Report original child exit statuses for comparison, and record the runner wrapper status separately. The intentional synthetic failure should preserve the direct child failure and produce the documented wrapper code 10. Compare counts where emitted and explicitly mark cases with no test count. Do not count P0 checks, duplicate executions or missing measurements toward the minimum of five measured pairs. Assess every planned case and report omitted cases and their reasons. Report incomplete coverage instead of promoting an unmet criterion.

Verify each runner evidence bundle read-only and require verify code 0, matched child statuses and applicable counts, clean privacy results, unchanged worktree and no lingering lock. Record exact commands, results, unexpected discrepancies and any environmental limits. Keep raw logs private. Do not retry to replace an unexpected result.

## Handoff

Write `TEST-INFRA-PKG-1-PILOT-01-RESULT.md`, its SHA-256 and sanitized evidence with SHA256SUMS.txt under the reports directory. Report in Polish. Preserve PR #106 as Draft. No code changes, Git writes, PR mutations, P3 rust.recovery, multi-module filters, FULL, merge or PKG-2 work. Stop at READY FOR INDEPENDENT PKG-1 PILOT REVIEW or BLOCKED with evidence.

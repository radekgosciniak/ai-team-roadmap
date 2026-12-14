# TEST-INFRA-PKG-1-FIX-02 · independent delta review

Perform the D-TI-34 independent follow-up on branch feat/test-infra-pkg1 in the testinfra worktree only. Review 8604d026fed1c996a8645b01080bdbea64ab3fcb..9a668795bccdcd0faba6e7653e4924b0932f1a97. Do not edit the candidate.

Read the [decision register](TEST-INFRA-01-DECISIONS.md), the local TEST-INFRA FIX-01 independent delta review, FIX-02 RESULT, REVIEW-HANDOFF and associated evidence. Verify ancestry, changed files, existing test preservation, result checksum and 19 evidence hashes. Report Git limitations without changing settings.

Run synthetic Node self-tests only. Reproduce the ten RED/GREEN cases from isolated exports and the five original cases on the candidate. Check the 25-row lifecycle matrix and independently exercise the prior defects using disposable synthetic fixtures. Compare observed exits, child outcome, runner errors, completeness, privacy, publication and subsequent verify. Report CIM and Git ownership failures separately and retain actual counts.

- B1.1 · Preserve observed exit through delayed close, drain timeout and late errors. Distinguish simulated event ordering from live measurements.
- B2.1–3 · Check partial JSON, inconsistent fields, changed log lengths, valid empty logs, both destinations before launch and readable errors. Verify failed finalization or sealing cannot produce success even after a full write with a late error. Include missing failure marker and interrupted commit cases. Separate valid evidence of a failed child from invalid evidence.
- B3.1–2 · Exercise diagnostics, structured values, numeric collisions, final warnings and fixed versus dynamic JSON keys using harmless canaries only. Check that withheld output or redaction never silently alters the recorded child outcome. Assess residual risk of retaining a public schema key on collision, without assuming operator acceptance. Check D-TI-30 wording separately.

No cargo, npm, rust groups, product suites, FULL, native app, credentials, providers, PKI, collector, elevation, ACL or Git configuration changes, other worktrees, Git writes, publication or roadmap changes. Keep raw logs private. Write only the independent report and its checksum under local reports/TEST-INFRA/ using TEST-INFRA-PKG-1-FIX-02-INDEPENDENT-DELTA-REVIEW-CODEX.md. Summarize in Polish with verdict per finding, direct regressions and limitations. Stop after reporting.

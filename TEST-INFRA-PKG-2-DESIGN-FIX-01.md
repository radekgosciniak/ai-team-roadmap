# TEST-INFRA-PKG-2-DESIGN-FIX-01

Claude B · 16 December 2026 · [D-TI-93](TEST-INFRA-01-DECISIONS.md)

Start only after completing the E4 validator analysis. Revise the [PKG-2 design](TEST-INFRA-PKG-2-DESIGN-01.md) in separate documents. D-P2-01–15 remain proposals. This assignment does not start PKG-1 FIX-07 or PKG-2 implementation.

## Inputs

Product reference 4ca6728cdd969244af12cd89c250b0352c14114c. Verify the cited local documents against their hashes. Use existing reports and frozen Git objects only. Do not inspect other active worktrees. Separate verified facts, reviewer inferences, recommendations and pending operator choices. Preserve historical documents unchanged. Frozen provisional runner 318fdce11099f312a36f011f9f653ee0a224c1a0. Keep it separate from product main.

Under C:\AI-Development-Team\reports\TEST-INFRA\ verify these SHA-256 values.

- TEST-INFRA-PKG-2-DESIGN-01.md — 026fcb13643d3663d13545e140c0f3464f3c9f178c39dd26fe0bbe57d45ae5ee
- TEST-INFRA-PKG-2-DESIGN-01-DECISIONS.md — 718aca4ebd18f0d90c8fc44369442e5f5e12f7505929fd27f0f82654b26d8c58
- TEST-INFRA-PKG-2-DESIGN-01-INDEPENDENT-REVIEW.md — 28a6b72976ca226d3b27d6c90c07d4f19660d98527ef28b74a3b5983fd40feea
- TEST-INFRA-PKG-1-STATE-MATRIX-01.md — c3a2ed8995d8a01261348eb5147766101ad25304aa9d4036ed23f0901f99917d
- TEST-INFRA-PKG-1-FIX-06-INDEPENDENT-DELTA-REVIEW-CODEX.md — 4945acf1937e17d01e9226b4ab2fa10c0f0b0f77baf1e1537919b611923e411e

## Correct all three false PASS paths

1. TAP. Preserve container outcomes independently of leaf counts. A failed parent with successful children must prevent PASS. Show nested plans, failures in setup or teardown, duplicates and multi-file attribution without double counting.
2. Helpers. Separate raw framework outcomes from evidence of substantive execution. Map crash_worker and tc4s4b1_helper to their prerequisites and roles. Preserve all 36 raw recovery results. Evaluate the 35 substantive plus one helper interpretation explicitly. Keep W6 separate. Do not retroactively alter historical reports or claim a measurement that never ran.
3. Provenance. Forbid PASS outside current mode in the actual validation rules. Prevent legacy PKG-1 evidence, replay and provisional derivations from claiming current authority. Address identical RUN_SCHEMA across revisions. Specify producer identity, revision binding, missing and ambiguous producer handling, and the difference between consistency and authenticity.

## Resolve P2-1 through P2-9 in order

1. Reconcile partial capture, verify 21 and diagnostic parsing without authorizing a complete result.
2. Preserve raw not ok with TODO and its impact on aggregate status.
3. Define gateScopes, indirect helper dependencies and unknown coverage. An environment variable alone cannot prove execution.
4. Distinguish started but unterminated libtest rows from NOT_RUN.
5. Match actual substring filter semantics including broker and trust_broker_status.
6. Bind the expected ID inventory to the exact source tree and address drift.
7. Specify canonical catalog bytes and validation against code-owned commands in both directions.
8. Treat an unexpected W6 observation as an exclusion violation. Preserve the observed outcome.
9. Reconcile write_probe with the independent PKG-1 matrix. stagesReached alone cannot close FIX-06 HOLD. Keep FIX-07 verifier duties separate.

For every P1 and P2 provide a paper counterexample, corrected rule, positive control, raw outcome, derived class, aggregate verdict and acceptance ID. Address P3 items or explicitly defer them. Cover V-1 multiple Cargo filters, V-2 explicit TAP, V-3 versioned libtest and V-4 multi-file attribution. Reconcile conflicting assumptions with the matrix. Separate static conclusions from future experiments.

## Deliverables

- TEST-INFRA-PKG-2-DESIGN-FIX-01.md with a coherent replacement specification, change map, decision tables, migration, rollback and proposed sequence. Distinguish independent design increments I-1–I-5 from PKG-1 changes and adapter integration requiring positive FIX-07 review.
- TEST-INFRA-PKG-2-DESIGN-FIX-01-DECISIONS.md preserving all 15 D-P2 IDs, recommendations, alternatives, consequences and remaining questions.
- TEST-INFRA-PKG-2-DESIGN-FIX-01.sha256 covering both documents.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this revision. Consult relevant pinned ECC, Agenting OS and AionCore sources. Cite exact revisions and paths for applicable patterns and their limits. Do not run external code or import it.

Static design and report writing only. No scripts, executable probes, builds, tests, code or policy edits, Git writes, roadmap edits, PR, publication, service or permission changes, credential access, TPM activity, real providers, Stage C or MXC. B3.1 remains open, AUTH-NQ-A–H closed and NQ-2/3 integration on hold. Report in Polish. Write the new files only in the input reports directory. Verify SHA-256 for both new documents. Report BLOCKED on an indispensable missing input or mismatch. Do not proceed to implementation.

Stop at READY FOR TEST-INFRA-PKG-2 REVISED DESIGN DECISIONS.

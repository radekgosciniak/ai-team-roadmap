# TEST-INFRA-PKG-2-DESIGN-01-INDEPENDENT-REVIEW

Claude C · 16 December 2026 · [Decision register](TEST-INFRA-01-DECISIONS.md)

## Scope

Static analysis only. Read local reports under C:\AI-Development-Team\reports\TEST-INFRA\ and verify the cited hashes. Read source through frozen Git objects only. The product reference is 4ca6728cdd969244af12cd89c250b0352c14114c. Treat local candidates separately. Do not inspect any active worktree or edit historical evidence.

## Independent PKG-2 technical design review

Read TEST-INFRA-PKG-2-DESIGN-01.md (026fcb13643d3663d13545e140c0f3464f3c9f178c39dd26fe0bbe57d45ae5ee) and its -DECISIONS.md (718aca4ebd18f0d90c8fc44369442e5f5e12f7505929fd27f0f82654b26d8c58). Read TEST-INFRA-PKG-2-PLAN-01.md and D-TI-70–92. Frozen PKG-1 candidate 318fdce11099f312a36f011f9f653ee0a224c1a0. Read FIX-06 RESULT, handoff and TEST-INFRA-PKG-1-FIX-06-INDEPENDENT-DELTA-REVIEW-CODEX.md (SHA-256 4945acf1937e17d01e9226b4ab2fa10c0f0b0f77baf1e1537919b611923e411e). FIX-06 remains HOLD.

1. Evaluate each D-P2-01 through D-P2-15 with a recommendation, evidence, dependency and acceptance test. Distinguish PKG-2 requirements from optional improvements. No approval or integration is implied.
2. Verify that only code authorizes execution and metadata cannot supply commands or arguments. Check catalog drift, historical group definitions and the three source profiles sharing a version string. Analyze ambiguous, missing and contradictory stage evidence. Provisional sources must never yield a false PASS.
3. Review immutable source bytes, separate derivatives, last receipt, privacy, original exits, withholding, partial capture, no-child states and ambiguous commit. Check the write_probe HOLD against proposed stagesReached without assuming the future source format fixes PKG-1.
4. Walk through libtest and TAP examples on paper. Check missing expected IDs, dynamic or parameterized tests, duplicates, zero tests, skips, truncation and mixed success signals. Distinguish environment prerequisites from proof that tests executed. Assess recovery 36 and W6 independently. Identify where classification must remain unknown.
5. Evaluate design implications of V-1–V-3 separately from Codex A's PKG-1 analysis. Identify which P2-S1–S4 designs are independent and what must wait for positive FIX-07 review. Return prioritized decisions, concrete corrections and migration/rollback risks.

## References and output

Consult the [roadmap adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) and relevant pinned references, including ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53, Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f and AionCore 503a87199eb978790ca77675b39c84b241535bf3 where relevant. Identify concrete paths, lines, useful concepts and limitations. Distinguish source evidence, documentation and inference. Do not execute or import external code.

Write TEST-INFRA-PKG-2-DESIGN-01-INDEPENDENT-REVIEW.md and its verified .md.sha256 under the reports directory above. Report in Polish. Include scope, sources, exact unresolved questions and prioritized handoff. Keep private data out. Do not overwrite another review. State any missing evidence explicitly.

No implementation, probes, scripts, builds, tests, installation, Git writes, roadmap edits, PR, publication, native execution, real providers, service or TPM activity. Existing restrictions remain. Stop after the report. Do not begin either fix.

Stop at INDEPENDENT TEST-INFRA-PKG-2 DESIGN REVIEW COMPLETE or BLOCKED with the precise missing prerequisite.

# TEST-INFRA-PKG-1-STATE-MATRIX-01

Codex A · 16 December 2026 · [Decision register](TEST-INFRA-01-DECISIONS.md)

## Scope

Static analysis only. Read local reports under C:\AI-Development-Team\reports\TEST-INFRA\ and verify the cited hashes. Read source through frozen Git objects only. The product reference is 4ca6728cdd969244af12cd89c250b0352c14114c. Treat local candidates separately. Do not inspect any active worktree or edit historical evidence.

## Independent PKG-1 state matrix before FIX-07

Apply D-TI-56–69 and D-TI-78–92. Frozen PKG-1 candidate 318fdce11099f312a36f011f9f653ee0a224c1a0. Read FIX-06 RESULT, handoff and TEST-INFRA-PKG-1-FIX-06-INDEPENDENT-DELTA-REVIEW-CODEX.md (SHA-256 4945acf1937e17d01e9226b4ab2fa10c0f0b0f77baf1e1537919b611923e411e). FIX-06 remains HOLD. Read TEST-INFRA-PKG-2-DESIGN-01.md (026fcb13643d3663d13545e140c0f3464f3c9f178c39dd26fe0bbe57d45ae5ee) and its -DECISIONS.md (718aca4ebd18f0d90c8fc44369442e5f5e12f7505929fd27f0f82654b26d8c58).

1. Derive reachable states from the producer first, then compare independently with the verifier. Inspect group definitions, prerequisites, provisioning, write probes, owner updates, command preparation, launch, capture, interruption, result, privacy, finalization, sealing, ambiguous commit and post-commit diagnostics. Include early refusals with no evidence.
2. Provide stable row IDs and explicit required, optional, forbidden, null and unknown fields. Map each row to source lines, governing decision, stage evidence, valid file set, root/probe set, child and runner exits, commitment, publication, expected verify result and applicable error reason. Separate integrity, completeness and command outcome. Explain observationally indistinguishable states. Do not infer stage solely from absent evidence.
3. Detail write_probe for single and multi-root groups. Include full roots with null results after a throw, null/missing/empty roots, all-success results inconsistent with a thrown probe, negative probes, owner-write failure after a negative result, early refusal and partial provisioning. Preserve valid no-child and unavailable stream cases. Identify the minimum checks that can be justified from PKG-1 records.
4. Specify a deterministic test-generation matrix on paper for Claude B. Include valid seeds, single-field and correlated mutations, expected independent rehash and verify outcomes, stale manifest controls, and fault removal before verification. State how equivalence classes cover the domain and list limits. Map existing 286 tests to remaining gaps where supported. No generated executable files.
5. Separately assess V-1 multi-filter Cargo arguments, V-2 explicit Node TAP reporter and V-3 libtest stability from frozen code and version-specific documentation. State what needs a later isolated experiment. Distinguish PKG-1 obligations from PKG-2 design choices.

## References and output

Consult the [roadmap adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) and relevant pinned references, including ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53, Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f and AionCore 503a87199eb978790ca77675b39c84b241535bf3 where relevant. Identify concrete paths, lines, useful concepts and limitations. Distinguish source evidence, documentation and inference. Do not execute or import external code.

Write TEST-INFRA-PKG-1-STATE-MATRIX-01.md and its verified .md.sha256 under the reports directory above. Report in Polish. Include scope, sources, exact unresolved questions and prioritized handoff. Keep private data out. Do not overwrite another review. State any missing evidence explicitly.

No implementation, probes, scripts, builds, tests, installation, Git writes, roadmap edits, PR, publication, native execution, real providers, service or TPM activity. Existing restrictions remain. Stop after the report. Do not begin either fix.

Stop at READY FOR TEST-INFRA-PKG-1-FIX-07 HANDOFF or BLOCKED with the precise missing prerequisite.

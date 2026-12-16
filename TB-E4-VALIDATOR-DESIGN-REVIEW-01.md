# TB-E4-VALIDATOR-DESIGN-REVIEW-01

Claude B · 16 December 2026 · [Decision register](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

## Scope

Static analysis only. Read local reports under C:\AI-Development-Team\reports\TRUSTED-CLI\ and verify the cited hashes. Read source through frozen Git objects only. The product reference is 4ca6728cdd969244af12cd89c250b0352c14114c. Treat local candidates separately. Do not inspect any active worktree or edit historical evidence.

## Independent validator design analysis before E4 FIX-05

Apply D-NQ-147–154. Read TB-E4-ARCH-01 and TB-E4-SYN-01-FIX-04-INDEPENDENT-DELTA-REVIEW-CODEX.md (SHA-256 3ab357f9e16acf392930255190475fe0c4908b87f51b3fae0d96bfcd0fd2d29a). Use frozen 77ec19a885011b61caf3742f6278cf041222e0c8 for submitted reports and model, with code at 0a8d20f7b776e52a0ea806e5750e4b023ed2b881. E4 FIX-04 remains BLOCKED. Read the original assignment [E4 FIX-04](TB-E4-SYN-01-FIX-04.md) and its frozen RESULT and handoff.

1. Reconstruct the model's legal event grammar independently from its public operations. Compare it with check_trace. Deliver a transition table indexed by session, generation, epoch, attempt, measurement, Job and phase. For each event specify prerequisites, legal predecessors, exact bindings, consumption, invalidation, new obligations, permitted successors and terminal checks.
2. Explain all review counterexamples including historical intent and ID reuse, SettlementRefused after JobStopRequested, mismatched ContinuityObserved and measurements before begin or from another session. Identify the first impossible event and the missing check. Preserve genuine restart uncertainty and both valid closure orderings.
3. Specify independent derivation of live Jobs, pending stops, first causes, recovery, permit generation, measurements and counters. Mark anything that cannot be derived from existing observations. Explain what minimal evidence would be required. Avoid assuming that a derived declaration proves itself.
4. Provide a deterministic negative and positive test matrix on paper covering deletion, duplication, reordering, substitution, stale identities and coordinated counter edits. Distinguish semantic rejection from diagnostic-only changes. Revisit X1/X1v, G3, W15 and the five diagnostic-only mutations against the reported 89 controls.
5. Give Claude C a prioritized bounded correction plan, with file and line references. Separate validator gaps from reachable model defects and future P10 or native questions. No changes to the candidate.

## References and output

Consult the [roadmap adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) and relevant pinned references, including ECC 4adeee6732a12d1540f49a4d50a38ce8c97f9a53, Agenting OS 6a673f3c9b8c5005740494a568eb1ffb7f3c5a8f and AionCore 503a87199eb978790ca77675b39c84b241535bf3 where relevant. Identify concrete paths, lines, useful concepts and limitations. Distinguish source evidence, documentation and inference. Do not execute or import external code.

Write TB-E4-VALIDATOR-DESIGN-REVIEW-01.md and its verified .md.sha256 under the reports directory above. Report in Polish. Include scope, sources, exact unresolved questions and prioritized handoff. Keep private data out. Do not overwrite another review. State any missing evidence explicitly.

No implementation, probes, scripts, builds, tests, installation, Git writes, roadmap edits, PR, publication, native execution, real providers, service or TPM activity. Existing restrictions remain. Stop after the report. Do not begin either fix.

Stop at READY FOR TB-E4-SYN-01-FIX-05 HANDOFF or BLOCKED with the precise missing prerequisite.

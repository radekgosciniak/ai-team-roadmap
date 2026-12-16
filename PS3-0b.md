# PS3-0b

Claude C · 16 December 2026 · [D-NQ-160](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)

Prepare a versioned annex to [PS-3-ARCH-01](PS-3-ARCH-01.md). The design direction was endorsed. Q-1 through Q-10 still require operator decisions. Do not assume approval of a reviewer recommendation.

## Inputs

Product reference 4ca6728cdd969244af12cd89c250b0352c14114c. Verify the cited local documents against their hashes. Use existing reports and frozen Git objects only. Do not inspect other active worktrees. Separate verified facts, reviewer inferences, recommendations and pending operator choices. Preserve historical documents unchanged.

Under C:\AI-Development-Team\reports\TRUSTED-CLI\ verify these SHA-256 values.

- PS-3-ARCH-01.md — 2a085bd71f3bd2c1bb430a5cc8bd83bea24fa0895c95f0ea144bc7e59e9de9d0
- PS-3-ARCH-01-DECISIONS.md — 3cc9468bc1777a2d667da9e88aeea9e15096d400ae43cd460ee3aa4650ad1cb8
- PS-3-ARCH-01-INDEPENDENT-REVIEW.md — 1e43520faaa334e800543a02a263ba274c9162664ea4a0b533384cc57cee8209

Read the B1, PS-2 and TB-E4 architecture inputs, the E4 FIX-04 independent review and D-NQ-147–154. Treat E4 FIX-04 as blocked. No dependency on an active FIX-05 or retry implementation.

## Required annex

1. Map every review finding R-01 through R-14 and L-1 through L-3 to the affected PS3-D01–D14 decisions, changed clauses, residual risk and a paper acceptance case. For each P1 include the old counterexample, proposed ordering, expected result and what remains unproven.
2. R-01 and Q-1. Compare durable intake of restrictive requests outside M with alternatives. Specify acceptance, persistence, authorization, duplicate handling, denial of invalid requests, crash recovery, fairness and ordering with M and the journal. Explain what happens when a new request arrives between draining the queue and creation or resume. State the precise point at which revocation takes effect.
3. R-02 and Q-2. Separate installationGeneration, issuerEpoch, policySeq, storeSeq, selectionSeq and journalSeq. Compare journal-only reservations with alternatives. Show how a valid attempt avoids invalidating its own consent or excluding itself while another session remains excluded. Provide an invalidation table for consent, eligibility, permits and running work.
4. R-03 and Q-3/Q-4/Q-8. Distinguish locally effective revocation from externally confirmed rollback protection. Cover unavailable registry, restored disk, remote revocations, uncertain advance, retry authority and operator-visible status. Compare conditional TPM and registry options. State when the guarantee is impossible. Do not infer proof of no outstanding offline revocation from Matching alone.
5. Q-5–Q-7. Specify reconciliation ownership for commitUnknown and abandoned pending writes, idle versus interrupted restarts and receipt authority. Compare asymmetric verification with a non-authoritative receipt. Keep R-06 separate from the E4 validator correction.
6. Q-9/Q-10. Compare reservation versus full-session publication exclusion, effects on running work, broker-clock deadlines and timeout handling. Assess epoch fencing under M against stale executors, lock loss and restart. Identify the limits of modeled fencing and what still requires P10 native proof. Preserve unknown history and separate recovery obligations.
7. Recalculate all 26 timelines with C/S/W/T, cumulative counts, assumptions and explicit uncertainty. Reconcile T-02, T-10, T-16, T-18 and T-25 individually. Include alternative outcomes where an operator choice affects the result. Add proposed entry criteria for PS3-SYN-01 and PS3-SYN-02. Keep both on hold.

## Deliverables

- PS3-0b.md with corrections, traceability and timelines.
- PS3-0b-DECISIONS.md preserving Q-1–Q-10 and their intent. Give alternatives, recommendation, consequences, dependencies and unresolved evidence. Prioritize Q-1–Q-3 then Q-5–Q-7.
- PS3-0b.sha256 covering both documents.

Read the [external repository map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) at this revision. Consult relevant pinned ECC, Agenting OS and AionCore sources. Cite exact revisions and paths for applicable patterns and their limits. Do not run external code or import it.

Static design and report writing only. No scripts, executable probes, builds, tests, code or policy edits, Git writes, roadmap edits, PR, publication, service or permission changes, credential access, TPM activity, real providers, Stage C or MXC. B3.1 remains open, AUTH-NQ-A–H closed and NQ-2/3 integration on hold. Report in Polish. Write the new files only in the input reports directory. Verify SHA-256 for both new documents. Report BLOCKED on an indispensable missing input or mismatch. Do not proceed to implementation.

Stop at READY FOR PS3-0b OPERATOR DECISIONS.

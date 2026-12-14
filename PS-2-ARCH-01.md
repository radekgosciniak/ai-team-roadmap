# PS-2-ARCH-01 · Codex assignment

## Assignment

Prepare the detailed B1 acquisition helper architecture for Command Center under D-NQ-56. Work in parallel with Claude A. This is static design only. Do not implement the helper or review the active PS-1 delta.

### Inputs

- Read [D-NQ-46–56](PKG-Q-NATIVE-DECISIONS-2026-12-14.md) and the [PS-1 contract](NQ-1-PS-1-HANDOFFS.md). Use frozen AI-Development-Team Git objects at `81d924fe6cb193a1601c530d5abc3948ed2ebac5` only. Record inaccessible inputs. Do not change Git settings.
- Read the local TRUSTED-CLI NQ-1-B3-ARCH-01 report set and independent review, including the guarantee matrix and §5. Verify their hashes. Expected independent report SHA-256 is `12d237e8323b26c02537c3c8da4459cb56c8662232ff5e3db391e97907838a1f`. Read applicable CUSTODY-01 and Trust Broker design material. Approved roadmap decisions govern conflicts.
- Consult the [external adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Evaluate relevant pinned material, including OpenWorker approval boundaries, Agenting OS reported versus verified state and ECC evidence ordering. Cite repository, revision, path, observed behavior and adapt/reject/defer rationale. Mark documentation-only or unavailable references. Use primary Microsoft and vendor documentation for platform and distribution claims. Keep assumptions and future measurements explicit.

### Design questions

1. Preserve U1–U3. Map trusted actors, bootstrap, independent machine authority, protected dependencies and policy, enrollment, replacement and revocation. Distinguish vendor authenticity, protected custody and live verifier integrity. Explain what remains unproven with a developer build and under the same operator token.
2. Define the smallest fixed-operation helper contract and operator confirmation model. Specify which decisions the helper owns independently, bounded inputs, outputs and refusal reasons. No caller-selected commands, paths or arbitrary signing. No elevated execution of vendor code. Compare reuse of Trust Broker concepts with a B2 fallback if B1 cannot meet the model.
3. Design Claude acquisition from official distribution, OpenPGP manifest, SHA-256 and Authenticode checks, identity and key rotation, dependency review and stop conditions. No weaker fallback or redistribution. Distinguish unresolved legal and authentication questions from technical feasibility.
4. Trace protected creation from the first object through committed publication. Define the PS-1 receipt contract, independent issuer trust, exact inventory, installation identity, generation and policy binding. Explain refusal on unknown history, replay or incomplete publication. Include handoff to PS-3 for update, rollback, restore, interrupted operations, exclusion during launch/retry, removal and D-NQ-51 retention. Identify any PS-1 interface mismatches as proposals only.
5. Provide a minimum PS-2 implementation plan, dependencies, alternatives, relative cost, operator decisions and evidence matrix. Separate synthetic checks, later authorized native probes and independent review. Explicitly identify what would block B1 and when to revisit B2. A future independent reviewer must be separate from this design session.

### Limits and output

No active worktree inspection, implementation, executable prototypes, tests, builds, installations, dependency changes, artifact downloads, UAC, ACL or system changes, provider execution, account or credential access, Stage C, MXC, Git writes, roadmap edits or publication. AUTH-NQ-A–H remain closed. NQ-2/3 integration remains on hold.

Write only local reports under reports/TRUSTED-CLI/ named PS-2-ARCH-01.md, PS-2-ARCH-01-DECISIONS.md and PS-2-ARCH-01.sha256 covering both. Verify the checksums. If the location is unavailable, return the reports directly. Summarize in Polish. Stop at READY FOR PS-2 ARCHITECTURE DECISIONS or identify the concrete blocker. No B3.1 closure or implementation authorization.

# Native qualification decisions · 14 December 2026

**Current work is NQ-1.** The owner approved D-NQ-01–10 and D-NQ-12–20 with the conditions below. D-NQ-11 is deferred to NQ-8. Implementation authority covers NQ-1 through NQ-4 with synthetic validation only. All AUTH-NQ-A–F remain closed.

[Verified merge checkpoint](CURRENT-STATUS-2026-12-14-PKG-Q-MERGE.md) · [External references](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md)

The implementation baseline is [c973439](https://github.com/radekgosciniak/AI-Development-Team/commit/c9734394e77b4dbe634c3bd3e302b0bf58f40f82). The merged code rejects incomplete evidence. Native admission remains unavailable. B-3 is incomplete for both providers, and all 12 Stage C checks are still inconclusive. Codex also lacks A-4/A-5 measurements, complete B-2 and an approved MXC recheck.

## Decisions

| ID | Owner decision |
|---|---|
| D-NQ-01 | B. Qualify Claude first. Codex proceeds independently on the shared framework. Both providers retain their required checks. |
| D-NQ-02 | Implement NQ-1–4 with synthetic fixtures only. Begin with NQ-1. |
| D-NQ-03 | A. Bind qualification to an installation. Each work account still requires a fresh verified identity at Start. |
| D-NQ-04 | A. One dedicated qualification account per provider for A/B/C, with an isolated logged-out fixture for B-3. |
| D-NQ-05 | The operator signs in through the existing official flow into an isolated managed profile after AUTH-NQ-A. |
| D-NQ-06 | A. One native intake consent covers the disclosed A+B launches for one session. C requires separate native consent. Final record approval remains separate. |
| D-NQ-07 | A. Give each child an explicit approved environment without inheritance or global changes. Include the environment policy and digest in launch binding. |
| D-NQ-08 | Adopt Claude stream-json with verbose output, system/init inventory and a versioned contract in NQ-2. |
| D-NQ-09 | A, conditional. Use a harness-owned loopback endpoint, positive control and tool events. Report only what the observation measures. Silence cannot establish complete network isolation. Missing controls or evidence yield INCONCLUSIVE. |
| D-NQ-10 | A. Disclose estimated usage and bound the session to at most 12 tests and three attempts per test under D-S0-2. No model usage authorized today. |
| D-NQ-11 | **Deferred to NQ-8.** Establish MXC recheck semantics and invalidation events before approval. A boot-session attestation is not approved. Codex stays blocked. |
| D-NQ-12 | A. Keep OS build binding for Claude. |
| D-NQ-13 | A, conditional. Evaluate the exact Codex binary and version against all required checks. Unproven delegation isolation blocks qualification. |
| D-NQ-14 | Reuse the strict account/read adapter for Codex B-2 against EXPECTED. |
| D-NQ-15 | A. Write-capable work needs separate qualification and Stage C semantics. Read-only evidence cannot authorize writes. |
| D-NQ-16 | A. Implement operator revocation with native approval, guarded storage and audit before MVP acceptance. |
| D-NQ-17 | A, conditional. Measure first. Consider one protected measurement per Start only after proving equivalent validation. No cross-Start cache. |
| D-NQ-18 | A, conditional. At expiry during consent, allow one automatic re-probe. Require age strictly below 60,000 ms and unchanged account, identity, installation, qualification digest, task and permissions. Changes require new consent. |
| D-NQ-19 | Modified A. Prepare requalification automatically after updates. A+B launches still require D-NQ-06 consent and C always requires separate consent. |
| D-NQ-20 | A. Keep NB-01, NB-02 and TEST-INFRA-01 independent. Prefer test environment improvements before NQ-3 validation. |

## Delivery sequence

1. **NQ-1** binds the disclosed session to native consent and isolated child environments. Review launch invariants and the delta independently.
2. **NQ-2** covers B-3 and Claude stream-json. **NQ-3** provides the synthetic Stage C core with positive controls. Both depend on NQ-1.
3. **NQ-4** integrates the Claude adapter and separate C consent after NQ-2 and NQ-3. Synthetic validation cannot produce a production qualification.
4. Planned work beyond the current implementation scope includes NQ-5 timing, NQ-6 UX and NQ-7 native Claude qualification. NQ-8–12 address Codex, NQ-13 revocation and NQ-14 write scope. PKG-W/A/F/U, outstanding acceptance work and real-agent E2E remain open.

## Separate execution approvals

| Closed approval | Scope |
|---|---|
| AUTH-NQ-A | Provision and sign in to isolated test accounts |
| AUTH-NQ-B | Native Claude qualification and approval |
| AUTH-NQ-C | First Claude read-only task on a fictional fixture |
| AUTH-NQ-D | Native Codex qualification including MXC |
| AUTH-NQ-E | First real Codex task |
| AUTH-NQ-F | Write-capable execution and real-agent E2E |

Functional MVP acceptance remains outstanding.

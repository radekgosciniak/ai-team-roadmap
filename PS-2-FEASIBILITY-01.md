# PS-2-FEASIBILITY-01 · Codex A

## Assignment

Prepare the final feasibility comparison for the operator's PS-2 architecture choice. D-NQ-57–66 authorize static analysis only. Reuse PS-2-ARCH-01. Do not repeat the design study or implement anything.

Read the [decision register](PKG-Q-NATIVE-DECISIONS-2026-12-14.md), [original scope](PS-2-ARCH-01.md), local TRUSTED-CLI PS-2-ARCH-01.md and PS-2-ARCH-01-DECISIONS.md, their checksum manifest, the independent B1 review and CUSTODY-01 evidence. Verify input hashes. Use frozen AI-Development-Team objects at `81d924fe6cb193a1601c530d5abc3948ed2ebac5` only. No inspection of active worktrees, PS-1 changes or other sessions.

Compare the following options using the same criteria.

| Option | Scope |
|---|---|
| A | B1 acquisition with an unprivileged local verifier |
| B | B1 acquisition with the existing Trust Broker. Identify proven reuse, required extensions and any transition to B2. |
| C | B1 or B2 with TPM 2.0 as a candidate for machine-state continuity. Evaluate both enforcement choices. |
| D | Independent external state registry. Specify the local enforcement it still requires. |

Separate launch enforcement from state freshness. C and D may complement A or B. Do not assume TPM, a remote registry or a broker solves both problems. For each option assess U1–U3, trusted bootstrap and issuer replacement, final E4 decision and retry, restoration, revocation, offline behavior, UX, operational cost, code reuse, dependencies and effect on Functional MVP. Distinguish application availability, local review and provider admission when offline. Include recovery after hardware replacement, loss of trusted state or a service outage. Unknown continuity must refuse admission. No mandatory external service or hardware dependency has been selected.

Use the [external adoption map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Cite relevant source paths and revisions for ECC and Agenting OS, distinguish OpenWorker documentation from approved pins, and explain what can be adapted or rejected. Verify platform claims against primary documentation. Identify documented guarantees, design assumptions and unmeasured claims separately.

Deliver one comparison table, one recommended minimum viable configuration or a reasoned no-go, one fallback, explicit stop conditions, and the smallest next decision for the operator. List any native measurements still needed without performing them. Give relative effort and critical dependencies. Avoid unsupported calendar estimates.

No code, builds, tests, native probes, elevation, UAC, ACL or OS changes, installs, provider downloads or execution, credentials, Git writes, roadmap edits, publication or integration. AUTH-NQ-A–H closed. Do not modify previous reports.

Write only local reports under reports/TRUSTED-CLI/ named PS-2-FEASIBILITY-01.md and PS-2-FEASIBILITY-01.md.sha256. Verify the checksum. If unavailable, return the report directly. Summarize in Polish. Stop at READY FOR PS-2 ARCHITECTURE SELECTION or report a concrete blocker. No B3.1 closure.

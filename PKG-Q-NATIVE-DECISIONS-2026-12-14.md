# Native qualification decisions · 14–16 December 2026

**16 December · NQ-RETRY-01 acceptance on hold.** [Claude A · bounded synthetic correction](NQ-RETRY-01-FIX-01.md) and [Claude D · contract review](NQ-RETRY-01-CONTRACT-REVIEW.md) can proceed independently. Codex A reviews the corrected model after the PKG-1 matrix. PS-1 merge verified. E4 FIX-04 blocked. B3.1 open. AUTH-NQ-A–H closed. NQ-2/3 integration on hold.

**PS-3 · [PS3-0b](PS3-0b.md) authorized for Claude C.** The independent architecture review identified three P1 gaps. The synthetic lifecycle model remains on hold.

[Verified merge checkpoint](CURRENT-STATUS-2026-12-14-PKG-Q-MERGE.md) · [External references](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md)

The implementation baseline is [c973439](https://github.com/radekgosciniak/AI-Development-Team/commit/c9734394e77b4dbe634c3bd3e302b0bf58f40f82). The merged code rejects incomplete evidence. Native admission remains unavailable. B-3 is incomplete for both providers, and all 12 Stage C checks are still inconclusive. Codex also lacks A-4/A-5 measurements, complete B-2 and an approved MXC recheck.

## Decisions

| ID | Owner decision |
|---|---|
| D-NQ-01 | B. Qualify Claude first. Codex proceeds independently on the shared framework. Both providers retain their required checks. |
| D-NQ-02 | Implement NQ-1–4 with synthetic fixtures only. Hold NQ-2 and NQ-3 integration until the NQ-1 corrections pass independent review. |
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

## NQ-1 review and corrective decisions · 14 December 2026

Independent review of local candidate `f861b7a883394f503e146cee0e39567a376d8fe3` found four blockers. GAP-03 passed. Submitted patches and evidence hashes were verified. Git ownership limited independent verification of worktree cleanliness.

| ID | Approved scope |
|---|---|
| D-NQ-21 | Correct B1–B4 together in NQ-1-FIX-01. Validate synthetically. |
| D-NQ-22 | B1/B2. Remove account selection from the qualification IPC request. The backend resolves a unique dedicated binding for the provider. |
| D-NQ-23 | Distinguish work and qualification purposes in trusted state. Never promote existing accounts automatically. Refuse missing, ambiguous, wrong-purpose or changed bindings. Exclude qualification accounts from work selection. Disclose only verified facts. |
| D-NQ-24 | Adapt only test expectations that encode the invalid IPC contract. Preserve negative assertions and all unrelated acceptance criteria. Document the before/after mapping. |
| D-NQ-25 | B3. Bind every actual launch and retry to the approved executable, installation and package under effective holds. Refuse changes or unverifiable identity before child creation. |
| D-NQ-26 | B4. Compare the actual child environment digest with its approved stage before creation. Authenticate measured digests in launch and observation evidence. Preserve confidentiality and verify historical evidence without recreating old temporary paths. |
| D-NQ-27 | Retain IntakeScope for now. Track future refactoring separately. |
| D-NQ-28 | Test real command deserialization for changed critical IPC contracts using synthetic state and fake confirmation. Preserve backend control of consent. |
| D-NQ-29 | Independently review B1–B4 and direct regressions before integrating NQ-2 or NQ-3. |

### Follow-ups outside the correction

| ID | Backlog |
|---|---|
| NQ-NB-01 | Replace ambient intake with an explicit typed dependency. |
| NQ-NB-02 | Localize native confirmation windows in Polish and English. |
| NQ-NB-03 | Distinguish authorizations from actual process starts. |
| NQ-NB-04 | Align Rust and TypeScript diagnostic categories. |
| NQ-NB-05 | Explain repeated calls and retries in the operator disclosure. |

Before AUTH-NQ-A, assess account licensing and isolated profile options. D-NQ-04 remains in force. No provisioning, login or native execution is authorized.

## FIX-01 review and owner decisions · 14 December 2026

Codex reviewed local candidate `dcafbee9613e7bdbc6f0f674f6e72602d5759132`. All 23 evidence hashes and patch bodies verified. Git ownership limited independent verification of worktree cleanliness. B3 and B4 block acceptance.

| ID | Approved decision |
|---|---|
| D-NQ-30 | Close B1 and B2 for synthetic scope. Native Tauri dispatch and actual account provisioning remain unverified. |
| D-NQ-31 | Ratify the four mechanical env_evidence None initializers in qualification_test_fixture.rs and tc5, tc6 and tc7 tests. This grants no current eligibility exception. |
| D-NQ-32 | Permit targeted changes to fixtures and expectations that accept missing current environment evidence. Document each change and retain unrelated assertions. |
| D-NQ-33 | At approval and admission require the provider's approved environment keys and both measured stage digests for the current contract, even if a record omits the keys. |
| D-NQ-34 | Preserve historical decoding and MAC verification independently of current eligibility. |
| D-NQ-35 | E4/NQ-1 owns package membership continuity through child creation, including retries. Assess feasibility and implement the minimal supported correction. Refuse when protection is unavailable. A fundamental redesign requires an owner decision. |
| D-NQ-36 | Authorize bounded synthetic recovery diagnostics with fresh short fixture roots. If failures persist compare with f861b7a under equivalent conditions. Keep the RT13 collector case separate. |
| D-NQ-37 | One NQ-1-FIX-02 package followed by independent review of B3, B4, recovery evidence and direct regressions. Hold NQ-2 and NQ-3 integration until acceptance. |

### Historical assignments before the FIX-02 review

- **Claude A** owns candidate changes, tests and FIX-02 evidence. The 36 earlier failures included 35 missing fixture cases and one collector-specific W6 test. The independent run excluding W6 yielded 2 passes and 34 access refusals. Cause unresolved.
- **Claude B** completed static planning and may implement [TEST-INFRA-PKG-1](TEST-INFRA-01-DECISIONS.md) in a dedicated worktree. Lightweight synthetic runner tests only. Claude A owns recovery diagnostics.
- **Codex** waits for FIX-02. Infrastructure planning does not gate the review. No FULL, publication or native execution is authorized by these decisions.

## FIX-02 review and approved decisions · 14 December 2026

Codex reviewed local candidate `81d924fe6cb193a1601c530d5abc3948ed2ebac5`. All 19 evidence hashes and three patches were verified. Ownership restrictions limited independent worktree status checks. The review found that a current permissions snapshot alone cannot establish continuous package protection.

| ID | Owner decision |
|---|---|
| D-NQ-38 | Close B4 and accept the bounded 36/36 recovery result. Keep the RT13 W6 collector case separate. The earlier access refusals remain unexplained. The executable hash transcription discrepancy limits evidence attribution. Preserve the original transcript. |
| D-NQ-39 | Ratify OD-2 for RESULT §6 items 4–6 only. Keep the private fixture and scoped test-only installer model with unmodified production controls. |
| D-NQ-40 | Include launch_integrity.rs in the harness digest before generating real evidence. Document requalification effects and preserve historical readability. |
| D-NQ-41 | NQ-6 must explain unverifiable installation protection in Polish and English before consent. Retain the authoritative check on every attempt. |
| D-NQ-42 | B3.1 remains the sole NQ-1 implementation blocker. Protected machine-wide installations are an initial compatibility target only when their actual provenance and continuous protection are established. |
| D-NQ-43 | NQ-1-B3-ARCH-01 compares managed provider storage with alternative approaches. Design and static analysis only. |
| D-NQ-44 | Use the same criteria for security, installation, privileges, updates, licensing, user experience, cost and Windows feasibility. |
| D-NQ-45 | Technical plans for NQ-2 and NQ-3 may proceed in parallel. Integration waits for B3.1 closure and independent verification. |

### NQ-1-B3-ARCH-01

Compare a verified machine-wide installation, a Command Center managed copy, an official standalone distribution if available, an isolated environment and a fifth approach grounded in the [reference map](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md). Separate evidence about source authenticity from protection through each launch and retry. A new copy requires its own installation identity and qualification. Report unproven assumptions and the smallest viable route to a first Claude task.

No FIX-03 implementation, installer, permission changes, account provisioning, provider execution or native tests are authorized by this decision. The separate [TEST-INFRA-PKG-1](TEST-INFRA-01-DECISIONS.md) review found three blockers. D-TI-26–34 authorize FIX-01 independently of NQ-1.

## B1 decision · D-NQ-46–55

The following decisions supersede the analysis-only limit for PS-1. B1 here names the storage architecture. The prior IPC finding B1 remains closed in synthetic scope.

| Decision | Approved scope |
|---|---|
| D-NQ-46 · OD-ARCH-01/02 | Select B1 with unchanged U1–U3. A fixed-operation elevated helper is planned for acquisition, update and removal. Normal operation stays unprivileged. |
| D-NQ-47 · OD-ARCH-03/04 | Require per-machine Command Center before Functional MVP. Defer developer bootstrap and explicit residual-risk review until before NQ-7. |
| D-NQ-48 · OD-ARCH-05 | Reserve `C:\Program Files\CommandCenterProviders\<provider>\<version>-<id>\`. The trusted creator must protect the tree from creation and record file and directory identities in protected provenance. |
| D-NQ-49 · OD-ARCH-06/07 | Target OpenPGP manifest verification, SHA-256 and Authenticode for Claude. Review dependencies separately. No fallback approved. Defer Codex specifics to NQ-8. |
| D-NQ-50 · OD-ARCH-08/09 | Disable vendor self-updates and verify effectiveness before reliance. Bind policy changes to evidence. Adapt PK-1 for store layouts. Under PK-3 every acquisition needs fresh qualification. User installations stay untouched and ineligible. |
| D-NQ-51 · OD-ARCH-10 | PS-3 retention covers active, previous and all versions referenced by unexpired records. No removal authorized now. |
| D-NQ-52 · OD-ARCH-11/12 | Defer alternatives beyond MVP. If B1 proves infeasible, reconsider B2 broker before any weakening of U1–U3. |
| D-NQ-53 · OD-LEG-05 | Never bundle or redistribute vendor binaries. OD-LEG-01–04 remain open. Assess personal local CLI use and commercial integration separately. No approval of subscription routing or credential handling. |
| D-NQ-54 | Claude A may implement PS-1 / FIX-03 locally with synthetic validation only. Preserve D-NQ-40/41. No PS-2, elevation, ACL changes, actual store, downloads, provider runs, FULL or product publication. |
| D-NQ-55 | Codex independently reviews B1 statically against the frozen baseline. A separate delta review must assess PS-1. B3.1 also requires independent evidence for trusted creation and lifecycle continuity. D-NQ-45 still applies. |

## D-NQ-56 · PS-2-ARCH-01

The operator authorized Codex to design the privileged acquisition helper in parallel with Claude A's synthetic PS-1. [Assignment and deliverables](PS-2-ARCH-01.md). No PS-2 or PS-3 implementation, bootstrap, elevation, downloads or native activity. The future PS-2 implementation review belongs to a different session.

The independent B1 architecture review at frozen product revision `81d924f` supports synthetic PS-1 conditionally. Its §5 proposes evidence for trusted origin, equal present states with different histories, issuer refusal, exact inventory, concurrency and evidence compatibility. These are review cases, not measured results. A separate PS-1 delta review and independent proof of creation and lifecycle continuity remain required under D-NQ-55.

## D-NQ-57–66 · Operator decisions on PS-2-ARCH-01 · 14 December 2026

| Decision | Approved direction and limits |
|---|---|
| D-NQ-57 · PS2-D01 | Preserve U1–U3. Compare live verifier and final E4 enforcement with existing Trust Broker capabilities before selecting B1 or B2. |
| D-NQ-58 · PS2-D02 | Design for an independently authenticated per-machine installer and issuer authority outside the package. Developer bootstrap remains undecided. |
| D-NQ-59 · PS2-D03 | Compare local, TPM 2.0 and external freshness options. No mandatory online service or TPM requirement approved. Refuse admission if continuity is unknown. |
| D-NQ-60 · PS2-D04 | Design minimum is one fixed acquisition, one policy-selected Claude Windows x64 release on local NTFS, separate PL/EN confirmation before acquisition. |
| D-NQ-61 · PS2-D05 | Require pinned OpenPGP, SHA-256 and publisher-bound Authenticode together. Dependencies and rotation require separate review. |
| D-NQ-62 · PS2-D06 | Trusted ownership and protection from creation. Protected staging and publication semantics require later proof. |
| D-NQ-63 · PS2-D07 | Align the versioned receipt outside package inventory with authoritative state, exact identities, PK-1 and fresh PK-3 qualification. PS-1 compatibility remains unverified. |
| D-NQ-64 · PS2-D08 | Separate acquisition, state commit, qualification and activation. Coordinate lifecycle transitions and retain all versions if references are incomplete. |
| D-NQ-65 · PS2-D09 | Keep OD-LEG-01–03 open for separate personal and commercial assessment. OD-LEG-04 deferred to NQ-8. |
| D-NQ-66 · PS2-D10 | Authorize [PS-2-FEASIBILITY-01](PS-2-FEASIBILITY-01.md) for Codex A as the final static comparison before selection. Implementation requires a new decision and a separate independent reviewer. |

No PS-2/3 implementation, purchases, native probes or execution authorized. B3.1 and the D-NQ-55 evidence requirements remain open.

## 14 December · PS-1 candidate awaiting independent review

Local FIX-03 at `4630440` on `81d924f` is ready for [independent delta review](PS-1-FIX-03-DELTA-REVIEW.md). Submitted NQ-1 FAST 56/56. INTEGRATION 801 passed, 32 failed, 6 ignored. Failure names match FIX-02. No new standalone 36-case recovery run or FULL. Production refuses all installations. Review must explicitly resolve the §5 final-decision timing gap in fix03_08. No deferral accepted by this checkpoint. B3.1 remains open.

## 15 December 2026 · D-NQ-67–75

The FIX-03 independent review accepted cases 1, 2, 3 and 6 within synthetic scope. Cases 4 and 5 failed. Recovery clarification: the reviewer counted 36 passes inside the supplied INTEGRATION run. W6 failed separately. No fresh standalone recovery run. The review reused existing test evidence.

| Decision | Operator-approved scope |
|---|---|
| D-NQ-67 | Select B1 trusted acquisition and B2 final launch enforcement as the local design direction. TPM 2.0 continuity remains conditional on feasibility. |
| D-NQ-68 | Base B2 on the existing Trust Broker. Its current custody-only mode does not enforce E4. |
| D-NQ-69 | Opening Command Center must remain possible without TPM. The proposed local launch profile requires independently verified continuity. Unknown continuity means refusal. No hardware requirement finalized. |
| D-NQ-70 | Keep B2 with an independent external registry as fallback for continuity only. No service deployment or automatic fallback authorized. |
| D-NQ-71 | Preserve U1–U3. Neither TPM nor an external registry substitutes for trustworthy E4 enforcement. |
| D-NQ-72 | Authorize [PS-1 / NQ-1-FIX-04](PS-1-FIX-04.md) locally and synthetically for image binding, duplicate identities and ordered revocation versus creation only. |
| D-NQ-73 | Permit the specific conflicting success expectation in fix03_08 to be replaced with pre-creation refusal and zero additional creation calls. Preserve unrelated assertions, successful controls and receipt protection. |
| D-NQ-74 | Preserve exact command exit codes and raw logs privately for subsequent runs. Supply hashes and sanitized review evidence. Record missing historical evidence without reconstruction. |
| D-NQ-75 | Authorize [TB-E4-ARCH-01](TB-E4-ARCH-01.md) as a static design of the minimum broker extension. No broker code, installation, service changes, native probes or TPM operations. |

Independent delta review still required. No PS-2/3 implementation, production trust, provider execution, product publication or merge is authorized.

## 15 December 2026 · D-NQ-76–83

| Decision | Approved scope |
|---|---|
| D-NQ-76 | Preserve custody-only behavior, refusals and existing tests unchanged. |
| D-NQ-77 | Keep E4 a separate, default-off capability. No service mode or production route is enabled. |
| D-NQ-78 | Model one active Claude qualification session with one attempt in flight. |
| D-NQ-79 | Require an ordered decision before creation and another before resume. Effective revocation before creation means zero new calls. Between creation and resume it means zero resumes and termination. After resume it means stop the job and prevent further attempts. |
| D-NQ-80 | Model shared ordering with PS-3. Unknown continuity, pending publication or lost exclusion prevents progress. Actual cross-process coordination remains open. |
| D-NQ-81 | Count creation calls, successful creations and resumes separately from authorizations, checks and helper activity. |
| D-NQ-82 | Authorize [TB-E4-SYN-01](TB-E4-SYN-01.md) in a separate local worktree. Deterministic test model only. No service, real IPC, child launch, OS integration or TPM operations. |
| D-NQ-83 | Require independent review by a different session from the model author. Review PS-1 separately. No automatic adoption or native authorization. |

U2 isolation and exclusion during service failure remain unproven. D-NQ-75's design phase is complete. D-NQ-82 is limited to the first synthetic increment in §6.

## 15 December 2026 · D-NQ-84–91

| Decision | Operator-approved scope |
|---|---|
| D-NQ-84 | Claude C may implement [TB-E4-SYN-01-FIX-01](TB-E4-SYN-01-FIX-01.md) in the existing isolated model only. |
| D-NQ-85 | Bind the store generation to consent for the whole session. A generation change requires fresh consent in a new session. |
| D-NQ-86 | Check current PS-1 data against approved context at both creation and resume. |
| D-NQ-87 | Observed unknown or divergent continuity after resume stops the job, prevents successful settlement and closes the session permanently. |
| D-NQ-88 | Acquire exclusion before the resume decision and preserve it through resume or safe refusal. Assert the event order. |
| D-NQ-89 | Retry only authorized steps with trusted retryable outcomes. Preliminary version is single-shot. Adapt t03, t08 and t13 accordingly, preserving budget, negative coverage and historical mapping. |
| D-NQ-90 | Separate the tracked manifest of shareable artifacts from private local evidence and its untracked manifest. No publication authorized. |
| D-NQ-91 | Require independent delta review before considering the next model increment. No changes to the service, native execution or broader integration. |

PS-1 FIX-04 at 4190c6f is a separate candidate. Submitted FAST fix03 + fix04 16/16, INTEGRATION 806/32/6. The open cross-process obligations remain outside the single-process model.

## 15 December 2026 · D-NQ-92–99

Claude B's independent review of Claude C's ef7a446 confirmed the original generation, PS-1 context and continuity corrections. A closed suspended session could still resume and settle successfully. The retry classification also needs an explicit rule.

| Decision | Approved scope |
|---|---|
| D-NQ-92 | Authorize [E4 FIX-02](TB-E4-SYN-01-FIX-02.md) in the deterministic test model only. |
| D-NQ-93 | Closing a session prevents resume, successful settlement and new attempts. Stop an outstanding job exactly once. Permit cleanup without reopening. |
| D-NQ-94 | Use the closed retry policy below per step. No blanket retry from Inconclusive or caller-supplied classification. |
| D-NQ-95 | Provider exit status or parsed output alone cannot authorize retry. Require independent trusted evidence of the cause. |
| D-NQ-96 | Bind retry permission to the same session, generation, step and preceding attempt. Consume it once. Invalidate stale rights on error or closure. |
| D-NQ-97 | Uncertain continuity requiring recovery blocks a new session until recovery is explicitly resolved. A later Matching observation alone cannot restore authority. |
| D-NQ-98 | Independently validate retry, generation and terminal-state event order from the trace. |
| D-NQ-99 | Require independent delta review before broader work. No production policy changes, integration or native authorization. |

### Shared retry decision for E4 and PS-1 assessment

| Condition | Decision |
|---|---|
| Preliminary version, unknown step or step with no explicit retry policy | Single attempt |
| Explicitly retryable measurement with trusted confirmation of a transient infrastructure failure before any process was created | Eligible for a fresh one-use permit, subject to all current checks and a maximum of three total attempts including the first |
| API failure with uncertain effect, ambiguous process state, provider nonzero exit, malformed output, loss of integrity or continuity, or any unlisted cause | No retry |

Count entry to a creation API separately from successful process creation. Failure alone never proves transience or absence of a process. A prior permit never survives consumption. A fresh permit requires its own eligible outcome. Compare PS-1 FIX-05 evidence against this target and distinguish existing product behavior from target policy. Report any mismatch separately. No production edits authorized here.

## 15 December 2026 · D-NQ-100–114

| Decision | Approved scope |
|---|---|
| D-NQ-100 | Accept PS-1 at e0577a7 for its original synthetic scope, including the actual retry-loop evidence. No native qualification or production enforcement claim. |
| D-NQ-101 | Close the PS-1 FIX-01–05 series. Retain the independent review and its evidence limitations. |
| D-NQ-102 | Separate NQ-RETRY-01 for D-NQ-94–96. [Codex B](AI-TEAM-2026-12-15-BATCH-02.md#codex-b) may design the contract only. |
| D-NQ-103 | Future evidence must preserve each attempt's observations, including an earlier observation when a later attempt is refused. |
| D-NQ-104 | [Claude A](AI-TEAM-2026-12-15-BATCH-02.md#claude-a) may prepare publication locally after scope and privacy checks. Push, PR and merge require separate decisions. |
| D-NQ-105 | Authorize [Claude C](AI-TEAM-2026-12-15-BATCH-02.md#claude-c) to correct the isolated synthetic E4 model at 36b0f12. |
| D-NQ-106 | Derive recovery obligations from observed continuity independently of the first named refusal or closure cause. |
| D-NQ-107 | An uncertain creation outcome requires explicit ProcessUnknown resolution. Do not infer process absence or permit another start. |
| D-NQ-108 | Reset the attempt budget only for a valid new session with fresh consent and resolved recovery. Keep cumulative creation entries across sessions. |
| D-NQ-109 | Refusal invalidates the one-use permit. |
| D-NQ-110 | Trace validation must require exactly one termination for an outstanding job on closure. Preserve legitimate event order variants. |
| D-NQ-111 | The retry unit is an individual process-creating measurement. Map steps to measurements explicitly at integration. Preliminary version remains single-shot. |
| D-NQ-112 | Correct B-3 and B-4 documentation findings in a versioned correction. Distinguish proven behavior from inference. |
| D-NQ-113 | Accept X4, X8, N3, N4, N10 and N11 as equivalent and X1 and X7 as outside the expressible FIX-02 model. Revisit if assumptions change. |
| D-NQ-114 | Require independent E4 delta review before further expansion. No automatic release or integration. |

The approved local profile still requires evidence for trusted creation and cross-process lifecycle protection. No change to AUTH-NQ-A–H.

## 15 December 2026 · D-NQ-115–124

| Decision | Approved scope |
|---|---|
| D-NQ-115 | Authorize Claude A to push only e0577a7c2ed8d1b8f1f5a3462da1fd1e06a3a88d on feat/nq-1-qualification-session and open one Draft PR to main in the private product repository. No merge. |
| D-NQ-116 | Preserve existing Git author metadata. No rewriting or disclosure of personal data in PR text or reports. |
| D-NQ-117 | Require FULL and fresh UI tests before a separate merge decision. This assignment authorizes neither test execution nor merge. |
| D-NQ-118 | Accept ClaudeWindowsX64_AB as the initial retry contract profile. |
| D-NQ-119 | Claude A-1, A-2 and B-1 are conditionally eligible for at most three attempts total per process-creating measurement, subject to D-NQ-94–96. |
| D-NQ-120 | PreVersion is single-shot and distinct from A-1 even when both use the same arguments. |
| D-NQ-121 | Keep the target production retry cause allowlist empty until trusted sources are approved. Current Inconclusive behavior is a known implementation gap. |
| D-NQ-122 | Adopt a private per-attempt journal and a versioned final result retaining the history of earlier observations. |
| D-NQ-123 | Decide retention, key protection and recovery evidence before implementation. No implementation authorized here. |
| D-NQ-124 | Defer Codex retry handling to a separate profile. |

## 15 December 2026 · D-NQ-125–129

[PS-1-VALIDATION-01](PS-1-VALIDATION-01.md) follows publication under D-NQ-115–117.

| Decision | Scope |
|---|---|
| D-NQ-125 | Authorize Claude A to run one direct serial Rust library FULL at e0577a7c2ed8d1b8f1f5a3462da1fd1e06a3a88d. No duplicate or automatic retry. TEST-INFRA FULL stays disabled. |
| D-NQ-126 | Run fresh TypeScript checks and the relevant Node UI suites on that same revision. |
| D-NQ-127 | Use isolated short fixture paths, existing AGCAT root, fresh empty recovery base and child-only environment. No live providers. |
| D-NQ-128 | Compare individual failures with historical evidence. Report 36 recovery cases, W6, PKI prerequisites, tc4 and new or unexplained failures separately. Preserve actual exits. |
| D-NQ-129 | Keep #105 in Draft pending evidence review and a separate operator decision. No approval to merge or run native qualification. |

## 16 December 2026 · D-NQ-130–137

| ID | Decision |
|---|---|
| D-NQ-130 | Authorize [E4 FIX-04](TB-E4-SYN-01-FIX-04.md) on local 0c6d6ac. Synthetic model and trace validator only. |
| D-NQ-131 | Unknown history independently blocks a new session and further starts. Preserve the first closure diagnostic. |
| D-NQ-132 | A subsequent restart, fresh consent or resolution of other obligations cannot restore lost history. Keep cumulative creation count unknown without trusted reconstruction. |
| D-NQ-133 | Accept AttemptOutcomeUnknown only for a matching actual restart, epoch, interrupted attempt and eligible phase. Preserve exactly-once Job termination outside that exception. |
| D-NQ-134 | Derive and enforce recovery obligations throughout the trace. Require the correct kind, originating cause and resolution evidence before allowing affected transitions. |
| D-NQ-135 | Independently verify retry permit generation at issuance and consumption against the session and measurement. |
| D-NQ-136 | Preserve all 44 tests and previous mutation controls. Explain any observable changes and re-evaluate surviving mutants if assumptions change. |
| D-NQ-137 | Require independent synthetic delta review. No expansion into P10, production, native execution or TPM. |

## 16 December 2026 · D-NQ-138–143

| ID | Decision |
|---|---|
| D-NQ-138 | Accept the independent [PS-1 validation](PS-1-MERGE-01.md#validation-evidence) regression comparison for e0577a7. No new failures or removed tests identified. |
| D-NQ-139 | Accept documented limitations for this merge. Preserve 31 tc1 and one W6 failure, nine ignored Rust tests, 20 historical Node failures and eight skips. No new FULL on the unchanged pair. |
| D-NQ-140 | Authorize Claude A to mark [#105](https://github.com/radekgosciniak/AI-Development-Team/pull/105) ready and merge only e0577a7c2ed8d1b8f1f5a3462da1fd1e06a3a88d into main at c9734394e77b4dbe634c3bd3e302b0bf58f40f82 using a standard two-parent merge commit under [PS-1-MERGE-01](PS-1-MERGE-01.md). |
| D-NQ-141 | Preserve the source branch, commit history, all worktrees and evidence. No cleanup or history rewriting. |
| D-NQ-142 | Require [independent post-merge verification](PS-1-POST-MERGE-VERIFY-01.md) by Codex A after Claude A reports completion. |
| D-NQ-143 | Keep B3.1 and production NQ-RETRY-01 open, AUTH-NQ-A–H closed and NQ-2/3 integration on hold. No native qualification, provider admission or Functional MVP acceptance. |

## 16 December 2026 · Verified PS-1 checkpoint and next assignments

D-NQ-142 completed. Merge 4ca6728cdd969244af12cd89c250b0352c14114c has the approved parents and candidate tree. Independent post-merge report SHA-256 9927158854725ecf0986bd5dc8522384f4da45134830ca432af2bc888508909b. PS-1 accepted within its original synthetic scope.

| ID | Assignment scope |
|---|---|
| D-NQ-144 | Claude A implements [NQ-RETRY-01](NQ-RETRY-01.md) starting with the test-only measurement model from the approved retry plan. D-NQ-118–124 apply. |
| D-NQ-145 | Model observation history and recovery in memory. Keep production causes empty in the target contract. Preserve historical tests and submit the production integration decisions under D-NQ-123 separately. |
| D-NQ-146 | Claude C prepares [PS-3-ARCH-01](PS-3-ARCH-01.md) for version lifecycle, revocation and shared ordering with E4. Static design only. |

## 16 December 2026 · D-NQ-147–154

The FIX-04 review at 77ec19a found acceptance of inconsistent traces. It did not demonstrate those transitions through the public model operations.

| ID | Decision |
|---|---|
| D-NQ-147 | Authorize Claude C to correct the synthetic validator in E4 FIX-05 on 77ec19a885011b61caf3742f6278cf041222e0c8 after [Claude B's analysis](TB-E4-VALIDATOR-DESIGN-REVIEW-01.md) and a separate implementation handoff. Before editing, reconcile the transition table with the independent analysis. |
| D-NQ-148 | Bind events unambiguously to the current session, attempt identity and epoch. Never reuse stale state across boundaries. |
| D-NQ-149 | Accept creation intent only in the proper phase of the active attempt. Invalidate stale intent on abort, closure and session changes. |
| D-NQ-150 | Settlement refusal cannot satisfy a pending Job termination obligation. Require matching termination evidence, preserving legitimate orderings and real restart uncertainty. |
| D-NQ-151 | Attribute continuity observations to the active attempt at the correct gate. Independently derive recovery obligations. |
| D-NQ-152 | Bind measurements to current session, attempt, generation and phase. A previous measurement cannot justify a later permit. |
| D-NQ-153 | Systematically test deletion, duplication, reordering and substitution of events, including consistent counter edits. Include valid controls. |
| D-NQ-154 | Preserve all prior guarantees, 48 tests and 89 mutation controls. Require independent synthetic review before acceptance. No P10 implementation or native authorization. |

## 16 December 2026 · PS-3 architectural direction

PS3-D01 through PS3-D14 are endorsed as design direction only, subject to [independent review](PS-3-ARCH-01-INDEPENDENT-REVIEW.md). The reference is PS-3-ARCH-01-DECISIONS.md, SHA-256 3cc9468bc1777a2d667da9e88aeea9e15096d400ae43cd460ee3aa4650ad1cb8.

- D01–04 cover logical authority split, installationGeneration versus storeSeq, chained conditional anchor updates and binding qualification to generation.
- D05–08 cover four withdrawal scopes, publication quiescence, machine-wide ordering and version selection through a fresh revision.
- D09–12 cover issuer rotation, retention without deletion, conditional continuity providers and independent recovery obligations. TPM remains provisional, with no automatic fallback.
- D13–14 defer fencing and suspended Job timeout decisions. The blocked E4 review does not satisfy a positive integration gate. No PS3-SYN-01, PS3-SYN-02 or production implementation is authorized.

## 16 December 2026 · D-NQ-155–159

| ID | Decision |
|---|---|
| D-NQ-155 | Record Codex B's interrupted review of a578c17e. No completed independent report was available at this checkpoint. Treat the measurement-binding and M12 observations as preliminary. No further work depends on resuming that session. |
| D-NQ-156 | Hold acceptance pending a full independent review. [Claude D](NQ-RETRY-01-CONTRACT-REVIEW.md) reviews documentation only and may work in parallel. |
| D-NQ-157 | Authorize [Claude A](NQ-RETRY-01-FIX-01.md) to correct measurement binding in the isolated synthetic model before a retry is allowed. No production changes. |
| D-NQ-158 | Reassess M12 against observable journal ordering as well as final state. Record the evidence for any equivalence claim. |
| D-NQ-159 | Preserve the 47 existing tests. Codex A independently reviews the complete corrected candidate after the PKG-1 matrix and FIX-01 handoff. No partial review or author test run confers acceptance. |

## 16 December 2026 · PS-3 design correction

| ID | Decision |
|---|---|
| D-NQ-160 | Authorize Claude C to prepare [PS3-0b](PS3-0b.md), a versioned design annex addressing the independent review, Q-1–Q-10 and all 26 timelines. The earlier direction remains provisional where challenged. The operator has not decided the ten answers or authorized implementation, fencing, native probes or changes to E4. |

## PS3-SYN-01 operator decision

**PS3-SYN-01 scope approved.** Q-1–Q-10 are endorsed as conditional design direction for the model. The real-time requirement remains zero entries into process creation after effective revocation (ΔC=0). Variant H is a comparison case, with RC-1 disclosed and scored against that same requirement. No native or production adoption follows from this approval. [Assignment](PS3-SYN-01.md).

## 19 December 2026 · D-NQ-169–179

Round 1 of the plan after `1499884`, coordinated by a Claude session in the operator's absence. Operator decisions recorded locally in `reports/COORD/DECISIONS-2026-12-19.md`. B3.1 remains open. AUTH-NQ-A–H remain closed. No native operation, TPM or P10 is authorized by these entries.

| ID | Decision |
|---|---|
| D-NQ-169 | D-NQ-42 is to be satisfied through B1: the PS-2 trusted creator and its receipt must establish both the actual provenance and the continuous protection of the installation. Until independently reviewed creator evidence exists, this condition stays open. |
| D-NQ-170 | The D-NQ-45 gate is full B3.1 closure plus independent verification (consistent with D-NQ-55 and D-NQ-143). The PS-1-only gate in NQ-1-B3-ARCH-01 §7 is superseded. Synthetic NQ-2/3 design may continue. |
| D-NQ-171 | For B3.1, AUTH-NQ-H covers only probes V-1–V-3. Native evidence A-1, A-2, A-4, A-5 (PS-3-ARCH-01 §5) and P10 require a separate, described authorization in the same test environment, without provider execution or TPM. None is granted. |
| D-NQ-172 | B3.1-track deliverables keep the Codex reviewers assigned by the plan (E4 → Codex A, PS3-SYN-01 → Codex B). Reviews by Claude subagents are additional evidence. For Vite and PKG-W/A they are accepted as preliminary reviews. |
| D-NQ-173 | Resolve PS2-D01–D03 first, then assign PS-2-SYN-01 with a security reviewer from a different session. |
| D-NQ-174 | Commission a documentation-only study of the W-10 freshness source: TPM (variant C) versus an independent registry (variant D). No TPM use. The choice precedes synthetic PS-3 step S-6. |
| D-NQ-175 | P-10 (laboratory profile for AUTH-NQ-C instead of full B3.1): not now. Revisit after step S-8 with the exact list of conditions it would leave open. |
| D-NQ-176 | P-04 resolved: the observable event order in the retry attempt journal (M12) is part of the retry contract, canonical variant (a), permit invalidation before session close. Next: full Codex A verdict on NQ-RETRY-01-FIX-01, then the D-NQ-123 package. |
| D-NQ-177 | PS-3: revocation "confirmation" means a durable write, not the requester's acknowledgement. The gate variant choice compares the physical C/S/W/T trace and the revoker's busy cost, not the strict failure count alone. T=0 after CancelSession/WithdrawConsent in V0/VM and the B-09 branch "T=1 after evidence in a new epoch" move to PS3-SYN-02. |
| D-NQ-178 | TB-E4-SYN-01-FIX-05: accept U-1–U-4 of the delta review. U-1 (grammar check in the shared `check_trace` for the 48 existing tests) is an authorized tightening, not a relaxation. The trace-inferred Init contract is recorded as limit L-05. |
| D-NQ-179 | PS3-SYN-01-FIX-01-COORD (`2446a1a`) and TB-E4-SYN-01-FIX-06-COORD (`c87f201`) were produced by coordinator subagents on copies of the candidates. They are proposals that Claude A and Claude C may adopt by cherry-pick or replace with their own fix. Codex reviews still apply. |

## 19 December 2026 (afternoon) · D-NQ-180–186

| ID | Decision |
|---|---|
| D-NQ-180 | W-10 scope (b): physical machines, trusted-side restore and disk clone. VM launches are unsupported. |
| D-NQ-181 | Freshness provider C (TPM NV) is the only profile provider. D-remote is an undeployed fallback (D-NQ-70). D-local is rejected as an anchor. Native evidence W10-N1…N5 comes later; if T cannot create the index without TPM Clear, D-remote applies after the operator accepts no offline launches. |
| D-NQ-182 | W-10 closure criterion = detection of a restore (not prevention). |
| D-NQ-183 | S-6 models three providers synthetically: C, D-local (negative test) and D-remote (delay/partition). |
| D-NQ-184 | After anchor loss: only admin re-registration with a new epoch; never initialization from a copy; no automatic C ↔ D-remote switching. |
| D-NQ-185 | E4 initial contract: target is an explicit contract passed by the tests (Claude C, after Codex A reviews FIX-05+FIX-06); until then L-05 stays an explicit limit. |
| D-NQ-186 | NQ-RETRY-01: the coordinator FIX loop (FIX-02..04-COORD, branch `fix/nq-retry-01-fix-02-coord` @ `b21ada96`) is stopped. All broker P1 are closed per Codex A; the validator still accepts 122/354 (34.5%) invalid trace variants (P2-2b). Claude A redesigns the validator in round 3, spec first (full phase grammar for attempt, session and Job), acceptance = audit04 measurement with 0 accepted invalid variants or an explicit list of equivalent exceptions, then Codex A review. D-NQ-123 stays blocked. |
| D-NQ-187 | PS-3 gate: ΔC=0 kept; PS3-SYN-02 models only V2 with bounded wait (after the limit: refusal or Job stop, never a silent effect). PS3-SYN-02 reviewed by Codex B: PASS WITH NOTES. |
| D-NQ-188 | E4 legacy L-05 path: tests t01–t51 unchanged; FIX-08 adds twins t01x–t51x with an explicit initial contract. FIX-08 reviewed by Codex A: PASS WITH NOTES. |
| D-NQ-189 | NQ-RETRY validator: NQV-Q-01..17 per Codex recommendations; implementation S0–S8 after SPEC-01-FIX-02 (`3cd6a87f6ae40c67d1766dc6a42af84cc1ea0309754eee838665a3d247adbf38`). |
| D-NQ-190 | NQ-RETRY-01 synthetic structural acceptance (D-NQ-159) granted with limits L-01..L-11. Codex A FIX-02 delta review PASS WITH NOTES (`f2e329f4c1abb7c3b57cf457c03e290be1d19b1d9247d1a32aa26097d12f08b1`). Merged as [PR #108](https://github.com/radekgosciniak/AI-Development-Team/pull/108) (`e7d93ed`), test-only, post-merge FAST 183/183, no FULL by operator consent. D-NQ-123 stays blocked. |
| D-NQ-191 | E4↔PS-3 continuity points F-1..F-4 normative in the strict variant with Codex B additions (check at pc=4, T after stop evidence, positive recovery path, A-4 open). F-5 (explicit idempotent abandon in E4 after durable Q-5 Abandoned) is a separate future decision; frozen E4 unchanged. |
| D-NQ-192 | PS-2-SYN-01: point-fix loop stopped after FIX-03 (P1/P2 per round 3/5 → 1/4 → 0/4 → 0/2). Validator redesign spec first; model `a667d52` kept as base. |
| D-NQ-193 | E4-PS3-ORDER-01 (S-6): point-fix loop stopped after FIX-02 (0/3 → 0/3 → 0/4 P2; post-RED equivalence classifier hid gaps). Checker spec first (E4-PS3-ORDER-01-CHECKER-SPEC-01) incl. F-1..F-4; driver and models kept. Spec FIX-01 awaits Codex B delta review. |
| D-NQ-194 | PS-2 validator: implement per SPEC-01-FIX-01 + FIX-02 + binding annex FIX-03 transcribing Codex B conditions (FIX-02 delta review 0/4/1, `c2255b1a18d81564217d4e06ca2892aed1dabf0d330c0ef7dd838a37c9f48623`); PS2V-Q-11 (a), Q-12 (a), Q-13 (b), Q-14 (a), Q-15 (a), Q-16 (a), Q-06 180 s. Codex B conformance check of the annex, then slices S0–S6. |
| D-NQ-195 | PS-3: SYN02-D1 = StopJob in the next iteration only with credible stop evidence (A-1/A-4), otherwise explicit refusal without confirmation; SYN02-D2 = SYN-02 is the named default profile for new scenarios, SYN-01 tests unchanged. Before combining bounded wait with B-09, require a live broker or an independent evidence source (Codex B P3-1). No production limit value chosen. |
| D-NQ-196 | PS-2: FIX01-A keep test T34 and an explicit T-18b residual for revocations (stronger guarantee only with a contract change and separate consent); FIX01-B keep fail-closed refusal for LocalAhead without a retryable change, with an operator procedure. |
| D-NQ-197 | TB-E4-SYN-01 (E4 synthetic model, FIX-01..09) accepted within synthetic scope. Codex A FIX-09 delta review PASS WITH NOTES (`56972d92f13c92dae8357cdb056b33210f272123a0d5944ff0602929ffcf3335`); P3 closed by errata 01. Merged as [PR #109](https://github.com/radekgosciniak/AI-Development-Team/pull/109) (`2e0162f`), test-only, FAST 119/119 on the merge result, no FULL by operator consent. Model stays frozen as S-6 base. |
| D-NQ-198 | S-6 checker: implement variant Base in slices. Codex B spec delta review (CHANGES REQUIRED 0/4/2, `3fcfd09aeeea3b1c232e2c7e58e68918de0720133e77ce570619e971a91c29af`) corrections A–F binding before RED; S6C-Q-01..15 per Codex B table (Q-12 b in Norm, Q-13 a, Q-14 a, Q-15 a→b after E4I measurement). No new spec round; F-5 separate. S0 accepted with conditions (`e6b8add65cc790e095098f4ba2c3706e7b8d26e197a433404d6a239513ad4630`). |
| D-NQ-199 | 21.12.2026 · PS-2 validator, variant (a): one last, strictly bounded delta S1-FIX-02 limited to Codex B P2-1..P2-4 (InvN tag ranges for FR-3-foreign, SUBID domain 0/999, T-WORD guards, double-counted emissions); new P2 in scope → (c) automatically. Rationale: gaps are mechanical harness defects, not spec defects. Outcome: S1 ACCEPTED (`b431e9f718b476c2c3ac3161233e7a7addecf5a0338be228baa197469f90ca40`), (c) not triggered. Register: DECYZJA-34. |
| D-NQ-200 | 21.12.2026 · S-6 checker, variant (a): method change instead of another point-fix round — slice S1-CLOSE: every S1 word family as an explicit closed automaton in a table derived from the spec, checker only interprets it; generic S0 mutation campaign moved early from S8, restricted to S1 families. Rationale: same pattern as D-NQ-186 (each fix round finds new gaps of the same class). Register: DECYZJA-35. |
| D-NQ-201 | 21.12.2026 · S-6 S1-CLOSE classification of 867 accepted mutants, variant (a): K1/K2/K4a/K4b as X-L0 only with independently checked L0 rejection; K3/K3b/K5 (306) frozen with a fingerprint as mandatory S2/S5 populations; K6 → ObDer. Rationale: no post-RED exclusions, slice boundary stays checkable. Register: DECYZJA-37. |
| D-NQ-202 | 21.12.2026 · PS-2 S3, variant (a): the only allowed edit of an existing test — `fix03.rs` case (d) `errors.len() == 1` → exact check of CommitUnknown + new G12 @ Unlock (18), `len() == 2`; before/after recorded in the S3 result. Rationale: strengthens instead of silently changing PASS/FAIL. Codex B accepted it in the S3 review; S3-FIX-01 is the last round. Register: DECYZJA-38. |
| D-NQ-203 | 21.12.2026 · S-6 after RESULT-02 (FAST G = 70, DP-1 G = 127 274), variant (a): one bounded slice S1-BIND — bind only `Reserved.session = Bind.p_session` and `JobTerminated.attempt = Map.p_attempt`; `Reserved.epoch`/`Restarted.history_known` frozen as S3 population; unclassified DP-1 population and 4 172 DUP frozen as a third list (owners S2/S5, confirmed by Codex B row by row). Criterion: G = 0 FAST and DP-1, 0 false rejections, S1 43/43, 177 expectations unchanged. Last S1 round; fallback variant (c) CHECKER-SPEC-02 automatically if Codex B rejects the split or a new P2 appears. Register: DECYZJA-40. |
| D-NQ-204 | 22.12.2026 · PS-2 S4 measurement §5 (K-4 not met: FALSE-ACCEPT 4, UNEXPLAINED 7 444, TAIL 1 548), D-S4-1 variant (a): versioned delta of the witness generator, measurement and PR-I, reviewed independently by Codex B before any re-run; run on `a667d52` and on the candidate; whatever remains without a witness → tightening of V/PR-I in S4-FIX. No existing expected value changes without versioning. D-S4-2 (coordinator): FALSE-ACCEPT fixed in V by S4-FIX-01 (`Register.epoch == hwm+1`, G17), result FALSE-ACCEPT 0. D-S4-3 (a): locality §5.2 only when the replacement ending is itself inadmissible. Codex B S4 review STEP 0 + P3 ACCEPTED (`3f7b333902eb984ec03bec375084a015e0fd95bfc894c8db1b2aac0878104ce8`). No edits of existing tests or the frozen manifest outside the versioned delta. Register: DECYZJA-41. |
| D-NQ-205 | 22.12.2026 · S-6 after CHECKER-SPEC-02 review (Codex B CHANGES REQUIRED, 4 × P2 + 2 × P3, `27f1a6e4f66c43ab36d2259f181268eea2632c8c167fa0e6e859441f51c7d57a`), variant (a): split paths without editing existing tests — current `check_j` and its tests stay a frozen, versioned S1 measurement; the full checker becomes a separate new module and target with its own tests, corpus and KT checks. SPEC-02-FIX-01 (P2-1..P2-4, P3-1..2, Codex B Q-SPEC02 answers, Q-02 in the Codex variant) is the last spec round; Codex B delta review; code only after acceptance. Rejection or a new P2 → variant (c): S-6 parked after S1 with its results preserved. Preceded by S1-BIND (FAST/DP-1 G = 0, Codex B P2-1 → variant (c) of DECYZJA-40, `77f4d7c755ae5cd38721c488e6901538ba5fd15c6ed95800fb0d04a05b7e5b7d`). Register: DECYZJA-42. |
| D-NQ-205 · info | 22.12.2026 · S-6 **parked after S1** (automatic variant (c) under DECYZJA-42 (a), no new decision): Codex B review of SPEC-02-FIX-01 (`1d81c4c7963bf9903517afc4e549d78aece10ae57b6150c2683b7d590bbaec7a`) CHANGES REQUIRED, 2 × P2 / 4 × P3 — P2-A contradictory first-error criteria between slices, P2-B §4 defines no function for ABS/Advance, WATCH/BWS, REQ, E/B. Results kept (S0/S1, SPEC-01..SPEC-02-FIX-01, lists #1–#3 with fingerprints, all reviews). Resume only by a separate operator decision and a new spec resolving P2-A and P2-B. Parking record `E4-PS3-ORDER-01-PARKED.md` (`52889e70a09fabfdb9cc9a4f6053390f1148330e1dfe9f88ad69a57b7e674613`), commit `595f409`. Register: information entry 22.12 13:07. |
| D-NQ-206 | 22.12.2026 · PS-2 S4 after phase 2 of DECYZJA-41 (PR-I panics fixed, #417 and 0c closed, V2/M2 frozen, FALSE-ACCEPT 0, CONFLICT 0; **K-4 not met: 1 786 UNEXPLAINED** — F1 1 372 changed parameters with M-derived hashes, F2 312 M-allocated identifiers, F3 102 other), variant (a): new measurement revision M3 reviewed by Codex B before measuring — witness up to consistent renaming of hashes (F1) and of allocated identifiers preserving freshness and order (F2); if the spec binds identifiers to allocation order, F2 instead gets a new independent V/PR-I rule with tests of both signs; F3 case by case after M3; M1/M2 kept as historical. Exclusion of families from K-4 rejected (weakens the criterion). Register: DECYZJA-45. |
| D-NQ-207 | 22.12.2026 · PS-2 S4, 1 349 F1 cases marked STOP in M3 (Register.helper/deps/min_build/kind/issuer, Rotate.helper, RecoveryBasis are not equality labels, confirmed by Codex B; phase 2 ACCEPTED, M3 CHANGES REQUIRED → M3-FIX-01), variant (a) limited to one round: versioned generator V3 (Codex B variant (iv)) with domains fixed in advance, full continuation checked, Codex B delta review before re-measurement, no variants added after seeing results. **Last round:** K-4 ≠ 0 afterwards → rest stays UNEXPLAINED, S4 not accepted, PS-2 parked after S3. Review `e3bcad16fc8e2efcf1e1e67187e0812633348cbd7a62b28043e5a890c68f7182`. Register: DECYZJA-47. |
| D-NQ-208 | 22.12.2026 · PS-2 M3 measurement (V3 spec frozen before measuring, commit `cd38000`; M3-FIX-01 ACCEPTED by Codex B, `7c162e90dbf588e55da49cc35e4cb6ac4aaddfd592333d0b37d3458908ce9926`): FALSE-REJECT/FALSE-ACCEPT/CONFLICT/panics/STOP 0, W loss 0, M2 agreement for 3 636 pairs, **K-4 FAIL, 1 120 UNEXPLAINED** (1 039 F1 STOP, 7 F1 qualified, 74 F3). Even a fully successful V3 would leave 81 cases outside its scope, so K-4 = 0 is unreachable. Variant (a): **PS-2 parked after S3** without implementing V3; results kept (S1–S3, phase 2, M3-FIX-01, M3 as an honest negative measurement, frozen V3 spec). Resume only by a separate operator decision with scope and round budget, V3 exactly per the frozen spec, a case-by-case plan for the 81 residuals and Codex B review of every delta before measuring. Parking record `PS-2-SYN-01-PARKED.md` (`b0abf2a709d411c36b34e6f92cd5c30270689a9865e69264781a27e1024b0c25`), commit `8c103aa`. Codex budget moves to PKG-F. Register: DECYZJA-48. |

These decisions authorize no native action, TPM operation or P10.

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
| AUTH-NQ-G | Store creation and first Claude acquisition |
| AUTH-NQ-H | Bounded native probes V-1 through V-4 |

Functional MVP acceptance remains outstanding.

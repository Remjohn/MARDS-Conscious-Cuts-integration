# Ledger Steward — Activation 1: Event and receipt continuity

Step: s3, Establish the source and evidence ledger
Saved: 24 Dec 2026, 07:01

# **Ledger Steward — Activation 1: Event and receipt continuity**

PARTIAL — continuity authority unresolved

**Task ID:** `LED-CC-01`\
**Role / skill:** Ledger Steward / draft 0.2\
**Execution mode:** `ANALYSIS_ONLY`\
**Source scope:** Brownfield archive and current `Remjohn/MARDS`, branch `main`\
**Human decision required:** Yes

## **1. Executive finding**

The sources describe a coherent intended continuity model, but the implementations do not yet demonstrate one integrated Operational, Epistemic and Preference event ledger.

The most important distinction is:

- **Chapter 13 and M22 define the intended model:** one immutable event log, viewed through three logical ledgers.
- **The brownfield repository contains several real, separately scoped persistence mechanisms:** event and command envelope contracts, authorization receipts, state-transition receipts, Universal Decision Records and measurement records.
- **The current MARDS repository contains only an initial refinement-receipt schema, identity and plugin contracts, and an unpopulated registry map.** It does not yet implement the M22 event log or its three projections.

Consequently, I can establish a source-level continuity map and reproduce selected integrity checks. I cannot establish that all real operational, epistemic and preference events are being recorded, linked and projected correctly. No actual database snapshots or complete ledger export were supplied.

**No ledger records are proposed for append, and no existing history is reconciled or rewritten.** The current source set does not establish a sufficiently clear canonical event-store and identity hierarchy for that action.

## **2. Source and contract manifest**

The following sources were reopened or inspected directly. The classifications distinguish actual contracts, implementations, tests and existing evidence records.

### **A. Intended continuity doctrine**

| Source                                                                                                     | Type / version                | Evidence and status                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/System Architect and Process Automation Engineer Foundations/Chapter 13_data_process_engineering.md` | Brownfield foundation chapter | §13.3 defines one event log and three logical ledger projections. Source SHA-256: `b9950c70941d9a8b417313507f824288e270ac31ee5651f5c4345c0cfa141761`.          |
| `references/foundations/Chapter 13_data_process_engineering.md`                                            | Current MARDS source snapshot | Git blob `08675a9dbc6ea9b242a65eb0794dd856b16974fd`. It contains the same central three-ledger passage, but is not byte-identical to the brownfield file.      |
| `modules/M22/module.json`                                                                                  | MARDS module manifest         | Defines M22's Ledger Architecture as one immutable event log with Operational, Epistemic and Preference projections. `implementation_status: not_implemented`. |
| `governance/agent_pod/roles.json`                                                                          | POD role contract             | Defines Ledger Steward's responsibility as preserving the three types of event continuity and transformation-receipt integrity.                                |

The brownfield and MARDS Chapter 13 copies have different sizes: 67,101 bytes and 66,534 bytes respectively. Their key continuity passage agrees, but their complete content has not been reconciled here.

### **B. Brownfield event and receipt contracts**

| Exact archive path                                                            | Contract identity / version                                                 | SHA-256                                                            |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `packages/ca_contracts/src/ca_contracts/schemas/event-envelope.schema.json`   | `EventEnvelope`, `0.1.0-dev.1`                                              | `e31d550e65bf50d2b57f61159a04861f7485db04b54ac660b15c101da9ea7c48` |
| `packages/ca_contracts/src/ca_contracts/schemas/receipt-envelope.schema.json` | `ReceiptEnvelope`, `0.1.0-dev.1`                                            | `5ec0c9412c99e75db3a0ad9239cd3f092e9107e7b11ce569ba8160a4efacc382` |
| `packages/ca_contracts/src/ca_contracts/schemas/CONTRACT_REGISTRY.json`       | `ca-activative-production-spine-registry/v1`, package version `0.1.0-dev.1` | `9fb9cb55d60bd4a5b79d81c4941c1391caef66f70f518fde521721a207e4ac6d` |
| `packages/ca_runtime/src/ca_runtime/merkle_receipt_chain.py`                  | CA-M043 receipt-chain implementation                                        | `ad202b3a1fe6f368bb149e0a733f1f5f296d00c1ef62bf7ac22457b0e43ee800` |
| `packages/ca_runtime/src/ca_runtime/auth_decision_receipts.py`                | Authorization receipt implementation                                        | `96ea6d50ac1398a5d958a75817c7877c028ee65e3dcac203af60764fe703c225` |
| `packages/ca_contracts/src/ca_contracts/schemas/decision-record.schema.json`  | Universal Decision Record schema                                            | `9b76fa8eaa6343f1e2f3f780470c335a5653d266312550b171a5036e8472fc9d` |
| `services/measurement-intelligence/src/cae_measurement_intelligence/store.py` | M0101/M0116 persistence implementation                                      | `2c7a5751bd2d9d1df0f7defdfcb53ddec9f51468f79dc38f6234af2e624e9dca` |

The Program Control contract registry reports:

`status: development_snapshot_unsigned_nonproduction`

The package README identifies the Program Control snapshot as the language-neutral authority and the package schemas as mirrors. The corresponding event and receipt schema copies have matching SHA-256 values across those two locations.

These are therefore **real versioned contract candidates**, not approved production MARDS contracts.

### **C. Current MARDS contracts and registry**

| Exact current repository path            | Purpose                                   | Current status                                       |
| ---------------------------------------- | ----------------------------------------- | ---------------------------------------------------- |
| `schemas/refinement-receipt.schema.json` | Six-stage transformation receipt          | Present; draft starting contract                     |
| `schemas/pod-task-contract.schema.json`  | Task envelope and authority field         | Present                                              |
| `schemas/canonical-identity.schema.json` | Stable identity and lifecycle             | Present                                              |
| `schemas/plugin-manifest.schema.json`    | Plugin identity, version and capabilities | Present                                              |
| `registries/registry-index.json`         | Registry ownership and population map     | `initial_registry_map_not_populated`                 |
| `src/mards/kernel/registry.py`           | In-memory metadata registry               | Present; not persistent and does not execute plugins |
| `modules/M22/module.json`                | Three-ledger responsibility               | Planned; not implemented                             |

The current MARDS tree contains no separate generic event-envelope schema, persistent event store, or implementation of the three M22 ledger projections.

## **3. What the continuity model requires**

Chapter 13 §13.3 defines three separate logical views over a single event log.

| Logical ledger         | Required continuity                                                                                           | What must not be confused with it                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Operational Ledger** | Task assignments, actions, state transitions, model/prompt/profile versions, retries and cost                 | A tool accepting a request does not prove that the target state changed.             |
| **Epistemic Ledger**   | Observations, atomic claims, primary-source evidence, confidence, unresolved contradictions and validity rank | An agent declaring something valid operationally does not establish that it is true. |
| **Preference Ledger**  | Versioned Preference Profiles, human corrections, and reasons for recalibration or retirement                 | An inferred preference is not an explicitly approved preference.                     |

Chapter 13 also defines the Four-State Execution Distinction:

1. `Attempted` — the call was issued.
2. `Accepted` — the tool acknowledged receipt; this is **not yet a state change**.
3. `Committed` — the target file or database was demonstrably mutated.
4. `Verified` — the result was checked against acceptance criteria.

This distinction is critical for receipt interpretation. An `accepted` command outcome cannot be used as evidence of a committed or verified application state.

Chapter 13 further specifies eight required transformation-receipt elements: sender and receiver roles, task/correlation reference, exact artifact and diff, evidence links and evidence class, model/prompt/preference versions, uncertainty and missing data, permitted authority, receiver-verified acceptance conditions, and typed handoff.

The current MARDS refinement receipt contains only part of that information.

## **4. Event and receipt manifest — implementation level**

### **A. Program Control EventEnvelope**

**Classification:** `DIRECT_SOURCE`

The legacy event envelope contains:

- `event_id`, `event_type`
- `aggregate_id`, `aggregate_version`
- `actor`, `authority`
- `payload_schema`, `payload_version`
- `payload_sha256`
- `occurred_at_utc`
- `causation_id`, `correlation_id`

This is a good starting envelope for attributable, versioned events. It does not itself assign an event to the Operational, Epistemic or Preference projection.

The JSON Schema also does not by itself enforce uniqueness of `event_id`, aggregate-version monotonicity, causal existence, append-only persistence or cross-record hash continuity. Those properties must be implemented and verified at the store boundary.

### **B. Program Control ReceiptEnvelope**

**Classification:** `DIRECT_SOURCE`

The legacy receipt contains:

- `receipt_id`
- `command_ref`
- `outcome`
- `result_refs`
- `failure`
- `authority`
- `evaluator`
- `recorded_at_utc`
- `receipt_sha256`

Outcomes are:

`accepted`, `denied`, `cancelled`, `failed`

This is a command-outcome receipt. It is not the full Chapter 13 transformation receipt and does not contain a predecessor receipt hash or explicit O/E/P projection class.

The distinction between `accepted` in this envelope and `Accepted` in Chapter 13's execution-state model must be preserved. Neither should be silently interpreted as `Committed`.

### **C. CA-M043 receipt chain**

**Classification:** `CODE_INSPECTION`

Source: `packages/ca_runtime/src/ca_runtime/merkle_receipt_chain.py`

The implementation defines a `MerkleReceipt` with:

- Receipt, workspace, execution and campaign identifiers.
- Sequence and receipt kind.
- Subject identifier and payload.
- Parent receipt SHA-256.
- Receipt SHA-256 and canonical receipt payload.

It checks scope, sequence, predecessor hash, duplicate receipt identity and chain integrity. It also computes a Merkle root.

The SQLite persistence table has uniqueness constraints for receipt identity/hash and scoped sequence/subject. The implementation is a real receipt-chain candidate.

However:

- The receipt has no dedicated top-level actor, causation or correlation fields.
- The receipt has no explicit Operational/Epistemic/Preference projection class.
- Actor identity can appear in the transition payload, but that is not the same as a common event-envelope contract.
- The chain's locally calculated Merkle root is not shown to be externally anchored or signed.
- The store docstring leaves integration with the canonical state runtime to the caller.

Therefore this establishes local hash-chain and Merkle-root computation, not a fully integrated, externally anchored, canonical MARDS ledger.

### **D. AuthorizationDecisionReceipt**

**Classification:** `CODE_INSPECTION`

Source: `packages/ca_runtime/src/ca_runtime/auth_decision_receipts.py`

This is a distinct authorization authority. It contains an actor, authorization decision, policy hash, resource identity/revision/state hash, timestamp, predecessor hash, receipt hash and HMAC signature.

The store supports append-only behavior, predecessor verification and HMAC verification using an externally supplied key.

It is important that authorization remains separate from the decision record and from the operational result. The M0116 implementation follows this distinction.

The inspected record does not show a key identifier or key-rotation metadata. That leaves an unresolved key-lifecycle and verification-history question.

### **E. M0116 UniversalDecisionRecord and M0101 store**

**Classification:** `CODE_INSPECTION`

Sources:

- `packages/ca_contracts/src/ca_contracts/schemas/decision-record.schema.json`
- `packages/ca_runtime/src/ca_runtime/decision_record.py`
- `services/measurement-intelligence/src/cae_measurement_intelligence/domain.py`
- `services/measurement-intelligence/src/cae_measurement_intelligence/store.py`

The UniversalDecisionRecord captures decision identity and lineage, revision, scope, actor and responsibility, rationale, alternatives, criteria and evidence references, action/auth/outcome references, predecessor relationships and hashes.

The store extends the existing M0101 `decision_records` persistence authority instead of introducing a second decision-record database. It enforces immutable records, workspace scope, monotonic revisions, predecessor linkage, idempotency and authorization-reference verification.

The broader MeasurementStore also persists measurement events, intervention records, outcome links, forecast records and conversation-outcome links.

This is strong decision-lineage prior art. But it is a separate decision and measurement persistence domain—not proof that the M22 single event log and three projections are implemented.

### **F. Existing Builder LedgerSteward**

**Classification:** `CODE_INSPECTION`

Source: `services/builder/src/cmf_builder/v2ws/ledger_steward.py`

This implementation manages four artifact classes:

- `class2_structural_grammar`
- `class6_adversarial_fixtures`
- `class7_runtime_packets`
- `class8_longitudinal_fingerprints`

It uses a `LedgerCommitReceipt` containing artifact class, path, SHA-256 and byte size.

There is an important limitation: its `commit` method writes bytes directly to the target path. A subsequent write to the same path can overwrite the earlier content. The returned receipt is an in-memory object, not a persisted append-only event record. Its `read` method does not verify the stored hash.

This is an artifact-class write boundary, not the M22 three-view event ledger. I found no test for this specific LedgerSteward implementation in the searched test set.

## **5. Existing evidence receipts**

The brownfield repository contains two directly relevant implementation evidence records.

| Record                                                         | Current recorded status                           | Continuity limitations                                                                                                                  |
| -------------------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `services/pipeline/evidence/M0094_IMPLEMENTATION_RECEIPT.json` | `VERIFIED_ADAPTER_WITH_NATIVE_RUNTIME_LIMITATION` | Eight-character commit reference; no embedded receipt ID, timestamp, receipt hash or formal envelope; exact upstream commit unavailable |
| `deployment/dev/caestudio/M0095_EVIDENCE_RECEIPT.json`         | `VERIFIED_WITH_NGINX_ENVIRONMENT_LIMITATION`      | Eight-character commit reference; no embedded receipt ID, timestamp or receipt hash; operator decision still required                   |

### **M0094**

This record says the CAE VideoEditProgram/VideoStoryboardProgram and human-resolution CAS paths remain canonical, while ConsciousCuts is a downstream runtime observation and execution surface.

It reports 33/33 tests and 20/20 Studio tests as passed. It also reports the native endpoint as unreachable in its test environment and states that live native operation is not claimed.

The record says the native runtime version is `0.2.14`, but its exact commit is unavailable.

### **M0095**

This record reports 9/9 orchestrator tests, 153/153 selected affected tests and 20/20 Studio tests passed. It records that nginx validation was blocked because nginx was unavailable in the active environment.

It also explicitly states:

`operator_decision_required: true`

with options `APPROVE`, `APPROVE-WITH-LIMITATIONS` and `REJECT`.

No operator disposition is recorded in that JSON. Therefore the record must not be treated as approved merely because its status contains the word `VERIFIED`.

**Both records are useful historical evidence, but they are not instances of the current MARDS&#x20;**`refinement-receipt`**&#x20;schema or the legacy Program Control&#x20;**`ReceiptEnvelope`**.**

## **6. Continuity chain**

The chain below is a **source-level lineage map**, not a claim that one complete live event stream was supplied or verified.

**1. Source and evidence**

Raw observations, immutable source references, hashes, evidence spans, permissions and provenance.

Relevant sources: Chapter 13, M02 responsibilities, SourceMediaService, evidence references.

**2. Attributable event**

Event identity, aggregate version, actor, authority, event type, payload digest, time, causation and correlation.

Relevant source: Program Control EventEnvelope, development snapshot 0.1.0-dev.1.

**Operational**

Task, attempt, acceptance, commit, verification, versions and cost.

**Epistemic**

Observation, claim, evidence, confidence and contradiction.

**Preference**

Profile version, human correction, validity and recalibration.

Intended projections from one log — the actual projection mappings and persistence are not yet demonstrated.

**3. Decision lineage**

Decision identity and revision, actor/authority, evidence, alternatives, authorization reference, action reference and outcome reference.

Relevant source: M0116 UniversalDecisionRecord and M0101 MeasurementStore.

**4. State transition and receipt**

Predecessor-linked transition receipt, canonical payload digest, receipt hash and chain verification.

Relevant source: M043 transition receipt-chain candidate and existing authorization receipt store.

**5. Result, verification and feedback**

Output references, criteria, verifier evidence, unresolved uncertainty and governed learning or preference update.

Relevant sources: M22 responsibilities, M0094/M0095 evidence records and MARDS refinement receipt schema.

### **Continuity status by link**

| Link                               | Status                          | What is actually established                                                                                            |
| ---------------------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Source → event                     | Partial                         | Event envelope supports source-adjacent references and payload digest; no complete live event stream supplied           |
| Event → O/E/P projections          | Unresolved                      | Chapter 13 defines the projections; no shared projection implementation or mapping was located in current MARDS         |
| Decision → authorization           | Implemented in legacy candidate | M0116 references and verifies the separate authorization store                                                          |
| Decision → action/outcome          | Partial                         | M0116 has action and outcome references; authority remains in separate domain components                                |
| State transition → receipt chain   | Implemented in legacy candidate | M043 computes and verifies predecessor-linked hashes; canonical state-runtime integration remains caller responsibility |
| Receipt → independent verification | Partial                         | Tests and evidence records exist; evidence records are not all formal typed receipts                                    |
| Verification → preference update   | Unresolved                      | Preference doctrine exists; canonical PreferenceProfile persistence and promotion contract were not located             |
| All events → one M22 ledger        | Not implemented                 | Current M22 manifest says `not_implemented`                                                                             |

## **7. Integrity checks**

Archive integrity and selected tests reproduced

| Check                                 | Result                                                  | Scope and limitation                                                 |
| ------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------- |
| Archive SHA-256                       | Verified                                                | Matches the SHA recorded in current MARDS source-authority README    |
| ZIP integrity                         | Passed                                                  | 7,958 entries; `unzip -t` reported no errors                         |
| Event schema copies                   | Identical                                               | Same SHA-256 at Program Control snapshot and `packages/ca_contracts` |
| Receipt schema copies                 | Identical                                               | Same SHA-256 at both locations                                       |
| Legacy contract JSON Schemas          | 22/22 schema definitions validated                      | JSON Schema Draft 2020-12 structural check                           |
| Contract fixtures                     | 12 positive and 5 negative fixtures behaved as expected | Fixture-level validation, not proof of production usage              |
| CA-M043 receipt-chain tests           | 26/26 passed                                            | Local SQLite/hash-chain tests                                        |
| M0116 Universal Decision Record tests | 9/9 passed                                              | Store, lineage and authorization-related assertions                  |

The M0116 test suite initially failed collection because the environment lacked `psycopg`, which is imported by the normal `ca_runtime` package initialization. I then ran it in an isolated test process with the package path constrained to avoid that unrelated dependency initialization. The 9 tests passed under that workaround.

That is a successful test run with an environment limitation, not evidence that the full runtime package was installed and tested.

### **What these checks do not prove**

They do not prove:

- A complete live O/E/P event stream exists.
- Every committed state change has a linked receipt.
- Every receipt has an independently identified verifier.
- Historical records are complete and immutable across all databases.
- The M043 Merkle root has an external trust anchor.
- Authorization keys are managed with a complete rotation and verification history.
- M0094 or M0095 was approved by an operator.
- The current MARDS repository has implemented any of the legacy ledger mechanisms.

No production database snapshot or full event/receipt export was supplied. Thus **actual historical continuity has not been verified**.

## **8. Integrity gaps and unresolved lineage**

| ID  | Finding                                                                                                                                                                                                   | Classification                   | Impact                                                                                                    |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------- |
| L1  | The M22 one-log/three-projection design is not mapped to the separate legacy event, authorization, decision and transition stores.                                                                        | `UNRESOLVED`                     | No verified unified continuity chain                                                                      |
| L2  | Current MARDS `refinement-receipt.schema.json` omits actor, authority, causation, correlation, event class, payload hash, predecessor hash, model/prompt/profile versions and explicit verifier identity. | `DIRECT_SOURCE`                  | It cannot alone satisfy the broader Chapter 13 continuity requirements                                    |
| L3  | Legacy `EventEnvelope` and `ReceiptEnvelope` are development-only, unsigned/nonproduction snapshots.                                                                                                      | `DIRECT_SOURCE`                  | Promotion into MARDS needs explicit human authority                                                       |
| L4  | `MerkleReceipt` chain does not itself establish external anchoring or a common O/E/P projection type.                                                                                                     | `CODE_INSPECTION`                | Local hash integrity is not equivalent to whole-system audit integrity                                    |
| L5  | M0101/M0116 and M043 use distinct persistence paths and distinct authority boundaries. Their integration with the M22 event log is not established.                                                       | `CODE_INSPECTION` / `UNRESOLVED` | Risk of parallel or disconnected continuity authorities                                                   |
| L6  | The old Builder LedgerSteward can overwrite an artifact at the same path; its receipt is not a persisted append-only event.                                                                               | `CODE_INSPECTION`                | Not suitable as the canonical immutable ledger                                                            |
| L7  | No canonical PreferenceProfile schema or persistent Preference Ledger implementation was located in the current MARDS tree.                                                                               | `UNRESOLVED`                     | Preference history, correction and recalibration cannot yet be traced end-to-end                          |
| L8  | M0094 and M0095 are implementation evidence records, not typed instances of the generic receipt envelopes.                                                                                                | `DIRECT_SOURCE`                  | Their status and operator decisions cannot be inferred from filenames or labels                           |
| L9  | M0095 explicitly requires an operator decision, but its receipt contains no operator disposition.                                                                                                         | `DIRECT_SOURCE`                  | Promotion/approval remains unresolved                                                                     |
| L10 | M043 names Q42 and the Master Canon as primary authority, but the exact Master Canon path named in the mandate is absent from the archive.                                                                | `DIRECT_SOURCE`                  | Its full governing semantic authority cannot be independently re-established from the supplied source set |

### **Critical source-authority gap in M043**

`docs/specs/catalog/wave_06_state_isolation/M0043_CRYPTOGRAPHIC_MERKLE_RECEIPT_CHAINING.md`, §3, states:

> Meaning is governed by the Q42 decision and the Master Canon.

It names these primary references:

- `docs/cae/cae_master_57_question_convergence_canon.md`
- `Context Chat/CAE_CONVERGENCE_SPINE_DECISION_LEDGER.md`

The exact Master Canon path is not present in the archive. A differently cased file exists at:

`docs/cae/CAE_CONVERGENCE_SPINE_DECISION_LEDGER.md`

but a literal `Q42` search in that file did not locate a matching section.

M043 also names the canonical transition ledger and state-runtime receipt path as runtime authority. Its own specification says to stop when canonical serialization or another authority boundary is unresolved.

This leaves M043's relationship to a future MARDS M22 unified event log unresolved.

## **9. Authority and identity conflicts requiring your decision**

There are two important seams. I am not selecting a winner.

### **Seam A — one event log versus multiple persistence authorities**

**Chapter 13 §13.3:**

> From that single event log, project three distinct logical ledgers without building three separate databases.

**M0116 §2 and §5:**

M0116 directs that the Universal Decision Record extend the existing M0101 decision-record representation and storage path rather than creating a second decision ledger.

**M043 §3:**

M043 identifies the canonical transition ledger and state-runtime receipt path as runtime authority.

These might be reconciled by one event log with specialized projections and references to other domain-authoritative records. However, the supplied implementation does not establish that relationship. Treating the stores as already unified would be unsupported.

### **Seam B — current MARDS refinement receipt versus complete transformation continuity**

**Current MARDS&#x20;**`schemas/refinement-receipt.schema.json`**:**

It requires `receipt_id`, `task_id`, `stage`, input/output/source references, transformer ID/version, verification status/criteria and timestamp.

**Chapter 13 §13.3:**

It additionally expects sender/receiver roles, correlation reference, exact artifact/diff, evidence class, model/prompt/preference versions, authority, uncertainty, receiver-verified acceptance and typed handoff.

The refinement receipt is a useful starting schema, but it does not yet represent the full continuity contract. Promoting it as complete would silently omit required information.

**Ledger Steward disposition:** These seams are unresolved. I propose no reconciliation records, no schema promotion and no source-authority change.

## **10. Human decision packet**

The following decisions should remain with you.

| Decision                | Needed from you                                                                                                                                                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Event-store authority   | Decide which source or contract is to govern the MARDS single immutable event log.                                                                                                                                              |
| Legacy CAE adoption     | Decide whether the Program Control, M043 and M0116 mechanisms are candidate implementation prior art only, or are intended to be adopted into MARDS after reconciliation.                                                       |
| Projection semantics    | Confirm that Operational, Epistemic and Preference remain three logical projections of one event log, and determine whether any existing domain-specific stores are authoritative sub-ledgers or merely legacy implementations. |
| Event identity          | Approve the relationship among `event_id`, `aggregate_id`, decision IDs, receipt IDs, transition IDs and source/artifact references.                                                                                            |
| Receipt authority       | Decide whether `refinement-receipt` is to remain a stage-specific receipt or be extended through a separately approved common receipt envelope.                                                                                 |
| Preference authority    | Supply or identify the canonical PreferenceProfile contract and persistence source.                                                                                                                                             |
| Cryptographic integrity | Confirm the intended digest/signature trust model, key ownership and key-rotation rules.                                                                                                                                        |
| Historical evidence     | Decide how M0095's still-required operator disposition should be recorded; do not infer it from its status string.                                                                                                              |

### **Missing source requests**

**BLOCKED — SOURCE REQUIRED**

**1. M043's governing Q42 authority**

- Needed artifact: Complete Master Canon and Q42 decision.
- Expected path: `docs/cae/cae_master_57_question_convergence_canon.md`, plus the exact Q42 decision text.
- Why required: M043 makes it a primary authority for receipt semantics.
- Blocks: Re-establishing the full authority for M043 and its relation to M22.
- Acceptable equivalent: The exact current, owner-designated Q42 decision and Master Canon source.

**2. Canonical transition ledger authority**

- Needed artifact: The governing transition ledger and state-runtime receipt contract.
- Expected paths: `packages/ca_runtime/src/ca_runtime/program_state_runtime.py`, `cae_program_state_transitions` schema/migrations, receipt hashing helpers and their tests, as named in M043.
- Why required: M043 says these are the runtime authority.
- Blocks: Establishing the precise relationship among state commits and receipt-chain records.
- Acceptable equivalent: Exact current source files, migrations and corresponding contract/version record.

**3. Preference Ledger contract**

- Needed artifact: The canonical PreferenceProfile schema, append semantics and persistence contract.
- Expected subject: The source that defines profile identity, subject, scope, evidence status, validity periods, corrections, versioning and recalibration.
- Why required: Chapter 9–11 describe preference doctrine, but no current MARDS implementation contract was found.
- Blocks: Preference event identity and continuity reconciliation.
- Acceptable equivalent: Owner-designated normative specification plus its actual schema and persistence implementation.

**4. Actual ledger records**

- Needed artifact: A bounded export or snapshot of existing events, receipts and the relevant store schemas.
- Expected subject: Operational, Epistemic and Preference records, including representative state transitions and authorization/decision links.
- Why required: Contracts and tests cannot establish the completeness of actual production history.
- Blocks: Real record-level continuity, duplicate detection and source-to-receipt lineage verification.
- Acceptable equivalent: Sanitized export preserving stable IDs, version fields, timestamps, hashes, predecessor references and scope boundaries.

**5. M0095 operator disposition**

- Needed artifact: The actual operator decision record for M0095.
- Expected subject: `APPROVE`, `APPROVE-WITH-LIMITATIONS` or `REJECT`, with the governing authority and timestamp.
- Why required: M0095 says `operator_decision_required: true`; no disposition is recorded in the supplied receipt.
- Blocks: Claiming M0095 promotion or acceptance.
- Acceptable equivalent: The original signed or otherwise authoritative operator decision record.

## **11. Proposed records and state changes**

None proposed

No append-only event records, correction records, promotion records or receipt updates are proposed.

Reasons:

- The M22 event-store authority and legacy persistence boundaries are not reconciled.
- Event identity and projection mappings are not yet approved.
- Preference persistence and profile identity are unresolved.
- M043's primary Q42 authority is incomplete in the supplied archive.
- No real event export or database snapshot was supplied to support record-level reconciliation.

No state diff is applicable: no baseline and candidate ledger state were supplied.

No repository file was modified.

## **12. Ledger Steward handoff**

**Next roles:** Coordinator and Verifier.

The handoff packet consists of:

- This source/contract manifest.
- The continuity chain and its unresolved links.
- The event and receipt integrity findings.
- The authority seam quotations.
- The missing-source request list.
- The recorded test commands and results from the M043 and M0116 test suites.

The Coordinator may track the unresolved dependencies, but cannot resolve the authority seams. The Verifier should receive the original contracts, relevant source code, actual records when supplied, and reproducible test evidence. The Verifier should not inherit conclusions that the three ledgers are already unified.

**Ledger Steward conclusion:** The brownfield repository has meaningful event, decision, authorization and cryptographic-receipt components worth preserving as candidates. MARDS has correctly assigned the three-ledger continuity responsibility to M22, but the current repository does not yet provide the event store, projection contracts or end-to-end continuity implementation. 


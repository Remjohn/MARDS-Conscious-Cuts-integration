# MARDS Source Material Manifest — Initial intake

**Important:** availability below means the artifact was directly mounted and its archive was opened in this conversation. It does not imply that every internal file has been read or that any source is ratified.

| ID | Supplied artifact / exact internal path | Status | Authority classification | Why / recipients |
|---|---|---|---|---|
| SRC-001 | `old_codebase_reference.zip` (7,958 entries; root `AGENTS.md`; `docs/methodology/jit_video_editing_compiler/strategy/22_MODULE_ARCHITECTURE_KNOWLEDGE_SYSTEM_PROPOSAL.md`; `docs/System Architect and Process Automation Engineer Foundations/Chapter 13_data_process_engineering.md`; 16 Decision Science chapters; 13 Foundations chapters; code/tests/standards) | Supplied; ZIP integrity passed; archive inventory inspected | Existing repository snapshot; individual internal authorities require routing review | Mapper, Auditor, all module work; Executor/Verifier only task-specific subsets |
| SRC-002 | `MARDS_Engineering_Bootstrap_v0.1.2.zip` (`MARDS_Engineering_Bootstrap/AGENTS.md`; `governance/source_authority/INTAKE_REGISTER.md`; `references/decision_ontology/PREFERENCE_AND_DECISION_ONTOLOGY_SPECIFICATION_DRAFT.md`; `references/module20_candidate/REVIEW_NOTES.md`; embedded candidate source) | Supplied; ZIP integrity passed; selected files inspected | Bootstrap/scaffold and proposed governance; not authority over original repo | All roles as working context; Mapper/Auditor to compare against original |
| SRC-003 | `mdrds_module20_v0.1.0(2).zip` (`mdrds_module20/README.md`, `docs/SOURCE_SCOPE.md`, `src/mdrds_module20/`, `schemas/`, `tests/`) | Supplied; ZIP integrity passed; selected source files inspected | Candidate implementation v0.1.0; not canonical/production-approved | Module 20 Auditor, Classifier, Executor after approval, independent Verifier |
| SRC-004 | `PREFERENCE_AND_DECISION_ONTOLOGY_SPECIFICATION_DRAFT(1).md` | Identified in bootstrap intake as readable snapshot; embedded copy at SRC-002 path | PDO-SPEC-001 v0.1.0 proposed normative draft; not ratified | Module 20 and decision/preference crosswalk; attach exact standalone file if independent agent needs it |
| SRC-005 | 16 Decision Science papers at `docs/methodology/jit_video_editing_compiler/decision_science_papers/` | Present in SRC-001; individual contents need task-specific inspection | Conceptual source material; precise precedence requires standards router | Module dossiers, PDO crosswalk, Auditor/Classifer |
| SRC-006 | 13 Foundations chapters at `docs/System Architect and Process Automation Engineer Foundations/` | Present in SRC-001 | General engineering theory source; standards router identifies ownership | POD, substrate, context, verification and module analysis |
| SRC-007 | `docs/standards/00_STANDARDS_ROUTER.md` and referenced current standards | Present in SRC-001; router and referenced standards need direct review per task | Repository's standards routing mechanism | Auditor, Mapper, all architecture work |
| SRC-008 | Existing root `AGENTS.md` and service-level AGENTS files in SRC-001 | Present; not yet fully reconciled against proposed MARDS.md | Existing repo operating instructions; retain and reconcile, do not overwrite | All agents; Mapper/Auditor first |
| SRC-009 | Existing tests, pyproject/package configs, runtime/plugin/kernel code in SRC-001 | Present in archive; exact subset depends on module/workstream | Implementation evidence, not automatically production authority | Executor/Verifier; Mapper first to identify dependency closure |

## Role-specific minimums
- **Mapper:** SRC-001 archive or checkout; root AGENTS; standards router; module proposal; task-specific directory; prior source register. SRC-002 only to compare scaffold state.
- **Ledger Steward:** actual event/receipt/provenance/registry contracts and state snapshots from SRC-001; source identity and version data; task event list. Do not use a generic manifest as a substitute for real ledger contracts.
- **Coordinator:** MARDS.md; task register; dependency DAG; file ownership table; source manifests; rework caps; human decision log. These operational registers must be supplied or generated as separate candidate artifacts.
- **Planner:** 22-module proposal; completed module dossiers and evidence-backed dependency edges; task constraints and write ownership. Before dossiers exist, plan only the analysis programme.
- **Auditor:** exact primary documents, root AGENTS, standards router, proposed change, relevant code/schemas/tests, bootstrap review notes where relevant.
- **Classifier:** source passages, module definitions, PDO draft where relevant, approved terminology and relevant schemas/registry contracts.
- **Executor:** approved plan; exact target and dependency files; contracts; tests; acceptance criteria; explicit write authorization. Never send only a filename.
- **Verifier:** original sources, approved requirements, complete candidate artifact, test code and reproducible environment/commands. Use a fresh chat/session; do not send Executor reasoning as authority.

## Module 20 minimum packet
1. `mdrds_module20_v0.1.0(2).zip` (complete candidate).
2. PDO-SPEC-001 v0.1.0 draft (exact standalone file or bootstrap snapshot).
3. 22-module proposal from SRC-001.
4. Decision Science Chapters 02–16 (and Chapter 01 if the task requires the full series).
5. Relevant Foundations Chapters 04, 06, 08, 12 and 13.
6. Standards ACT5-03, ACT7-03, ACT7-05, ACT7-07, ACT7-09 and standards router.
7. Existing repository implementations for M0116, M0127, preference vault/ledger, measurement and relevant runtime only after Mapper locates exact paths.
8. Claude review text and bootstrap `REVIEW_NOTES.md` as review leads, not primary evidence.

## Module 01–22 intake
Start with the complete 22-module proposal, standards router, repository inventory and all 16 Decision Science + 13 Foundations chapters. Then Mapper creates per-module exact source bundles from the standards, code, tests and schemas. Do not guess individual module sources from module number alone.

## Missing-source request format
`BLOCKED — SOURCE REQUIRED`
- Needed artifact:
- Exact expected filename/path or subject:
- Why required:
- Which decision/test is blocked:
- Acceptable equivalent (if any):
- What can proceed without it:
- Human action requested:

## Integrity
For every supplied archive, record filename, byte size, SHA-256, ZIP integrity result and intake timestamp in the operational ledger. The archive checks above passed; cryptographic hashes should be calculated and recorded by the deterministic intake script before a formal source freeze.

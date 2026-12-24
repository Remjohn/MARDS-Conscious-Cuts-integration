# mards_mapper_report.md

Step: s1, Map all supplied source material and establish the module catalogue
Saved: 24 Dec 2026, 03:19

# MARDS Mapper --- Source Inventory and Reconciliation Report

**Task ID:** MAP-2026-12-24-001\
**Mode:** ANALYSIS_ONLY\
**Status:** PARTIAL --- available-source inventory completed; Module 20
package verification and M23/M24 identity resolution remain blocked.\
**Scope confirmation:** The owner confirmed 24 as the intended programme
scope and 22 as the existing catalogue to investigate. This report does
not invent M23 or M24.

## 1. Task setup and evidence rules

-   `PASTED-1`: user-supplied `MARDS.md` draft in the current
    conversation.
-   `PASTED-2`: user-supplied `Skill: Mapper` draft 0.2.
-   `PASTED-3`: Mapper Activation 1 request.
-   Old repository archive: `/mnt/data/old_codebase_reference.zip`.
-   New repository: https://github.com/Remjohn/MARDS, branch `main`.
-   No repository files were changed. No implementation was performed
    and no tests were run in this Mapper pass.

Evidence labels used: - `DIRECT_SOURCE`: stated in a directly inspected
document. - `CODE_INSPECTION`: established by reading source code. -
`REPO_TREE`: established from the GitHub tree/API. - `INFERENCE`: a
reasoned crosswalk, not an approved ownership decision. - `UNRESOLVED`:
conflicting, missing or unverified.

## 2. Source Material Manifest

### 2.1 Old repository archive

  --------------------------------------------------------------------------------------------------------
  Field                               Result
  ----------------------------------- --------------------------------------------------------------------
  Uploaded filename                   `old_codebase_reference.zip`

  SHA-256                             `f899195039d02b897e45409f54c35c65a58dba4ca07974d6dc07743b5e42a026`

  ZIP integrity                       PASS (`testzip()` returned no corrupt entry)

  Entries                             7,958 files; no explicit directory entries

  Uncompressed bytes                  137,592,615

  Compressed bytes                    38,475,667

  Git metadata                        Not present in the archive; old branch/commit cannot be identified
  --------------------------------------------------------------------------------------------------------

The SHA-256 and entry count match the identity recorded by the new
repository's `references/source-archive-manifest.json`, which calls the
archive `codebase_full_jit_docs.zip`. The uploaded filename differs, but
the archive identity matches.

### 2.2 New MARDS repository

  ---------------------------------------------------------------------------------------------------------------------------
  Field                               Result
  ----------------------------------- ---------------------------------------------------------------------------------------
  Repository                          `Remjohn/MARDS`

  Branch                              `main`

  Current commit                      `11afe1eb8eaf5fb837ce5abd8bf42b51e324ca08`

  Commit date                         2026-12-23 22:04:49 UTC

  Commit message                      `chore: initialize MARDS engineering bootstrap v0.1.2 (excluding module20_candidate)`

  Tree entries                        262, including directories

  Initial commit changed files        181

  Module directories                  M01--M22 only

  M23/M24 directories                 None

  History                             One initial commit; no earlier commit history available
  ---------------------------------------------------------------------------------------------------------------------------

The README identifies the repository as Engineering Bootstrap v0.1.2 and
expressly says it is a planning/code bootstrap, not proof that the 22
modules or intelligence registries are implemented.

### 2.3 Source groups in the old archive

  ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Source group            Count / location                                                                                             Status
  ----------------------- ------------------------------------------------------------------------------------------------------------ -----------------------
  Foundations chapters    13 files under `docs/System Architect and Process Automation Engineer Foundations/`                          Direct source material

  Decision Science papers 16 files under `docs/methodology/jit_video_editing_compiler/decision_science_papers/`                        Direct source material

  Standards               837 files under `docs/standards/`                                                                            Indexed; not all
                                                                                                                                       audited

  Modernized              41 files under `docs/methodology/modernized_methodologies/`                                                  Indexed; not all
  methodologies                                                                                                                        audited

  Revised module          `docs/methodology/jit_video_editing_compiler/strategy/22_MODULE_ARCHITECTURE_KNOWLEDGE_SYSTEM_PROPOSAL.md`   Working proposal, not
  catalogue                                                                                                                            ratified

  Existing implementation `api/`, `apps/`, `engines/`, `packages/`, `programs/`, `services/`                                           Brownfield
                                                                                                                                       implementation
                                                                                                                                       candidates

  Tests                   `tests/`                                                                                                     Test sources exist; not
                                                                                                                                       run in this pass

  Conscious Cuts          `docs/Prototypes/ConsciousCuts-Video-Editor-v7.html`                                                         Original reference
  prototype                                                                                                                            asset
  ------------------------------------------------------------------------------------------------------------------------------------------------------------

A full 7,958-entry path/hash index is supplied separately as
`mards_archive_path_index.csv`.

## 3. Principal source/path index

### Old archive --- architecture and authority

-   `AGENTS.md`
-   `docs/standards/00_STANDARDS_ROUTER.md`
-   `docs/standards/INDEX.yaml`
-   `docs/standards/ARCHITECTURE.md`
-   `docs/methodology/jit_video_editing_compiler/strategy/22_MODULE_ARCHITECTURE_KNOWLEDGE_SYSTEM_PROPOSAL.md`
-   `docs/methodology/jit_video_editing_compiler/strategy/DECISION_ARCHITECTURE_INVENTORY.md`

### Old archive --- requested foundations chapters

-   `docs/System Architect and Process Automation Engineer Foundations/Chapter 9 Agentic Process Automation (APA).md`
-   `docs/System Architect and Process Automation Engineer Foundations/Chapter 12_Data_Strategy_Domain_Modeling_and_The_Good_Soil.md`
-   `docs/System Architect and Process Automation Engineer Foundations/Chapter 13_data_process_engineering.md`

### Old archive --- decision science and related domains

-   `docs/methodology/jit_video_editing_compiler/decision_science_papers/CHAPTER_01_WHY_DECISION_READY_KNOWLEDGE.md`
-   `.../CHAPTER_02_NATURE_OF_DECISIONS.md`
-   `.../CHAPTER_03_DECISION_ONTOLOGY_CANONICAL_VOCABULARY.md`
-   `.../CHAPTER_04_DECISION_CONTEXT_INTENT_OBJECTIVE.md`
-   `.../CHAPTER_05_MATHEMATICAL_REPRESENTATION_LANDSCAPE.md`
-   `.../CHAPTER_06_FEATURES_MEASUREMENTS_CLASSIFICATION_UNCERTAINTY.md`
-   `.../CHAPTER_07_MULTIDIMENSIONAL_VECTORS_MATRICES_WEIGHTED_SCORING.md`
-   `.../CHAPTER_08_VECTOR_GEOMETRY_INTERACTIONS.md`
-   `.../CHAPTER_09_PREFERENCE_SUBJECTS_OWNERSHIP_SCOPE.md`
-   `.../CHAPTER_10_PREFERENCE_ASSESSMENT_ELICITATION_DISCOVERY.md`
-   `.../CHAPTER_11_PREFERENCE_PROFILES_VALUE_FUNCTIONS.md`
-   `.../CHAPTER_12_CONSTRAINTS_INVARIANTS_COMPATIBILITY.md`
-   `.../CHAPTER_13_CANDIDATE_GENERATION_RETRIEVAL.md`
-   `.../CHAPTER_14_MULTI_CRITERIA_DECISION_RANKING.md`
-   `.../CHAPTER_15_TEMPORAL_ENTITIES_EVENTS_FEEDBACK.md`
-   `.../CHAPTER_16_INTEGRATION_EXECUTABLE_DECISIONS.md`

### Old archive --- existing code and mandates relevant to M20/M22

-   `docs/specs/catalog/wave_12_agentic_memory_forecasting/M0101_MEASUREMENT_FORECASTING_OUTCOME_LEARNING.md`
-   `docs/specs/catalog/wave_14_operational_capability_fabric/M0116_UNIVERSAL_DECISION_RECORD.md`
-   `docs/specs/catalog/wave_14_operational_capability_fabric/M0122_FAILURE_LEARNING_CONTINUAL_LEARNING_CANDIDATE_REVALIDATION.md`
-   `docs/specs/catalog/wave_15_production_convergence/M0127_ACTIVATIVE_INTELLIGENCE_AND_DECISION_PROGRAM_RUNTIME.md`
-   `packages/ca_runtime/src/ca_runtime/plugin_host.py`
-   `packages/ca_contracts/src/ca_contracts/plugin_kernel.py`
-   `packages/ca_runtime/src/ca_runtime/activative_decision_program.py`
-   `packages/ca_runtime/src/ca_runtime/decision_record.py`
-   `packages/ca_runtime/src/ca_runtime/bounded_repair.py`
-   `packages/ca_runtime/src/ca_runtime/learning/models.py`
-   `packages/ca_runtime/src/ca_runtime/learning/candidate_pipeline.py`
-   `services/air/src/cmf_activative_intelligence/application.py`
-   `services/air/src/cmf_activative_intelligence/services/decision_program_service.py`
-   `services/measurement-intelligence/src/cae_measurement_intelligence/domain.py`
-   `services/measurement-intelligence/src/cae_measurement_intelligence/store.py`
-   `services/pipeline/src/cmf_pipeline/workflow/application/run_service.py`
-   `api/main.py`

### New MARDS repository --- bootstrap and source references

-   `AGENTS.md`
-   `README.md`
-   `planning/STATUS.md`
-   `planning/module-catalogue.json`
-   `planning/DEPENDENCY_RULES.md`
-   `planning/CONSCIOUS_CUTS_FIRST_SLICE.md`
-   `governance/source_authority/README.md`
-   `governance/source_authority/INTAKE_REGISTER.md`
-   `governance/source_authority/SUPPLIED_SOURCE_SHA256SUMS.txt`
-   `governance/agent_pod/roles.json`
-   `governance/agent_pod/workstreams.json`
-   `references/source-archive-manifest.json`
-   `references/source_file_index.csv`
-   `references/decision_ontology/PREFERENCE_AND_DECISION_ONTOLOGY_SPECIFICATION_DRAFT.md`
-   `references/decision_science/` (16 papers)
-   `references/foundations/` (13 chapter copies)
-   `modules/M01/` through `modules/M22/` (README and module.json per
    module)
-   `src/mards/contracts/plugin.py`
-   `src/mards/kernel/registry.py`
-   `schemas/`
-   `docs/architecture/kernel/KERNEL_AND_PLUGIN_HOST_SPEC.md`
-   `apps/conscious-cuts/prototype/source/ConsciousCuts-Video-Editor-v7.html`

## 4. The current 22-module catalogue

`planning/module-catalogue.json` states: - `module_count: 22` -
`catalogue_status: revised_six_layer_working_catalogue_not_ratified` -
`dependency_status: pending_original_intermediate_reconciliation`

The 22 module names and their current manifest status are in
`mards_22_module_catalogue.csv`. In brief: - M01--M16: Authoring -
M17--M18: Compilation - M19: Runtime - M20: Intelligence - M21:
Execution - M22: Verification

All module directories contain a README and a machine-readable
`module.json`; the manifests mark dependencies `not_yet_reconciled`.
M01--M19 and M21--M22 state `not_implemented`. M20 claims a partial
candidate slice, not integrated.

### Important versioning issue

The long 22-module proposal contains multiple revisions. An intermediate
table renumbers responsibilities (for example, M02 Ontology, M03
Evidence, M19 Decision Engineering, M20 Agentic Orchestration/Data
Refinement), whereas the revised six-layer catalogue now has M02 Source
Truth, M03 Identity, M20 Decision Engineering and M22 Data Refinement.
The later decision-readiness section also changes M02/M03/M20
responsibilities. The new repository extracted the revised six-layer
list but does not yet contain the original/intermediate/revised
crosswalk. The repository's WS-B workstream explicitly assigns that
crosswalk as future work.

The proposal also says Activation Intent Lineage is cross-cutting, not a
23rd module, and that the Vectorial Multi-Dimensional Representation &
Decision Doctrine is an upstream shared foundation, not a 23rd creative
module. These statements do not define M23 or M24.

## 5. What the sources support about the two capabilities

### Data / Experiment Readiness

**Direct source support** - Chapter 12 §§12.1--12.3: domain modelling,
entity identity, systems of record, derived data, event logs, OLTP/OLAP
separation, temporal lineage and data contracts. - Chapter 12 §12.5:
sovereign data ethics, derived embedding governance and the local
flywheel. - Chapter 13 §13.1: six-stage refinement continuum --- RAW
OBSERVATIONS, STRUCTURED DATA, INTERPRETED DATA, QUALIFIED DATA,
ACTIVATABLE DATA and ECOSYSTEM FEEDBACK. - Chapter 13 §13.5:
activation-readiness setpoints, sensors/measurements, authorized
actuators, cohort-sliced evaluation, unseen-input validation and
experimental allocation. - Chapter 13 §13.6: bounded real vertical
slices and pre-live audit.

**Preliminary MARDS crosswalk (`INFERENCE`, not approved)** - M02 Source
Truth, Evidence & Provenance Architecture - M20 Decision Engineering,
Measurement & Dependency-Aware Solving - M22 Data Refinement POD,
Verification & Governed Learning

The capability is clearly supported as an architectural requirement. The
sources do not identify it as a separate M23 or M24 module.

### Model Adaptation / Optimization

**Direct source support** - Chapter 12 §12.5 describes governed derived
embeddings and a local flywheel toward specialist edge models. - Chapter
13 §13.5 specifies a governed adaptation cycle: Variation →
Experimentation → Evaluation → Selection → Retention → Recalibration;
Pareto retention of complementary specialists; BIBD for comparable task
blocks; unseen-input and cohort-sliced evaluation. - Decision Science
Chapters 05--16 provide representation, measurement, uncertainty,
preference, constraint, candidate, ranking, temporal feedback and
executable-decision foundations. - PDO-SPEC-001 §§6--10 and §§15--17
define representation semantics, preferences, decision operations,
authority, lifecycle/feedback, Stage 3 crosswalk outputs and open
governance decisions.

**Preliminary MARDS crosswalk (`INFERENCE`, not approved)** - M20
Decision Engineering, Measurement & Dependency-Aware Solving - M22 Data
Refinement POD, Verification & Governed Learning - M02 supplies
evidence/provenance foundations.

Again, the sources support the capability but do not identify it as a
separate module ID.

## 6. Existing brownfield implementation candidates

These are CAE mandate identifiers, not MARDS module IDs; keep the
namespaces distinct.

  -------------------------------------------------------------------------------
  Existing CAE asset        Directly observed state    MARDS relevance /
                                                       limitation
  ------------------------- -------------------------- --------------------------
  M0101                     Mandate,                   Useful measurement/outcome
  measurement/forecasting   measurement-intelligence   prior art; not proof of
                            domain/store/API and       complete experimentation
                            forecasting skill exist    or optimization

  M0116                     Schema, domain/store and   Candidate decision-lineage
  UniversalDecisionRecord   runtime adapter exist      authority; exact
                                                       ownership/use must be
                                                       reconciled

  M0127 DecisionProgram     Evaluator/runtime and AIR  AIR exposes a bind method,
                            service exist              but runtime construction
                                                       appears only in tests;
                                                       service returns `BLOCKED`
                                                       when runtime dependencies
                                                       are not bound

  M0122 continual learning  Failure signatures,        Candidate staging and
                            LearningCandidate,         ProductionStateStore are
                            revalidation and promotion in-memory/test-oriented;
                            code exist                 not proof of production
                                                       learning promotion

  KernelPluginHost          Real host class and        Constructor call sites
                            manifest contracts exist   found in tests, not
                            in old code                production; reuse only
                                                       after host compatibility
                                                       and startup-binding proof

  Conscious Cuts v7         Exact source prototype is  New repo copy is
  prototype                 present in old archive     byte-identical by SHA-256
                                                       and Git blob identity; app
                                                       integration is not
                                                       implemented
  -------------------------------------------------------------------------------

### Role/authority collision requiring human review

Chapter 13 §13.4 and the new MARDS `AGENTS.md` state that the
Coordinator has zero approval authority. The M0122 mandate assigns
promotion authority to a human Operator/Commander, but
`PromotionReceipt` in
`packages/ca_runtime/src/ca_runtime/learning/models.py` hardcodes
`responsibility="COORDINATOR"` and rejects other responsibility values.
Do not silently map these role names. Record this as an authority
collision for Auditor and human disposition.

## 7. New repository implementation reality

`README.md` and `planning/STATUS.md` describe a bootstrap, not a
complete implementation.

-   `src/mards/contracts/plugin.py` validates typed plugin metadata.
-   `src/mards/kernel/registry.py` is an in-memory metadata registry;
    its docstring explicitly says it does not load or execute plugin
    code.
-   `plugins/`, `algorithms/` and `workflows/` contain README scaffolds
    only.
-   `platform/` contains README scaffolds, not platform service
    implementations.
-   `apps/conscious-cuts/` contains README placeholders and the
    preserved HTML prototype; no integrated API/frontend workflow is
    present.
-   The 22 module directories contain documentation and manifests, not
    executable module implementations.
-   The first executable workflow is explicitly `Not implemented` in
    `planning/STATUS.md`.

The Conscious Cuts first slice is a proposed integration proof, not a
substitute for the owner's full 24-module programme scope.

## 8. Source integrity and authority conflicts

### 8.1 Chapter snapshot drift

The old archive is the exact source baseline. The new repo's
`references/source_file_index.csv` records the archive SHA-256 values,
but those values do not prove the current GitHub chapter copies are
identical.

  ------------------------------------------------------------------------------------------------------------------------------------------
  Source                  Old archive bytes / SHA-256                                          New GitHub copy
  ----------------------- -------------------------------------------------------------------- ---------------------------------------------
  Chapter 9               57,428 bytes;                                                        Git blob
                          `23fd9aaa7081bb716137daf85a4180c4a079eb147e022e5bb19a130accd3a1bd`   `362bb96ca84305a7647264da57231ce772bb8385`;
                                                                                               not equal to old Git blob

  Chapter 12              54,845 bytes;                                                        Git blob
                          `3b6add7c85e4586ce84e5e9138062c7b9e47068a9ad204a19f065a2a04d09459`   `25b3e13bb3155bc2830838e3970eb13333f638b0`;
                                                                                               not equal to old Git blob

  Chapter 13              67,101 bytes;                                                        Git blob
                          `b9950c70941d9a8b417313507f824288e270ac31ee5651f5c4345c0cfa141761`   `08675a9dbc6ea9b242a65eb0794dd856b16974fd`;
                                                                                               not equal to old Git blob

  22-module proposal      245,756 bytes                                                        Git blob
                                                                                               `c5e48e3aa819c2fba54d4401c737d32d9e4c724e`;
                                                                                               exact Git blob match
  ------------------------------------------------------------------------------------------------------------------------------------------

The prototype copy is exact: 239,372 bytes; SHA-256
`ab8db4e92ed9d64f06bb21c2c5208247fb4de0cc399aa66bc6aac67c38314e41`; Git
blob `f31faa003ee01ae69b2e8ba0dadcb793c91d7ea4`, matching the new repo.

### 8.2 Stale old-repository navigation pointers

Old `AGENTS.md` points to
`docs/standards/01_OPERATION_CAVALIER_ACTIVATION_MANUAL.md`,
`02_OAME_V2_ONTOLOGICAL_ACTIVATION_ENGINE.md`, `03_SYSTEM_TOPOLOGY.md`,
`04_PRODUCT_REQUIREMENTS.md`, and `docs/cae/modernized_methodologies/`.
Those exact paths are absent in the archive. The current active
standards structure is `docs/standards/00_STANDARDS_ROUTER.md` plus
`docs/standards/INDEX.yaml` (7 Acts, 49 chapters, 67 absorbed legacy
slots and 39 rescued OVC cards). The old `03_SYSTEM_TOPOLOGY.md` exists
only inside the legacy archive. This is a navigation/authority-pointer
conflict, not a reason to guess which document should replace it.

`docs/standards/ARCHITECTURE.md` declares itself ratified for the CAE
system. That status does not automatically make it the MARDS target
architecture.

### 8.3 Module 20 package inconsistency

The current GitHub tree does not contain
`references/module20_candidate/`. The initial commit message explicitly
says it excluded that directory. However, the README,
`references/README.md`, source-authority README, M20 README and M20
manifest claim the candidate package is present.
`planning/module-catalogue.json` and
`references/source-archive-manifest.json` correctly say it is not
embedded/not currently verifiable. The original package SHA-256 is
recorded in `governance/source_authority/SUPPLIED_SOURCE_SHA256SUMS.txt`
as `29e5758e168d6f88513d29fae78b876ac334ef1e1c6906592cb6a28fa1289238`,
but the ZIP itself is not in the current workspace.

### 8.4 PDO location/status inconsistency

PDO-SPEC-001 v0.1.0 is present in the new repo at
`references/decision_ontology/PREFERENCE_AND_DECISION_ONTOLOGY_SPECIFICATION_DRAFT.md`
(941 lines). It is explicitly a proposed normative draft requiring
architecture, domain-owner and HUMAN_COMMANDER review; it is not
ratified. It is absent from the old archive, which is consistent with
the source archive manifest. However, `planning/module-catalogue.json`
still says the exact standalone filename was not found, despite the file
being present in the current new repo.

## 9. 24-module scope finding

-   The owner has confirmed 24 as the intended programme scope.
-   The old archive contains no source defining MARDS M23 or M24, and no
    explicit "24-module" or "24 modules" architecture statement was
    found.
-   The new repo has M01--M22 only.
-   M23/M24-like references in the old archive are unrelated
    mandate/university numbering, not definitions of MARDS modules.
-   The two named capabilities (Data/Experiment Readiness and Model
    Adaptation/Optimization) are described in Chapters 12--13 and
    overlap the current M20/M22 responsibilities. The sources do not say
    they are M23 and M24.

Therefore, the 24-module scope is an owner-confirmed target, but only 22
module identities are source-supported at this point. Do not create two
placeholder modules or assign those capability names to M23/M24 without
the missing source or an explicit owner decision.

## 10. Dependency and parallelism status

`governance/agent_pod/workstreams.json` defines seven workstreams and
`max_parallel_workstreams: 4`: - WS-A (source authority) and WS-G
(POD/skills) have no dependencies and can start in parallel. - WS-B
(22-module reconciliation) and WS-C (kernel/plugin) depend on WS-A. -
WS-D (identity/registry) and WS-E (representation/measurement/decision)
depend on WS-A and WS-B. - WS-F (Conscious Cuts vertical slice) depends
on WS-C, WS-D and WS-E.

`planning/DEPENDENCY_RULES.md` confirms this sequencing. This is a
workstream DAG, not a module-level dependency DAG. The 22 module
manifests have no reconciled dependency edges. No 24-module
implementation DAG exists in the inspected repository.

## 11. Missing-source request list

1.  **Module 20 candidate ZIP** --- please re-upload
    `mdrds_module20_v0.1.0(1).zip`. The expected SHA-256 is recorded
    above. The package is specifically needed to verify the claimed
    partial implementation, schemas, tests and feasibility evaluator.
2.  **M23 and M24 source definitions** --- provide the authoritative
    source(s) identifying their names, purpose, responsibilities,
    ownership, inputs/outputs and dependencies, or confirm that the two
    named capabilities are cross-cutting capabilities rather than two
    additional modules.
3.  **Optional provenance check:** if byte-level validation of the
    separately supplied PDO original is required, provide the original
    file. The GitHub copy is readable, but the original supplied file is
    not present in the current upload workspace.

## 12. Mapper conclusion and handoff

**Status: PARTIAL.** The old archive is identified and indexed; the new
repository tree, current 22-module catalogue, relevant foundation
chapters, decision science sources, PDO draft and selected brownfield
implementation candidates have been inspected. No files were modified.

Next bounded handoffs: - **Auditor:** adjudicate the source-pointer,
chapter-snapshot, Module20-presence, PDO-status and
Coordinator-authority conflicts without promoting any candidate. -
**Classifier / Structurer:** produce the original/intermediate/revised
22-module crosswalk from the long proposal and map existing CAE
mandates/code to the current MARDS module domains. - **Planner:** only
after the crosswalk and 24-module identity gap are resolved, create the
module-level dependency DAG and parallel implementation waves.

The full archive path/hash index and 22-module manifest table are
supplied as separate CSV files.


# CLS-01 — Concept and taxonomy classification

Step: s4, Establish module identities and boundaries
Saved: 24 Dec 2026, 07:41

# **CLS-01 — Concept and taxonomy classification**

**Owner decisions resolved (2026-12-24):**
- Architecture: Kernel+Plugins model. Conscious Cuts is a plugin.
- Shared: intelligence principles and algorithms (kernel-managed).
- Event log, O/E/P projections, PreferenceProfile, cryptographic keys: Kernel-managed.
- Event IDs: Kernel-assigned. Receipts: Hybrid envelope.
- Module Adaptation gap: Explicit capability gap register in kernel.
- Legacy CAE mechanisms: Reference prior art only.


RESOLVED

Owner decisions applied · 24 December 2026

**Role:** Classifier / Structurer, draft 0.2\
**Scope:** All 22 modules, shared concepts, domain taxonomies and ownership relationships\
**Execution mode:** `ANALYSIS_ONLY`\
**Human approval:** All owner decisions resolved (2026-12-24).

The two GitHub repositories and the newly uploaded brownfield archive are now part of the working source set. I’ll use:

- [MARDS — architecture and module baseline](https://github.com/Remjohn/MARDS?utm_source=chatgpt.com)
- [MARDS Conscious Cuts integration — role work and progress records](https://github.com/Remjohn/MARDS-Conscious-Cuts-integration/tree/main/MARDS%20Conscious%20Cuts%20integration?utm_source=chatgpt.com)
- The newly uploaded `codebase_complete_jit_docs.zip` as the current brownfield archive.

The classification below is a crosswalk derived from the current module manifests and supporting source material, updated with all owner decisions. The Kernel+Plugins architecture is confirmed.

## **1. Source and authority baseline**

### **Sources inspected**

| Source                                                                                 | What it establishes                                                           | Status                                                  |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------- |
| `governance/decisions/OWNER-DECISION-0001-22-module-baseline.md`                       | Owner-approved M01–M22 working baseline                                       | Approved for catalogue scope                            |
| `planning/module-catalogue.json`                                                       | Six layers and all 22 module identities                                       | Current derived catalogue                               |
| `modules/M01/module.json` through `modules/M22/module.json`                            | Eight responsibilities per module                                             | Direct source; definitions still require reconciliation |
| `registries/registry-index.json`                                                       | Candidate shared and module-owned registries and consumers                    | Initial registry map; not populated                     |
| `schemas/canonical-identity.schema.json`                                               | Identity fields and lifecycle enum                                            | Initial contract                                        |
| `schemas/plugin-manifest.schema.json`                                                  | Plugin kinds, determinism and capability references                           | Initial contract                                        |
| `schemas/algorithm-contract.schema.json`                                               | Algorithm inputs, outputs, preconditions and postconditions                   | Initial contract                                        |
| `schemas/pod-task-contract.schema.json`                                                | Task envelope and authority enum                                              | Initial contract                                        |
| `schemas/refinement-receipt.schema.json`                                               | Six-stage refinement receipt                                                  | Initial contract                                        |
| `references/decision_ontology/PREFERENCE_AND_DECISION_ONTOLOGY_SPECIFICATION_DRAFT.md` | Preference, decision and representation concepts                              | PDO-SPEC-001 v0.1.0, proposed draft                     |
| Brownfield Chapters 9, 12 and 13                                                       | Process orchestration, domain modelling, refinement and verification doctrine | `DRAFT_READY_FOR_REVIEW`                                |
| Tracker repository `DESIGN.md`                                                         | CAE product and operator-experience design                                    | Design-system source, not MARDS ontology authority      |
| Tracker repository Mapper and Ledger Steward reports                                   | Earlier source and continuity findings                                        | Candidate findings; primary sources take precedence     |

### **Archive verification**

The new archive was independently checked:

Archive entries

# **7,216**

ZIP integrity

# **Passed**

File size

**40,405,638 bytes**

Uncompressed size

**130,083,534 bytes**

SHA-256:

`786993ebb9a415bd782940e57517f36b32d75cce631b02f0f2a6b9b4132d26c5`

This is a **different snapshot** from the older archive recorded in MARDS's source manifest (`f899195...`, 7,958 entries). I have not treated the two archives as identical. The newer archive does contain the same v7 Conscious Cuts prototype and Chapter 13 bytes previously inspected, but it does not contain the original 22-module proposal at the old internal path. The current MARDS repository preserves a proposal snapshot and uses it as the source for its derived catalogue.

### **Status boundary**

The current MARDS repository establishes:

- Catalogue baseline approval: **owner-approved working baseline**.
- Module-definition completeness: pending per-module reconciliation.
- Dependency reconciliation: pending.
- Contract and ontology approval: pending individual review.
- Implementation: `not_implemented` for each of the 22 module manifests.
- Independent verification: pending.
- Production readiness: not assessed.

I have kept those dimensions separate throughout this classification.

## **2. Six-layer taxonomy**

The six catalogue layers are the source-defined high-level grouping. They are not the same thing as six stages of data refinement, the six states in the visual narrative sequence, or the five-layer visual compiler.

**Layer 01 — Authoring**

16 modules

Defines the world, source truth, identity, meaning, activation intent, semantic invariants, audience state, visual meaning, sensory direction, operators, composition and reusable production blueprints.

M01–M16

**Layer 02 — Compilation**

2 modules

Defines content formats, story structures and archetypes, then compiles selected authoring outputs into a format-specific production program.

M17–M18

**Layer 03 — Runtime**

Resolves governed definitions and preferences, partitions context, instantiates recipes and constructs scene-specific execution capsules.

M19

**Layer 04 — Intelligence**

Measures, classifies decisions, checks feasibility, selects and adapts candidates, and resolves dependencies under constraints.

M20

**Layer 05 — Execution**

Turns scene and composition decisions into timeline and renderer-ready instructions, media processing and recovery.

M21

**Layer 06 — Verification**

Manages refinement, task responsibilities, evidence and receipts, independent verification, evaluation and governed learning.

M22

The following finer groupings are useful for classification, but are **analytical groupings within the six source-defined layers**, not additional official layers.

| Candidate semantic family                                        | Modules |
| ---------------------------------------------------------------- | ------- |
| Constitutional, source, identity and context                     | M01–M04 |
| Meaning, activation and semantic discernment                     | M05–M07 |
| Mood, visual meaning, narrative and sensory experience           | M08–M11 |
| Visual attention and composition                                 | M12–M13 |
| Creative subsystem, production function and blueprint registries | M14–M16 |
| Format, story and compilation                                    | M17–M18 |
| Runtime and decision intelligence                                | M19–M20 |
| Scene execution, rendering and governed verification             | M21–M22 |

## **3. Module concept inventory and candidate I/O**

The module names and responsibility summaries below are directly grounded in the current `modules/Mxx/module.json` files. The inputs and outputs are **inferred from those responsibilities** because the manifests do not yet define complete, validated I/O contracts.

### **Layer 01 — Authoring**

| Module                                                                      | Purpose and capability                                                                                                                  | Candidate inputs → outputs                                                                                                                                              |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M01 — Activative Constitution, Governing Principles & Taste**             | Establishes human activation purpose, governing invariants, human autonomy, taste, creative freedom and fidelity.                       | Values, purpose, consent and constraints → governing principles, taste criteria, hard/soft boundaries.                                                                  |
| **M02 — Source Truth, Evidence & Provenance Architecture**                  | Preserves original sources, evidence granularity, claims, epistemic classifications, privacy boundaries and provenance.                 | Sources, observations, media, permissions → source identities, evidence references, claim classifications, provenance records.                                          |
| **M03 — Business Owner Identity DNA & Activative Brand Vault**              | Represents business-owner identity, Sacred Core, lived contradictions, relational signature, credible territory, brand and preferences. | Owner-provided material, validated identity evidence, approved preferences → `BusinessOwnerIdentityDNA`, `Activative Brand Profile`, versioned identity/brand material. |
| **M04 — Context Premise, Local Town DNA & Amplification Research**          | Models audience reality, local town context, audience/tribe segmentation and evidence-grounded amplification hypotheses.                | Local evidence, audience observations, business and community context → `ContextPremise`, `AmplificationResearch`, candidate hypotheses.                                |
| **M05 — Matrix of Edging, Meaning Primitives & Edge Products**              | Discovers hidden pressure and surviving meaning, organizes the 244 Meaning Primitives and compiles Edge Products.                       | Source/context material, meaning candidates, governing stance → primitive coalitions, `EdgeProduct`, hypothesis portfolio.                                              |
| **M06 — Activative Intelligence & Psychological Role-Tension Architecture** | Models role-tension, six Activation Directions, viewer roles, identity urges, relief returns and participation.                         | `EdgeProduct`, audience/context, identity and purpose → activation intent, viewer-role progression, candidate call/participation path.                                  |
| **M07 — SDA: Semantic Discernment & Invariant Preservation**                | Defines semantic entities, invariants, allowed transformations, contradiction boundaries and semantic validation.                       | Semantic intent, evidence and representations → invariants, transformation permissions, semantic validation requirements and SDA-to-SFL crosswalk.                      |
| **M08 — Mood State Architecture & Audience Routing**                        | Models audience affect, consumption modes, regulation goals, mood routes and trajectory.                                                | Audience state, context, narrative intent → `MoodTrajectoryPlan`, `SceneMoodDirective`, mood-routing constraints.                                                       |
| **M09 — Activative Visual Semantics**                                       | Connects recognition intent with a physical carrier, visual amplifier seed, sensory anchors and wrong-reading locks.                    | Activation and semantic intent, available authentic visual evidence → `VisualSemanticPack`, `RecognitionIntent`, `RecognitionCarrier`, wrong-reading constraints.       |
| **M10 — Activative Visual Narrative Engine**                                | Builds visual pattern matching, semantic rupture, viewer-role progression, six-state sequence and beat timing.                          | Visual semantics, story evidence, source timings, affective intent → `VisualNarrativeProgram`, ordered beats and beat-level requirements.                               |
| **M11 — T/V Somatic Routing & Sensory Experience Architecture**             | Models T-Code and V-Code registries, T × V pairings, mode modifiers, sensory routes and contraindications.                              | Mood, visual narrative and sensory intent → beat-level T/V route assignments, SFL production directives, compatibility restrictions.                                    |
| **M12 — Visual Attention Operators & Feature Contracts**                    | Defines eight visual operator families, 24 subtypes, 11 feature contracts and authentic-source constraints.                             | Scene/shot requirements, authentic footage and gaze/gesture/posture evidence → visual operator directives, feature requirements, verification rules.                    |
| **M13 — Visual Syntax Builder & Composition Intent**                        | Models composition ontology, bounding boxes, hierarchy, protected areas, spatial transformation and layout validation.                  | Narrative and visual requirements, canvas and media geometry → `CompositionIntent`, `CompositionAssetPack`, spatial constraints.                                        |
| **M14 — Creative Subsystem Policy Registry**                                | Defines CS-001–CS-034, capability families, subsystem types, typed signals, activation conditions and enforcement policies.             | Subsystem definitions, input signals, scope and policy → versioned CS definitions, capability references, enforcement decisions and activation constraints.             |
| **M15 — SFL: Subliminal Function & Sensory Production Operator Registry**   | Defines production functions, function families, allowed operations, contraindications and execution contracts.                         | Approved semantic/sensory intent, CS/SDA/T/V/visual references → compatible SFL functions, parameterization and permitted production directives.                        |
| **M16 — Blueprint & Intelligence Vault / Scene Builder Architecture**       | Organizes blueprints, narrative containers, editorial components, scene templates, recipes and examples.                                | Format, story, semantic and production requirements → candidate blueprints, scene templates, scene recipes, executable examples.                                        |

### **Layer 02 — Compilation**

| Module                                                                  | Purpose and capability                                                                                                   | Candidate inputs → outputs                                                                                                                                                                             |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **M17 — Format Harness, Story Arc, Storybeat & Archetype Architecture** | Models content formats, harnesses, story arcs, beats, 96 archetypes, compatibility and sequence timing.                  | Activation purpose, narrative candidates and output-channel requirements → compatible format harness, arc/beat structure, archetype references and sequence constraints.                               |
| **M18 — Activative Compiler & Five-Layer Visual Compilation**           | Compiles authoring outputs into an activation and visual production program while tracking activation transfer fidelity. | Source evidence, identity, context, EdgeProduct, activation, visual semantics, narrative, mood, T/V, composition and format selections → compiled production program and application-specific handoff. |

### **Layer 03 — Runtime**

| Module                                                         | Purpose and capability                                                                                             | Candidate inputs → outputs                                                                                                                                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M19 — JIT Skill Compiler & Scene Execution Capsule Runtime** | Resolves registries and sealed preferences, partitions context, instantiates recipes and pins versions/provenance. | Approved program, registry references, relevant preferences and runtime requirements → scene execution capsule, typed runtime contract, pinned context and compilation receipt. |

### **Layer 04 — Intelligence**

| Module                                                                 | Purpose and capability                                                                                               | Candidate inputs → outputs                                                                                                                                      |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M20 — Decision Engineering, Measurement & Dependency-Aware Solving** | Classifies decisions, calibrates measurements, evaluates candidates, adapts within ranges and resolves dependencies. | Candidates, constraints, measurements, uncertainty and preferences → feasibility results, selected/adapted candidate, dependency solution and decision receipt. |

### **Layer 05 — Execution**

| Module                                                           | Purpose and capability                                                                                           | Candidate inputs → outputs                                                                                                                            |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M21 — Scene Graph, VideoEditProgram & Rendering Architecture** | Compiles execution nodes, composition, VideoEditProgram, timelines, frame-level effects, rendering and recovery. | Compiled scene/capsule, media references, timeline and renderer capabilities → scene graph, renderer-ready VEP, rendered media and execution results. |

### **Layer 06 — Verification**

| Module                                                          | Purpose and capability                                                                                                                                  | Candidate inputs → outputs                                                                                                                                                             |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M22 — Data Refinement POD, Verification & Governed Learning** | Governs the six-stage refinement continuum, POD responsibilities, event/ledger architecture, receipts, independent verification and learning promotion. | Observations, task records, transformed artifacts, evidence, execution results and feedback → qualified/activatable data, receipts, verification findings and human-review candidates. |

**Important limitation:** These candidate I/O descriptions must not be used as plugin contracts. The actual field types, requiredness, lifecycle, identity, error and version rules need a later contract crosswalk.

## **4. Concept inventory: shared versus domain-specific**

The key structural distinction is between **shared concepts that many modules use** and **domain concepts whose meaning belongs to a particular module or domain**.

### **A. Shared platform concepts**

These are cross-module concepts. Their exact schemas and semantic ownership are not all settled.

| Shared concept                                          | Meaning to preserve                                                                                      | Main module relationships                                                  |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Entity / Identity**                                   | The thing being represented is distinct from its descriptions, classifications and profiles.             | Shared identity infrastructure; M02, M03, M04 and every downstream module. |
| **Source / Observation / Evidence**                     | Origin, recorded observation and support for a claim are distinct.                                       | M02; consumed by M04–M10, M18, M20–M22.                                    |
| **Provenance / Version**                                | Origin, derivation, transformation history and version identity.                                         | M02, M19, M21, M22; shared platform contracts.                             |
| **Context / Scope**                                     | Determines which information, preference, policy and representation applies.                             | M04, M19, M20 and all domain modules.                                      |
| **Preference**                                          | A subject-relative value or desired state, not automatically a hard constraint or policy.                | M01, M03, M20; PDO-SPEC-001 draft.                                         |
| **Constraint / Invariant**                              | A condition that cannot be traded away by a high desirability score.                                     | M01, M07, M12, M13, M14, M20, M21.                                         |
| **Measurement / Estimate / Score**                      | Different value-producing concepts with distinct methods, units, scales and uncertainty.                 | M05, M09, M12, M20, M22.                                                   |
| **Decision / Authorization / Execution / Verification** | Separate operations and authority states.                                                                | M01, M14, M18–M22.                                                         |
| **Registry / Contract / Capability**                    | Governed definitions and interfaces, distinct from executable implementation.                            | M14–M16, M19–M22 and kernel/plugin infrastructure.                         |
| **Event / Receipt / State transition**                  | A record of occurrence, a record of command/result, and a verified state change are not interchangeable. | M02, M19, M20, M21, M22.                                                   |
| **Confidence / Uncertainty / Epistemic status**         | What is known, inferred, estimated or unresolved.                                                        | M02, M04, M07, M09, M14, M20, M22.                                         |
| **Feedback / Learning / Promotion**                     | New information may inform future versions without rewriting historical decisions.                       | M20 and M22; domain-specific consumers.                                    |

The PDO-SPEC-001 draft provides especially important support for these distinctions. It says ontology, schema and registry are different layers; one entity may have multiple representations; and epistemic status must not silently become stronger through transformation.

### **B. Domain-specific concept families**

| Domain                               | Source-defined concepts                                                                             | Candidate domain owner |
| ------------------------------------ | --------------------------------------------------------------------------------------------------- | ---------------------- |
| Constitutional and creative judgment | Governing Invariants, Taste Doctrine, Creative Freedom Boundaries                                   | M01                    |
| Source and epistemic domain          | Source Ontology, Evidence Granularity, Claim Boundaries, Observation vs Interpretation              | M02                    |
| Business identity and brand          | `BusinessOwnerIdentityDNA`, Sacred Core, Relational Signature, Activative Brand Profile             | M03                    |
| Local and audience context           | `ContextPremise`, Local Town DNA, Audience & Tribe Segmentation                                     | M04                    |
| Meaning construction                 | 244 Meaning Primitives, Primitive Coalitions, Edge Product                                          | M05                    |
| Human activation                     | Six Activation Directions, Viewer Role Registry, Identity Urges & Relief Returns                    | M06                    |
| Semantic fidelity                    | SDA Semantic Ontology, Semantic Invariants, Allowed Transformations                                 | M07                    |
| Mood and audience routing            | Consumption Mode, Regulation Goal, `MoodTrajectoryPlan`                                             | M08                    |
| Visual recognition                   | `RecognitionIntent`, `RecognitionCarrier`, `VisualSemanticPack`                                     | M09                    |
| Visual narrative                     | Six-State Visual Sequence, `VisualNarrativeProgram`                                                 | M10                    |
| Sensory experience                   | T-Code, V-Code, T × V Pairings                                                                      | M11                    |
| Visual attention                     | V\_\* operators, 24 subtypes, 11 Feature Contracts                                                  | M12                    |
| Composition                          | Bounding Box Architecture, `CompositionIntent`, `CompositionAssetPack`                              | M13                    |
| Creative subsystem policy            | CS-001–CS-034, eight Capability Families                                                            | M14                    |
| Sensory/production functions         | SFL function inventory and function family taxonomy                                                 | M15                    |
| Creative blueprints                  | Narrative Container, Scene Template, Scene Recipe                                                   | M16                    |
| Format and narrative grammar         | Format Harness, Story Arc, 96 Archetypes                                                            | M17                    |
| Compilation                          | `ActivativeIntelligencePack`, `VisualNarrativeProgram` compilation and Activation Transfer Fidelity | M18                    |
| Runtime capsule                      | `ContextLedger`, Micro-Capsule, Typed Runtime Contract                                              | M19                    |
| Decision and measurement             | Decision Classification, Measurement Ontology, Tolerance Profiles                                   | M20                    |
| Execution and rendering              | Scene Execution Graph, VideoEditProgram, OpenTimelineIO                                             | M21                    |
| Refinement and verification          | Six-Stage Data Refinement Continuum, POD roles, three ledgers, Transformation Receipts              | M22                    |

These domain assignments are the candidate ownership implied by the module manifests. The fact that a module has the relevant name does not yet settle every shared concept or registry authority.

## **5. Taxonomy and ontology crosswalk**

### **A. Explicit registry ownership candidates**

The most concrete current ownership evidence is `registries/registry-index.json`. It records the following assignments and relationships:

| Registry                                                        | Recorded owner                  | Consumers                                | Population state                                       |
| --------------------------------------------------------------- | ------------------------------- | ---------------------------------------- | ------------------------------------------------------ |
| `REG-IDENTITIES` — Canonical Identity Index                     | Shared platform                 | All modules/plugins/workflows            | Contract only                                          |
| `REG-PRIMITIVES` — Meaning Primitives                           | M05                             | M05/M06/M07 and downstream compilers     | Extraction and identity crosswalk pending              |
| `REG-SDA` — SDA Semantic Ontology and Invariants                | M07                             | M07/M18/M19/M20/M21/M22                  | Doctrine reconciliation pending                        |
| `REG-SFL` — SFL Function / Sensory Production Operator Registry | M15                             | M15/M18/M19/M21                          | Function inventory and contract reconciliation pending |
| `REG-CS` — Creative Subsystem Policy Registry                   | M14                             | M14/M18/M19/M20/M21                      | Source inventory and contract reconciliation pending   |
| `REG-TAXONOMIES` — Domain Taxonomy Index                        | Module-owned                    | Classification capabilities              | Pending                                                |
| `REG-ONTOLOGIES` — Domain Ontology Index                        | Module-owned                    | Representation and decision capabilities | Pending                                                |
| `REG-MEASUREMENTS` — Measurement Profile Registry               | M20/shared measurement          | M20 and algorithm plugins                | Methods, scales, units and provenance pending          |
| `REG-ALGORITHMS` — Algorithm Capability Registry                | Shared platform + module owners | Kernel/workflows                         | Contract only                                          |

The registry index itself says not to populate entries until canonical identity, authoritative source, owner, consumers, version and validation are established.

This gives us a useful initial distinction:

- Shared platform registries manage shared identity or cross-module capabilities.
- Domain registries remain owned by the domain that defines the concepts.
- Consumers can reference a registry without owning it.
- A registry entry is not itself proof of executable capability.

### **B. Candidate cross-module relationships**

The following relationship map is an **inference from module responsibilities and registry consumers**, not a dependency DAG. The dependency fields in all 22 current module manifests remain `not_yet_reconciled`.

**Evidence and context**

M02 Source Truth · M03 Identity · M04 Context

**Meaning and activation**

M05 Meaning Primitives · M06 Activative Intelligence · M07 SDA

**Affective, visual and sensory intent**

M08 Mood · M09 Visual Semantics · M10 Narrative · M11 T/V

**Operators, composition and blueprints**

M12 Attention · M13 Composition · M14 CS · M15 SFL · M16 Blueprints

**Format and compilation**

M17 Format Harness · M18 Activative Compiler

**Runtime and decisions**

M19 Execution Capsule · M20 Decision Engineering

**Execution and governed feedback**

M21 Scene Graph / VEP / Rendering · M22 Refinement / Verification / Learning

Candidate information-flow view. It does not assert that every step is a mandatory prerequisite or that the architecture is strictly linear.

Some cross-module relationships are more specifically recorded:

- M05 → M06/M07 and downstream compilers through `REG-PRIMITIVES`.
- M07 → M18/M19/M20/M21/M22 through `REG-SDA`.
- M14 → M18/M19/M20/M21 through `REG-CS`.
- M15 → M18/M19/M21 through `REG-SFL`.
- M20 supplies shared measurement capabilities to algorithms and decision consumers.
- M22's data/experiment readiness role is provisional and explicitly interfaces with M02, M04 and M20.

### **C. Capability ownership audit — preserve the two open areas**

The current planning checkpoint is explicit that these are audit targets, not new modules or finalized ownership assignments.

**Data / Experiment Readiness**

| Responsibility                                      | Candidate relationship            |
| --------------------------------------------------- | --------------------------------- |
| Source identity, integrity and evidence             | M02                               |
| Contextual/domain qualification                     | M04                               |
| Measurement and decision readiness                  | M20                               |
| End-to-end refinement lifecycle and readiness gates | M22 — provisional lifecycle owner |

This is a cross-module capability, not a single isolated M22 function.

**Model Adaptation / Optimization**

| Responsibility                                            | Candidate relationship |
| --------------------------------------------------------- | ---------------------- |
| Subsystem calibration and evaluation                      | M14                    |
| Measurement, selection and constrained adaptation         | M20                    |
| Governed learning, experimentation feedback and promotion | M22                    |

Still-unresolved lifecycle concerns include dataset preparation, experiment tracking, model versioning, training/fine-tuning, deployment, rollback and lifecycle governance. Those need an explicit capability-gap register and interface specification before ownership is finalized.

## **6. Ownership matrix**

This matrix separates **candidate semantic ownership** from **shared infrastructure, consumption and human authority**.

| Concept family                           | Candidate semantic owner                                                   | Shared infrastructure / consumers                    | Status                                                 |
| ---------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| Canonical identity                       | Domain owner defines each entity; shared platform maintains identity index | All modules                                          | Initial candidate                                      |
| Source truth and provenance              | M02                                                                        | All evidence-consuming modules                       | Module responsibility defined; contracts pending       |
| Business-owner identity                  | M03                                                                        | M01, M04, M18, M19                                   | Module responsibility defined                          |
| Local context and audience               | M04                                                                        | M05, M06, M08, M17, M18                              | Module responsibility defined                          |
| Meaning primitives                       | M05                                                                        | M06, M07, compilers                                  | Registry owner recorded                                |
| Activative Intelligence and viewer roles | M06                                                                        | M08–M10, M17–M18                                     | Module responsibility defined                          |
| SDA ontology and invariants              | M07                                                                        | M18–M22                                              | Registry owner recorded                                |
| Mood state and routing                   | M08                                                                        | M10, M11, M18                                        | Module responsibility defined                          |
| Visual semantics                         | M09                                                                        | M10, M12, M13, M18                                   | Module responsibility defined                          |
| Visual narrative                         | M10                                                                        | M17–M21                                              | Module responsibility defined                          |
| T/V sensory routing                      | M11                                                                        | M15, M18, M21                                        | Module responsibility defined                          |
| Visual attention operators               | M12                                                                        | M13, M14, M18, M21                                   | Module responsibility defined                          |
| Composition                              | M13                                                                        | M18–M21                                              | Module responsibility defined                          |
| CS policies                              | M14                                                                        | M18–M21                                              | Registry owner recorded                                |
| SFL functions                            | M15                                                                        | M18, M19, M21                                        | Registry owner recorded                                |
| Blueprints and scene recipes             | M16                                                                        | M17–M21                                              | Module responsibility defined                          |
| Format/story/archetype grammar           | M17                                                                        | M18, M21                                             | Module responsibility defined                          |
| Compilation                              | M18                                                                        | M19–M21                                              | Module responsibility defined                          |
| Runtime capsules and context partition   | M19                                                                        | Kernel, workflows, M20–M21                           | Module responsibility defined                          |
| Measurement and decision methods         | M20                                                                        | Shared algorithm capabilities and decision consumers | Registry owner partly recorded                         |
| Scene graph, VEP and rendering           | M21                                                                        | Renderer, Conscious Cuts and other applications      | Module responsibility defined                          |
| Refinement and verification              | M22                                                                        | All modules and POD tasks                            | Module responsibility defined; lifecycle audit pending |

**Authority distinction:** A domain module's semantic ownership is not necessarily the same as custody of records, technical operation of a registry or authority to approve a policy. PDO-SPEC-001 explicitly makes those distinct. The current `canonical-identity.schema.json` has only one generic string field named `owner`, so it does not yet represent the distinction adequately.

## **7. Schema and semantic collision report**

These are potential collisions found by comparing the module manifests, current schemas, registry index and PDO draft. They are not approved corrections.

| ID    | Concepts or fields involved                                                                                                  | What must remain distinct                                                                                                                            |
| ----- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| SC-01 | `owner` in identity, plugin and algorithm schemas                                                                            | Semantic owner, record custodian, registry operator and approval authority are different responsibilities.                                           |
| SC-02 | `status` across identity, plugin, module and receipt schemas                                                                 | Identity lifecycle, plugin lifecycle, module definition status, implementation status and verification outcome are different status dimensions.      |
| SC-03 | `inputs` / `outputs` in algorithm versus POD task contracts                                                                  | Algorithm inputs use named objects with `contract_ref`; POD task inputs are strings. They may reference different information levels.                |
| SC-04 | Plugin `kind` versus `determinism`                                                                                           | Whether something is an algorithm/workflow/application is separate from whether it is deterministic, stochastic, model-assisted or human-authorized. |
| SC-05 | M05 seven-dimensional evaluation, M09 twenty-dimensional Semiotic MCDA and M20 Measurement Ontology                          | These are not one generic score/vector. Their dimensions, purposes, scales and aggregation rules need separate definitions.                          |
| SC-06 | M06 Viewer Role Registry versus M22 POD roles versus product access roles                                                    | Narrative roles, workflow responsibilities and application permissions are distinct role taxonomies.                                                 |
| SC-07 | M08 Consumption Mode and Regulation Goal                                                                                     | `PROCESSING`, `ESCAPE`, `DISCOVERY`, `STATUS` must not be merged into `COOLING`, `WARMING`, `CHANNELING`, `MAINTENANCE`.                             |
| SC-08 | M09 recognition carriers, M12 V\_\* operators, M13 composition, M14 CS and M15 SFL                                           | Recognition meaning, attention operations, layout, subsystem policy and production functions are different abstractions.                             |
| SC-09 | M11 V-Code versus M12 V\_\*                                                                                                  | The shared `V` prefix does not establish a shared namespace or type.                                                                                 |
| SC-10 | M14 CS registry versus M15 SFL inventory versus M12 operator taxonomy                                                        | Different registry identities, function families, purposes and consumers.                                                                            |
| SC-11 | M16 scene blueprint/recipe, M17 narrative format, M10 `VisualNarrativeProgram`, M19 Scene Execution Capsule, M21 Scene Graph | Related representations at different stages and abstraction levels; "scene" is overloaded.                                                           |
| SC-12 | M01 activation purpose, M06 activation architecture, M18 activation compilation and M22 Activation Transfer                  | The word `Activation` is reused across purpose, semantic intent, compilation and fidelity. No single common `Activation` type has been established.  |
| SC-13 | M22 six-stage refinement versus M10 six-state visual sequence                                                                | Both have six entries, but describe different processes and must remain different enums.                                                             |
| SC-14 | Six catalogue layers versus M18 Five-Layer Visual Compilation                                                                | Catalogue structure and compiler stages are different architectures.                                                                                 |
| SC-15 | A0–A4 authority versus POD task `authority` enum                                                                             | Authority levels and permitted write-operation levels may be related, but no mapping is approved.                                                    |
| SC-16 | Explicit, inferred and approved preferences                                                                                  | Preference content, epistemic confidence and authorization status are independent dimensions.                                                        |
| SC-17 | `Measurement`, `Estimate`, `Score`, `Evaluation`, `Feature` and `Dimension`                                                  | These are explicitly distinguished in PDO-SPEC-001; they must not be used as interchangeable labels.                                                 |

### **Particularly important schema issue: ownership**

PDO-SPEC-001 §5 distinguishes:

- **Ownership:** semantic responsibility for a concept or domain.
- **Custody:** responsibility for maintaining a specific record or artifact.
- **Authority:** the right to approve, constrain or change something.

The current identity schema has a single `owner` string. This is not sufficient to encode all three roles without additional conventions or a later approved contract.

### **Status is multidimensional**

For example, the current schemas use:

| Source             | Status field            | Values / meaning                                                       |
| ------------------ | ----------------------- | ---------------------------------------------------------------------- |
| Canonical identity | `status`                | `draft`, `proposed`, `approved`, `deprecated`, `superseded`, `retired` |
| Plugin manifest    | `status`                | `draft`, `experimental`, `approved`, `deprecated`, `retired`           |
| Refinement receipt | `verification.status`   | `not_run`, `pass`, `fail`, `deferred`                                  |
| Module manifest    | `status`                | `planned_source_reconciliation_required`                               |
| Module manifest    | `implementation_status` | `not_implemented`                                                      |
| Module catalogue   | `catalogue_status`      | `owner_approved_working_baseline`                                      |

These enums should not be collapsed into a common status field. A module can be part of an approved catalogue while its detailed definition and implementation remain incomplete.

## **8. Loss declaration**

The following information would be lost or become ambiguous if we normalized the taxonomy too aggressively.

| Proposed simplification                      | Information lost                                                                                                                          |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Merge all roles into `Role`                  | Viewer psychology, POD responsibility and product access permissions.                                                                     |
| Merge all operators into `Operator`          | Visual attention, CS policy, SFL production functions and sensory route operations.                                                       |
| Merge all scene objects into `Scene`         | Narrative intent, reusable recipe, executable capsule, scene graph and rendered result.                                                   |
| Merge all preference/taste/brand fields      | Human subject, scope, explicit approval, evidence, inferred preference and organizational policy boundaries.                              |
| Merge score, measurement and evaluation      | Unit, method, scale, uncertainty, criterion and decision purpose.                                                                         |
| Merge all activation fields                  | Original human purpose, psychological role tension, program compilation and transfer-fidelity measurement.                                |
| Merge all six-stage sequences                | Data lifecycle and visual story progression.                                                                                              |
| Collapse all status fields                   | Approval, implementation, lifecycle and verification become indistinguishable.                                                            |
| Use one generic `owner`                      | Semantic stewardship, custody and approval authority.                                                                                     |
| Treat all registries as one registry         | Domain-specific identity, lifecycle, taxonomy, policy and compatibility rules.                                                            |
| Collapse all representations into one vector | Different coordinate systems, semantic dimensions, units, scales, aggregation rules and information that cannot legitimately be compared. |

**Classification recommendation:** retain these as explicit distinctions in the crosswalk. Do not normalize these names or fields until the source owners decide whether they are aliases, related concepts or genuinely separate entities.

## **9. Candidate typed structures**

The following are **PROPOSALS for later contract discussion**, not existing MARDS schemas. They are intended to expose the distinctions that current schemas do not yet represent adequately.

### **A. Concept identity and stewardship**

```plaintext
ConceptDefinition {
  stable_id
  preferred_label
  original_labels[]
  definition
  domain
  semantic_owner
  record_custodian
  approval_authority_ref
  version
  lifecycle_status
  source_refs[]
  supersedes_ref?
}
```

Purpose: separate identity, original terminology, stewardship, custody and approval authority.

### **B. Source-backed assertion**

```plaintext
SourceAssertion {
  assertion_id
  subject_ref
  predicate
  object_ref_or_value
  source_ref
  actor_ref
  observed_at?
  epistemic_status
  confidence?
  scope_ref?
  claim_boundary
}
```

Purpose: keep source, claim, actor, evidence and epistemic standing together without treating an assertion as a verified fact.

### **C. Representation definition**

```plaintext
RepresentationSpecification {
  representation_id
  represented_entity_ref
  representation_purpose
  representation_family
  dimensions[]
  value_domain
  units?
  coordinate_convention?
  transformation_method?
  uncertainty_model?
  source_refs[]
  version
}
```

Purpose: prevent two representations from being compared or combined solely because they have equal vector length.

### **D. Preference assertion and resolved profile**

```plaintext
PreferenceAssertion {
  assertion_id
  subject_ref
  source_actor_ref
  preference_form
  scope_ref
  value_or_direction
  epistemic_status
  authority_status
  valid_from?
  valid_to?
  evidence_refs[]
}

PreferenceProfile {
  profile_id
  subject_ref
  scope_ref
  context_ref?
  included_assertion_refs[]
  resolution_method
  version
  approval_ref?
}
```

Purpose: retain the distinction between an observed preference, inferred preference, explicitly expressed preference, approved preference and resolved profile. The labels here are informed by PDO-SPEC-001, which remains a proposed draft.

### **E. Decision frame and result**

```plaintext
DecisionFrame {
  decision_id
  question
  objective
  context_ref
  candidate_refs[]
  hard_constraints[]
  soft_preferences[]
  measurements[]
  uncertainty_refs[]
  method_ref
  authorization_requirement
}

DecisionResult {
  decision_ref
  feasibility_result
  evaluation_profile_ref?
  selected_candidate_ref?
  rationale_refs[]
  recommendation_status
  authorization_ref?
  execution_ref?
  verification_ref?
}
```

Purpose: keep feasibility, desirability, recommendation, authorization, execution and verification distinct. It also avoids treating a high score as permission to violate a mandatory constraint.

These structures would need a later crosswalk to the actual `canonical-identity`, `algorithm-contract`, `pod-task-contract` and decision schemas before any serialization or implementation is considered.

## **10. Unresolved semantic decisions**

These are the decisions that I would return to you rather than settle within this role.

| ID    | Decision required                                                                                                                                           | Why it remains unresolved                                                                                                                     |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| SD-01 | How should shared ontology governance relate to module-owned domain ontologies?                                                                             | PDO proposes shared ontology governance, while the registry index assigns domain ontologies to modules.                                       |
| SD-02 | Should `owner`, custodian and authority become separate typed relationships?                                                                                | Existing schema does not distinguish them; PDO does.                                                                                          |
| SD-03 | What are the exact boundaries between SDA, CS and SFL?                                                                                                      | The crosswalk connects them, but the precise semantic ownership and permitted transformation relations require further source reconciliation. |
| SD-04 | Are T-Code/V-Code and V\_\* separate registries or linked vocabularies?                                                                                     | Their current names and responsibilities are distinct; no common namespace is established.                                                    |
| SD-05 | How should M05, M09 and M20 evaluation/measurement systems interoperate?                                                                                    | Their dimensional systems and purpose differ.                                                                                                 |
| SD-06 | What is the canonical identity and status model for narrative roles, POD roles and application roles?                                                       | They are currently distinct taxonomies, and no crosswalk contract has been approved.                                                          |
| SD-07 | What are the exact identities and boundaries of `Scene`, `Scene Template`, `Scene Recipe`, `Scene Execution Capsule`, `Scene Graph` and `VideoEditProgram`? | There are multiple representations and lifecycle stages; "scene" is overloaded.                                                               |
| SD-08 | What is the shared concept of `Activation`, if one is needed?                                                                                               | The current modules use activation in several different senses.                                                                               |
| SD-09 | How are M22 refinement stages and M10 visual narrative states represented and versioned separately?                                                         | The same count and similar stage language could lead to accidental enum reuse.                                                                |
| SD-10 | How do A0–A4 authority levels map, if at all, to task-contract write permissions?                                                                           | The representations have different apparent purposes and no approved mapping.                                                                 |
| SD-11 | What is the final ownership and interface split for Data / Experiment Readiness?                                                                            | M22 is only the provisional lifecycle owner; M02/M04/M20 provide other responsibilities.                                                      |
| SD-12 | Which existing modules own complete Model Adaptation / Optimization lifecycle capabilities?                                                                 | M14/M20/M22 cover portions, but end-to-end lifecycle responsibilities remain a gap.                                                           |
| SD-13 | Which of the PDO-SPEC-001 concepts are approved vocabulary versus draft terminology?                                                                        | The document explicitly remains proposed and unratified.                                                                                      |

## **11. Missing-source and authority blockers**

### **BLOCKED — SOURCE REQUIRED**

The current brownfield archive contains two different root instruction files: `AGENTS.md` and `AGENT.md`. They materially disagree about permitted web research and AI-generated media.

For example:

**Plural&#x20;**`AGENTS.md`**:**

> “Local-first is a priority order, not a hard ban.”

It permits targeted external research for specified verification and research purposes and describes some AI-assisted editing proposals as acceptable.

**Singular&#x20;**`AGENT.md`**:**

> “Generic online search permanently banned.”

It also says:

> “CAE does NOT use AI-generated images or synthetic avatars AT ALL.”

It restricts AI to non-generative utility operations.

The two files also point to different required current PRD paths. The plural file refers to `docs/standards/04_PRODUCT_REQUIREMENTS.md`; the singular file refers to `docs/standards/04_CANONICAL_PRD_CURRENT.md`. Neither exact file was found in the uploaded archive.

In addition, the plural `AGENTS.md` refers to mandatory standards files that are not at their stated paths:

- `docs/standards/01_OPERATION_CAVALIER_ACTIVATION_MANUAL.md`
- `docs/standards/02_OAME_V2_ONTOLOGICAL_ACTIVATION_ENGINE.md`
- `docs/standards/03_SYSTEM_TOPOLOGY.md`
- `docs/standards/04_PRODUCT_REQUIREMENTS.md`
- `docs/PRD/CURRENT.md`
- `docs/PRD/CAE_PRODUCT_REQUIREMENTS_V2.md`

The referenced `docs/cae/modernized_methodologies/` directory was not found; `docs/methodology/modernized_methodologies/` exists as a different path.

The brownfield root `AGENTS.md` describes a 6-book / 67-slot active standards spine, while the supplied `docs/standards/INDEX.yaml` describes 7 acts and 49 chapters. I have not silently selected one as the standard.

**Needed artifact:** Owner-designated current brownfield standards package and a decision about which root instruction governs.\
**Blocks:** Complete semantic reconciliation against brownfield product policy, particularly the boundaries among M01, M07, M09, M11, M12, M14 and M15.\
**Acceptable equivalent:** An explicit current standards archive with exact paths and a human authority statement.\
**Can proceed without it:** Candidate classification from the approved M01–M22 catalogue, module manifests, current MARDS schemas and source snapshots.

### **Other important missing sources**

| Needed source                                        | Why it matters                                                                                                        | What it blocks                                                                     |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Full original proposal version history               | The original proposal path is absent from the newly uploaded ZIP; the MARDS repository preserves one source snapshot  | Complete cross-version reconciliation of concepts and historical module boundaries |
| All 16 Decision Science papers reviewed individually | The current PDO draft summarizes their conceptual vocabulary, but not every individual paper has been reconciled here | Full decision, representation and preference ontology crosswalk                    |
| Complete standards and methodology content review    | 837 standards and 41 modernized methodology files are indexed; not all have been reviewed in this classification      | Claims of complete brownfield standards alignment                                  |
| Approved Preference and Decision Ontology            | PDO-SPEC-001 v0.1.0 is a proposed normative draft                                                                     | Promotion of preference/decision vocabulary to authoritative contract terminology  |
| Detailed module source and contract crosswalk        | Current manifests point to the revised module proposal and have no reconciled dependency IDs                          | Final module-level ownership and executable I/O contracts                          |

## **12. Coverage and completion status**

| Area                                  | Coverage in this activation                                                                         |
| ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| M01–M22 module manifests              | All 22 fetched and read                                                                             |
| Current catalogue and owner decision  | Read                                                                                                |
| Registry index                        | Read                                                                                                |
| Current shared schemas                | Five central schemas read                                                                           |
| PDO-SPEC-001                          | Read selected sections and definitions; not independently approved                                  |
| Foundations Chapters 9, 12 and 13     | Read relevant material; not full cross-chapter audit                                                |
| All 16 Decision Science papers        | Indexed and represented in the PDO draft; not individually reconciled in full                       |
| 837 standards files                   | Inventory/source references only; not full content audit                                            |
| 41 modernized methodology files       | Inventory/source references only; not full content audit                                            |
| Conscious Cuts integration repository | Tracking/design files and role records inspected; not a new implementation audit in this activation |

**Overall status: PARTIAL / CANDIDATE.**

The candidate classification covers every module at the responsibility-summary level. It does not yet satisfy the full Module Intelligence and Implementation Dossier requirement for each module, and it does not establish an approved dependency DAG or final schema ontology.

## **13. Progress tracking snapshot**

At the time of this inspection:

| Repository                                                                                                             | Branch | Latest observed commit | What it currently contains                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------- | ------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [MARDS](https://github.com/Remjohn/MARDS?utm_source=chatgpt.com)                                                       | `main` | `3f1ee68`              | Owner-approved 22-module baseline, module manifests, initial schemas, registry map, planning checkpoints and preserved sources |
| [MARDS-Conscious-Cuts-integration](https://github.com/Remjohn/MARDS-Conscious-Cuts-integration?utm_source=chatgpt.com) | `main` | `a0e11ed`              | First commit containing the design pack, role skills, prompts, manifest and Mapper/Ledger Steward reports                      |

The integration repository has only its initial commit at the moment of this snapshot. Its Mapper CSV still contains the historical `revised_six_layer_working_catalogue_not_ratified` wording. That historical report must not override the newer owner decision in the core MARDS repository.

I can re-check these repositories when you return with more work or ask for an updated status. I cannot continuously monitor them or detect commits between conversations.

## **14. Human review packet**

The most consequential decisions to return to you are:

1. Whether to adopt a shared ontology-governance layer while retaining domain-owned taxonomies and registries.
2. How to represent semantic ownership, record custody and approval authority separately.
3. How to preserve the distinctions between SDA, CS, SFL, T/V and V\_\* while specifying their interfaces.
4. Whether the M05, M09 and M20 measurement/evaluation systems need separate typed profiles and an explicit compatibility map.
5. How to resolve the overloaded concepts of Role, Scene, Activation and Status.
6. Whether M22 remains the provisional Data / Experiment Readiness lifecycle owner and how M14/M20/M22 divide Model Adaptation / Optimization.
7. Which brownfield root instruction file and missing standards package govern product-policy interpretation.

**Classifier / Structurer conclusion:** The current 22-module baseline has a coherent domain structure: authoring defines the creative and semantic knowledge, compilation assembles it, runtime instantiates it, intelligence evaluates decisions, execution realizes the program, and verification governs its evidence and evolution. The greatest semantic risks are not missing module names; they are overlapping vocabularies, overloaded concepts, and the lack of typed boundaries between related but distinct domains. Those boundaries should be reconciled before contract promotion or implementation planning.

**Recommended next handoff:** Return this candidate crosswalk to you for semantic decisions. Once you approve or reject the specific ownership and terminology proposals, the Planner can use the approved crosswalk to build the evidence-backed dependency DAG and module dossier sequence.

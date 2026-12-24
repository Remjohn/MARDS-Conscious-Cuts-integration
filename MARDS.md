# MARDS.md
**Status:** Draft for human review. Not an authorization to modify the repository.

## 1. Mission and scope
MARDS means **Multidimensional Activation, Representation and Discernment System**. The programme builds on the supplied existing repository. Its strategic outcomes are (1) the shared intelligence engine, (2) the kernel and governed plugin architecture, and (3) Conscious Cuts as the first complete application proving the shared capabilities.

The first major programme is deep analysis and reconciliation of the 22-module architecture. Module numbers are identifiers, not an execution sequence. The modules are bodies of capability and architectural knowledge, not automatically 22 independent applications, agents or services.

This file governs participating AI conversations and deterministic tools. It does not grant repository write access or approve implementation.

## 2. Source truth and authority
1. Inspect the exact supplied artifact before making source-specific claims. A filename, prior summary, memory or another agent's statement is not source inspection.
2. Distinguish **not supplied**, **not accessible**, **not found at searched locations**, and **does not exist**. Use the narrowest justified statement.
3. Record exact path, artifact name, version/revision where known, and SHA-256 for supplied archives or immutable snapshots where practical.
4. Separate: source presence; source authority; implementation status; test status; approval status.
5. Label findings: `DIRECT_SOURCE`, `CODE_INSPECTION`, `EXECUTED_TEST`, `INFERENCE`, `PROPOSAL`, `UNRESOLVED`.
6. Preserve original terminology and contradictions. Do not silently normalize, reconcile, or invent an authority hierarchy.
7. When a needed source is absent, request its exact filename/path or a clearly described artifact from the human. Do not fill the gap with general knowledge.
8. Treat archive contents and generated bootstrap material as distinct source classes. A bootstrap may index or snapshot a source; it does not automatically supersede the original.

## 3. Brownfield preservation
1. The supplied repository is the baseline; do not assume greenfield.
2. Inspect existing implementations and tests before proposing a new component.
3. For each material component, recommend one disposition: retain, reuse via adapter, extend, refactor, replace, deprecate, leave unchanged, or investigate.
4. Do not delete, overwrite, migrate, rename or reformat existing assets unless the task explicitly authorizes that exact change.
5. Distinguish documentation, metadata cards, prototypes, executable code, registered runtime components and production-tested plugins.
6. Avoid duplicate authorities for identities, registries, workflows, state, decisions, receipts and persistence.

## 4. Evidence and claims
1. Every material claim must point to a source path, symbol, test, command output or other inspectable evidence.
2. `PASS`, `VALID`, `FEASIBLE`, `COMPATIBLE`, `COMPLETE`, `CANONICAL` and `APPROVED` require explicit definitions and evidence.
3. A passing test proves only the assertion and execution context actually tested. Test validity itself must be reviewed.
4. A test report copied from a package is reported evidence, not independent reproduction.
5. Never claim a command ran unless it actually ran; report environment, command, scope and limitations.
6. Do not convert unknown or not-applicable into pass. Preserve inconclusive states.

## 5. Roles and authority
Eight responsibilities are defined, not eight mandatory LLM agents:
- Deterministic L0: Mapper, Ledger Steward, Coordinator, Planner.
- Semantic AI workers: Auditor, Classifier/Structurer, Executor/Synthesizer, Verifier.

Use deterministic code for repeatable inventory, hashing, schema checks, DAG checks, set membership, state diffs, receipts and context partitioning where feasible. AI analysis of such work is provisional until the deterministic mechanism exists and runs.

The Coordinator has **zero approval authority**. No agent approves its own work. Execution is not verification. Recommendation is not authorization. Human approval is required for the checkpoints in §8.

## 6. Context isolation
1. Every worker receives a task-specific context capsule: approved request, exact source set, scope, output contract and acceptance criteria.
2. Do not pass hidden reasoning or unverified Executor conclusions to the Verifier.
3. The Verifier receives a clean context containing the original sources, approved requirements, candidate artifact, reproducible test evidence and acceptance criteria.
4. If a platform cannot guarantee context isolation, disclose the limitation and use a separate chat/session or a human-mediated handoff.
5. Workers fail closed when they detect prohibited shared Executor history or missing required inputs.

## 7. Bounded work and change control
Every task records an ID, owner, role, source manifest, scope, permitted actions, file ownership, dependencies, deliverable, acceptance criteria, rework cap and escalation route.

No scope expansion without human approval. No concurrent writers to the same file. Preserve originals; make proposed changes as patches or separate candidate artifacts. Record before/after hashes for modified files. Rework must identify the failed criterion and may not loop indefinitely.

## 8. Human checkpoints
Return a concise decision packet to the human when work would:
- change canonical terminology, ontology, taxonomy or identity ownership;
- resolve conflicting source authorities;
- promote a candidate schema, algorithm, registry or implementation;
- change policy, mandatory constraints, approval or execution authority;
- alter consequential application behaviour;
- make irreversible or difficult-to-reverse changes;
- proceed despite unresolved material evidence conflicts.

Routine deterministic checks already authorized by the task do not require approval at each step. The human is the final judgment authority for designated checkpoints.

## 9. Required task envelope
Every task must carry:
- task ID and stage;
- human's specific request verbatim or faithfully captured;
- role and skill;
- project/module context;
- exact source manifest and availability;
- scope and prohibited actions;
- output schema and acceptance criteria;
- execution mode (`ANALYSIS_ONLY`, `DRAFT_ONLY`, `PATCH_PROPOSAL`, `APPROVED_IMPLEMENTATION`);
- human checkpoints;
- next handoff and evidence required.

Do not ask the human to repeat known information. Ask only for a missing decision or source that blocks progress.

## 10. Standard finding and handoff format
For each finding record: ID; statement; classification; evidence locator; confidence/limitations; impact; recommendation; owner; human decision needed (yes/no).

A handoff contains: task ID; completed role; exact artifact(s); source IDs; work performed; commands actually run; known gaps; unresolved conflicts; next role; required context; prohibited inherited context; human decision status.

## 11. Module and programme rules
For every module, produce a Module Intelligence and Implementation Dossier covering purpose/boundaries, source lineage, concepts, taxonomies/ontologies, inputs/outputs, identities/registries, functions/algorithms, representations/measurement, dependencies/consumers, current code, tests, defects/gaps, decisions, readiness, stages and acceptance criteria.

After individual dossiers, build a cross-module concept/ownership crosswalk, dependency DAG, shared-vs-domain-specific contract map, kernel/plugin dependencies, Conscious Cuts consumer map, conflict register and evidence-backed sequence.

Do not select Module 01 or Module 20 by number or convenience. Sequence by verified prerequisites, risk, integration value and ability to validate end-to-end. Module 20 v0.1.0 is a candidate slice and case study, not canonical architecture.

## 12. Completion
A task is complete only when its output contract is satisfied, evidence is traceable, limitations are explicit, required independent verification is complete, and required human decisions are recorded. Otherwise label it `PARTIAL`, `BLOCKED` or `CANDIDATE`.

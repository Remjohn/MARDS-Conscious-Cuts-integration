# MARDS — Human-in-the-Loop Multi-Agent Engineering Workflow
**Draft v0.1 — operating-model design only; no project implementation authorized.**

## 1. Operating architecture
Use a layered system:
1. **Human Input and Judgment:** supplies task intent, source material, context, priorities and approvals.
2. **MARDS.md:** global invariants, evidence rules, authority boundaries and isolation.
3. **Role skills:** detailed procedures and output contracts.
4. **Task/Taste Capsule:** per-task context, approved constraints, domain preferences and task-specific criteria. It is passive data, not an authority source.
5. **Activation prompt:** asks a particular model to load the contract and skill and perform one bounded role.
6. **Deterministic L0 services:** inventory, hashes, DAG validation, event receipts, state diffs, context partitioning and set-membership.
7. **Semantic workers:** Auditor, Classifier, Executor and Verifier.
8. **Independent verification and human promotion:** evidence-backed result is returned for judgment; only then may a candidate be promoted.

The four L0 roles are responsibilities, not necessarily four agents or always-on processes. The four semantic workers are reusable roles, not eight autonomous committee members.

## 2. Recommended task lifecycle
`INTAKE → MAP → AUDIT → CLASSIFY (when needed) → PLAN → HUMAN CHECKPOINT → EXECUTE (if authorized) → VERIFY IN CLEAN CONTEXT → HUMAN ACCEPT/PROMOTE → LEDGER CLOSE`

Not every task needs every role. Mapper is the source backbone; Ledger Steward is used when event/state continuity is affected. Coordinator and Planner are activated when dependencies, parallel work or context partitioning demand them. Auditor is preflight for consequential transformations. Classifier is used for semantic modeling. Executor only runs after scope and acceptance are approved. Verifier is independent for material changes.

## 3. Human checkpoints
Human review occurs after:
- source and authority map when sources conflict;
- audit when assumptions or missing evidence could change the result;
- semantic crosswalk when canonical ownership/meaning is proposed;
- plan before implementation;
- any policy/constraint/authority change;
- verification before candidate promotion;
- application behaviour change with consequential impact.

No checkpoint is needed for routine, pre-authorized deterministic operations such as hashing, archive listing or schema parsing. Human approval is not delegated to Coordinator.

## 4. Routing across ChatGPT, Claude, Gemini and Mistral
Use capability- and context-based routing, not brand authority:
- **Deterministic Python/scripts:** archive integrity, hashes, inventory, schema meta-validation, test execution, DAG checks and diffs.
- **Primary analyst:** one model receives the exact source bundle and a single POD role.
- **Independent reviewer:** a different model/session receives original sources, criteria and candidate only; it does not receive the Executor's explanation as trusted evidence.
- **Human:** resolves semantic/authority conflicts and accepts promotion.

Suggested rotation, not fixed ranking: ChatGPT can coordinate the working conversation and integrate handoffs; Claude or Gemini can perform an independent audit/review; Mistral can provide a bounded second-pass critique or classification. Rotate assignments on high-impact tasks. Do not infer that a particular model is more reliable because of brand or agreement. Mistral 5 Nano may be used for small bounded classification/checklist work only where context capacity and output quality are adequate; do not route high-stakes semantic adjudication to a small model without independent review.

## 5. Context isolation and handoff
Every chat receives:
- MARDS.md;
- exactly one role skill;
- task capsule;
- source manifest and exact attachments;
- prior approved decisions needed for this task;
- acceptance criteria.

For Verifier, start a new conversation/session. Supply original source, requirements, candidate artifact, tests and execution evidence. Do not supply Executor chain-of-thought or ask it to trust the Executor's claims. If platform history cannot be isolated, say so and use a separate chat.

## 6. Rework controls
Default material-task cap: one initial execution plus two bounded correction cycles. Each cycle must name failed criterion, changed files and new evidence. If still failing, stop and escalate. Coordinator tracks this but cannot waive a failed criterion.

## 7. 22-module programme
**Pass A — repository/source baseline:** map repo, AGENTS files, standards router, 22-module proposal, Decision Science, Foundations, runtime, registries, tests and application prototype.
**Pass B — module dossiers:** analyse each module consistently; no implementation sequence yet.
**Pass C — cross-module reconciliation:** concept/term crosswalk, taxonomy/ontology ownership, registry/identity ownership, algorithm/function ownership, representation/measurement compatibility, contract collisions, shared/domain-specific boundaries.
**Pass D — dependency graph:** hard prerequisite vs soft dependency vs consumer relationship; evidence each edge; detect cycles; identify unknowns.
**Pass E — implementation readiness:** rank by prerequisites, risk reduction, shared leverage, integration feasibility and ability to verify a vertical slice. Number is not a priority score.
**Pass F — human-approved roadmap:** staged plan for intelligence engine foundations, kernel/plugin convergence, then Conscious Cuts vertical slice and later reuse.

Each Module Intelligence and Implementation Dossier includes: identity/version; purpose/boundaries; authoritative sources and lineage; concept inventory; taxonomy/ontology; I/O contracts; identity/registry ownership; functions/algorithms; representations/measurement; dependencies/consumers; existing implementation; tests/evidence; collisions/defects/gaps; decisions; readiness; stages; acceptance; human checkpoints.

## 8. Module 20 sequencing and disposition
Module 20 was a candidate first slice, not evidence that it is the correct first dependency. The supplied package describes itself as a partial executable slice and explicitly defers calibration, ranking/selection, optimization, dependency-aware scheduling, adaptation, receipts, persistence, workflow orchestration and model routing. Its own README says it does not replace M0116/M0127. The correct action is not automatic rewrite: conduct the PDO-to-contract crosswalk, inspect feasibility edge cases, map ownership with existing repository authorities, then disposition each component as retain/repair/redesign/adapter/replace/deprecate/investigate. Sequence its implementation only after dependency analysis and human approval.

## 9. Existing repository → engine → kernel/plugins → Conscious Cuts
- The repository is the evidence baseline.
- The 22 modules define capability knowledge and ownership to be reconciled.
- The intelligence engine supplies shared registries, representations, algorithms, measurement, activation and discernment.
- The kernel hosts governed capabilities and application workflows.
- Plugins implement bounded capabilities behind contracts; a card/manifest is not proof of executable production registration.
- Conscious Cuts consumes shared intelligence while retaining its own domain ontology, criteria and workflow.
Preserve existing UI/prototypes unless a specific requirement justifies change.

## 10. Verification contract
Verify five dimensions:
1. Artifact against requirements.
2. Evidence against primary sources.
3. Test validity (including tests that would fail if the target rule were removed).
4. Integration with existing authorities and runtime.
5. Residual defects across the full changed artifact.

Each criterion is `PASS`, `FAIL` or `INCONCLUSIVE`; never use one aggregate PASS to hide an inconclusive critical criterion. Report exact commands, environment, test IDs, outputs, limitations and untested surfaces. Human acceptance is distinct from verifier recommendation.

## 11. Open decisions for human approval
- Ratification status and precedence of the 22-module revised catalogue.
- Ratification status of PDO-SPEC-001 and its relationship to existing standards.
- Whether the proposed eight-role split is accepted as the operating model.
- Initial rework cap and approval checkpoints.
- Whether ChatGPT is the primary integration workspace or whether routing should be fully model-neutral.
- First module analysis batch (recommendation: map all 22 at a shallow inventory level, then deep-dive in dependency-informed batches rather than selecting Module 01 or 20 by number).
- Whether existing repository AGENTS.md is to be preserved as-is and MARDS rules added as a non-conflicting overlay, after a full reconciliation.

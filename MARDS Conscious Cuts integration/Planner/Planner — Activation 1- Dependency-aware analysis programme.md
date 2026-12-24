# Planner — Activation 1: Dependency-aware analysis programme

Step: s7, Build the complete 22-module dependency graph
Saved: 24 Dec 2026, 09:06

Planner — Activation 1: Dependency-aware analysis programme
CANDIDATE
Scope confirmed
ANALYSIS_ONLY

Task ID: PLAN-01
Stage: PLAN
Role: Planner
Skill: Planner / draft 0.2
Task scope: WS-A–WS-G, using existing repository workstream evidence.

Your clarification establishes that this activation is to plan the analysis programme, not wait for all 22 module dossiers and not invent a module-level dependency graph.

The resulting plan remains a recommendation. It does not authorize implementation, file changes or contract promotion.
1. Evidence baseline
The principal source is:

governance/agent_pod/workstreams.json

Current inspected file SHA: 39661654c07edd6d48fb2212476f84777cb05c1f

Supporting sources:
- planning/DEPENDENCY_RULES.md
- planning/STATUS.md
- planning/CAPABILITY_OWNERSHIP_AUDIT.md
- planning/module-catalogue.json
- Mapper reconciliation report
The governing source establishes a maximum of four parallel workstreams.

Evidence distinctions
Classification	How it is used
DIRECT_SOURCE	Explicit dependency or requirement in repository documents
CODE_INSPECTION	Repository structure and machine-readable manifest inspection
INFERENCE	Operational consequence derived from source-supported relationships
PROPOSAL	Recommended schedule, milestone or resource allocation
UNRESOLVED	Missing evidence or conflicting source statements
The M01–M22 catalogue is owner-approved as a working baseline. Its module-level dependencies and specifications remain separate pending work.
2. Dependency DAG
No cycles detected
The following graph represents the declared workstream dependencies, not module dependencies.
#chatgpt-mermaid-_r_25l_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:18px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_25l_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_25l_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_25l_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_25l_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_25l_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_25l_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_25l_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_25l_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_25l_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_25l_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_25l_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:18px;}#chatgpt-mermaid-_r_25l_ p{margin:0;}#chatgpt-mermaid-_r_25l_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_25l_ .label text,#chatgpt-mermaid-_r_25l_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .node rect,#chatgpt-mermaid-_r_25l_ .node circle,#chatgpt-mermaid-_r_25l_ .node ellipse,#chatgpt-mermaid-_r_25l_ .node polygon,#chatgpt-mermaid-_r_25l_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .rough-node .label text,#chatgpt-mermaid-_r_25l_ .node .label text,#chatgpt-mermaid-_r_25l_ .image-shape .label,#chatgpt-mermaid-_r_25l_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_25l_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .rough-node .label,#chatgpt-mermaid-_r_25l_ .node .label,#chatgpt-mermaid-_r_25l_ .image-shape .label,#chatgpt-mermaid-_r_25l_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_25l_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_25l_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_25l_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_25l_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_25l_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_25l_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_25l_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_25l_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_25l_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_25l_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_25l_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_25l_ .icon-shape,#chatgpt-mermaid-_r_25l_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_25l_ .icon-shape p,#chatgpt-mermaid-_r_25l_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_25l_ .icon-shape .label rect,#chatgpt-mermaid-_r_25l_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_25l_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_25l_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_25l_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_25l_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_25l_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_25l_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_25l_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_25l_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_25l_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_25l_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_25l_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_25l_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_25l_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_25l_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_25l_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_25l_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_25l_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_25l_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_25l_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .node rect,#chatgpt-mermaid-_r_25l_ .node circle,#chatgpt-mermaid-_r_25l_ .node ellipse,#chatgpt-mermaid-_r_25l_ .node polygon,#chatgpt-mermaid-_r_25l_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_25l_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_25l_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_25l_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_25l_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_25l_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}WS-ASource authorityWS-GPOD and skills auditWS-B22-module reconciliationWS-CKernel and plugin hostWS-DIdentity and registriesWS-ERepresentation and decisionWS-FConscious Cuts vertical slice





Declared relationships
Prerequisite	Dependent workstream	Classification
WS-A	WS-B	DIRECT_SOURCE
WS-A	WS-C	DIRECT_SOURCE
WS-A	WS-D	DIRECT_SOURCE
WS-A	WS-E	DIRECT_SOURCE
WS-B	WS-D	DIRECT_SOURCE
WS-B	WS-E	DIRECT_SOURCE
WS-C	WS-F	DIRECT_SOURCE
WS-D	WS-F	DIRECT_SOURCE
WS-E	WS-F	DIRECT_SOURCE
WS-G has no declared prerequisites or downstream dependants.

There are nine explicitly declared edges. The parallelism rules additionally identify the conditions under which work can proceed after initial source-path availability and an approved WS-B crosswalk.

Soft dependencies: None are explicitly recorded as such. The parallel_group labels are not sufficient evidence of soft dependencies.
3. Proposed execution sequence
PROPOSED — four-stage schedule
The order below follows the repository's declared dependencies. It does not infer execution order from module identifiers.
Stage 1 — Establish foundations
Parallel

WS-A

Source authority and traceability


WS-G

POD and skills audit



Both have zero declared prerequisites.

Stage 2 — Establish architecture
Parallel

WS-B

22-module reconciliation


WS-C

Kernel and plugin host



Both require WS-A. WS-G may continue in parallel.

Stage 3 — Define shared contracts
Parallel

WS-D

Identity and registry contracts


WS-E

Representation, measurement and decision contracts



Require WS-A and the first approved WS-B crosswalk identifying ownership and consumers. WS-C may still be running.

Stage 4 — Integrate the application
Gated

WS-F — Conscious Cuts vertical slice

One bounded, end-to-end video-editing workflow with verified output and lineage evidence.

Requires WS-C, WS-D and WS-E, including the relevant approved kernel and foundational contract gates.


The schedule uses at most four concurrent workstreams.
Important milestone distinction
WS-B has two useful planning milestones:

WS-B.1 — Initial approved crosswalk

Enough source-backed module ownership and consumer information exists to permit WS-D and WS-E to start.

WS-B.2 — Completed reconciliation

Original/intermediate/revised crosswalk, module responsibilities, dependency analysis and the required capability-ownership audit are recorded.

The second milestone is important because the repository requires the capability-ownership audit before final ownership and implementation-wave approval.

This distinction is a proposed operational interpretation of the existing dependencies, not a new approved repository rule.
4. Workstream execution cards
The following cards preserve the repository's existing role assignments and file ownership.

Human or individual accountable owners have not been supplied, so they remain UNASSIGNED.
Workstream	Lead roles	Owned paths
WS-A	Mapper, Auditor, Ledger Steward	governance/source_authority/**, planning/source_to_module/**
WS-B	Classifier, Planner, Auditor	modules/**, planning/architecture/**, planning/dependency_graph/**
WS-C	Planner, Executor, Verifier	platform/kernel/**, contracts/plugin/**, schemas/plugin/**, docs/architecture/kernel/**
WS-D	Mapper, Classifier, Executor, Verifier	registries/**, contracts/identity/**, schemas/identity/**
WS-E	Auditor, Classifier, Executor, Verifier	platform/representation/**, platform/measurement/**, platform/decision/**, contracts/decision/**, schemas/decision/**
WS-F	Planner, Executor, Verifier	apps/conscious-cuts/**, workflows/conscious-cuts/**, plugins/applications/conscious-cuts/**
WS-G	Mapper, Auditor, Planner, Verifier	governance/agent_pod/**, governance/skills/**
These are proposed work assignments inherited from the source manifest, not seven mandatory autonomous agents.
Acceptance gates
Workstream	Required outcome
WS-A	Exact source paths, versions and authority; source-to-module matrix; gaps and contradictions register
WS-B	Historical crosswalk, reconciled module responsibilities, dependency DAG, capability-ownership audit
WS-C	Kernel topology, plugin lifecycle and capability contract, compatibility assessment
WS-D	Identity rules, registry manifest schema, legacy identity crosswalk plan
WS-E	Multidimensional representation, measurement profiles, decision operation contracts
WS-F	Real media input, typed deterministic transformation, verified output and lineage receipt
WS-G	Skills inventory, skill dispositions, updated skill contracts
The repository's own acceptance criteria apply. In particular:
- WS-D must preserve identity, provenance, ownership and lifecycle.
- WS-E must preserve non-numeric representations and distinguish feasibility from preference optimization.
- WS-F needs end-to-end evidence, not merely a prototype or isolated unit test.
- WS-G must treat skills as capabilities, not autonomous agents.
Execution restriction: WS-B through WS-F may eventually require documentation, schema or code changes. Those changes are not authorized by this activation. Any such work requires an appropriately approved execution mode and explicit permission.
5. Critical path and graph verification
I performed a structural DAG check over the seven workstreams and their nine declared dependency edges.
Dependency-critical chains
Path 1
WS-A → WS-B → WS-D → WS-F

Path 2
WS-A → WS-B → WS-E → WS-F

Shorter path
WS-A → WS-C → WS-F

Longest dependency depth

3 edges

Detected cycles
None

Independent branch

WS-G


The local deterministic check used a topological sort and predecessor-depth calculation.

Limitations: The calculation used the exact edges transcribed from the inspected JSON file. It was not a run of a committed MARDS DAG-validation tool or a repository CI test. It verifies the declared graph structure, not the truth or completeness of the dependencies.
Critical-path interpretation
The two longest chains are equally long in dependency depth.

I cannot determine which is the actual time-based critical path because there are no sourced duration estimates.

WS-B is particularly consequential because both WS-D and WS-E require its crosswalk.

WS-C is a separate prerequisite to WS-F.

WS-G is independent under the declared graph. Its completion is required for completion of the entire seven-workstream programme, but it does not formally block WS-F.
6. Context capsules and handoffs
Each workstream must receive only the source material needed for its assignment.

The request is approved for planning; execution authorization remains NOT GRANTED.
Capsule	Minimum source set	Required handoff
WS-A	MARDS contract, repository instructions, standards, methodology, source inventory and original source snapshots	Authority inventory, source-to-module matrix, gap register
WS-B	Approved catalogue, owner decision, all 22 module manifests and READMEs, historical proposal, Mapper crosswalk, WS-A outputs	Reconciled module architecture, ownership and dependency evidence
WS-C	WS-A source authority packet, kernel specifications, existing plugin contracts, schemas, brownfield kernel implementation	Kernel topology and plugin-host candidate specification
WS-D	WS-A outputs, WS-B initial approved crosswalk, identity schemas, registry contracts and legacy identity evidence	Identity and registry contract candidates
WS-E	WS-A outputs, WS-B crosswalk, all 16 Decision Science chapters, decision ontology draft, representation and measurement sources	Representation, measurement and decision contract candidates
WS-F	Approved WS-C, WS-D and WS-E outputs, existing Conscious Cuts assets, integration and test evidence	Bounded end-to-end workflow and independent verification evidence
WS-G	Repository instructions, POD definitions, current role skills, workstream manifest and workflow references	Skills inventory, dispositions and governance recommendations
Context isolation rules
Every capsule must contain:
- The approved scope and exact task request.
- Its source manifest and source approval status.
- Its own permitted scope and output contract.
- Acceptance criteria and dependencies.
- NOT YET APPROVED for unapproved architecture or semantic decisions.
The Verifier must receive original sources, approved requirements, the candidate artifact, reproducible test evidence and acceptance criteria.

It must not inherit Executor reasoning or unverified conclusions.
7. Deterministic work allocation
The repository rules place repeatable structural work with deterministic tools rather than relying on AI interpretation.
Workstream	Deterministic operations	Semantic work
WS-A	Source inventory, hashes, path checks, manifest consistency	Authority conflicts and source interpretation
WS-B	Module ID validation, manifest comparisons, dependency graph checks	Responsibility boundaries and historical reconciliation
WS-C	Schema validation, contract consistency, compatibility checks	Kernel and plugin boundary decisions
WS-D	Identity uniqueness, schema validation, lifecycle consistency	Ownership and identity authority
WS-E	Type, enum, unit and scale checks	Representation and decision semantics
WS-F	Build, test, artifact integrity and lineage checks	Workflow acceptance and consequential behavior
WS-G	Skill inventory, version and reference consistency	Role boundaries and procedural adequacy
The following operations should be zero-token wherever practical:
1. SHA-256 calculation and source inventory.
2. JSON and schema validation.
3. Module and identity set comparisons.
4. DAG construction, topological sorting and cycle detection.
5. Dependency and file ownership diffs.
6. Test execution and machine-readable receipts.
AI classifications remain provisional until the relevant deterministic validation exists and runs.
8. Resource and budget assumptions
All relative estimates below are PROPOSAL / ASSUMPTION, not measured costs.
Workstream	Relative effort	Main cost driver
WS-A	High	Multiple authorities and historical sources
WS-B	Very high	22 modules, reconciliation and ownership
WS-C	High	Existing architecture and compatibility
WS-D	Medium	Identity and registry contracts
WS-E	High	Multidimensional semantics and decision science
WS-F	Very high	End-to-end integration and verification
WS-G	Medium	Skills and governance reconciliation
No financial, token or calendar budget is supplied by the repository or by you.

The four-workstream concurrency ceiling should be retained, but all four slots should not automatically be filled. Parallel work is useful only when inputs and file ownership are sufficiently independent.

Rework cap: One initial attempt plus two correction cycles, as specified by the Planner skill. Each correction must identify the failed acceptance criterion.
Escalation and contingency
Situation	Proposed response
Required source unavailable	Mark BLOCKED; return exact source request to Mapper
Dependency evidence missing	Mark UNRESOLVED; do not invent an edge
Cycle detected	Suspend the affected scheduling branch and investigate the source edges
File ownership overlap	Separate branches/worktrees or serialize the affected work
Contract approval delayed	Keep dependent promotion and WS-F gates blocked
Rework limit exhausted	Return to human for a scope or acceptance decision
The Integration Coordinator remains responsible for cross-workstream merging and dependency updates. The individual accountable coordinator is currently UNASSIGNED.
9. Risks and unresolved relationships
There are five particularly important observations.
R01 — WS-B versus WS-C sequencing
Human decision required
Your project context states:
The first major programme is deep analysis of all 22 modules, followed by dependency-led intelligence-engine, kernel/plugin and Conscious Cuts work.

But planning/DEPENDENCY_RULES.md states:
WS-B and WS-C can start after source paths and working requirements are available; both can proceed in parallel with disjoint ownership.

The repository therefore permits WS-C to start alongside WS-B, whereas the project-context wording suggests deep analysis should precede kernel/plugin work.

The main schedule follows the repository DAG, but this discrepancy must not be silently resolved.
R02 — Shared intelligence engine
There is no separately named shared intelligence-engine workstream in WS-A–WS-G.

Its architecture appears across the module reconciliation, kernel/plugin, representation and decision-contract workstreams.

Whether those workstreams completely cover the shared intelligence engine remains UNRESOLVED.

No eighth workstream is proposed.
R03 — Capability ownership gate
The repository specifically requires two investigations:
- Data / Experiment Readiness: M22, M02, M04 and M20.
- Model Adaptation / Optimization: M14, M20 and M22.
These are audit targets, not new modules or finalized ownership assignments.

The capability-ownership audit must be completed before final module ownership and implementation-wave approval.

Source: Capability-Ownership Audit.
R04 — Mapper report status inconsistency
The inspected Mapper report still contains the historical statement:

catalogue_status: revised_six_layer_working_catalogue_not_ratified

in its catalogue discussion.

That conflicts with the current planning/module-catalogue.json and OWNER-DECISION-0001, which record the M01–M22 working baseline as owner-approved.

The Mapper report also describes its overall status as PARTIAL near the beginning and COMPLETE in its concluding section.

These are source-text inconsistencies for WS-A to record and qualify. They do not overturn the explicit owner decision.
R05 — Integration authority
The repository requires:
- One Integration Coordinator.
- Independent verification.
- Human authorization before consequential promotion.
- End-to-end integration evidence.
The workstreams cannot collectively approve their own outputs.

No downstream workstream should promote draft contracts or registry entries merely because its predecessor has finished.
10. Blocked and ready nodes
Readiness here means dependency readiness, not implementation readiness.
Workstream	Dependency position	Current planning disposition
WS-A	No prerequisites	Ready to start
WS-G	No prerequisites	Ready to start
WS-B	Requires WS-A	Waiting for WS-A gate
WS-C	Requires WS-A	Waiting for WS-A gate
WS-D	Requires WS-A and WS-B	Blocked by upstream gates
WS-E	Requires WS-A and WS-B	Blocked by upstream gates
WS-F	Requires WS-C, WS-D and WS-E	Blocked by contract gates
WS-G does not block WS-F in the current graph.

All downstream readiness statuses are proposed planning assessments, not evidence that the actual work has started.
11. Human decision packet
The following decisions remain yours.
ID	Decision	Status
H01	Permit WS-C to proceed alongside WS-B, or require WS-B first?	Required
H02	Confirm that WS-G remains independent of WS-F.	Pending
H03	Confirm coverage of the shared intelligence engine across WS-B, WS-C and WS-E.	Pending
H04	Approve the WS-B initial-crosswalk milestone for WS-D/E entry.	Pending
H05	Assign accountable workstream owners and Integration Coordinator.	Pending
H06	Approve eventual canonical identity, registry and contract decisions.	Future checkpoint
H07	Approve implementation-wave sequence and consequential application behaviour.	Future checkpoint
No decision is implied by this plan.
12. Planner handoff
PLAN-01 handoff
Completed role

Planner / draft 0.2

Scope

WS-A–WS-G

Dependency verification

Structural check performed

Repository modifications

None

Implementation authorization

Not granted

Next handoff: You for approval of the proposed plan, then Integration Coordinator.

Required evidence for handoff: Approved workstream ordering, task ownership, accepted dependency gates and any revised constraints.

Prohibited inherited context: Unverified Executor conclusions, hidden reasoning and assumptions treated as approved architecture.

CANDIDATE — awaiting human decisions
One immediate question: Should WS-C (Kernel and Plugin Host Specification) begin alongside WS-B (22-module reconciliation), as the existing repository DAG permits, or must WS-C wait until WS-B completes, in accordance with the sequential programme context?

That decision determines which execution schedule should be presented for final approval.

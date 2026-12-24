# Mapper — Activation 1: Conscious Cuts source and authority map

Step: s42, Map Conscious Cuts requirements to MARDS capabilities
Saved: 24 Dec 2026, 06:24

# **Mapper — Activation 1: Conscious Cuts source and authority map**

CANDIDATE — partial mapping

**Task ID:** `MAP-CC-01`\
**Role / skill:** Mapper / draft 0.2\
**Execution mode:** `ANALYSIS_ONLY`\
**Sources:** Brownfield archive and current `Remjohn/MARDS` repository\
**Human decisions required:** Yes

The source selection is confirmed. I inspected the brownfield archive as the source for existing Conscious Cuts assets and the current MARDS repository as the source for the new module baseline and planned architecture.

The mapping is still a **candidate**, not an approved architecture or implementation plan. The main reasons are unresolved legacy source-authority conflicts and the absence of the native ConsciousCuts application source.

No original repository files were changed. I extracted the archive to a temporary directory for inspection and built the Studio TypeScript package there to run its tests.

## **1. Main findings**

There are four distinct things in the supplied material. They should not be treated as one integrated application:

1. **ConsciousCuts v7 HTML prototype:** a substantial interactive browser editor prototype. It has a timeline, inspector, captions, media panels, editing controls, local preview, simulated audio, proposal-based editing assistance and JSON export.
2. **Existing CAE media pipeline:** real Python source-media, VideoEditProgram, rendering, evaluation and release components. These are reusable brownfield implementation candidates.
3. **ConsciousCuts MCP adapter:** a Python adapter that translates a CAE VideoEditProgram into commands for a separate native ConsciousCuts runtime, then checks the native timeline and records a receipt.
4. **Conscious Activations Studio:** a separate supervisory surface that projects a canonical VideoEditProgram into a read-only timeline and compiles typed operator changes. Its current status explicitly says it has no live Pipeline command transport.

The current MARDS repository preserves the v7 HTML prototype but does **not** contain an integrated Conscious Cuts frontend, API or workflow implementation. Its application directories contain README placeholders.

**The strongest reusable implementation is not just the HTML prototype. It is the combination of the prototype UI, Pipeline source and VEP services, CAE runtime coordinator, MCP adapter and Studio timeline projection.** However, I found no direct application call site invoking `self.conscious_cuts.handoff(...)`, and the native ConsciousCuts server source is not in the supplied archive at its documented location.

## **2. Source Material Manifest**

### **Supplied sources**

| ID          | Source                                 | Status                                     |
| ----------- | -------------------------------------- | ------------------------------------------ |
| `PASTED-1`  | `MARDS.md`                             | Read in full                               |
| `PASTED-2`  | `Skill.md — Mapper`, draft 0.2         | Read in full                               |
| `ARCHIVE-1` | `/mnt/data/old_codebase_reference.zip` | Opened, inventoried and integrity-checked  |
| `MARDS-1`   | `Remjohn/MARDS`, branch `main`         | Inspected through GitHub repository access |

### **Brownfield archive verification**

ZIP integrity passed

| Property          | Result                                                             |
| ----------------- | ------------------------------------------------------------------ |
| Supplied filename | `old_codebase_reference.zip`                                       |
| Size              | 40,317,399 bytes                                                   |
| SHA-256           | `f899195039d02b897e45409f54c35c65a58dba4ca07974d6dc07743b5e42a026` |
| Entries           | 7,958                                                              |
| Uncompressed size | 137,592,615 bytes                                                  |
| `unzip -t`        | No errors reported                                                 |
| Git metadata      | Not present in the archive                                         |

Archive hash was computed using `sha256sum`. File-level hashes below were computed by reading the ZIP entries and hashing their uncompressed bytes with Python `hashlib.sha256`.

The current MARDS source-authority records identify an archive under a different filename, `codebase_full_jit_docs.zip`, with the same SHA-256. That is evidence that the supplied archive matches the recorded archive bytes, despite the different upload filename.

### **Current MARDS repository**

| Property                | Result                                     |
| ----------------------- | ------------------------------------------ |
| Repository              | `Remjohn/MARDS`                            |
| Branch                  | `main`                                     |
| HEAD commit             | `3f1ee68fd13e06c4698e44b2174ae693435697a4` |
| Commit date             | 2026-12-24 03:08:52 UTC                    |
| Files in recursive tree | 183                                        |
| Module directories      | M01–M22                                    |
| M23 / M24               | Not present                                |

The current repository records the 22-module catalogue as the **owner-approved working baseline**. Its module specifications, contracts, implementation status and production readiness remain separate questions.

All 22 current module manifests report:

`implementation_status: not_implemented`

That status is important: brownfield CAE code may be reusable prior art, but its existence does not mean the corresponding MARDS module has already been implemented.

## **3. Source and path index**

### **A. Conscious Cuts prototype assets**

| Exact archive path                                                                             | Size      | SHA-256                                                            | Inspection        |
| ---------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------------------------ | ----------------- |
| `docs/Prototypes/ConsciousCuts-Video-Editor-v7.html`                                           | 239,372 B | `ab8db4e92ed9d64f06bb21c2c5208247fb4de0cc399aa66bc6aac67c38314e41` | Code-inspected    |
| `docs/Prototypes/consciouscuts_v6_agentic_documentary_video_editor.html`                       | 175,542 B | `d1eebafe34214f027b0382c51e18184ad1a418218cc06dbc4f6ca2e4e72c2ab5` | Inventoried       |
| `Compound Activation Engine/Prototypes/consciouscuts_v6_agentic_documentary_video_editor.html` | 175,542 B | `d1eebafe34214f027b0382c51e18184ad1a418218cc06dbc4f6ca2e4e72c2ab5` | Identical v6 copy |
| `docs/Prototypes/ConsciousCuts_v7_Delegation_Pack/ConsciousCuts-Video-Editor-v7-WAVE-A.html`   | 101,982 B | `235f91b9b98c7016ae0a75a7ff30cc8307d0dde8b858dbf939295b822cf199c4` | Inventoried       |

The v7 delegation pack also contains candidate specifications, build instructions and an acceptance checklist. These are **present but not yet read** because the brownfield root instruction files contain unresolved requirements about which product standards must first govern specification reading.

Important pack paths include:

- `ConsciousCuts_v7_Delegation_Pack/ConsciousCuts_v7_Delegation_Pack/README_START_HERE.md`
- `ConsciousCuts_v7_Delegation_Pack/ConsciousCuts_v7_Delegation_Pack/BUILD_V7_PROMPT.md`
- `ConsciousCuts_v7_Delegation_Pack/ConsciousCuts_v7_Delegation_Pack/specs/CODEBASE_REALITY_AND_INTEGRATION.md`
- `ConsciousCuts_v7_Delegation_Pack/ConsciousCuts_v7_Delegation_Pack/specs/V7_ARCHITECTURE_AND_DELTA_SPEC.md`
- `ConsciousCuts_v7_Delegation_Pack/ConsciousCuts_v7_Delegation_Pack/tests/V7_ACCEPTANCE_CHECKLIST.md`

There are duplicate pack locations and duplicate v7 architecture-spec copies. Their lineage should be preserved rather than assuming that the most convenient path is authoritative.

### **B. Existing CAE implementation**

| Exact archive path                                           | Size     | SHA-256                                                            | Role                                            |
| ------------------------------------------------------------ | -------- | ------------------------------------------------------------------ | ----------------------------------------------- |
| `services/pipeline/src/cmf_pipeline/application.py`          | 7,604 B  | `3dc4e3435c0dcf7302a333f50ad052632bf7c8a0195799540278640f38f9f643` | Pipeline composition and adapter initialization |
| `services/pipeline/src/cmf_pipeline/media/conscious_cuts.py` | 56,012 B | `a0e8b2de721296c53a5e1d22943b580c39d9dc1d476dd9ca78cd9d58a2d8d662` | ConsciousCuts MCP adapter                       |
| `services/pipeline/src/cmf_pipeline/media/program.py`        | 12,252 B | `05bc46cde7bd4ddcc38fe0f5dc21b2c0e91777276fafc6404bbea3c2b2c36a5b` | VideoEditProgram service                        |
| `packages/ca_runtime/src/ca_runtime/video_edit_program.py`   | 47,498 B | `c6f77dbfe57c04c070a2e37eb7913a69aa252203471262130c7a4830d1899b2c` | Source-led video production coordinator         |
| `engines/video/conscious_cuts/AGENT_HANDOFF.md`              | 824 B    | `331716b8a9f95a1736e5aafdf4c3033ecc2eb57125861b0903540c4713dcf668` | Adapter/runtime handoff description             |
| `engines/video/conscious_cuts/CONSCIOUS_CUTS_MAPPING.md`     | 453 B    | `553af8faef3628accd64d31d8c365ea72e4cc89ba90026b9268cc0b5c5f73ae5` | Adapter path and invariant pointers             |

### **C. Tests and execution evidence**

| Exact archive path                                             | Size     | SHA-256                                                            | Status                 |
| -------------------------------------------------------------- | -------- | ------------------------------------------------------------------ | ---------------------- |
| `tests/phase6/test_m065_conscious_cuts_runtime.py`             | 19,550 B | `7c10f05a05ea158b86fc4f645d0341eee1b8c0a2e0df187b8f31db624b57347e` | Executed: 12/12 passed |
| `services/pipeline/evidence/M0094_IMPLEMENTATION_RECEIPT.json` | 2,767 B  | `68ad32e6c53f43275df7b057869d96762c503a93fa8f521b3762768a6ad0e31f` | Read                   |
| `deployment/dev/caestudio/M0095_EVIDENCE_RECEIPT.json`         | 3,280 B  | `9c12c958ee4e2303b972e4d1e2c246da6a96646e57436748833acf81b0645b92` | Read                   |

### **D. Studio and orchestration assets**

| Exact archive path                          | Size     | SHA-256                                                            | Inspection     |
| ------------------------------------------- | -------- | ------------------------------------------------------------------ | -------------- |
| `services/studio/AGENTS.md`                 | 1,713 B  | `7156b016e815e2e28822a2143526ff689c93dbdb73a8a137396d76118b980427` | Read in full   |
| `services/studio/CURRENT_PROJECT_STATUS.md` | 1,279 B  | `f76ce13bed65e1450e9d895a004e5854345b8f1a96a67fd732d646c49ef81800` | Read in full   |
| `services/studio/src/timeline.ts`           | 4,996 B  | `2e64ba206c6509f3783afb6290b2024d012d8d968088f51657380f9a93f8f94d` | Code-inspected |
| `deployment/dev/caestudio/manifest.json`    | 4,677 B  | `813c10786226692c39f0315eb2dddeb61f8d468bceede29d5c04df88ca02cf1e` | Read           |
| `deployment/dev/caestudio/orchestrator.py`  | 35,234 B | `3397186f24a47e4ee4dbe7f612e2225ee7578164cf05a5b2798d69de53e7e3f6` | Code-inspected |

### **E. Current MARDS app paths**

The current repository contains these Conscious Cuts paths:

```plaintext
apps/conscious-cuts/
  README.md
  api/README.md
  frontend/README.md
  prototype/PRESERVATION.md
  prototype/source/ConsciousCuts-Video-Editor-v7.html
  workflows/README.md
```

The API, frontend and workflows directories contain README placeholders, not executable Conscious Cuts application code.

`apps/conscious-cuts/prototype/PRESERVATION.md` records that the prototype was copied from:

`docs/Prototypes/ConsciousCuts-Video-Editor-v7.html`

It records the same 239,372-byte size and SHA-256 as the archive-computed source hash.

## **4. What the existing v7 prototype actually does**

**Classification:&#x20;**`CODE_INSPECTION`

Source: `docs/Prototypes/ConsciousCuts-Video-Editor-v7.html`

The file identifies itself as version `7.0.0`, Wave 4, and has substantial interactive browser behavior.

Its main capabilities include:

- Review, script and timeline layouts.
- Multi-track timeline, playhead, selection, zoom, mute, solo and lock controls.
- Story-beat editing, splitting, trimming, duplication and alternate takes.
- Caption editing and visual positioning.
- B-roll, visual-effect and sound-effect panels.
- Inspector controls for position, scale, opacity, speed and audio settings.
- A canvas-based monitor preview.
- Undo/redo and per-project interaction state.
- Readiness checks and export of a `.vep.json` file.

### **Important implementation boundaries**

**The editing assistant is simulated.**

`buildAgentProposal()` at line 2713 uses local text-pattern matching. For example, it recognizes requests concerning pauses, foley, visual accents, filler words and music ducking, then constructs deterministic local proposals. `sendAgentMessage()` at line 2818 displays those proposals.

I found no model/API call in that implementation.

**Audio is simulated.**

The audio engine at line 2233 is explicitly labelled `SIMULATED`. It uses Web Audio oscillators and generated noise for preview effects. This is not evidence that the prototype uses real imported music or recorded SFX as a rendered audio mix.

**The monitor is a browser preview.**

`renderMonitorCanvas()` begins at line 2374. It composites the current scene and B-roll in a canvas. This is not a video-rendering pipeline.

**Local video upload is not a durable source-media intake flow.**

At lines 4250–4264, the browser creates an object URL for the local video file and stores the URL in the prototype's current state. The exported B-roll objects include clip metadata and source notes, but not the local file bytes or `video_url`.

**Export is JSON, not a finished video.**

`buildExportPayload()` begins at line 3816 and produces schema version:

`vep-v7-video-only`

`downloadExport()` at line 3857 downloads the resulting JSON. The inspected function does not render or download an MP4.

**The readiness rules are local prototype rules.**

`checkReadiness()` at line 2091 currently checks:

- Owner consent.
- Cut shifts against a 1.2-second limit.
- Preservation of spoken words in core-proof beats.

It also emits warnings for long pauses, bounding-box collisions and missing local-upload source notes.

These rules are real prototype behavior, but I have not established that they are approved MARDS policy or the final Conscious Cuts product requirements.

## **5. Existing application and runtime lineage**

The brownfield repository contains a more substantial editing pipeline than the HTML prototype alone suggests.

### **A. Source media to canonical VideoEditProgram**

**Classification:&#x20;**`CODE_INSPECTION`

Relevant source paths:

- `services/pipeline/src/cmf_pipeline/media/source.py`
- `services/pipeline/src/cmf_pipeline/media/program.py`
- `services/pipeline/src/cmf_pipeline/media/edl.py`
- `packages/ca_runtime/src/ca_runtime/video_edit_program.py`

The existing pipeline includes:

1. Source-media registration and verification.
2. Source-media SHA-256 identity.
3. Evidence spans and quote hashes.
4. Word-boundary EDL compilation.
5. Typed VideoEditProgram compilation.
6. Track and element validation.
7. Wrong-reading locks.
8. Export-binding compilation.
9. FFmpeg source-led rendering.
10. Semantic and render QA.
11. Human-authorized release.

The `VideoEditProductionCoordinator` begins at line 298 of `packages/ca_runtime/src/ca_runtime/video_edit_program.py`. It orchestrates source registration at line 405, word-boundary EDL compilation at line 505, VideoEditProgram compilation at line 596, export binding compilation at line 747, rendering at line 806, QA at line 885 and human release at line 1017.

Importantly, it delegates VideoEditProgram construction to `PipelineApplication.video_programs.compile()`. The pipeline service creates a structured program with source references, timebase, canvas, tracks, elements and timeline-authority fields.

This is strong reusable prior art for MARDS M02, M18, M20, M21 and M22.

### **B. ConsciousCuts MCP adapter**

**Classification:&#x20;**`CODE_INSPECTION`

Source: `services/pipeline/src/cmf_pipeline/media/conscious_cuts.py`

The adapter:

- Implements a Streamable HTTP MCP client.
- Initializes an MCP session and discovers available tools.
- Requires specific native operations such as project creation, edit-session handling, timeline reading, track editing and asset import.
- Validates the incoming VideoEditProgram.
- Checks source-media identity and bytes against the CAE media digest.
- Imports assets and maps canonical tracks/elements into native timeline operations.
- Reads the native timeline after execution.
- Compares native timeline items against the canonical program.
- Records a handoff receipt and a repository edge.
- Creates a blocked receipt when the runtime fails.

The validation requires the canonical timeline authority:

`CANONICAL_VIDEO_EDIT_PROGRAM`

It also requires the source A-roll spine and requires `production_authorized` to remain false at the M0065 handoff stage.

The adapter config defaults to:

`CONSCIOUS_CUTS_APPROVAL_MODE=auto`

A manual mode also exists. The default automatic behavior is a consequential policy decision for you, not something I am treating as approved.

### **C. Application wiring is incomplete**

`services/pipeline/src/cmf_pipeline/application.py` initializes the adapter at line 55:

```python
self.conscious_cuts = ConsciousCutsRuntimeAdapter(
    self.repository,
    ConsciousCutsRuntimeConfig.from_environment()
)
```

However, a repository search across the relevant application, API, package, Studio and deployment code roots found no direct call site for:

```python
self.conscious_cuts.handoff(...)
```

The adapter is therefore present and initialized, but I have not found evidence that the normal application workflow actually invokes its handoff.

This is an important integration gap, not proof that no indirect or dynamic call could exist.

### **D. The native ConsciousCuts application is external to this archive**

The root brownfield instructions describe:

`engines/video/conscious_cuts/upstream/`

as the native desktop editor and MCP server location.

That exact directory was not found. The directory `engines/video/conscious_cuts/` contains only:

- `AGENT_HANDOFF.md`
- `CONSCIOUS_CUTS_MAPPING.md`
- `__init__.py`

The M0094 receipt identifies an upstream source as `CAE_CONSCIOUS_CUTS_RUNTIME`, version `0.2.14`, but says its exact commit is unavailable from the supplied source metadata.

The M0094 receipt also records the native MCP endpoint as unreachable in its original test environment. I did not perform a live endpoint probe in this activation.

### **E. Studio is a supervisory projection, not the editor**

**Classification:&#x20;**`CODE_INSPECTION`

Relevant paths:

- `services/studio/src/timeline.ts`
- `services/studio/src/rpc.ts`
- `services/studio/CURRENT_PROJECT_STATUS.md`

The Studio timeline function `projectVideoEditProgram()` projects the canonical program into a read-only timeline structure. It explicitly returns:

`READ_ONLY_CANONICAL_PROGRAM_PROJECTION`

Its operation model includes typed operations such as `TRIM_SEGMENT`, `MOVE_BBOX`, `RESIZE_BBOX`, `EDIT_TEXT` and `SET_PARAMETER`.

The Studio instructions say the timeline is a projection, not a second authority. Its status document says it has deterministic revision compilation, HumanResolution capture and selective rerun planning, but no live Pipeline command transport or adopted third-party timeline UI foundation.

It is a valuable interaction and control-flow foundation. It is not the native ConsciousCuts editor and does not prove the HTML prototype is integrated.

### **F. Development orchestrator**

`deployment/dev/caestudio/manifest.json` defines an optional ConsciousCuts runtime:

- `enabled_default: false`
- `required: false`
- `route_prefix: /runtime/conscious_cuts`
- operator-supplied runtime command and UI URL
- MCP initialize health check against port 5199
- `authority_boundary: downstream_runtime_only`

The M0095 receipt records that native ConsciousCuts availability was not established and that optional runtimes remain disabled unless an operator supplies their commands and URLs.

This is a reusable process and routing boundary, not the native editor itself.

## **6. Test and verification results**

12/12 adapter tests passed

I extracted the archive into a temporary directory and ran:

```bash
PYTHONDONTWRITEBYTECODE=1 pytest -q -p no:cacheprovider \
  tests/phase6/test_m065_conscious_cuts_runtime.py
```

Environment: Python 3.13.5, pytest 9.0.2.

Result: **12 passed**.

The tests cover the fake-MCP adapter path, source identity checks, native timeline divergence, edit-session handling, operator-gated timing reconciliation and failure behavior.

They do **not** prove that the real ConsciousCuts MCP server is reachable or that a native editor session works.

20/20 Studio tests passed

I also ran the Studio TypeScript build and tests in the temporary extraction:

```bash
npm run build
node --test tests/*.test.mjs
```

Environment: Node 22.16.0.

Result: **20 passed**.

The first direct test attempt, before the build, failed because the archive did not include `services/studio/dist/`. The build generated that directory in the temporary copy, after which all tests passed.

The Studio tests verify deterministic read-only timeline projection and supervisory behaviors. They do not prove a live Pipeline connection or native ConsciousCuts integration.

The M0094 and M0095 evidence receipts contain additional reported test results, but I have not independently reproduced all of those broader suites.

## **7. Candidate mapping to MARDS modules**

The following mapping is an **evidence-backed candidate crosswalk**. The module names and responsibilities come from the current M01–M22 manifests. The mapping from brownfield code to those modules is an `INFERENCE`, not an approval of final ownership or a claim that the MARDS modules are implemented.

| Module                                                                  | Conscious Cuts relationship                                   | Brownfield evidence and present gap                                                                                                                                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M01** Activative Constitution, Governing Principles & Taste           | Consent, constraints, review and release governance           | Prototype owner-consent gate; CAE human A4 release gate. No full MARDS taste or constitutional evaluation engine.                                                                                        |
| **M02** Source Truth, Evidence & Provenance                             | **Strong direct fit**                                         | SourceMediaService, source hashes, evidence spans, quote hashes, source references and adapter byte verification.                                                                                        |
| **M03** Business Owner Identity DNA & Activative Brand Vault            | Brand and owner context in editing                            | Prototype stores business name, handle and review metadata. No complete identity vault or governed preference inheritance.                                                                               |
| **M04** Context Premise, Local Town DNA & Amplification Research        | Local context for content decisions                           | Prototype carries a town field and business metadata. No evidence of the full context or amplification-research capability.                                                                              |
| **M05** Matrix of Edging, Meaning Primitives & Edge Products            | Meaning inputs to story construction                          | VEP carries semantic roles and story-beat data. No implementation of the canonical meaning-primitive system was found in the CC code.                                                                    |
| **M06** Activative Intelligence & Psychological Role-Tension            | Human roles and activation intent entering the edit           | Semantic and sequence roles appear in the program structures. No complete role-tension or activation-economy engine in the editor.                                                                       |
| **M07** SDA: Semantic Discernment & Invariant Preservation              | Wrong-reading prevention and semantic fidelity                | VEP requires wrong-reading locks; CAE semantic QA checks for them. This is related prior art, not proof of the complete SDA contract.                                                                    |
| **M08** Mood State Architecture & Audience Routing                      | Affect and mood direction during editing                      | Visual look and audio controls exist, but no explicit audience mood routing or MoodTrajectoryPlan was found.                                                                                             |
| **M09** Activative Visual Semantics                                     | Meaning-to-visual realization                                 | Prototype includes visual operators, scene kinds and visual elements. No complete VisualSemanticPack or RecognitionCarrier contract was found.                                                           |
| **M10** Activative Visual Narrative Engine                              | Story-beat sequence and source alignment                      | Strong prototype and VEP relationship: story beats, evidence references, timings, scene elements and timeline editing. Full narrative-engine responsibilities remain broader.                            |
| **M11** T/V Somatic Routing & Sensory Experience                        | Sound, sensory choices and scene-level experience             | Audio tracks, ducking and SFX controls exist. Prototype audio is simulated; no formal T/V route registry or pairing contract was found.                                                                  |
| **M12** Visual Attention Operators & Feature Contracts                  | Visual attention and shot/feature operations                  | Visual operators and effect presets exist, but not the complete canonical V\_\* operator taxonomy or feature contracts.                                                                                  |
| **M13** Visual Syntax Builder & Composition Intent                      | Layout, crop, bounding boxes and protected space              | Prototype position, scale and caption controls; VEP bounding-box intent references; Studio typed layout operations. A shared MARDS schema is still missing.                                              |
| **M14** Creative Subsystem Policy Registry                              | Policy and capability selection                               | Prototype has local rule-based proposal logic. No canonical CS-001–CS-034 registry or typed enforcement policy was found in the editor.                                                                  |
| **M15** SFL: Subliminal Function & Sensory Production Operator Registry | Production operations and effect compatibility                | VFX/SFX presets are present, but not the canonical function inventory and SFL execution contract.                                                                                                        |
| **M16** Blueprint & Intelligence Vault / Scene Builder                  | Reusable production recipes and scene structures              | Prototype includes sample programs, scene kinds and effect/audio libraries. No complete governed blueprint, scene-template and recipe registry.                                                          |
| **M17** Format Harness, Story Arc, Storybeat & Archetype                | Formats and sequence structures                               | Prototype carries format families, story beats, duration and music BPM. No complete format/archetype registry or 96-archetype implementation.                                                            |
| **M18** Activative Compiler & Five-Layer Visual Compilation             | Compilation of intent into edit instructions                  | Pipeline compiles a typed VideoEditProgram from source and semantic references. The full five-layer MARDS compilation flow is not established by this code alone.                                        |
| **M19** JIT Skill Compiler & Scene Execution Capsule Runtime            | Runtime preparation and execution boundary                    | MCP session and operation lifecycle exist. That is not equivalent to the full MARDS JIT skill compiler, context ledger and sealed execution capsule.                                                     |
| **M20** Decision Engineering, Measurement & Dependency-Aware Solving    | Edit constraints, candidate changes and reconciliation        | Deterministic readiness checks, timeline divergence classification and Studio revision compilation are reusable prior art. No complete MARDS calibration/selection/adaptation engine.                    |
| **M21** Scene Graph, VideoEditProgram & Rendering Architecture          | **Strongest execution fit**                                   | Existing VideoEditProgram, FFmpeg rendering, Remotion/HyperFrames bindings, native ConsciousCuts adapter and timeline verification. MARDS still needs to reconcile these representations and interfaces. |
| **M22** Data Refinement POD, Verification & Governed Learning           | Evidence, QA, receipts, human review and controlled promotion | Existing receipts, dual-axis QA and human release controls are relevant. The full six-stage refinement POD and governed-learning architecture is not implemented here.                                   |

**Key status distinction:** these are brownfield implementation candidates mapped to the approved 22-module baseline. The current MARDS repository still marks all 22 module manifests `not_implemented`.

## **8. Reusable assets and required integration work**

The following dispositions are proposals, not approvals.

| Asset or boundary                  | Candidate disposition              | Reason                                                                                                                                           |
| ---------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| v7 HTML prototype                  | **Retain unchanged**               | It contains extensive existing UI and behavior. It should remain the preservation baseline unless a specific approved change requires otherwise. |
| Pipeline SourceMediaService        | **Reuse via adapter / reconcile**  | Already provides source registration, identity and integrity behavior relevant to M02.                                                           |
| Pipeline VideoEditProgramService   | **Reuse and reconcile**            | Existing typed program compiler is strong prior art for M18/M21.                                                                                 |
| CAE VideoEditProductionCoordinator | **Reuse / investigate**            | It coordinates source intake, EDL, VEP, rendering, QA and human release.                                                                         |
| ConsciousCutsRuntimeAdapter        | **Reuse via governed integration** | Existing protocol and timeline-verification implementation. Its current application invocation is not established.                               |
| Studio timeline projection         | **Reuse via adapter**              | Provides a read-only canonical timeline projection and deterministic operator-change path.                                                       |
| M0095 orchestrator                 | **Reuse / extend after review**    | Provides process lifecycle, optional runtime slots, health checks and downstream routing.                                                        |
| Native ConsciousCuts server        | **Investigate / obtain source**    | Not present at the expected archive path; cannot map its internals without the actual source.                                                    |

### **Main gaps to resolve**

**1. The prototype VEP format and the Pipeline VEP contract are not yet shown to be connected.**

The prototype exports `vep-v7-video-only`. The Pipeline program compiler requires a richer object containing source registration, semantic package, final script, activation-transfer, harness and evaluation references, canonical source identity, canvas, timebase, tracks and timeline authority.

I found no adapter that translates the prototype's exported JSON into that canonical program shape.

That is a candidate interface gap—not a decision that either format should be replaced.

**2. Local uploads need a durable source-media handoff.**

The prototype currently uses a browser object URL. Its JSON export includes clip metadata but not the uploaded media bytes or URL. The existing SourceMediaService provides a possible route for source registration and hashing, but the prototype is not wired to it.

**3. The UI, canonical program and native editor need explicit ownership boundaries.**

The current material contains:

- Prototype-local editing state.
- Pipeline canonical VideoEditProgram objects.
- Studio read-only timeline projections.
- A downstream native ConsciousCuts timeline.

MARDS needs a clear contract for how these relate and which layer owns edits, program identity, rendering and receipts.

**4. Rendering and native editing need a clear boundary.**

The brownfield repository has an FFmpeg source-led rendering path as well as a native ConsciousCuts MCP adapter. The current evidence does not establish whether ConsciousCuts is intended as the primary renderer, an editable downstream runtime, a review surface, or a combination of those.

**5. Real native runtime verification is missing.**

The M0065 fake-MCP tests pass, but the native editor implementation and a live endpoint were not supplied. Real session, UI and perceptual acceptance therefore remain unverified.

**6. The MARDS application still needs concrete contracts and integration code.**

The new MARDS repo has generic plugin, identity, algorithm and receipt schemas, but no concrete ConsciousCuts VEP schema, native editor plugin implementation or integrated application workflow. The plugin and workflow directories remain scaffolds.

## **9. Authority candidates and conflicts**

### **Current MARDS authority candidates**

| Source                                                           | Evidence                                                      | Authority assessment                                                                                                  |
| ---------------------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `governance/decisions/OWNER-DECISION-0001-22-module-baseline.md` | Explicit owner decision record, dated 2026-12-24              | **Approved** for M01–M22 as the working baseline; not blanket approval of specifications, contracts or implementation |
| `planning/module-catalogue.json`                                 | `owner_approved_working_baseline`, `module_count: 22`         | Current catalogue representation; dependency reconciliation still pending                                             |
| `modules/M01/module.json` through `modules/M22/module.json`      | Current module responsibility manifests                       | Candidate capability definitions; all report `not_implemented`                                                        |
| `planning/CONSCIOUS_CUTS_FIRST_SLICE.md`                         | Proposed first-slice plan                                     | Proposal, not an approved production workflow                                                                         |
| `ADR-0002`, `ADR-0003`, `ADR-0004`, `ADR-0006`                   | Each has Proposed status                                      | Architecture proposals, not final binding decisions                                                                   |
| New repository root `AGENTS.md`                                  | Owner-approved 22-module baseline and repository restrictions | Current repository instruction source; consistent with the pasted MARDS contract                                      |

### **Brownfield root authority conflict**

The archive contains both:

- `AGENTS.md`
- `AGENT.md`

They are different files with different content and hashes.

The plural `AGENTS.md` requires the following exact paths before reading further specifications:

```plaintext
docs/standards/01_OPERATION_CAVALIER_ACTIVATION_MANUAL.md
docs/standards/02_OAME_V2_ONTOLOGICAL_ACTIVATION_ENGINE.md
docs/standards/03_SYSTEM_TOPOLOGY.md
docs/standards/04_PRODUCT_REQUIREMENTS.md
docs/PRD/CURRENT.md
docs/PRD/CAE_PRODUCT_REQUIREMENTS_V2.md
```

The exact paths for these files were not found in the archive. The first four filenames do exist under:

`docs/standards/archive/legacy_standards_2026_12_12/`

I have not substituted those archived copies for the missing active-path sources.

The singular `AGENT.md` instead refers to:

`docs/standards/04_CANONICAL_PRD_CURRENT.md`

That exact path was also not found.

There is a second conflict: the plural `AGENTS.md` describes a “6-book / 67-slot active spine” in its navigation table, while `docs/standards/00_STANDARDS_ROUTER.md` and `docs/standards/INDEX.yaml` describe a **7-act, 49-chapter** active spine, with older material recorded as archived.

Both root files also point to:

`docs/cae/modernized_methodologies/`

That exact directory was not found. A different path exists:

`docs/methodology/modernized_methodologies/`

I have not assumed those directories are interchangeable.

### **Consequence**

The brownfield prototype and code can be mapped to the current MARDS module responsibilities, but I cannot safely claim that the resulting mapping satisfies the brownfield repository's **canonical product requirements** until you resolve the missing and conflicting legacy authority references.

The v7 architecture and acceptance documents are present in the archive, but remain unread pending that source-authority resolution.

## **10. Missing-source request list**

### **BLOCKED — SOURCE REQUIRED**

**Request 1 — Current brownfield product standards**

- **Needed artifact:** Current canonical product standards and product requirements package.
- **Exact expected filename/path or subject:** The paths listed under the plural `AGENTS.md` above, plus the alternative `docs/standards/04_CANONICAL_PRD_CURRENT.md` referenced by singular `AGENT.md`.
- **Why required:** The repository's own instructions require these sources before relying on additional product specifications. Exact active paths are missing, and the two root documents disagree.
- **Which decision/test is blocked:** Establishing authoritative Conscious Cuts product requirements and validating the prototype against them.
- **Acceptable equivalent:** An explicit owner-supplied current standards bundle with exact paths and an authority statement identifying which legacy instruction file and standards index govern.
- **What can proceed without it:** Code inventory, prototype behavior mapping, existing implementation inspection and candidate MARDS crosswalk.
- **Human action requested:** Provide the current files or identify the intended replacement paths and authority hierarchy.

**Request 2 — Native ConsciousCuts application source**

- **Needed artifact:** The actual native ConsciousCuts application and MCP server source.
- **Exact expected filename/path or subject:** The missing `engines/video/conscious_cuts/upstream/` source, or the upstream repository identified in M0094 as `CAE_CONSCIOUS_CUTS_RUNTIME`, version `0.2.14`.
- **Why required:** The supplied archive contains the adapter but not the native editor/server implementation. M0094 records that the exact upstream commit was unavailable.
- **Which decision/test is blocked:** Mapping native editor behavior, UI implementation, runtime APIs, native timeline semantics and real end-to-end integration.
- **Acceptable equivalent:** A source archive or checkout with exact version, commit identifier and relevant build/runtime instructions.
- **What can proceed without it:** Adapter code inspection and fake-MCP contract tests.
- **Human action requested:** Supply the native runtime source and its exact revision.

**Request 3 — Missing mapping document referenced by the receipt**

- **Needed artifact:** Upstream-to-CAE mapping.
- **Exact expected filename/path or subject:** `engines/video/conscious_cuts/UPSTREAM_TO_CAE_MAPPING.md`
- **Why required:** M0094 lists this path in its implementation paths, but it was not present in the supplied archive at that location.
- **Which decision/test is blocked:** Full lineage and interface mapping from upstream native runtime to CAE adapter.
- **Acceptable equivalent:** The exact mapping document at its current path, or a replacement with an explicit supersession record.
- **What can proceed without it:** The interface mapping supported by `AGENT_HANDOFF.md` and `CONSCIOUS_CUTS_MAPPING.md`.
- **Human action requested:** Supply the document or confirm that it was intentionally removed and identify its replacement.

**Request 4 — Modernized methodologies path authority**

- **Needed artifact:** Confirmation of the authoritative modernized-methodology directory.
- **Exact expected filename/path or subject:** `docs/cae/modernized_methodologies/` versus `docs/methodology/modernized_methodologies/`
- **Why required:** Root agent documents identify the first path as approved; only the second path was found.
- **Which decision/test is blocked:** Determining which methodologies control Conscious Cuts requirements and implementation constraints.
- **Acceptable equivalent:** An authoritative path map or repository decision record.
- **What can proceed without it:** Inventory of both path references and candidate code mapping.
- **Human action requested:** Confirm the intended current directory and its authority.

## **11. State diff**

**Repository-wide state diff:&#x20;**`NOT APPLICABLE`**.**

The supplied brownfield ZIP is not a Git checkout with commit metadata, while the current MARDS repository is a separate Git repository. They are not two versions of the same repository state.

**Prototype-specific comparison:**

| Comparison                        | Result                                                                    |
| --------------------------------- | ------------------------------------------------------------------------- |
| Brownfield source                 | `docs/Prototypes/ConsciousCuts-Video-Editor-v7.html`                      |
| MARDS copy                        | `apps/conscious-cuts/prototype/source/ConsciousCuts-Video-Editor-v7.html` |
| Brownfield computed SHA-256       | `ab8db4e92ed9d64f06bb21c2c5208247fb4de0cc399aa66bc6aac67c38314e41`        |
| MARDS preservation-record SHA-256 | Same value                                                                |
| Recorded size                     | 239,372 bytes in both                                                     |
| Recorded change                   | Copy preserved without redesign or framework conversion                   |

This supports a byte-preservation claim in the MARDS repository's preservation record. I independently computed the brownfield source hash; I did not independently recompute the SHA-256 from the remote MARDS file bytes.

## **12. Human checkpoint packet**

The following decisions should remain with you:

1. **Source authority:** Which legacy root instruction and product-standard paths are current? The singular and plural root files disagree.
2. **Native source:** Which exact upstream ConsciousCuts version and commit should MARDS treat as the source for the native editor?
3. **Timeline authority:** Should the existing canonical Pipeline VideoEditProgram remain the source of truth, with native ConsciousCuts acting downstream as the adapter and execution surface? This is what M0094 currently records, but it still needs reconciliation with the MARDS M21 SceneGraph/VEP boundary.
4. **Rendering authority:** How should the existing FFmpeg rendering path and the native ConsciousCuts runtime divide responsibilities?
5. **Runtime approval:** Is automatic MCP handoff an acceptable default, or must native edits remain manually gated?
6. **Module ownership:** The proposed mappings to M18, M20, M21 and M22 should be reviewed before they become authoritative module contracts.
7. **Prototype preservation:** Keep the existing v7 prototype unchanged unless you approve specific behavior or interface changes.

### **Mapper handoff**

**Recommended next role:** Auditor, then Planner.

The Auditor should receive the source manifest, the authority conflict register, the code-to-module mapping, test results and the missing-source list. The Auditor should independently examine the evidence and challenge the proposed crosswalk without inheriting unverified conclusions as facts.

The Planner should only sequence implementation after the authority and interface decisions above are resolved.

**Mapper conclusion:** The brownfield repository already contains substantial reusable editing and rendering infrastructure. The main problem is not a lack of editing code; it is the incomplete connection between the preserved v7 UI, canonical VideoEditProgram, Studio change pathway, native ConsciousCuts runtime and the new MARDS module contracts.

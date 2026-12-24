---
name: Conscious Activation Engine
description: Fieldcraft with Brotherhood — DDIA-Tiimo visual edition (warm cream daylight, neutral night, cocoa ink, Segoe UI native stack, 6 pastel hues, pill geometry)
canonical: true
system_version: 2.1
tokens: apps/web/src/styles/tokens.css
metadata_mirror: .impeccable/design.json
copy_authority: COPY.md
---

# CAE Operator Experience Design System (DDIA-Tiimo Edition)

## Product and audience

CAE is a governed operating system for local activation and content production. Field Activation Operators work on the move: preparing business visits, meeting people, conducting spontaneous interviews, capturing original evidence, and handing material into production. Content Production Managers work with the evidence, storyboard, editor, runtime, review, and release. They are distinct environments over shared CAE authorities—not two products and not interchangeable roles. The interface must make the next authorized task, its source context, and its actual state easy to understand.

## Creative north star: Fieldcraft with Brotherhood · DDIA-Tiimo Edition

The interface should feel approachable, warm, human, and unmistakable: **warm cream paper (`#f7f2e8`)** and **cocoa ink (`#302828`)** in daylight/editorial surfaces paired with **neutral night (`#141417`)** in studio and dark surfaces, the native system font (`"Segoe UI", -apple-system, BlinkMacSystemFont, Roboto, system-ui, sans-serif`) for headings and UI copy, self-hosted `JetBrains Mono` / `IBM Plex Mono` for technical data and diagram nodes, `999px` pill controls, `20px` rounded panels, coral focus rings (`#ff7e49`), and **6 pastel category hues** (peach `#ffcfb8`, butter `#ffe08a`, mint `#bfe6c9`, sky `#c3ceff`, lilac `#d3c3f2`, rose `#ffc2da`).

CAE remains the platform and customer-facing product. "Cavaliers of Christ" is a provisional internal operator-program label only. Do not rename CAE or impose the internal faith identity, crest, or language on business and community workspaces. The crest is identity, never a status, grant, evidence, or completion indicator.

The experience follows the product's operating truth: **identify → understand context → prepare → capture → transform → review → release → learn**. The UI is a view over canonical CAE state. A suggestion is not a decision, a successful animation is not proof, and a button click is not a completed operation. Preserve source provenance, grant boundaries, receipts, and role separation. Pair this visual and UX contract with [`COPY.md`](COPY.md) on every screen so spatial restraint and Founder Voice DNA reinforce each other.

## Surface modes (Match craft to visitor intent)

Choose layout density and visual emphasis from what the visitor is here to accomplish on that specific surface, not from category habit:

- **Persuade** *(Investor Door 1, public town onboarding, counter gift landing):* Earn attention in eight seconds. Airy paper canvas, clear hierarchy, one primary path, zero internal acronyms or engineering chrome on the surface.
- **Operate** *(Studio Control Tower, Builder Workspaces, Business Owner Portal, Field Cockpit):* Scanability, speed, and task completion outrank ornament. Let the live artifact (map, flow, switch, queue) lead from the first viewport; tuck secondary settings into drawers.
- **Read** *(StoryBench, Canonical Spine, University guides):* Optimize for comprehension first (`65–75ch` measure, clean hierarchy, zero competing side-clutter).
- **Experience** *(Sugar Land Living Town twin, live Trivia projector):* The world or live event leads full-bleed; interface chrome recedes into compact HUD capsules.

## UX restraint, whitespace & progressive disclosure (The Impeccable Floor)

Visual tokens alone do not prevent cluttered screens. Every CAE web app, prototype, and offline HTML workbench MUST obey these spatial and interaction constraints (synthesized from `.agent/skills/impeccable/reference/craft-floor.md`, `distill.md`, and Standard `10_UI_DESIGN_AND_COMPONENTS.md` §3.3):

1. **One screen, one primary job, one primary CTA:** Reserve the primary action pill for the single consequential next step. Secondary actions use quiet tonal fills (inset surface) or an outlined control edge; tertiary tools sit inside drawers or overflow menus.
2. **Calm progressive disclosure (SALT):** Never display every filter, editor, raw JSON payload, or long table list simultaneously on initial load. Multi-county switchers use scalable dropdowns/popovers (40+ counties); long read/write table inventories show a compact 3-item preview with a `44px` expandable `<details>` control; technical specs, brand customization, and deep inspectors live inside slide-over drawers or collapsed `<details>`.
3. **Generous whitespace & clear grouping:** Tight spacing inside related groups, generous separation between groups, and more vertical space above a heading than below it. Keep prose measure to `65–75ch` and cut explanatory UI text in half per [`COPY.md`](COPY.md).
4. **Hard visual refusals (Banned lazy defaults):**
   - **Zero eyebrow kickers above headings:** Let the heading carry its own weight; delete stacked micro-labels above titles.
   - **Zero nested cards inside cards:** Flatten layout trees; use whitespace, alignment, and surface tone instead of boxes inside boxes.
   - **Zero default hero-metric KPI walls:** Do not open every tool screen with a 4–6 card stat banner unless those metrics ARE the primary decision.
   - **Zero decorative section numbers (`01 / 02 / 03`):** Use numbers only when the sequence itself carries real operational order.
   - **Zero hairlines:** No `1px` rules between rows or sections, no card or panel outlines, no header or footer border lines, no low-opacity divider lines, no `<hr>` dividers. Separate with whitespace, alignment, and surface tone (canvas, raised, inset). Only interactive controls (inputs, selects, outline buttons, toggles) keep a `1.5px` edge so their boundary stays visible; the edge belongs to the control, never to the layout. The two explicit exceptions are the dashed perforation on redeemable pass tickets and swimlane rules inside node-based diagrams.
   - **Zero shouting type:** No bold-plus-uppercase UI labels, no bold sentences, and no bold on every row of a list. See Typography for the weight rules.
   - **Zero decorative surface clutter:** No colored `border-left`/`border-right` stripes above `1px`, no gradient text, no neon glow halos, no frosted `backdrop-filter: blur` bars as decoration, and no hard offset neobrutalist shadows.
   - **Zero raw emojis or Unicode glyphs as UI icons:** Draw icons with a consistent SVG line set; always pair status color with a readable word. Inside bright pastel SVG tiles, keep inner shapes bound to `--cae-slide-day-bg` (`#fffdf7`) and deep pastel ink (`--cae-pastel-*-deep`) so icons remain crisp in Studio Night mode.
5. **Strict token binding & full `44px` touch floor:** Never hardcode hex colors inside feature `.tsx`/`.js` files (consume `var(--cae-*)` semantic tokens exclusively). Every interactive button, tab, range slider, segmented switch, and pill MUST maintain `min-height: 44px` and comfortable vertical padding (`9–10px` top/bottom) so wrapped text never collides with borders. Text on selected states and primary action pills keeps `>= 7:1` contrast against its fill (WCAG AAA), and selection is never carried by color alone: pair the tint with a `1.5px` accent border or inset ring and expose it with `aria-pressed` or `aria-current` (reserving `--cae-focus` coral strictly for `:focus-visible`). Body and supporting text keep `>= 4.5:1`.
6. **Scaled surfaces keep an unscaled 44px path:** Zoomable canvases, maps, and node graphs shrink controls drawn on the scaled layer. A control on a scaled layer may exist only as a shortcut, and the same action MUST also be reachable from an unscaled control of at least `44px` on the same screen (inspector, toolbar, or list row). Selecting the scaled item itself is a valid primary target; it stays keyboard-focusable with a visible `--cae-focus` ring at any zoom.

## Eight non-negotiable interaction & trust laws

Every React component, HTML workbench, and JIT `WidgetSpec` / `ComposableFormSpec` must satisfy all eight laws before leaving `DRAFT`:

1. **One primary action per viewport** inside the thumb zone on mobile or clear focal anchor on desktop.
2. **Tokens-only business branding:** Verified Business Owners may customize only logo, authentic photos, display name, and one contrast-checked (`>= 4.5:1`) accent; the Verified Checkmark (`VBADGE`), live countdown timers, quantity pips, consent checkboxes, and `"No payment required"` notices remain globally locked.
3. **Strict public vs. private `$` segregation:** Any container tagged `data-surface="public"` (leaderboards, HUDs, Community Chest scoreboards, counter cards) contains **zero dollar signs (`$`)** or private operator payout math.
4. **Walking-speed `44px` touch floor** and `>= 7:1` selected-state and primary-action text contrast on all tappable controls, with an unscaled `44px` path for anything drawn on a zoomable surface.
5. **Deterministic `prefers-reduced-motion` killswitch** in both CSS and JS runtime animations (including anti-screenshot sweep bars, Ken Burns motion, and diagram auto-play loops).
6. **Honest CAS numbers & zero fake FOMO:** Every scarcity pip, open-chair count, and expiry timer reads real state; simulated models visibly display a dashed `SIMULATED` pill.
7. **Zero internal taxonomy leakage:** Codes (`PLG-*`, `PRM-*`, `ACH-*`, `SLOT-*`, `sha256`, `OAME`, `RLS`, `CAS`) never appear on default Neighbor, Business Owner, or Investor front screens.
8. **Unconditional dignity & unlinked consent checkboxes:** No consent box is ever pre-checked; recording, public identity, and story reuse remain independent choices with a plain-text skip/decline option.

## One system across the two operator environments

Both Field Activation and Content Production consume the same semantic CSS token source at `apps/web/src/styles/tokens.css`. Their information density may differ, but their type, color, shape, focus, state, and motion grammar remains one. Carbon React may be used where its interaction behavior and accessibility help; it is an implementation library only. Carbon G100 is not a visual authority. Earlier Carbon G100 visual directions in M0140 and M0142–M0147 are superseded by this contract for appearance only; their functional, role, state, evidence, and authorization requirements remain intact.

## Mobile Operator Experience Direction & Physical-Local Fieldcraft (`TS-CAE-DESIGN-001` v2 · DDIA-Tiimo)

Across all standalone HTML prototypes (`docs/October Updates 17/`), the CAE Workbench (`docs/cae_lab/`), and live Sugar Land (`apps/web/cavalier_sugarland.html`), mobile cockpits, ChatGood threads, and daylight field surfaces share the unified DDIA-Tiimo grammar (`docs/October Updates 17/design-system/ddia-skin.css`):

1. **Native System Typography (`Segoe UI` on Windows):** The native system stack (`"Segoe UI", -apple-system, BlinkMacSystemFont, Roboto, system-ui, sans-serif`) drives UI copy (400), labels and headings (600–700), and page display titles (800, `text-wrap: balance`, `-0.02em` tracking). Self-hosted `JetBrains Mono` / `IBM Plex Mono` (`font-variant-numeric: tabular-nums`) stamps receipt codes, postmarks, counters, timers, and node-based diagram lettering. Zero UI font files are downloaded or bundled, keeping pages 100% offline- and `file://`-safe with instant render.
2. **Warm Cream Daylight Canvas (`#f7f2e8`) & Neutral Night Dark Mode (`#141417`):** Daylight/Fieldcraft mode (`[data-surface-mode="fieldcraft"]` / `"daylight"`) pairs **Warm Cream (`#f7f2e8`)** ground and `#d2c5a8` control edges with `#fffdf7` raised panels, `#eee5d3` inset surfaces, and `#302828` cocoa ink. Studio/Night mode uses **Neutral Night (`#141417`)**, `#1d1d22` raised panels, `#2b2b33` chips, `#464652` control edges, and `#f4f2ec` warm-white ink.
3. **Dual Primary-Action Language & 6-Hue Pastel Category Coding:**
   - **Site / Product & Mobile UIs (`data-ddia="site"`):** Cocoa ink pill (`#302828` on `#f7f2e8` light; `#f4f2ec` on `#141417` dark) with warm coral hover (`#d95f33` light / `#ff7e49` dark), flat pastel hero blobs, and subtle paper grain.
   - **Studio & Control Tower (`data-ddia="studio"` / `tokens.css`):** Tiimo purple (`#4f44b8` light / `#c3ceff` dark) primary action pills and lavender active states (`#e8dff4` / `#3e344d`), keeping warm coral (`#d95f33` / `#ff7e49`) for production runs and focus rings.
   - **Isometric Living Town (`data-ddia="town"`):** Neutral Night HUD capsules (`#141417` / `#1d1d22`) with `999px` pill docks, butter `#ffe08a` Passport pills, sky `#c3ceff` & coral `#ff7e49` CTAs, and warm cream `#f7f2e8` `.warm-card` inspector sheets.
4. **Hardware & Counter Ticket Mechanics:** Redeemable passes/drops keep crisp `1px dashed` perforated ticket dividers and dated **Cancellation Postmark Seals** matching physical `xTool` counter placards (`TS-CAE-HAT-001`), paired with neighborhood copy and authentic local storefront photography when available or procedural SVGs (per Amendment `CAE-AMD-2026-12-01`: never fabricate research, people, or media).
5. **Universal Calm, Progressive Disclosure & Plain 6th-Grade English:** Keep primary viewports uncluttered with `44px` minimum touch targets, scalable county dropdowns, `Brand & Look` slide-over drawers, and zero internal taxonomy codes (`EXP-*`, `PRM-*`, `PLG-*`, `sha256`) on user/host viewports.

## Palette and meaning

The exact values are encoded in `apps/web/src/styles/tokens.css` and mirrored in `.impeccable/design.json`. That CSS file is the implementation mirror; this document is the human authority. Do not copy hex values into feature-local styles or invent a parallel palette.

### Studio / Control Tower Dark Palette (`:root`)

| Role | Token | Value | Use |
|---|---|---:|---|
| Neutral night canvas | `--cae-canvas` | `#141417` | App background |
| Main surface | `--cae-surface` | `#1d1d22` | Navigation and work areas |
| Raised surface | `--cae-surface-raised` | `#2b2b33` | Selected panels and focused regions |
| Field surface | `--cae-surface-field` | `#24242b` | Input and map/route field context |
| Control edge | `--cae-border` | `#464652` | Edges of inputs, selects, and outline controls only; never dividers or panel outlines |
| Warm primary text | `--cae-text-primary` | `#f4f2ec` | Headings and essential copy |
| Secondary text | `--cae-text-secondary` | `#b8b5ad` | Instructions and supporting content |
| Helper text | `--cae-text-helper` | `#8b8880` | Metadata and quiet labels |
| Primary action | `--cae-action-primary` | `#c3ceff` | Primary action and earned emphasis |
| Action hover | `--cae-action-hover` | `#e7ebff` | Hover state for primary actions |
| Action pressed | `--cae-action-pressed` | `#a9b9ff` | Pressed state for primary actions |
| Action text | `--cae-action-foreground` | `#302828` | Cocoa ink on primary controls |
| Keyboard focus | `--cae-focus` | `#ff7e49` | Visible coral focus ring |
| Locality route | `--cae-route` | `#8dcbff` | Route and place path, never success |

### Daylight / Fieldcraft Palette (`[data-surface-mode="fieldcraft"]` / `"daylight"`)

Warm Cream paper ground `#f7f2e8`, raised card `#fffdf7`, inset chip `#eee5d3`, control edge `#e2d8c2` (`#d2c5a8` interactive), cocoa ink `#302828`, muted `#6e665c`, faint `#9b9184`, Tiimo purple action `#4f44b8` (`#9278ef` hover, `#3b3296` pressed, `#ffffff` text) or cocoa `#302828` on product sheets, coral focus `#ff7e49`, and route `#3b5fc0`.

Status tokens are separate. Pair every status color with a readable word and, when appropriate, a familiar icon or shape. Do not infer a meaning from hue alone. Route blue describes geography, not an operational result.

| Status meaning | Token | Dark Value | Daylight Deep Value |
|---|---|---:|---:|
| Verified (Mint) | `--cae-status-verified` | `#bfe6c9` | `#2e7d54` |
| Pending (Butter) | `--cae-status-pending` | `#ffe08a` | `#97721a` |
| Blocked (Peach) | `--cae-status-blocked` | `#ffcfb8` | `#d95f33` |
| Stale | `--cae-status-stale` | `#b8b5ad` | `#6e665c` |
| Unavailable | `--cae-status-unavailable` | `#8b8880` | `#9b9184` |
| Error (Rose) | `--cae-status-error` | `#ffc2da` | `#c2437f` |
| Informational (Lilac) | `--cae-status-informational` | `#d3c3f2` | `#6a4fd0` |

### Builder and workflow states

Workbenches that generate and review content (Show Builder Studio, script and storyboard editors) reuse the status tokens above. Do not add new hues for builder states. Always show the word next to the color.

| State | Meaning | Token role | Word shown |
|---|---|---|---|
| Not generated, to check | Work is waiting on someone | Pending (Butter) | "Not generated", "2 to check" |
| Drafted, locked | Content exists or the operator chose to freeze it; neither is evidence | Informational (Lilac) | "Drafted", "Locked" (lock icon for Locked) |
| Muted | Deliberately skipped | Stale (neutral) | "Muted" |
| Blocked | A rule stops release or approval (over word limit, private payout word, safety test tripped) | Blocked (Peach) | "Blocked", "Fix" |
| Error | An operation failed or a system fault | Error (Rose) | "Failed" with the reason |
| Passed | A check computed from real state passed | Verified (Mint) | "Pass" |
| Not checked, simulated | The prototype or tool does not run this check | `SIMULATED` pill, never a score color | "Not checked in prototype", "SIMULATED" |

A check that was not actually computed never earns Verified. Locked is a decision, not a verification.

### Overlay, preview & diagram tokens

These tokens are defined in `tokens.css` (and `ddia-tiimo.css`) and mirrored in `.impeccable/design.json`. Feature code consumes them; it does not copy hex values.

| Role | Token | Daylight | Night | Use |
|---|---|---:|---:|---|
| Scrim | `--cae-scrim` | `rgba(48,40,40,0.46)` | `rgba(0,0,0,0.62)` | Backdrop behind drawers and sheets |
| Pop shadow | `--cae-shadow-pop` | `0 14px 36px rgba(48,40,40,0.18)` | `0 14px 36px rgba(0,0,0,0.5)` | Sheets, toasts, expanded canvases |
| Slide preview night | `--cae-slide-night-bg`, `-panel`, `-ink`, `-muted` | `#141417`, `#24242b`, `#f4f2ec`, `#b8b5ad` | same | Dark slide preview, independent of surface mode |
| Slide preview day | `--cae-slide-day-bg`, `-panel`, `-ink`, `-muted` | `#fffdf7`, `#eee5d3`, `#302828`, `#6e665c` | same | Light slide preview & pastel-tile icon fills |
| Diagram dot grid | `--cae-grid-dot` | `rgba(79,68,184,0.14)` | `rgba(195,206,255,0.16)` | `22px` dot grid on node-diagram stages |
| Diagram lane hues | `--cae-diagram-sky`, `-mint`, `-butter`, `-lilac`, `-gap` | `#3b5fc0`, `#2e7d54`, `#97721a`, `#6a4fd0`, `#c2437f` | `#8dcbff`, `#bfe6c9`, `#ffe08a`, `#d3c3f2`, `#ffc2da` | Swimlane node tints & strokes |

Tints of palette colors (for example phase lanes or tinted nodes) use `color-mix(in srgb, var(--cae-*) N%, transparent)` or `color-mix(in srgb, var(--cae-*) N%, var(--cae-surface))`, never a new hex.

## Typography and content

Use the native system stack for UI and display typography: `"Segoe UI", -apple-system, BlinkMacSystemFont, Roboto, system-ui, sans-serif`. It renders as `Segoe UI` on Windows, San Francisco on Apple devices, and Roboto on Android. Use `JetBrains Mono` / `IBM Plex Mono` / `ui-monospace` (`tabular-nums`) for IDs, hashes, timestamps, receipt references, literal technical values, and lettering inside node-based diagrams (see [Node-based diagrams](#node-based-diagrams)).

| Role | Size / line height | Weight | Use |
|---|---|---|---|
| Display | 2.25rem / 1.12 (`-0.02em`) | `800` | Page title (`h1`), normally one per view |
| Heading | 1.5rem / 1.25 | `700` | Major work area (`h2`) |
| Subheading | 1.125rem / 1.35 | `600–700` | Panel or task title (`h3`) |
| Label | 0.9375rem / 1.3 | `600–700` | Buttons, pills, tabs, chips, field labels |
| Body | 1rem / 1.5 | `400` | Instructions and explanations |
| Supporting | 0.875rem / 1.45 | `400` | Secondary information, not essential warnings |
| Technical data | 0.8125rem / 1.4 | Mono `400` | Provenance, telemetry, and receipt codes |

**Weight discipline.** Text should not shout. Weight `800` is reserved for page titles (the Display `h1` role). Everything else in headings and controls stays `600–700`. Body and supporting text are `400`, with `500` for emphasis inside a sentence; running text is never bold. If every label in a view is heavy, none of them leads, so let size, spacing, and one filled pill carry the hierarchy. Slide, poster, and meme artifacts are content, not interface, and may use heavier display weights.

Use plain language. Name actions by their consequence ("Start visit", "Upload interview", "Send to production"). Do not compress copy into tiny uppercase tags or narrow cards that make one- or two-word line wraps.

## Layout, components, and icon grammar

Use the shared spacing scale: 4, 8, 12, 16, 24, 32, and 48 CSS pixels. Panels use a `20px` (`1.25rem`) radius; single-line controls and status pills use `999px` pill geometry; list/choice cards use `16px`; multi-line clickable link cards (such as chapter or StoryBench jump buttons) use `12px` radius with `10px 14–16px` padding so wrapped titles never distort into ovals. Diagram nodes are the exception at `8px`. Buttons and touch controls remain at least `44px` high with `9–10px` vertical padding. Interactive controls keep a clean `1.5px` edge. Panels and cards have no outline: they separate by surface tone, whitespace, and subtle elevation (`0 6px 14px rgba(48,40,40,0.08)` on hover).

The desktop shell may keep persistent navigation and a purposeful multi-column layout. On phone widths, prioritize the next visit/task and the action needed now, collapse secondary navigation into a clear mobile pattern, stack supporting context, and retain all essential evidence and role boundaries. Verify at 390px and 1440px and test at 200% zoom.

Use the existing Carbon icon library or a consistent installed line-icon library where appropriate. Icons supplement visible text and expose accessible names; do not use emoji or raw Unicode glyphs as interface icons.

### Pill balance

Pills are the signature shape and stay for short single-line controls, tabs, and status. They read best when the layout around them is quiet, so balance them with whitespace and calm neighbors:

- **Room to breathe:** At least `12px` between adjacent pills and `24px` around a pill cluster (from the spacing scale), more on phone widths.
- **One loud pill per cluster:** One filled pill (the primary action or the selected state). The rest are tonal or outlined.
- **Pills carry state, category, or action:** A plain fact beside text, such as a count or a date, stays plain text. Never nest a pill inside a pill or a card inside a card. Long multi-line link labels step down to `12px` rounded buttons instead of `999px` pills.
- **Quiet surroundings:** Prefer text, tonal surfaces, and whitespace around pills over extra borders, icons, or tints.

## Long-form reading

These rules apply to chapters, guides and other Read surfaces. All rules above still hold: no hairlines or stripes, the type scale, coral for focus only and the 44px touch floor.

- **Contents:** a collapsed `<details>` under the subtitle, never a side column. Links are at least 44px high. The current section has an inset tint, a `1.5px` ink ring and `aria-current`.
- **Reading progress:** optional `3px` bar at the top edge in `--cae-action-primary`. It is decorative and hidden from assistive technology.
- **Code blocks:** a raised surface with no outline, the language named in words and a "Copy code" button. Technical data size. Highlight with `--cae-diagram-*` tokens: lilac keywords, sky function names, mint strings, rose (`-gap`) numbers, italic secondary text for docstrings. The button reports the result in words.
- **Tables:** separate rows by surface tone. Below `560px`, stack each row and label each value with its column name.

## Node-based diagrams

These rules apply to any surface that shows steps, states, or systems as connected nodes: show builders, pipelines, StoryBench chapter flows, lifecycles, route plans, and architecture views. A diagram is for reading order and state at a glance. Editing detail belongs beside or cleanly below it, not crammed inside nodes.

### What keeps it clean

1. **A node carries a name and one fact.** A short label and a single sub-line under it (`12 slides · drafted`). Full title, settings, scripts, and buttons live in one shared inspector (a slide-over drawer below `1160px`, or full-width row below wide system maps so detail cards never squeeze into narrow columns).
2. **Position shows structure.** One horizontal swimlane per phase or role, labelled vertically at the left, separated by a dashed hairline. Order runs left to right and wraps within its lane (up to six per row). No heavy boxes around groups.
3. **Color shows category only.** One hue per lane (`--cae-diagram-sky`, `-mint`, `-butter`, `-lilac`): a `12%` tint fill over `--cae-surface` and a `1.5px` stroke of the same hue, with primary ink text. State is shown by icon, word, stroke style, or outline, never by hue alone.
4. **Lines are quiet until they mean something.** Right-angled orthogonal connectors, rounded corners (`8–10px`), small arrowheads. Label only the handoffs that need words (`then bridge`), masked over the line in small mono.
5. **One legend, under the canvas.** It names every hue and line style in use, shows counts where relevant, and category entries can focus that category by dimming the rest.
6. **Few tools, in one place.** Trace path, fit, and zoom sit in one bar at the bottom right. Show a minimap only when part of the diagram is off screen. Optional layers (such as source links) are off by default.

### Geometry and type

| Part | Value |
|---|---|
| Node | `150 × 70px` (up to `166 × 78px` on chapter flows), `8px` radius |
| Spacing | `176px` between node starts, `130px` between lanes |
| Canvas | Main surface with a dot grid at `22px` (`--cae-grid-dot`) |
| Node label | `JetBrains Mono` or `IBM Plex Mono`, 700, `12–12.5px` |
| Node sublabel and edge label | Same family, `9.5` to `11px`, secondary text |
| Zoom | `65%` to `160%`. Fit never goes below `65%`; pan instead |

Sizes are at 100% zoom. Below `78%`, lettering shrinks with the diagram, so never put essential information only in a sublabel. Self-host `JetBrains Mono` (`SIL OFL 1.1` notice travels with it).

### Lines and states

| Meaning | Treatment |
|---|---|
| Next step | Thin helper-text grey |
| Completed path | Solid verified green, heavier |
| Traced / active path | Primary action color, heavier, dashed and flowing |
| Optional input link | Dashed, in the source's hue |
| Skipped | Dashed, faded, with the word `skipped` |
| Missing evidence / blocked | Dashed error stroke (`--cae-diagram-gap`), alert icon, clear word (`missing proof` / `stopped at gate`) |
| Done or locked | Small check or lock icon at the top left |
| Selected | Ink outline offset from the node (`--cae-focus` on `:focus-visible`) |
| Start and end | Green dot with arrow before the first node; double border on the last |

### Interaction

- Nodes are real buttons with an accessible name that includes position, full title, and state. Lines are decorative; order and state must be readable without them.
- Keyboard: left and right follow the sequence, up and down change lane, `Alt` with arrows moves a node on editable canvases, `Escape` leaves trace or full screen.
- Touch: one finger pans, two fingers zoom, tap opens the inspector. Controls keep the `44px` floor, including drag handles whose visible circle is smaller.
- Trace path: pick a start and an end, dim everything else, and state the totals in words.
- Offer an unscaled `44px` list view of the same data, and make it the default below `820px`.

## Actions, statuses, and interaction

Every interactive element has default, hover where available, focus-visible, pressed, disabled, loading, and error behavior. Data-bearing surfaces also distinguish success/verified, pending, blocked, stale, unavailable, and synthetic/demo.

Primary pill actions are reserved for the one consequential next step. Secondary actions use tonal fills or the outlined control edge; destructive actions use the error role and plain confirmation language. The browser holds no canonical state.

A `SIMULATED` pill is a `999px` outline pill with a dashed `1.5px` border, transparent fill, secondary text, and `0.04em` letter spacing. It sits next to the number or result it qualifies. It is not a status color and never shows a score tint.

### Overlays, drawers, and undo

- **One overlay at a time.** Drawers (settings, specs) and sheets (add, pick) share one `--cae-scrim`. Clicking the scrim, pressing `Esc`, or using the visible close button closes the overlay.
- **Focus:** Opening an overlay moves focus inside it and traps `Tab`. Closing returns focus to the control that opened it. Re-rendering a list or inspector keeps focus on the same control.
- **Undo over confirm:** Reversible actions (regenerate, change flavor, reset filters/dials, remove, duplicate) act immediately and offer `Undo` in a toast for several seconds. Use a confirm step only for actions that discard a lot of work (for example replacing a whole show from a blueprint), and state what is lost in plain words.
- **Honest disabled states:** When a primary action is unavailable, keep it focusable with `aria-disabled="true"` and show the reasons as a list beside it. Do not hide the button or leave it silently dead.

## Motion and optional audio

Motion is short (160–220ms), using `cubic-bezier(0.22, 0.8, 0.24, 1)`, interruptible, and tied to real navigation, selection, upload, or verified milestone feedback. The one looping motion allowed is the flow along a path the user has asked to trace or inspect in a diagram; it stops when closed or when `prefers-reduced-motion` is active. Respect `prefers-reduced-motion` in both CSS and JS runtime animations.

Sound is an optional enhancement, not part of the status model. It is off by default, starts only after the operator explicitly enables it, includes an immediately reachable persistent mute/preference, and is limited to meaningful verified events. No autoplay, ambient loop, or sound-only alert.

## Accessibility and governance

Target WCAG 2.1 AA contrast (`>= 7:1` AAA on primary/selected controls) and full keyboard operation. Visible focus uses `--cae-focus` (`#ff7e49`) and is not removed. Controls have names and states for assistive technology; touch targets meet the `44px` minimum; content remains usable at 200% zoom.

Never fabricate research, people, media, business facts, locality signals, revenue, commission, user grants, or completion. Preserve server-derived grants, tenant fencing, canonical runtime state, and evidence lineage.

## Implementation and verification

`apps/web/src/styles/tokens.css` defines the shared CSS vocabulary. `apps/web/src/design-system/carbon.css` maps any retained Carbon primitives onto it. Both field and production entrypoints import the same shared stylesheet. `.impeccable/design.json` is machine-readable metadata checked against the CSS values; it is not another authority.

Run `npm --prefix apps/web run check:design`, `typecheck`, `test`, and `build`.

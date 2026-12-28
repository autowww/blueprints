---
public_publish: true
audience: public
handbook_area: blueprints
learning_level: reference
---

# Forge & planning — naming reference

Quick map of **terms**, **plain meaning**, and **where each is defined** in this blueprint (`blueprints/` repo). Paths are repo-relative from the **blueprints** root.

| Term | Meaning (short) | Where stored / documented |
|------|------------------|---------------------------|
| **Product Spark** | Potentially shippable **product** slice: PoC, MVP, or phased increment — **not** the same as a Forge **Spark** (task). **Aliases** (same meaning, contextual): **release slice**, **product increment**. | [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`process-and-flows.md`](process-and-flows.md) · [`product-manager/forge-product-manager.mdc.template`](product-manager/forge-product-manager.mdc.template) (§ Forge vocabulary) |
| **Meeting** | Scheduled, accountable **team** collaboration (daily sync, refinement, planning, review, retro, Assay Gate). Preferred **public** label for Forge events in prescriptive docs. | [`ceremonies-prescriptive.md`](ceremonies-prescriptive.md) · [`meetings-model.md`](meetings-model.md) · [`foundation-connection.md`](foundation-connection.md) |
| **Meeting delivery mode** | How a meeting is run: **human-only**, **hybrid**, or **Versona-only** (prepare, simulate, synthesize, draft—**not** a substitute for human sign-off on binding decisions). | [`meetings-model.md`](meetings-model.md) |
| **Ceremony** | Blueprint **foundation** term: recurring collaboration mapped to **intent types C1–C6** in [`SDLC.md`](../../SDLC.md). Names the **same** events as **meetings** when describing foundation fit. | [`../ceremonies/ceremony-foundation.md`](../ceremonies/ceremony-foundation.md) · [`ceremonies-prescriptive.md`](ceremonies-prescriptive.md) |
| **Why** (vs **For what**) | **Why** = rationale, motivation, problem framing. **For what** = beneficiary, outcome, target decision, or practical purpose. Keep both distinct in meeting design—do not merge into one vague field. | [`ceremonies-prescriptive.md`](ceremonies-prescriptive.md) (preamble) |
| **Forge iteration** | Delivery cycle (often 1–2 weeks) **inside** a Product Spark; scope and evidence assessed at the boundary. | [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`process-and-flows.md`](process-and-flows.md) |
| **Ore** | Raw, unrefined intake — ideas, problems, opportunities — **before** refinement. | [`process-and-flows.md`](process-and-flows.md) · [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`planning/README.md`](planning/README.md) |
| **Ingot** | Refined, **plannable** work (often story-level) with acceptance criteria. | [`process-and-flows.md`](process-and-flows.md) · [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) |
| **Forge Spark** | Smallest **delivery** unit: executable task (~1–4 h), often **phase-prefixed** (`discover:`, `specify:`, …). Maps to WBS **task**. **Not** an exploration spike. | [`process-and-flows.md`](process-and-flows.md) (§ Spark = Task, exploration spike contrast) · [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`README.md`](README.md) · [`foundation-connection.md`](foundation-connection.md) |
| **Epic execution profile** | **Opt-in overlay** on core Forge: smallest **committed** unit = **Epic** (`M1E3`) at autonomy **L3** with OpenSpec acceptance; agents decompose **runs** inside the Epic — not Charge-visible WBS Tasks. Core Forge **keeps** Spark → Charge. | [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) · [`AUTONOMY-LEVELS.md`](AUTONOMY-LEVELS.md#epic-execution-profile) · [`CONCEPT-MAP.md`](CONCEPT-MAP.md) |
| **Epic** (committed, under profile) | WBS **Epic** grain (`M1E3`) when **under the Epic execution profile**: one OpenSpec change, testable SHALLs, one primary repo, reviewable diff — **Charged** as the daily commitment unit instead of Forge Spark. | [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) · [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) (§ Mapping to WBS) · [`../../../pdlc/templates/WBS.template.md`](../../../pdlc/templates/WBS.template.md) |
| **Charge** (core Forge) | **Today’s** selected **Forge Sparks** (daily commitment) — default delivery profile. | [`process-and-flows.md`](process-and-flows.md) · [`daily/README.md`](daily/README.md) · [`daily/charge.template.md`](daily/charge.template.md) |
| **Charge** (Epic execution profile) | **Today’s** selected **Epics** — same **view, not board** semantics; **not** Sparks on Charge under this profile. | [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) · [`daily/README.md`](daily/README.md) |
| **Spec Flow board** | **Derived Kanban lens** (Intent → Archived) for Epic + OpenSpec work **under the Epic execution profile**; projects WBS + OpenSpec + Charge — drag writes phase, **not** a parallel SoT. Core Forge Spark Charge unchanged. | [`SPEC-FLOW-BOARD.md`](SPEC-FLOW-BOARD.md) · [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) · [`setup/OPENSPEC-ADOPTION.md`](setup/OPENSPEC-ADOPTION.md) |
| **OpenSpec change** (profile) | **1:1** with a **ready Epic** (`M#E#`): `openspec/changes/<slug>/` with Lite spec + scenarios; size gate before Charge; Archive closes the folder — **Archive ≠ Released** | [`setup/OPENSPEC-ADOPTION.md`](setup/OPENSPEC-ADOPTION.md) · [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) |
| **Documentation dual wiki** | **documentation dual wiki** — same-turn pair: **(a)** in-repo / code-adjacent Markdown and **(b)** handbook source that feeds **local derived** HTML. Distinct from **dual-profile** (Spark vs Epic Charge) and Dark Factory dual-wiki trace. | [`SPEC-FLOW-BOARD.md`](SPEC-FLOW-BOARD.md#dual-wiki-documentation) · [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) |
| **Estimation (method)** | **Fibonacci** / **t-shirt** / **token bands**, roll-up Spark → Ingot → Product Spark, **defect multipliers** — owned by **Estimation** Versona (`versona-estimation`); **`docs/requirements/ESTIMATES.md`** + **`forge/estimation/ESTIMATION-RULES.md`**. **PM** consumes sizes for commitments; does not own the method. | [`versona/catalog/discipline/governance/versona-estimation.mdc.template`](versona/catalog/discipline/governance/versona-estimation.mdc.template) · [`../../templates/forge/estimation/ESTIMATION-RULES.template.md`](../../templates/forge/estimation/ESTIMATION-RULES.template.md) · [`planning/README.md`](planning/README.md) |
| **Assay Gate** | Evidence-based **release** decision (market-ready vs code-only, etc.). | [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`product-manager/forge-product-manager.mdc.template`](product-manager/forge-product-manager.mdc.template) · [`../../templates/forge/assay-gate.template.md`](../../templates/forge/assay-gate.template.md) |
| **Quality gate** | **Machine-evaluated** YAML manifest vs golden etalon (DB + disk datapoints); feeds Assay evidence — **not** the human release meeting. | [`QUALITY-GATE.md`](QUALITY-GATE.md) · `forge-platform/schemas/qgate_manifest.v1.schema.json` |
| **Autonomy level (L0–L8)** | **Execution** ladder for governed unattended agent work — unit of delivery, fixed boundaries, human gates. Extended with **maturity grades a–d** (Defined → Operational) and **sub-levels L1.1–L4.3**; notation `L<level>.<sub><grade>` (e.g. `L2.2c in forge-lenses`). **Not** LCDL schema maturity (L0–L4) or standards precedence (L1–L6). | [`AUTONOMY-LEVELS.md`](AUTONOMY-LEVELS.md) · [`AUTONOMY-MATURITY-FRAMEWORK.md`](AUTONOMY-MATURITY-FRAMEWORK.md) (per-project score) · [Platform hub](https://platform.forgesdlc.com/docs-autonomy-levels-index.html) (readiness + reference architecture) |
| **Ember Log** | **Decision** journal — trade-offs, risk acceptance, scope/priority changes (`ember-logs/YYYY-MM-DD.md`). | [`daily/README.md`](daily/README.md) · [`scripts/forge-ember.sh`](scripts/forge-ember.sh) · [`../../templates/forge/ember-log-entry.template.md`](../../templates/forge/ember-log-entry.template.md) · [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) |
| **Day journal** | Dated operational log (e.g. `forge/journal/YYYY-MM-DD.md`) — sessions, outcomes. | [`daily/day-journal.template.md`](daily/day-journal.template.md) · [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) |
| **Exploration spike** / **discipline spike** | Time-boxed **learning**; outcome is evidence + record; **not** a Forge Spark. | [`versona/DISCIPLINE-SPIKE.md`](versona/DISCIPLINE-SPIKE.md) · [`process-and-flows.md`](process-and-flows.md) |
| **Product spike** (informal) | Colloquial: discipline spike on **product/strategy**; use `spike_discipline` + Product Management lens — **not** a fourth official type, **not** a Product Spark. | [`versona/DISCIPLINE-SPIKE.md`](versona/DISCIPLINE-SPIKE.md) §1 |
| **Milestone (`M1`…)** | WBS / roadmap milestone; often aligns with one **Product Spark**. | [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) (§ Mapping to WBS) · [`../../../pdlc/templates/WBS.template.md`](../../../pdlc/templates/WBS.template.md) · [`../../templates/ROADMAP.template.md`](../../templates/ROADMAP.template.md) |
| **Theme / Epic / Story / Task** | WBS hierarchy; **Task** ↔ Forge **Spark** in **core** Forge when using shared IDs (e.g. `M1E1S1T1`). **Under the Epic execution profile**, **Epic** is the committed Charge grain — Story/Task are agent scratch inside the Epic, not Charge rows. | [`planning/PLANNING-FLOW.md`](planning/PLANNING-FLOW.md) · [`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md) · [`../../../pdlc/templates/WBS.template.md`](../../../pdlc/templates/WBS.template.md) · [`product-manager/product-bootstrap-flow.md`](product-manager/product-bootstrap-flow.md) |
| **Product hat** (and other hats) | **Product** vs **Engineering** vs **Challenge** vs **Governance** perspective when deciding. | [`roles.md`](roles.md) · [`versona/catalog/discipline/product/versona-product-management.mdc.template`](versona/catalog/discipline/product/versona-product-management.mdc.template) (baseline) |
| **Versona** | Discipline **virtual persona** (§5 structured concern report when used); templates under `versona/catalog/`. | [`versona/README.md`](versona/README.md) · [`versona/VERSONA-CONTRACT.md`](versona/VERSONA-CONTRACT.md) · [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) |
| **Versona session** | One interaction with a Versona—folder under `forge-logs/versona/<actor>/<session-id>/`; may include several **activities**. | [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) §1 · [`process-and-flows.md`](process-and-flows.md) |
| **Challenge pass** | Informal name for a **§5-shaped** discipline review (pressure-test); one possible session/activity type—not what “Versona” means globally. | [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) §1 · [`versona/VERSONA-CONTRACT.md`](versona/VERSONA-CONTRACT.md) §5 |
| **Forge Product Manager** (agent) | Dialog agent: bootstrap, roadmap → WBS → Product Spark → Sparks → Charge (orchestration). Uses **Roadmap Definition of Ready** before WBS; suggests a Product Management Versona session after roadmap draft. | [`product-manager/forge-product-manager.mdc.template`](product-manager/forge-product-manager.mdc.template) · [`product-manager/product-bootstrap-flow.md`](product-manager/product-bootstrap-flow.md) · [`product-manager/README.md`](product-manager/README.md) |
| **Forge Agent** | Bounded governable agent session under a **ForgeRun**; recorded as **AgentRun** (`arun_*`) with a workcell id. Forge is not an agent. | Forge Platform handbook: [Forge Agent](https://platform.forgesdlc.com/docs/forge-agent.html) · `forge-platform/docs/forge-agent.md` |
| **Forge Campaign** | Multi-repo branch-aware automation under one **ForgeRun**, manifest-driven; distinct from marketing “campaign” and from **Charge** (not a branch). | Forge Platform handbook: [Forge Campaign](https://platform.forgesdlc.com/docs/forge-campaign.html) · `forge-platform/docs/forge-campaign.md` · branching: [`setup/BRANCHING-STRATEGY.md`](setup/BRANCHING-STRATEGY.md) § Forge Campaign automation |
| **Product Management Versona** | **Template scope** (not the global Versona definition): challenge-oriented **product-strategy** pass—strategy, roadmap coherence (incl. roadmap DoR), Product Spark fit, Assay — **not** BA/PM-governance/UX/SE scope. Output adds **Suggested next Versonas** (see [`versona/VERSONA-CONTRACT.md`](versona/VERSONA-CONTRACT.md) §5). | [`versona/catalog/discipline/product/versona-product-management.mdc.template`](versona/catalog/discipline/product/versona-product-management.mdc.template) · [`versona/catalog/workflow/versona-roadmap-gate.mdc.template`](versona/catalog/workflow/versona-roadmap-gate.mdc.template) (optional gate) |
| **`forge-logs/`** | Spark-level notes, DoD, journals; **Versona** sessions under `forge-logs/versona/<actor>/<session-id>/`. | [`process-and-flows.md`](process-and-flows.md) · [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) |
| **Work item kind** (`work_item_kind`) | Session/manifest: e.g. `spark`, `spike_discipline`, `spike_general`. | [`versona/VERSONA-FRAMEWORK.md`](versona/VERSONA-FRAMEWORK.md) · [`../../templates/forge/versona-session.template.md`](../../templates/forge/versona-session.template.md) · [`../../templates/forge/session.manifest.yaml.template`](../../templates/forge/session.manifest.yaml.template) |
| **Tracking spine** (commits ↔ work units) | Methodology-neutral model: contributors, events, linkage — supports traceability alongside Forge. | [`../../templates/sdlc/TRACKING-FOUNDATION.md`](../../templates/sdlc/TRACKING-FOUNDATION.md) · [`foundation-connection.md`](foundation-connection.md) |

## Why vs For what

**Why** = rationale, motivation, problem framing. **For what** = beneficiary, outcome, target decision, practical purpose. In prescriptive meeting design, keep both explicit—do not collapse into one vague “purpose” field. (Summary also appears in the table above.)

## Meetings vs ceremonies vs Versona sessions

These are **not** three competing “object types.” **Meetings** are what goes on the team calendar and carries human accountability. **Ceremonies** are how this blueprint ties those same events to **C1–C6** intents. **Versona sessions** are bounded discipline work (folder under `forge-logs/versona/`, one or more activities)—including challenge passes, drafting, and spikes—not a replacement for daily sync, retro, or gates.

## Seven-phase benchmark vs Forge PDLC (P1–P6)

External literature often uses a **seven-phase** product-development **benchmark** (e.g. discovery → scoping → business case → design/prototype → development → test/validate → launch/learn). Forge **does not** claim a universal seven-phase standard; it publishes **P1–P6** in [`PDLC.md`](../../../pdlc/PDLC.md), with **SDLC** (Discover / Prioritize → … → Release) as the **Build & release engine** nested after P3—see the **SDLC — Build & release** subsection there. The **full** benchmark table and terminology cautions (Release vs Launch, two “discovers,” two “validates”) live in [`PDLC.md` § Benchmark map](../../../pdlc/PDLC.md#benchmark-map-seven-phase-reference). Use the short table below when **comparing** to seven-phase models; avoid implying Forge has exactly seven **public** PDLC phases.

| Benchmark (7-phase style) | Nearest Forge anchor |
|---------------------------|----------------------|
| Discovery | **P1** Discover problem; overlaps **SDLC** Discover / Prioritize when validated work enters the delivery backlog |
| Scoping / screening | **P1** exit / **P2** Validate solution entry |
| Business case / planning | **P3** Plan & Commit |
| Design / prototype | **P2** (prototypes, experiments) + **SDLC** Design (C) |
| Development | **SDLC** Build (D) |
| Test and validate | **SDLC** Verify (E); **P2** evidence for solution fit |
| Launch and learn | **SDLC** Release (F) → **P4** Launch → **P5** Grow |

**Note:** **P6** Sunset, dual-track overlap, and full obligations live in [`PDLC.md`](../../../pdlc/PDLC.md).

## Related

- **Workspace repo abbreviations** (bp, ks, fl, ff, …): [term hub](https://blueprints.forgesdlc.com/sdlc--methodologies-forge-workspace-abbreviations.html) · [`WORKSPACE-ABBREVIATIONS.md`](WORKSPACE-ABBREVIATIONS.md) · [plan-chat bridge](https://blueprints.forgesdlc.com/sdlc--methodologies-forge-workspace-abbreviations-bridges-plan-chat-vocabulary.html)
- Concept matrix, per-concept detailed notes, and term-collision register (expanded): [`CONCEPT-MAP.md`](CONCEPT-MAP.md)
- Lifecycle bridge (Forge ↔ PDLC ↔ SDLC): [`FORGE-SDLC-PDLC-BRIDGE.md`](FORGE-SDLC-PDLC-BRIDGE.md)
- PMI-style phase map (problem → delivery): [`PRODUCT-DELIVERY-FORGE-IPE.md`](PRODUCT-DELIVERY-FORGE-IPE.md)
- Forge package index: [`README.md`](README.md)
- Published overview (external): [forgesdlc.com methodology overview](https://forgesdlc.com/methodology-overview.html)

---

*Blueprint reference — update when planning or Versona contracts change.*

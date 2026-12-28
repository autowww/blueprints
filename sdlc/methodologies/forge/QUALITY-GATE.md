---
public_publish: true
audience: public
handbook_area: blueprints
learning_level: reference
content_id: forge.docs.blueprints.forge.quality-gate
canonical_owner: blueprints
primary_persona: engineering_leader
reader_stage: adopt
maturity: defined
evidence_level: canonical_doc
refresh_policy: on_claim_change
last_reviewed: '2026-08-28'
nav_title: Quality gate — machine-evaluated evidence
---

# Quality gate

## Introduction

A **quality gate** is a **machine-evaluated, YAML-declared** check that compares an actual run (DB rows, on-disk artifacts, metrics) against a **golden etalon** captured from a known-good state. Gates produce structured pass/fail evidence (`forge.qgate_result.v1`) suitable for CI, regression loops, and **Assay Gate** packets — but they are **not** the human release decision itself.

**Grain:** One bounded **subject** per manifest (e.g. one Outlook ingest day, one deploy digest, one website crawl). A gate owns **what** to verify, **how** to re-run it in isolation, and **thresholds** for severity aggregation — not the product UI under test.

**When to adopt:** Use a quality gate when a pipeline has a **repeatable golden day** or **fixture corpus** and you need deterministic proof that a purge + re-ingest (or redeploy) restores DB + disk parity without touching production data.

---

## What a quality gate owns

| Element | Role |
|---------|------|
| **Manifest** (`forge.qgate_manifest.v1`) | Declares subject, lanes, checks, per-message datapoints, severity thresholds |
| **Etalon capture** | Read-only snapshot from production DB + disk → YAML (subjects, sizes, hashes — not full bodies) |
| **Lanes** | How to re-execute: e.g. `disk_rewire` (offline DB wire from golden files) vs `live_owa` (operator Edge re-harvest) |
| **Sandbox** | Isolated `COCKPIT_DATA_DIR` + `COCKPIT_FILES_DIR`; production tree never written |
| **Checks** | Typed rules (`db_row_count`, `subject_parity`, `per_message_expectations`, …) with Kitchen Sink severity |
| **Result** (`forge.qgate_result.v1`) | Per-check pass/fail, threshold violations, contamination guard, workcell-shaped summary |

Schema home: `forge-platform/schemas/qgate_manifest.v1.schema.json` and `qgate_result.v1.schema.json`.

---

## Relationship to other gates

| Term | Relationship |
|------|----------------|
| **Assay Gate** | Human **release** decision with evidence packet. Quality gates **feed** Assay evidence; they do not replace the meeting. |
| **CI quality gate** | Industry term (SonarQube, pipeline `gates:`). Forge **quality gate** is the workspace pattern for **declarative YAML + isolated runner**; map CI steps to `checks[].kind`. |
| **Epic size gate** | Readiness gate for Charging an Epic ([`EPIC-EXECUTION-PROFILE.md`](EPIC-EXECUTION-PROFILE.md)). Different grain — Epic scope, not ingest parity. |
| **KS UX quality gate** | Severity-threshold aggregation over UX findings (`evaluateQualityGate` in Kitchen Sink). Same **threshold vocabulary**; different subject (HTML/UX vs mail ingest). |
| **Lenses deploy gates** | `forge/delivery-pipeline.yaml` `gates[].kind` (http_probe, manual, …). Same **id + kind + required** shape; different runtime (Fleet/Lenses orchestrator). |

**Collision register:** Do not call a human Assay meeting a “quality gate” without disambiguation. Prefer **machine quality gate** or **qgate** in automation docs.

---

## Lanes (example: Outlook day parity)

| Lane | Requires | Steps (typical) |
|------|----------|-----------------|
| `disk_rewire` | Sandbox only | Seed golden dirs → purge DB day → import from manifest (one row per `message_identity_key`) → promote titles → reseed files → check |
| `live_owa` | `COCKPIT_OUTLOOK_LIVE`, operator Edge CDP | Seed empty files → purge → `run-day-hour-chunk-ingest` → check (`.eml` hash checks relaxed to size-only) |

Default lane is declared in the manifest (`lanes.default`). **Unexercised** lanes report `skipped`, never `passed`.

---

## Manifest sketch

```yaml
schema: forge.qgate_manifest.v1
id: cockpit.outlook.day-parity
subject: { kind: outlook_day, day: '2026-06-01', account_id: 4 }
lanes:
  default: disk_rewire
  disk_rewire:
    steps: [seed_golden_files, purge_db_day, import_golden_from_manifest, promote_titles_from_disk]
checks:
  - { id: DB.ROW_COUNT, kind: db_row_count, severity: blocker, expect: 48 }
  - { id: PARITY.SUBJECT, kind: subject_parity, severity: critical, expect: { matches: 48 } }
  - { id: MSG.DATAPOINTS, kind: per_message_expectations, severity: major }
messages:
  - { identity_key: '…', subject: '…', eml_bytes: 1234, eml_sha256: '…', files: 9, dir_bytes: 45678, … }
```

---

## Runner and workcell

- **Capture:** `scripts/qgate-capture-etalon.py` (product repos)
- **Run:** `scripts/qgate-run.py --manifest forge/qgates/….qgate.yaml --lane disk_rewire`
- **Future workcell:** `qgate_runner` in `forge-workcells` consuming `forge.workcell_request.v1` — see [Platform quality lane](https://platform.forgesdlc.com/docs-quality-lane.html) unification section.

---

## Anti-patterns

- Running the gate against **production** `COCKPIT_DATA_DIR` / `files/` (always use sandbox + contamination guard).
- Storing **full message bodies** in the etalon YAML (use key datapoints only).
- Treating **import-by-Message-ID dedupe** as sufficient for UI-dup days (one row per `message_identity_key` required).
- Claiming **Assay Gate passed** because a machine qgate passed (human release still required).

---

## Related

- [`ARTIFACT-AND-DECISION-MODEL.md`](ARTIFACT-AND-DECISION-MODEL.md) — artifact classes and evidence
- [`CONCEPT-MAP.md`](CONCEPT-MAP.md) — concept matrix
- [`ceremonies-prescriptive.md`](ceremonies-prescriptive.md) — Assay Gate ceremony
- Forge Cockpit handbook — `docs/handbook/system/quality-gates.md` (operator runbook)

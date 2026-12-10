<!--
Copyright (c) 2026 JG Systems Consulting Ltd. All Rights Reserved.
See LICENSE for terms.
-->

# Changelog — JGS SysML v1 PRO Skills

## 0.3.0 - 2026-12-10

Removed the migration skills from this pack. jgs-v1-migrate-read, jgs-v1-migrate-write, and jgs-v1-cross-model now live in the standalone jgs-magic-migration-pro-skills repository. This pack ships only jgs-v1-import-requirements. Staging now emits full skill bodies (the fetch_skill stub mechanism is retired) and aborts unless the migration repo holds the promoted skills.

## 0.2.0 — 2026-09-11

Minor release. Adds the migration write phase, completing the v1→v2 story:
import → inventory → write → cross-model.

**Added:**

- `jgs-v1-migrate-write` — build the v2 model from the live v1 model: packages, part
  definitions/usages, requirement definitions/usages. User-approved plan before any write;
  find-before-create duplicate protection; v1 requirement IDs re-applied in v2 as join keys;
  v1→v2 ID map with repair-on-rerun; migration manifest with created/skipped/failed accounting.

**Changed:**

- Workflow docs now show four phases (import, inventory, write, cross-model)
- `install.py` header corrected: PRO pack, not Free Skills distribution

## 0.1.1 — 2026-09-09

Patch release. The three PRO skills are unchanged from 0.1.0; this cycle hardens the
release payload around them.

**Added:**

- Root `CITATION.cff` with the version and release date generated from the build, so citations cannot drift
- GitHub issue forms: Bug Report for malformed or incorrect tool output, plus an issue chooser that routes security reports to the private advisory path

**Changed:**

- `RELEASE-INFO.txt` records the intended release tag (`v0.1.1`) instead of an internal source SHA

## 0.1.0 — 2026-06-18

Initial release. Paid companion to jgs-magic-sysmlv1-read-skills.

**Skills included (3):**

- `jgs-v1-import-requirements` — import requirements from legacy Word / PDF / Excel documents into CATIA Magic as Requirement blocks (write-tier)
- `jgs-v1-migrate-read` — v1→v2 migration read phase; complete structural inventory of a SysML v1 model (read-only, PRO)
- `jgs-v1-cross-model` — cross-model gap analysis comparing satisfied v1 requirements against v2 element presence (read-only, PRO)

Each skill carries a Common-Mistakes / tool-gotchas table and a dependency-honesty callout for the
bridge tools it uses.

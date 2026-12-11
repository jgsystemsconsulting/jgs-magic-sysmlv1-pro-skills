---
name: jgs-v1-import-requirements
description: 'Import requirements from legacy Word, PDF, or Excel documents into CATIA Magic SysML v1 as Requirement blocks. Processes section by section with user checkpoints. PRO tier required. Trigger: user says "import legacy requirements", "load requirements from [doc]", "recreate requirements from [file]".'
bridges: [v1]
---
<!--
Copyright (c) 2026 JG Systems Consulting Ltd. All Rights Reserved.
See LICENSE for terms.
-->

# jgs-v1-import-requirements

Import requirements from legacy documentation into CATIA Magic SysML v1 as Requirement blocks.

**Tier required:** PRO (`enable_writes(secret)` must succeed)

---

## Step 0 — Liveness and target package

Call `mcp__jgs-sysmlv1__ping`. If it fails, stop and tell the user the bridge is not reachable.

Ask the user:
> "Where should I import the packages? Options:
> 1. Model root (default)
> 2. An existing package — provide the package name"

**If model root chosen:**
- Call `mcp__jgs-sysmlv1__get_root_package` to obtain `target_package_id`.
- Do not call `find_by_name` or `find_by_qualified_name`.

**If existing package chosen:**
- Call `mcp__jgs-sysmlv1__find_by_name` with the user's package name.
- `find_by_name` is model-wide and returns up to 50 results. If result count equals 50, warn: "Results may be truncated" and ask the user for a more specific name. Loop back and re-run this lookup with the narrower name before proceeding to the branches below — never branch on a possibly truncated result list.
- If no results: report "Package not found. Please check the name and try again." Stop.
- If one result: use that element's ID as `target_package_id`.
- If multiple results: `find_by_name` returns only id, name, type, and ownerId (no qualified name). For each match call `mcp__jgs-sysmlv1__get_qualified_name(element_id=<match id>)`. Present all matches by qualified name. Ask user to select one. Then call `mcp__jgs-sysmlv1__find_by_qualified_name` with the selected qualified name to obtain the confirmed `target_package_id`.

---

## Phase 1 — Document Parsing (no model writes)

Ask the user to paste the document content, or describe what they've attached.

Parse the content using the rules below to produce a list of sections. Each section has:
- `section_name` — becomes the CATIA Magic package name (spaces removed)
- `requirements` — list of `{req_id, req_text}` pairs
- `warnings` — list of strings describing skipped items

### Parsing rules by format

**Excel / CSV:**
- Each sheet = one section. Section name = sheet name.
- If a sheet contains multiple logical tables separated by blank rows, each table = a sub-section (name = sheet name + table index, e.g. `Interfaces_T1`).
- Scan column headers: first column header matching `id`, `req`, or `ref` (case-insensitive) -> ID field. Then scan for the text field (first header matching `text`, `requirement`, or `shall`) among the remaining columns only — a column already assigned as the ID field is never also the text field, even if its header (e.g. `Requirement ID`) matches both scans.
- Rows with empty text cells are skipped with warning: `"Row N: no text — skipped"`.

**Word / PDF (numbered requirements):**
- Numbered detection takes precedence over prose — a numbered paragraph is never re-processed by the prose rule even if it contains "shall".
- Paragraphs whose first token matches `^\d+\.\d+\.\d+` (3 or more dot-separated numbers) are requirement entries.
- Paragraphs whose first token matches `^[A-Z]{1,5}[-_]?\d{3,5}` (e.g. `REQ-001`, `SRS-0042`) are requirement entries.
- For Word/PDF input: all other numbered paragraphs with 1–2 numeric parts (e.g. `3.2`) are section headings.
- The most recent heading before each requirement becomes its section name. Requirements before the first heading go into a `Preamble` section. If the document has no headings at all, everything goes into one section named after the document (or `Requirements` if no title is available); SECTION_CODE then derives from that name.

**Word / PDF (prose):**
- Section headings become package names. For uploaded files with formatting metadata, bold or heading-styled lines are reliable signals. For pasted plain text, all-caps lines are the only reliable heading signal — treat them as section boundaries.
- Paragraphs containing "shall", "must", or "is required to" are candidate requirements.
- IDs auto-assigned per the ID assignment rules below.

### ID assignment rules

| Situation | Rule |
|---|---|
| Paragraph starts with `^[A-Z]{1,5}[-_]?\d{3,5}` | Use that token as `req_id` |
| Paragraph starts with `^\d+\.\d+\.\d+` (hierarchical) | Reformat by joining the numeric parts with `-`, zero-padding every part after the first to 3 digits: `3.2.1` -> `SEC3-002-001`, `3.2.1.4` -> `SEC3-002-001-004` |
| No ID present (prose) | Auto-assign `<SECTION_CODE>-NNN` (NNN = 001, 002, …) |
| Duplicate `req_id` (within this run) | Skip second occurrence; log `duplicate-skipped-<req_id>` |

**SECTION_CODE derivation for prose IDs:**
1. Strip all non-alphanumeric characters from the section heading.
2. Take the first 5 characters of the result, uppercase.
3. If the result is empty (e.g. heading was `"--- §§§ ---"`), use `SEC<N>` where N is the section's position in document order (1-based).
4. If two or more headings produce the same SECTION_CODE, append the section's document-order position: `INTER1`, `INTER2`, `INTER3`, …

### Extraction output table

After parsing, display:

```
Section                      Package name              Reqs   Warnings
─────────────────────────────────────────────────────────────────────
1. Introduction              Introduction              0      Skipped (no requirements found)
2. System Requirements       SystemRequirements        43     2 skipped (no text boundary)
3. Interface Requirements    InterfaceRequirements     18     0
4. Safety Requirements       SafetyRequirements        12     1 skipped (duplicate ID REQ-201)
─────────────────────────────────────────────────────────────────────
Total                                                  73     3 skipped

Proceed section by section? Sections with 0 requirements will be skipped. (y/n)
```

If the user says **n**, stop. No model writes have occurred.

---

## Phase 2 — Chunked Write Loop

Take the write secret from the `JGS_V1_WRITE_SECRET` environment variable. Never invent a secret and never print it. If the variable is not set, stop and tell the user to set `JGS_V1_WRITE_SECRET` before running this skill.

Call `mcp__jgs-sysmlv1__enable_writes(secret=<write secret>)` once before the loop begins. If `enable_writes` returns an error or indicates insufficient licence tier, stop immediately and tell the user: "Write permission could not be enabled. Verify your PRO licence is active and the bridge is running." Do not proceed into the loop. Do not call it again per section unless a write-permission error occurs mid-loop (see error handling below).

For each section where `requirements` count > 0. For each section where `requirements` count == 0, log it in the manifest as `auto-skipped-empty` and continue without entering the loop body.

### Step 1 — Conflict pre-check

Call `mcp__jgs-sysmlv1__find_by_name` with `name=<section_name>`.
- `find_by_name` is model-wide and matches by substring — inspect results for a match whose `name` exactly equals `<section_name>` and whose `ownerId` equals `target_package_id`. Partial-name matches are not conflicts.
- If a child of `target_package_id` already has the same name, report:
  > "A package named `<section_name>` already exists under the target. Choose: **skip** this section / **rename** (will create `<section_name>-imported`) / **abort** run."
  - skip → log `user-skipped`, continue loop
  - rename → use `<section_name>-imported` as the package name, continue
  - abort → log `user-aborted` for the current section and for every remaining unprocessed section, write manifest, call `mcp__jgs-sysmlv1__save_project`, stop

### Step 2 — Create package (pre-batch)

```
mcp__jgs-sysmlv1__create_package(name=<section_name>, parent_id=<target_package_id>)
```

Capture the returned `package_id`.

> **Note:** This call is outside the batch. If `commit_batch` later fails, this package will remain in the model as an empty package. Cleanup requires ENTERPRISE `delete_element`. This is accepted behaviour.

### Step 3 — Begin batch

```
mcp__jgs-sysmlv1__begin_batch()
```

Capture the returned `batch_id`. You must pass this exact value to `commit_batch`.

### Step 4 — Write requirements (between begin_batch and commit_batch)

For each `{req_id, req_text}` in the section:

```
element_id = mcp__jgs-sysmlv1__create_element(
    parent_id=<package_id>,
    name=<req_id>,
    element_type="Requirement"
)

mcp__jgs-sysmlv1__set_requirement_id(
    element_id=<element_id>,
    req_id=<req_id>
)

mcp__jgs-sysmlv1__set_requirement_text(
    element_id=<element_id>,
    text=<req_text>
)
```

**Parameter names are exact — do not substitute synonyms:**
- `create_element` → `element_type` (NOT `type`)
- `set_requirement_id` → `req_id` (NOT `id`)
- `set_requirement_text` → `text`

**The element name (`name=<req_id>`) is intentional.** Requirements are navigable by ID in the CATIA Magic tree. The full text lives in the `text` tagged value, not in `name`.

**Error handling inside the batch:** If any of the three calls above fails:
1. If the error is a write-permission error: call `mcp__jgs-sysmlv1__enable_writes(secret=<write secret>)` once and retry that specific call. If the retry also fails, treat as a tool error.
2. For any other failure (including a failed retry): do NOT call `commit_batch`. Log `tool-error-<req_id>` in the manifest. Prompt:
   > "Tool error on `<req_id>` in section `<section_name>`. Choose: **skip** this section / **abort** run."
   - skip → call `mcp__jgs-sysmlv1__abort_batch(batch_id=<batch_id>)` to roll back the active batch, log `tool-error-<req_id>`, continue to next section
   - abort → call `mcp__jgs-sysmlv1__abort_batch(batch_id=<batch_id>)` to roll back the active batch, log `tool-error-<req_id>` for the current section and `user-aborted` for every remaining unprocessed section, write manifest, call `mcp__jgs-sysmlv1__save_project`, stop

An active batch must always be closed before the next section begins. Leaving it open makes the next `begin_batch` fail with a batch-already-active error.

### Step 5 — Commit

```
mcp__jgs-sysmlv1__commit_batch(batch_id=<batch_id>)
```

If `commit_batch` fails, log `batch-failed-<section_name>` in the manifest. Prompt:
> "Batch commit failed for `<section_name>`. The package was created but no requirements were written. Choose: **skip** to next section / **abort** run."
- skip → continue to next section. Do not begin a new batch while the failed batch may still be active. If the next `begin_batch` returns a batch-already-active error, call `mcp__jgs-sysmlv1__abort_batch(batch_id=<batch_id>)` first, then begin again.
- abort → log `batch-failed-<section_name>` for the current section and `user-aborted` for every remaining unprocessed section, write manifest, call `mcp__jgs-sysmlv1__save_project`, stop. On a batch-already-active commit failure the batch may still be open. Call `mcp__jgs-sysmlv1__abort_batch(batch_id=<batch_id>)` before saving when that error is reported.

### Step 6 — Report and checkpoint

Report: `✓ <section_name> — <N> requirements written.`

Prompt:
> "Continue to next section? (y / skip / abort)"

- **y** → continue loop
- **skip** → log `user-skipped` for the next unprocessed section, continue loop at the section after it
- **abort** → the current section is already committed and reported as done. Log `user-aborted` for every remaining unprocessed section (no entry when none remain), write manifest, call `mcp__jgs-sysmlv1__save_project`, stop.

---

## After the loop

Call `mcp__jgs-sysmlv1__save_project`.

Write the manifest file (see format below).

---

## Manifest format

Write as Markdown to the same directory as the source document. If the document was pasted (no file path), write to the current working directory. If that directory is read-only, fall back to the user's home directory and report the actual path used.

Filename: `import-manifest-<YYYYMMDD-HHMMSS>.md`

```markdown
# Import Manifest — <source document name>
Generated: <YYYY-MM-DD HH:MM:SS>

## Completed sections
| Package name            | Requirements written | Status |
|-------------------------|----------------------|--------|
| SystemRequirements      | 43                   | done   |
| InterfaceRequirements   | 18                   | done   |

## Skipped / aborted sections
| Section name            | Reason                        |
|-------------------------|-------------------------------|
| Introduction            | auto-skipped-empty            |
| SafetyRequirements      | user-aborted                  |

Reason codes: auto-skipped-empty | user-skipped | user-aborted | tool-error-<req_id> | duplicate-skipped-<req_id> | batch-failed-<section_name>

## SECTION_CODE map (prose-extraction runs only)
| SECTION_CODE | Original heading          |
|---|---|
| INTER1       | Interface Requirements    |
| INTER2       | Interface Control Reqs    |

## Extraction warnings
- REQ-201 (SafetyRequirements): duplicate ID — second occurrence skipped
- Row 7 in SystemRequirements: no text — skipped
```

---

## Known constraints — read these before every run

- `find_by_name` is always model-wide (cannot be scoped). Returns up to 50 results. Warn if count == 50.
- `create_element` uses `element_type=` (not `type=`).
- `set_requirement_id` uses `req_id=` (not `id=`).
- `set_requirement_text` uses `text=`.
- `begin_batch` returns a `batch_id`. Pass it exactly to `commit_batch` and to `abort_batch` when a write in the batch fails.
- `enable_writes(secret)` takes the write secret from `JGS_V1_WRITE_SECRET`. Call it once before the loop. Re-call once on write-permission error, then stop retrying.
- Sections with 0 requirements are logged `auto-skipped-empty` in the manifest. They never enter the write loop.
- `create_package` is pre-batch. A failed commit leaves an empty package. Cleanup = ENTERPRISE `delete_element` (out of scope for this skill).
- `list_diagrams` is not used — no diagram creation in scope.
- Do not call `enable_dangerous_writes` — this skill is PRO tier only.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `create_element` called with `type=` | The parameter is `element_type=` — `type=` is silently ignored/rejected |
| `set_requirement_id` / `set_requirement_text` wrong arg names | Use `req_id=` and `text=` respectively (not `id=`) |
| Losing the `batch_id` between `begin_batch` and `commit_batch` | `begin_batch` returns a `batch_id` — pass it exactly to `commit_batch`; do not assume an implicit batch |
| Creating the package inside the batch | `create_package` is pre-batch — a failed commit leaves an empty package (cleanup is ENTERPRISE `delete_element`, out of scope) |
| Retrying `enable_writes` in a loop | Call `enable_writes(secret)` once before the loop (secret from `JGS_V1_WRITE_SECRET`); re-call once on a write-permission error, then stop. Never call `enable_dangerous_writes` (PRO tier only) |
| Skipping a section after an in-batch tool error without closing the batch | Call `abort_batch(batch_id=...)` before the next section. An open batch blocks the next `begin_batch` |
| Presenting `find_by_name` matches by qualified name from the find results | `find_by_name` returns no qualified name. Call `get_qualified_name(element_id=...)` per match first |
| `find_by_name` result of exactly 50 treated as complete | It is model-wide and capped at 50 — warn at 50 and use `find_by_qualified_name` for an exact target |

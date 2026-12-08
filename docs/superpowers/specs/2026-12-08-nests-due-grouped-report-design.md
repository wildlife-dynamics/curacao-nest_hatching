# Nests Due Hatching: one Word report per beach, and config cleanup

Status: design approved by the user on 2026-12-08. Not built yet.
Handoff files (local, untracked): `.claude/nests-due-handoff/` in this worktree.

## Why
The Word report was built on its own path from the ungrouped data: a second map, table and counts that repeated work the dashboard already does per group. That second map also forced a second set of map settings onto the config page. Reusing the dashboard's per-group outputs removes the duplicate work and the duplicate settings.

## Goals
- One standalone Word report per group, following the dashboard's grouper. File name `{safe(group)}_nests_due_hatching_report.docx`, e.g. `Porto_Marie_PM_nests_due_hatching_report.docx`.
- No grouper means one report, `nests_due_hatching_report.docx`, with no subtitle under the title.
- Reports are built from the dashboard's per-group outputs (map, nests-due table, counts). Nothing is computed twice.
- One map config on the config page (Nests Map).
- Status colours named and tied to their status.

## Non-goals
- No change to the dashboard layout.
- Turtle Monitoring and Turtle Care stay as they are.

## Approaches considered
- **A. A separate report per group, tied to the grouper (picked).**
- B. One merged report with a summary page and a section per beach (the lion-guardians pattern). Not picked: the user wants the reports to follow the grouper one-to-one.

## Report layout (approved; do not redesign)
The exact formatting is in `.claude/nests-due-handoff/spike_per_group_docx2.py`. The approved samples are in `.claude/nests-due-handoff/approved-sample-docx/`.
- All pages landscape, 0.75" margins on every side, one section.
- **Page 1 (cover):**
  - Logo and title (24pt).
  - Group name subtitle, only when grouped: 15pt, grey `595959`, not bold.
  - Period and Generated date.
  - Key Statistics table at the full 9.5" width: three equal columns, cell padding 80/80/180/180 twips, centred, vertically centred.
- **Page break → page 2:** "Nests Map" heading, then the map PNG 9.5" wide (16:9, from `html_to_png` of the dashboard map).
- **Page break → page 3:** "Nests Due for Hatching" table.
  - The original 15 columns, headers, order and sort (Overdue first).
  - The original TableGrid lines. No shading, no colour coding.
  - Fixed layout. Widths `[w * 9.5 / 10.3 for w in [0.6, 0.8, 0.85, 0.75, 0.85, 0.65, 0.6, 0.7, 0.6, 0.7, 0.6, 0.7, 0.6, 0.7, 0.6]]` inches.
  - Cell padding 50/50/60/60 twips, 8pt text, line spacing 1.1, vertically centred.
  - Header row repeats on each page, and rows don't split across pages.
- Rejected after trying, so don't reintroduce:
  - Portrait pages.
  - Colour coding, or a grey header.
  - "All beaches" wording.
  - Joining the triangulation columns.
  - Content-sized column widths.
  - A 0.5" table section.
  - Horizontal-only borders.

## Config form (approved)
The approved rjsf preview is `.claude/nests-due-handoff/rjsf-preview-approved.json`. Its Nests Colormap section is hand-written until ext-curacao 0.0.13 exists.

**Order:**
1. Workflow Details
2. Data Source
3. Time Range
4. Set Groupers
5. Fetch Nest Events
6. Base Maps
7. Nests Colormap
8. Nests Map
9. Report Template Path

This is done with a top-level `uiSchema.ui:order` override, already in `spec.yaml`.

**Set Groupers:** no default; the old default of Beach is removed. The choices stay Beach and Location.

**Nests Colormap (option A):** four fixed, named colour-picker rows.
- Rows, with defaults:
  - Overdue `#e53e3e`
  - Due Within 2 Weeks `#dd6b20`
  - Active `#38a169`
  - Unknown `#718096`
- No title (the "Status Colors" label is dropped). Description: "One color per nest status."
- Always four rows: no add, no bin.
- Schema: an array with tuple `items` (each item has a status title and a default), `minItems`/`maxItems` 4, and `uiSchema` `ui:widget: color` on each item and `ui:options.displayLabel: false`.
- Option B (a colour list with bins) was rejected: its rows can't be named, and deleting a row shifts the colours.

**Nests Map:**
- Visible fields, one after another: Max Zoom (17), Legend Placement (bottom-left), Scale Bar Placement (bottom-right). The placement fields offer the four corners.
- Everything else sits under one Advanced section (the `nests_layer` fields): Scatter Radius, Scatter Opacity, Stroked, Scatter Line Color, Scatter Line Width, Tooltip Columns.
- `legend_style: null` is set on the draw step so the map gets no second Advanced box.

**Word Report:** no form section. Report Template Path stays where it is, under Advanced.

## Changes to build
- **ext-curacao 0.0.13** (wd-partner-tasks, release tag `curacao-v0.0.13`):
  - **Per-group report:** `generate_nests_due_report` renders one report per group.
    - Inputs: the group name, plus that group's map PNG, table and counts.
    - It writes a unique file name per group, instead of the fixed hash name.
    - It applies the approved template and table formatting.
  - **Status colour map task:** a new task takes the four status colours by position and calls `apply_color_map` with a dict `{status: colour}`.
    - It validates that exactly four colours are given.
    - Bug it fixes: today, with a list of colours, `apply_color_map` gives colours out in the order statuses first appear in the data, so a status's colour changes from run to run.
  - **Zoom fix in `compute_fitted_view_state`:** drop the extra `+log2(650/256)` zoom (about +1.34 levels).
    - It makes far-apart nests fall off the map. Porto Marie's map currently shows no nests because of it.
- **Workflow spec** (curacao-nest_hatching):
  - **Remove** the Word Report group's own layer, view state, map, table and count tasks.
  - **Add:**
    - `html_to_png` over the per-group dashboard maps.
    - `groupbykey` over each group's map PNG, table and counts.
    - `mapvalues` over `generate_nests_due_report`.
  - **Swap** `apply_qualitative_color_map` for the new status colour task, and add the Nests Colormap rjsf overrides above.
  - **Keep** the Nests Map changes already in `spec.yaml`.
  - **Template:** the group-name subtitle (`{%p if beach_name %}`) and the page breaks, as in the spike.
  - **Compile:** recompile with `bash dev/recompile.sh --update`, never `--clobber` alone, then run and verify.
  - **Push** to PR wildlife-dynamics/curacao-nest_hatching#3 on branch `zak/nesting-report-updates`. No Claude attribution, explicit `git add` paths, never `.claude/`.

## Current state of the files
- `spec.yaml` (uncommitted) has:
  - No default grouper.
  - Legend and scale `set_string_var` tasks wired into both draw steps, with `legend_style: null`.
  - Tooltip Columns under Advanced.
  - The `ui:order` override.
- The earlier shared point and outline settings were reverted; a backup is `.claude/nests-due-handoff/spec.shared-config.bak.yaml`.
- The compiled package files are still from that reverted shared-config compile (4.0.0) and need recompiling: restore `VERSION.yaml` and `pixi.lock` from HEAD (3.3.0), then run `--update`.
- `param.yaml` is restored to HEAD.

## Left to the builder
- What happens with an empty group: no report is written for it.

## Build notes (2026-12-08)
- **Colour pickers:** the compiler's JSON Schema check rejects a fixed-row list (`items` given as a list), so the four colours are four separate fields: Overdue, Due Within 2 Weeks, Active, Unknown. They sit in a "Nests Colormap" section and feed `apply_fixed_color_map` as a list.
- **Empty status counts:** the Overdue and Due-soon counts run on an empty group and give 0. Skipping them left a group with no Overdue nests short of report inputs.
- **Map zoom:** ext-curacao 0.0.14 fits the zoom to the 1280×720 map the report renders. 0.0.13's fit left the all-nests map zoomed out to Bonaire.
- **Workflow ext version:** ext-curacao 0.0.14, not 0.0.13.

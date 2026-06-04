# App UI Kit

This kit is a runnable browser example for applying the macOS Updates design
system to a modern product/workspace surface. It uses the refreshed editorial
direction: floating pill navigation, large rounded canvas, script proof strip,
browser-style report window, terminal script motion, consent panel,
and editable command composer.

## Structure

- `index.html`: browser entry that loads React, Babel, `../../colors_and_type.css`,
  each component file, and renders `window.App`.
- `components/App.jsx`: composes the full product-like interface.
- `components/Sidebar.jsx`: floating product navigation and primary CTA.
- `components/AssistantsList.jsx`: compatibility role that delegates to the
  category rail.
- `components/CategoryRail.jsx`: source-backed category modules with counts and
  consequence summaries.
- `components/OperationRow.jsx`: reusable plan row with risk, path/command,
  size, rollback, and decision state.
- `components/MessageBubble.jsx`: compact report/status component for info,
  safe, review, and dangerous states.
- `components/ChatArea.jsx`: main workspace role that composes the report
  window, animated terminal, and status messages.
- `components/ReportArea.jsx`: browser-style plan/report window.
- `components/ConsentBar.jsx`: explicit action panel for apply decisions.
- `components/InputBar.jsx`: compatibility input role that delegates to the
  command composer.
- `components/CommandComposer.jsx`: safe command starter for analysis and plan
  generation.

## Usage Workflow

1. Open `ui_kits/app/index.html`.
2. Use it as a layout and component reference for landing-page proof sections
   and app-shell prototypes.
3. Keep the role split: navigation, category rail, report area, operation rows,
   terminal proof, command composer, and consent panel.
4. Replace sample rows only with source-backed categories, paths, commands, or
   honest placeholders.
5. Preserve `SAFE`, `REVIEW`, `DANGEROUS`, `Analyze`, `Plan`, `Apply`, and
   `Quarantine` vocabulary.

## Design Notes

- The shell matches the preview cards: pale outer page, rounded canvas, faint
  grid, and high-contrast system type.
- Risk colors are always paired with labels.
- The primary action remains `Run a safe analysis` until the user has a plan.
- Animated terminal lines show sequence and consequence; do not animate away
  risk state.
- `DANGEROUS` rows are blocked, not selectable.
- Native commands without quarantine rollback are visibly marked.
- Unknown sizes are shown as `Unknown`, not invented values.

## Source Basis

Relevant source snapshots:

- `context/local-code/macOS_cleanup/files/DESIGN.md`
- `context/local-code/macOS_cleanup/files/design_system/components.md`
- `context/local-code/macOS_cleanup/files/docs/ux_dx_safety_model.md`
- `context/local-code/macOS_cleanup/files/dev-sync/INDEX.md`
- `source_examples/dev_sync_core.py`

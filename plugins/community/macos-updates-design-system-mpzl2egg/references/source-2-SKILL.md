---
name: macos-updates-design-system
description: Source-backed Open Design system for macOS Updates, a modern editorial safety-first macOS cleanup product with light/dark themes, animated terminal proof, Analyze/Plan/Apply flow, risk labels, and rollback-aware cleanup.
user-invocable: true
---

# macOS Updates Design System Skill

Use this skill when generating landing pages, product prototypes, report views,
operator workspaces, consent panels, or documentation surfaces for the
`macOS Updates` / `macOS_cleanup` product.

## What's inside

- `README.md`: package guide, product context, source map, preview manifest, and
  reuse workflow.
- `DESIGN.md`: canonical design-system rules for color, type, spacing, layout,
  components, motion, copy, and anti-patterns.
- `colors_and_type.css`: CSS-ready OKLCH tokens, light/dark themes, motion
  classes, and reusable base components.
- `preview/`: focused review cards for palettes, typography, spacing,
  components, risk model, brand asset handling, and terminal motion.
- `assets/`: current asset notes and proposed macOS-like terminal/script SVG
  mark. No source binary assets were captured.
- `source_examples/`: preserved source-backed examples copied from local intake
  snapshots.
- `ui_kits/app/`: runnable React/Babel app kit with floating nav, report window,
  animated terminal, consent panel, and command composer.
- `context/`: bounded local source evidence and intake notes.

`build/` and `fonts/` are not present because the evidence did not include
runtime icons or font files. If future evidence captures them, read and preserve
those folders before generating new artifacts.

## Source context

The design system is based on the linked local folder:

- `/Users/mk/Dev_Env/macOS_cleanup`

Read these evidence files before creating a new artifact:

- `context/source-context.md`
- `context/local-code/macOS_cleanup.md`
- `context/local-code/macOS_cleanup/files/DESIGN.md`
- `context/local-code/macOS_cleanup/files/design_system/tokens.css`
- `context/local-code/macOS_cleanup/files/design_system/components.md`
- `context/local-code/macOS_cleanup/files/design_system/copy_system.md`
- `context/local-code/macOS_cleanup/files/docs/ux_dx_safety_model.md`

Also inspect the attached visual inspiration screenshots in the project root
for the current art direction: pale shell, rounded editorial canvas, pill nav,
large black/white type, framed product windows, compact terminal-like brand
marks, and animated proof modules.

## When to use

Use it for:

- Premium minimalist landing pages for technical macOS users.
- Light and dark product pages showing how cleanup scripts work.
- App shells showing cleanup categories, report rows, plans, and consent state.
- Risk summaries using `SAFE`, `REVIEW`, and `DANGEROUS`.
- Documentation pages explaining protected paths, dry-run behavior, quarantine,
  restore manifests, and generated report files.
- Reviewable UI kits for future product surfaces.

Do not use it for unrelated macOS brands, generic cleaner products, or playful
consumer utility surfaces. This system is premium and modern, but still
conservative about destructive actions.

## How to use

1. Read `README.md`, then `DESIGN.md`.
2. Import `colors_and_type.css` into the artifact.
3. Inspect `preview/colors-theme-light.html`,
   `preview/colors-theme-dark.html`, and
   `preview/components-terminal-motion.html` before making product pages.
4. Inspect the relevant `preview/*.html` card for the component or token area.
5. Use `source_examples/` for concrete implementation terms and workflow
   patterns.
6. For app prototypes, start from `ui_kits/app/index.html` and compose the
   provided components rather than making a generic static mock.
7. Keep product vocabulary stable: `Analyze`, `Plan`, `Apply`, `SAFE`,
   `REVIEW`, `DANGEROUS`, `Quarantine`, `Restore`, and `Purge`.
8. Use honest placeholders such as `--` and `Unknown` when source values are not
   known.

## Design System Highlights

- Modern editorial shell: pale grey outer page, rounded canvas, faint grid,
  floating pill navigation, and large direct headlines.
- First-class light and dark versions.
- Animated terminal windows show sequence and consequence: analyze, write plan,
  classify risk, prepare quarantine.
- Script proof strips and terminal windows use the accent gradient sparingly.
- Risk colors are labels first and decoration never.
- Product visuals should show credible plan rows, commands, report paths,
  protected data, and rollback state.
- Primary CTA copy should describe the immediate safe action, such as
  `Run a safe analysis`.
- Never imply one-click deletion of everything.
- Never claim Mail, keychains, browser profiles, documents, identity files,
  SSH/GPG keys, or signing certificates are automatically cleaned.
- Never call quarantine a backup.

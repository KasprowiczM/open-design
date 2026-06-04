# macOS Updates Design System

Reusable Open Design package for `macOS Updates`, a safety-first macOS cleanup
and maintenance product backed by the `macOS_cleanup` source repository. This
workspace uses the linked local source evidence under
`context/local-code/macOS_cleanup/` and the attached visual inspiration
screenshots to define a modern editorial product system with light/dark themes
and animated terminal proof modules.

## Product Overview

`macOS Updates` is the polished product name for the `macOS_cleanup` source
repository: a professional macOS maintenance utility for developers, power
users, and careful operators. The product is not a one-click cleaner. Its trust
model is visible sequence and consequence:

The tool helps users inspect cleanup candidates, understand protected data
boundaries, generate report and plan files, and apply only the scope they have
approved.

- `Analyze`: read-only scan and reporting.
- `Plan`: structured cleanup candidates with risk, consequence, size, and
  rollback information.
- `Apply`: guarded execution only after explicit approval.
- `Quarantine / Restore`: rollback path for supported user-scope removals.

Primary UI surfaces:

- Premium landing pages for technical macOS users.
- Light and dark product pages.
- Animated script/terminal demonstrations.
- Analyze / Plan / Apply app workspaces.
- Report, plan, journal, restore manifest, and risk summary views.
- Consent panels and protected-path explainers.

Core capabilities evidenced by README/package/source files:

- Protected path rules for Mail, keychains, browser profiles, documents,
  identity files, SSH/GPG keys, and signing assets.
- Risk classes `SAFE`, `REVIEW`, and `DANGEROUS`.
- Report files, plan JSON, journal JSONL, and restore TSV outputs.
- Bash 3.2-compatible macOS operation and Python dev-sync helpers.
- Conservative copy rules that avoid fake storage metrics and one-click-clean
  framing.

## Product Context

The current art direction is modern, editorial, and simple: pale grey outer
shells, large rounded canvases, faint construction grid lines, pill navigation,
huge system-sans headlines, and framed browser/terminal/report windows. Use
animated terminal lines and report-progress proof strips to show how scripts work,
but keep every risk consequence explicit.

Primary design surfaces:

- Premium landing pages for technical macOS users.
- Light and dark product pages.
- Animated script/terminal demonstrations.
- Analyze / Plan / Apply app workspaces.
- Report, plan, journal, restore manifest, and risk summary views.
- Consent panels and protected-path explainers.

## Source Context

Primary source folder:

- `/Users/mk/Dev_Env/macOS_cleanup`

Bounded intake evidence:

- `context/source-context.md`
- `context/local-code/macOS_cleanup.md`
- `context/local-code/macOS_cleanup/files/DESIGN.md`
- `context/local-code/macOS_cleanup/files/design_system/README.md`
- `context/local-code/macOS_cleanup/files/design_system/tokens.css`
- `context/local-code/macOS_cleanup/files/design_system/components.md`
- `context/local-code/macOS_cleanup/files/design_system/copy_system.md`
- `context/local-code/macOS_cleanup/files/design_system/landing_page_brief.md`
- `context/local-code/macOS_cleanup/files/docs/ux_dx_safety_model.md`
- `context/local-code/macOS_cleanup/files/docs/agents/security.md`
- `context/local-code/macOS_cleanup/files/dev-sync/dev_sync_core.py`

Visual direction references:

- `mpzj8by4-Screenshot-2026-06-04-at-15.28.59.jpg`
- `mpzj8by5-Screenshot-2026-06-04-at-15.29.10.jpg`
- `mpzj8by6-Screenshot-2026-06-04-at-15.29.17.jpg`
- `mpzj8by7-Screenshot-2026-06-04-at-15.29.26.jpg`
- `mpzj8by7-Screenshot-2026-06-04-at-15.29.33.jpg`

No GitHub repository was linked for this run. No source image assets, runtime
icons, wordmarks, or font files were found in the linked local folder, so this
package includes a generated macOS-like terminal SVG mark proposal instead of
fabricated binary brand assets.

## Package Contents

- `DESIGN.md`: canonical design-system rules and product posture.
- `colors_and_type.css`: reusable OKLCH color, typography, spacing, shape,
  light/dark, state, motion, and base component tokens.
- `SKILL.md`: agent-usable skill entry for future Open Design projects.
- `PROVENANCE.md`: evidence notes, intake method, and asset findings.
- `assets/README.md`: asset inventory and guidance for future real assets.
- `assets/macos-updates-mark.svg`: generated macOS-like terminal/script brand
  proposal because no source binary mark was captured.
- `source_examples/`: preserved source-backed examples copied from intake
  snapshots.
- `preview/`: focused review cards for tokens, brand, components, themes, and
  animated terminal proof.
- `ui_kits/app/`: runnable React/Babel app kit using the design tokens.
- `context/`: original bounded evidence notes and snapshots.

`build/` is intentionally absent because no runtime build icons or installer
assets were present in the evidence. If future intake captures files such as
`context/.../files/build/icon.png`, preserve them under a root `build/`
directory byte-for-byte and update this guide.

## Preview Manifest

Review these focused cards in the Design System tab:

| Preview path | What to inspect | Demonstrates |
|---|---|---|
| `preview/colors-primary.html` | Outer shell, canvas, accent lanes, proof gradient | `--bg`, `--canvas`, `--surface`, `--accent`, `--accent-2`, `--accent-3` |
| `preview/colors-theme-light.html` | Light editorial product page and report window | Pale shell, white canvas, pill nav, script proof strip, report rows |
| `preview/colors-theme-dark.html` | Dark theme terminal/product proof | `.theme-dark`, terminal contrast, risk chips in dark mode |
| `preview/typography-specimens.html` | Large display type, body copy, mono evidence | System display/body stacks, mono paths and commands |
| `preview/spacing-tokens.html` | Section rhythm and compact evidence spacing | `--space-*`, editorial spacing scale |
| `preview/spacing-radius.html` | Control, card, window, and pill radii | `--radius-md`, `--radius-xl`, `--radius-2xl`, `--radius-pill` |
| `preview/spacing-shadows.html` | Soft depth for panels, windows, terminals | `--shadow-soft`, `--shadow-raised`, `--shadow-terminal` |
| `preview/components-buttons.html` | Primary, secondary, and proof-action buttons | CTA language, pill buttons, accent budget |
| `preview/components-inputs.html` | Consent-oriented command inputs | Editable command preview, default-no consent posture |
| `preview/components-risk-model.html` | Risk pills, workflow steps, protected data list | `SAFE` / `REVIEW` / `DANGEROUS`, protected-path promise |
| `preview/components-terminal-motion.html` | Animated terminal sequence and timeline | `od-terminal-reveal`, dry-run script flow, risk sequence |
| `preview/brand-assets.html` | Proposed macOS-like terminal mark, wordmark, and documented asset status | `assets/macos-updates-mark.svg`, CSS `.od-brand-mark`, future `build/` contract |

Keep this manifest synchronized with the actual preview HTML files whenever
previews are added, renamed, or removed.

## Reuse Workflow

1. Read `DESIGN.md` for product posture, safety vocabulary, component rules,
   motion, copy, and anti-patterns.
2. Import `colors_and_type.css` into the first stylesheet of the artifact.
3. Inspect the preview card closest to the output surface you are making.
4. Use `preview/colors-theme-light.html`,
   `preview/colors-theme-dark.html`, and
   `preview/components-terminal-motion.html` when making product pages.
5. Use source examples when you need source-backed wording, workflow structure,
   or implementation patterns.
6. For app-like prototypes, start from `ui_kits/app/index.html` and its
   components.
7. Keep `Analyze`, `Plan`, `Apply`, `SAFE`, `REVIEW`, `DANGEROUS`, and
   `Quarantine` unchanged unless source docs change.

## Source-backed Design Highlights

- Modern editorial product look: large type, rounded canvases, faint grid,
  floating pills, browser windows, and terminal proof modules.
- Light and dark themes are first-class.
- Risk colors are labels first and decoration never.
- Product visuals should show credible plan rows, commands, report paths,
  protected data, and rollback state.
- CTAs must be exact: `Run a safe analysis`, `Start with dry-run`, or
  `Generate cleanup plan`.
- Unknown sizes stay `--` or `Unknown`; never invent reclaimed storage metrics.
- Quarantine is rollback, not backup.

## Maintenance Notes

Run package audit after structural changes:

```bash
node /Users/mk/Dev_Env/open-design/apps/daemon/bin/od.mjs tools connectors design-system-package-audit --path . --fail-on-warnings
```

If the daemon wrapper variables are available in a future run, use the setup
command form from `context/source-context.md` instead.

## Provenance

Formalized by Open Design from candidate 42ce2982-2b49-4337-873f-76a3001aa62b.

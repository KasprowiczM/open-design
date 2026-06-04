# Assets

No real source image assets, runtime icons, wordmarks, tray icons, installer
icons, avatars, or font files were captured for this package.

Use `preview/brand-assets.html` for the proposed CSS wordmark and
`macos-updates-mark.svg`. Treat the mark as a design proposal, not source
evidence.

The proposed mark should feel like a polished macOS utility icon: rounded
squircle, dark terminal pane, prompt chevron, script cursor, and protected
checkpoint. Do not replace it with broom, sparkle, trash, rocket, or generic
report-sheet imagery.

If future intake captures real assets:

1. Copy source runtime/build assets byte-for-byte into root `build/` with their
   original filenames and path intent.
2. Copy convenience aliases into `assets/` only after preserving `build/`.
3. Put font files in `fonts/` and bind them in `colors_and_type.css`.
4. Update `README.md`, `SKILL.md`, `PROVENANCE.md`, and
   `preview/brand-assets.html`.

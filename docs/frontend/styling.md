# Styling

Components use CSS Modules, with native CSS nesting. All global styles are imported via `frontend/src/styles/index.css`.

Custom properties have two layers in `frontend/src/styles/variables/`:

- `primitives/` - raw design tokens (colors in OKLCH, spacing scale, typography, etc.)
- `semantics/` - purpose-mapped tokens that reference primitives (e.g. `--surface-primary: var(--twilight-indigo)`)

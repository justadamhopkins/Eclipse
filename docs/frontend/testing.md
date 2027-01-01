# Testing

Run from `frontend/`.

## Vitest

```bash
pnpm test                         # Run all tests
pnpm test --reporter=verbose      # Run with verbose output
pnpm test path/to/file.test.ts    # Run a single test file
```

## Storybook

The repo has no `.storybook/` config yet, which these commands need.

```bash
pnpm sb:dev      # Start Storybook on port 6006
pnpm sb:build    # Build Storybook static output
```

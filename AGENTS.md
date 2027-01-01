# AGENTS.md

Eclipse is a personal portfolio monorepo: a Next.js app in `frontend/` and a standalone Sanity Studio in `studio/`.

Use pnpm. Run from the repo root:

```bash
pnpm dev:frontend
pnpm dev:studio
pnpm lint:fix
pnpm typecheck
pnpm prettier:fix
```

Leave AI attribution out of commit messages.

## Read before you start

- Committing: [Git workflow](docs/git-workflow.md)
- Adding or moving frontend code, imports or env vars: [Frontend architecture](docs/frontend/architecture.md)
- Writing CSS: [Styling](docs/frontend/styling.md)
- Running or writing tests and stories: [Testing](docs/frontend/testing.md)
- Any Sanity work, in either package: [Sanity index](docs/sanity/README.md)

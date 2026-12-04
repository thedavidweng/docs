# site

- Run `mise run gate` before every push (`hk.pkl` enforces this on `pre-push`).
- Keep this single root `AGENTS.md`; never add `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, or `.clinerules`.
- Standards baseline: `thedavidweng/home` (`docs/standards.md`).
- Skills (reference only; install project-level via `npx skills add <pkg> -a codex`): `mattpocock/skills` (engineering/review), `emilkowalski/skills` (design/UI/motion), `thedavidweng/skills` (maintenance).

## Commands

- Install dependencies: `bun install --frozen-lockfile`
- Dev server: `bun run dev`
- Lint: `bun run lint`
- Unused exports/deps: `bun --bun run knip --no-progress`
- Build (with agent files & sitemap): `bun run build`
- Sync docs from upstream CLI repos: `bun run sync-docs --source=/path/to/repos`

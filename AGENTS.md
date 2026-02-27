# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Antigravity Kit (UI UX Pro Max) is an AI-powered design intelligence toolkit with two main components:

1. **Python Search Engine** (`src/ui-ux-pro-max/scripts/`) — BM25 + regex hybrid search over CSV databases. Zero external Python dependencies (stdlib only). Runs with `python3`.
2. **CLI Installer** (`cli/`) — TypeScript/Node.js CLI (`uipro-cli`) that installs the skill into user projects. Built with `bun build`.

### Running the components

- **Python search** (no setup needed): `python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain>` — see `CLAUDE.md` for full usage.
- **Design system generation**: `python3 src/ui-ux-pro-max/scripts/search.py "<query>" --design-system -p "ProjectName"`
- **CLI build**: `cd cli && bun run build` — outputs to `cli/dist/index.js`.
- **CLI test**: `node cli/dist/index.js init --ai claude --offline` (run from a temp directory to avoid modifying the repo).

### Non-obvious caveats

- **bun is required** for the CLI build step (`bun build`). It is installed at `~/.bun/bin/bun`; ensure `$HOME/.bun/bin` is on `PATH`.
- **No formal test suite exists** — there are no test scripts in `package.json` or test frameworks configured. Verify functionality by running the Python search and CLI init commands manually.
- **No linter configured** — neither ESLint nor any Python linter is set up in this repo. TypeScript type-checking can be done with `cd cli && npx tsc --noEmit`.
- **CLI uses `package-lock.json`** — use `npm install` (not yarn/pnpm) for the `cli/` directory.
- **Sync before publish**: If you edit files in `src/ui-ux-pro-max/`, copy them to `cli/assets/` before building the CLI (see `CLAUDE.md` sync rules).

# AGENTS.md

This repository contains **Mission Control**, a single Next.js 15 app located in `mission-control/` (not the repo root). See `README.md`, `CONTRIBUTING.md`, and `CLAUDE.md` for product details, data schemas, and agent protocols.

## Cursor Cloud specific instructions

- **The app lives in `mission-control/`, not the repo root.** All `pnpm` commands (`dev`, `build`, `lint`, `test`, `tsc --noEmit`, `verify`) must be run from `mission-control/`. The only `package.json` and lockfile are there.
- **Toolchain:** Node 22 + pnpm 10 (matches `.github/workflows/ci.yml`). Dependencies are installed by the update script (`pnpm install --frozen-lockfile`).
- **Run the dev server** with `pnpm dev` (from `mission-control/`); it serves UI + API routes on `http://localhost:3000`. Use a background/tmux session since it is long-running. Standard commands are documented in `README.md` and `CONTRIBUTING.md`.
- **No database or external services are required** to run or test the core product. All data is stored in local JSON files under `mission-control/data/` — these files are git-tracked and are the shared source of truth for both the UI and agents.
- **Data files are runtime state.** Clicking "Load Demo Data" in the UI (or hitting write API routes) mutates `mission-control/data/*.json`. Revert these with `git checkout -- mission-control/data/` before committing so test runs don't pollute the repo.
- **API auth is open on localhost.** `MC_API_TOKEN` / `NEXT_PUBLIC_MC_API_TOKEN` are optional; when unset, API requests pass through. Write endpoints (POST/PUT) validate `Origin` for CSRF protection — send `-H "Origin: http://localhost:3000"` when testing writes via `curl`.
- **Lint passes with warnings** (unused-vars) — these are expected and non-blocking; CI treats them as warnings.
- **Optional, not needed for env setup:** the autonomous daemon (`pnpm daemon:start`) and one-click task execution require the `claude` CLI; Field Ops adapters (X, Ethereum, Reddit, etc.) require per-service credentials in the encrypted vault. None of this is required to run/test the core app.

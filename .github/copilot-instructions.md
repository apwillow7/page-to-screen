<!--
  Purpose: Provide concise, repo-specific guidance to AI coding agents (Copilot/GPT).
  This file is intentionally short — update the placeholders below after you inspect
  the repository so future agents can act without human clarification.
-->
# Copilot / AI Agent Instructions

Purpose: Help AI agents quickly discover the project's architecture, developer workflows,
and project-specific conventions so they can produce focused, correct changes.

Short summary (update after scanning the repo):
- Repository state: empty (no source files detected). Fill this with the high-level
  architecture (e.g., static site, Node + API, Python service, monorepo) once known.

What to do first (discovery checklist):
- Look for `package.json`, `pyproject.toml`, `requirements.txt`, `Dockerfile`, `docker-compose.yml`,
  `Makefile`, `index.html`, and `README.md` to determine stack and commands.
- If found, copy the authoritative run/build/test commands and paste them under **Build & Run**.
- Identify primary directories (examples: `src/`, `frontend/`, `backend/`, `public/`, `tests/`) and
  add them to **Big Picture**.

Sections to populate (examples provided):

1) Big Picture
- One-sentence architecture: e.g., "Single-page React app (`frontend/`) served static files from `public/`, backend API in `api/` (Express, `package.json`)."
- Data flow: specify how data moves between components (e.g., browser -> `api/` -> database).
- Key files: list files that succinctly show structure (e.g., `package.json`, `src/index.js`, `api/server.js`).

2) Build & Run (copy exact commands)
- Install: e.g., `npm install` or `pip install -r requirements.txt` (paste exact file paths).
- Start dev server: e.g., `npm run dev` (point to the `scripts` entry in `package.json`).
- Build production: e.g., `npm run build` or `docker build -t myapp .`.
- Tests: e.g., `npm test` or `pytest tests/` (include any required env vars or secrets file names).

3) Tests & Debugging
- Test locations: where tests live (e.g., `tests/`, `__tests__/`).
- How to run headless tests or end-to-end tests and any flaky-test notes.
- Debugging tips: special environment variables, common breakpoints, or log locations.

4) Conventions & Patterns (project-specific)
- Example patterns to document: e.g., "UI components live under `components/` and use CSS Modules",
  or "database migrations live under `migrations/` and use `alembic`".
- Commit/message conventions, branch naming, or PR checklist if present.

5) Integrations & External Dependencies
- Note external services, API keys, and how to mock them locally (e.g., `AUTH_URL`, `STRIPE_KEY`).
- Describe cross-repo hooks or submodule links, if any.

6) When to ask for human guidance
- If a change touches build pipelines, deployment manifests, or secret handling, ask a maintainer.

Minimal example entry to replace placeholders (paste after discovery):
- Big Picture: "React SPA in `frontend/` + Express API in `api/`; shared types in `shared/`."
- Build & Run: "`cd frontend && npm ci && npm run dev` — API: `cd api && npm ci && npm run start:dev`."

Notes for contributors (agents): be conservative with CI/CD, do not change `Dockerfile` or deployment
configs without an explicit maintainer sign-off; add tests for behavior changes and run the project's
test suite locally before opening a PR.

If you (human) want me to fill this in: either add source files to the repo or allow an agent scan. After
the code is present, update the **Short summary** and the concrete entries under the sections above.

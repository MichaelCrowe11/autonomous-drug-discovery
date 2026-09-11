# autonomous-drug-discovery

Repository shell from August 2025 with an Apache 2.0 license, a lint and test toolchain in package.json, a committed node_modules tree, and a broken submodule pointer for Crowe-Logics-DeepResearchServer; it holds no drug discovery code.

## Status

archived

Development stopped on 2025-08-18 (`git log`: 2 commits, 2025-08-16 and 2025-08-18). On 2026-09-11 the toolchain installed but had nothing to run: `npm test` found no test files and `npm run lint` found no ESLint config. The code is kept for reference.

What does not work:

- `Crowe-Logics-DeepResearchServer` is a git submodule pointer (mode `160000`, commit `95e21ff`) with no `.gitmodules` file, so no URL exists to fetch it. The directory is empty in every clone. `REPOSITORY_GUIDELINES.md` describes files inside it (`main.py`, `models.py`, `package.json`, `Dockerfile`, `docker-compose.yml`, `config/state-regulations.json`, `test-finance-mcp.js`, `test-cannabis-tools.ts`) that are not in this repository.
- CI (`.github/workflows/ci.yml`) runs `npm ci`, `npm run build` and `pip install -e` inside that empty directory. Both runs failed (push to `main` 2025-08-18, Dependabot PR 2025-09-09).
- `node_modules/` is committed: 4,969 of the 4,976 tracked files, about 104 MB.
- `npm test` (`vitest run`) exits 1: "No test files found". `npm run lint` (`eslint .`) exits 2: "ESLint couldn't find an eslint.config.(js|mjs|cjs) file".
- Dependabot PR #1 (vite bump, 2025-09-09) is open and unmerged.
- There is no application code: the tracked files outside `node_modules` are `LICENSE`, `REPOSITORY_GUIDELINES.md`, `package.json`, `package-lock.json`, `.github/workflows/ci.yml` and `.github/prompts/rerpo prompt.prompt.md`.

## Install and first run

Not maintained. No supported install path.

Tried on 2026-09-11 with Node 26.5.0 and npm 11.17.0, in a scratch copy of `package.json` and `package-lock.json` so the committed `node_modules` was left untouched:

    npm ci
    added 189 packages in 2s

    npm test
    RUN  v3.2.4
    No test files found, exiting with code 1

    npm run lint
    ESLint: 9.33.0
    ESLint couldn't find an eslint.config.(js|mjs|cjs) file.

Not run: anything in `Crowe-Logics-DeepResearchServer` (empty), the CI steps that depend on it, and `@ai-sdk/openai` (the only runtime dependency; no code imports it).

## What runs today

Nothing is maintained. The only dependency that is not dev tooling is `@ai-sdk/openai@2.0.15`, and no file in the repository imports it.

## Limits

- Not a drug discovery tool, model, dataset or result. Nothing in this repository analyses, screens, ranks or proposes any compound, and nothing here supports a claim about any substance's safety or effect. The name is the only thing that mentions the subject.
- `REPOSITORY_GUIDELINES.md` describes a finance MCP server, cannabis tooling and a state regulations file. None of that code is present, and nothing here gives legal, financial or regulatory guidance.
- If a key is supplied to `@ai-sdk/openai`, requests go to OpenAI. No code does so today. No data handling promise is made.
- No secrets are committed. No `.env` file is tracked.

## License and contact

Apache License 2.0 (see `LICENSE`). `package.json` has no license field.

Contact: michael@crowelogic.com

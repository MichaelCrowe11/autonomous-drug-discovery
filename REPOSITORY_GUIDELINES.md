# Repository Guidelines

## Project structure

- `Crowe-Logics-DeepResearchServer/` – MCP servers and deployment assets
  - `main.py`, `models.py` – Python MCP server (OpenAI Vector Store + Flask/SQLAlchemy)
  - `package.json`, `tsconfig.json`, `Dockerfile`, `docker-compose.yml` – TypeScript MCP server (Node 18+/20)
  - `config/state-regulations.json` – domain configuration
  - `server/db.ts` – server-side utility code
  - `deploy/`, `aws-deploy/` – Docker/AWS infra (Terraform, ECS, scripts)
  - Tests and scripts: `test-finance-mcp.js`, `test-cannabis-tools.ts`, `test-health.sh`


## Build, test, and development commands

- TypeScript MCP (from `Crowe-Logics-DeepResearchServer/`):
  - Install: `npm install`
  - Dev (watch): `npm run dev` (tsx runs `src/index.ts`)
  - Build: `npm run build` (tsup -> `dist/`)
  - Start: `npm start` (runs `dist/index.js`)
  - Docker (optional): `docker compose up -d` (exposes 3000; nginx optionally on 80/443)
- Python MCP (from `Crowe-Logics-DeepResearchServer/`):
  - Env (Python 3.11): install deps via uv (recommended) or pip
    - uv: `uv sync`
    - pip: `pip install fastmcp flask flask-migrate flask-sqlalchemy openai psycopg2-binary sqlalchemy uvicorn`
  - Run: `python main.py` (SSE on `0.0.0.0:8000`)


## Coding style & naming

- TypeScript: 2-space indent, ES modules, strict TS enabled. Prefer `kebab-case` for files, `camelCase` for functions/vars, `PascalCase` for types/classes.
- Python: 4-space indent, PEP 8 conventions. Modules/files `snake_case`.
- Lint/format: No ESLint/Prettier configured in this repo; use your editor defaults or add them in a separate PR.


## Testing guidelines

- Test files live alongside the server: `test-*.js/ts` and shell tests.
  - Node tests: `node test-finance-mcp.js`, `tsx test-cannabis-tools.ts`
  - Health script: `bash test-health.sh`
- Coverage: not enforced; include happy-path plus 1–2 edge cases for new tools.


## Commit & pull request guidelines

- Commit messages: use Conventional Commits (e.g., `feat: add zapier webhook tool`, `fix: handle empty vector search`).
- PRs should include:
  - Clear description and motivation, linked issues (e.g., `Closes #123`).
  - Local test steps and expected output; attach logs/screens for server endpoints.
  - Updates to docs/config examples when env vars or behavior change.


## Security & configuration tips

- Never commit secrets. Use `.env`/secrets managers. Required vars commonly include:
  - Node: `OPENAI_API_KEY`, `VECTOR_STORE_ID`, `ELEVENLABS_API_KEY`, `NOTION_API_KEY`, `ZAPIER_WEBHOOK_URL`
  - Python: `OPENAI_API_KEY`, `DATABASE_URL`, `VECTOR_STORE_ID`
- For AWS/ECS: validate Terraform/Task Definitions and Nginx config before deploy; run `docker compose` locally to smoke test.

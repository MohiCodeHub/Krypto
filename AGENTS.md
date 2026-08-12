# AGENTS.md

## Cursor Cloud specific instructions

Krypto is one product with two dev services (see `README.md` for architecture). npm is the package manager; each service has its own `package.json`/lockfile (no workspace root). Dependencies are installed by the startup update script (`npm --prefix backend install`, `npm --prefix frontend install`).

Services and how to run them (start each in its own long-lived shell, e.g. tmux):

| Service | Dir | Dev command | Port | Notes |
|---|---|---|---|---|
| Backend API | `backend/` | `npm run dev` | 3002 | Express + `tsx watch`. Auto-spawns the MCP memory server (stdio subprocess) — do NOT start it separately. `GET /api/health`, `POST /api/chat`. |
| Frontend | `frontend/` | `npm run dev` | 5173 | Vite; proxies `/api` → `http://localhost:3002` (hardcoded in `vite.config.ts`). |

Non-obvious caveats:

- Port alignment matters: the Vite proxy targets `http://localhost:3002`, but the backend defaults to port **3001** when `PORT` is unset. Create `backend/.env` from `backend/.env.example` (it sets `PORT=3002`) before starting the backend, or export `PORT=3002`. Otherwise the frontend cannot reach the API.
- `OPENAI_API_KEY` is required for `POST /api/chat` (and thus the whole chat flow). Without it `/api/health` reports `keyConfigured: false` and `/api/chat` returns HTTP 500. Provide it as a Cursor secret (injected as an env var); the backend reads `process.env.OPENAI_API_KEY`. `dotenv` does not override existing env vars, so the injected secret wins even if `backend/.env` still holds the placeholder. The literal placeholder `your-openai-api-key-here` is treated as "not configured".
- There is no separate lint step. The type gate is `npm run typecheck` (backend, `tsc --noEmit`) and `npm run build` (frontend runs `tsc && vite build`).
- No database, Docker, or other backing services are needed. State is plain Markdown in `agent/*.md`; the `remember` tool appends to `agent/memory.md`. The README mentions `backend/Dockerfile`, but it is not present in the repo.

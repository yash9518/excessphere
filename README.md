# ExecSphere

A sandboxed remote code execution platform — submit source code in a supported
language, and it runs inside an isolated Docker container with resource limits,
streaming status/output back over SSE.

**Stack:** Node.js/TypeScript monorepo (npm workspaces) — Express API, a worker
that launches sandbox containers via the Docker socket, a React/Vite frontend,
Postgres for job state, and Redis as the job queue.

```
apps/api      REST API — submit jobs, poll status, SSE event stream
apps/worker   Picks jobs off the queue, runs them in sandbox containers
apps/web      React UI (Vite + nginx in production)
packages/     shared-types, repository (Postgres), event-bus (Redis)
docker/images Sandbox Dockerfiles (python:3.12-slim, gcc13)
docker/compose docker-compose.yml for the full stack
scripts/      migrate.ts, seed-dev-data.ts
```

## Prerequisites

- Docker + Docker Compose
- Node.js >= 22 and npm

**If you're on Windows:** run everything from inside **WSL2**, with the project
copied into the WSL filesystem (e.g. `~/projects/execsphere`) — not from a
Windows path like `/mnt/c/Users/...`. npm workspace symlinks created on the
Windows filesystem bake in absolute Windows paths, which break once they cross
into the Linux build container. See [Troubleshooting](#troubleshooting) below
if you hit `Cannot find module '@execsphere/...'` errors during a Docker build.

## Setup

```bash
npm install

# Build the sandbox execution images (what submitted code actually runs inside)
docker build -t execsphere/python:3.12-slim docker/images/python
docker build -t execsphere/cpp:gcc13 docker/images/cpp

# Build and start the full stack (postgres, redis, api, worker, web)
docker compose -f docker/compose/docker-compose.yml build --no-cache
docker compose -f docker/compose/docker-compose.yml up -d

# Apply the database schema
DATABASE_URL=postgres://execsphere:execsphere@localhost:5432/execsphere npm run migrate

# Optional: seed some dev data
DATABASE_URL=postgres://execsphere:execsphere@localhost:5432/execsphere npm run seed
```

Then open:
- Web UI — http://localhost:5173
- API — http://localhost:3000

Check everything's healthy:
```bash
docker compose -f docker/compose/docker-compose.yml ps
```
You should see `postgres`, `redis`, `api`, `worker`, and `web` all `Up`.

## Smoke-test mode (no Docker/Postgres/Redis)

For quick local iteration without standing up the full stack, in-memory
fallbacks are available:
```bash
USE_IN_MEMORY_REPOSITORY=true USE_IN_MEMORY_EVENT_BUS=true USE_LOCAL_SANDBOX=true npm run dev:api
USE_IN_MEMORY_REPOSITORY=true USE_IN_MEMORY_EVENT_BUS=true USE_LOCAL_SANDBOX=true npm run dev:worker
npm run dev:web
```
Warning: `USE_LOCAL_SANDBOX=true` runs submitted code **directly on your host**, not
inside a container. Fine for testing your own code, not safe for untrusted input.

## Known limitations

- "Recent Jobs" in the UI is in-memory per browser tab only — it's not
  persisted or fetched from the server. Job records themselves *are* persisted
  in Postgres (`jobs` table), but there's currently no `GET /api/v1/jobs`
  list endpoint or frontend code to read history back after a refresh/new tab.
- The design doc's Phase 4 and Phase 5 are not implemented yet.

## Troubleshooting

**Docker build fails with `Cannot find module '@execsphere/shared-types'`
even though the package builds successfully:**
Usually means `node_modules` workspace symlinks were generated on Windows and
got copied into the Linux build context with Windows-absolute-path targets
(`C:/Users/.../packages/shared-types`), which don't resolve inside the
container. Fix: delete `package-lock.json`, move the project into the WSL2
filesystem (not a `/mnt/c/...` path), delete any stray `node_modules`
directories, and rebuild with `--no-cache`.

**Worker fails with `relation "workers" does not exist`:**
Migrations haven't been applied yet — run the `npm run migrate` command above
against `localhost:5432` (not the in-container `postgres` hostname).

**Worker fails with `can't open file '/sandbox/main.py': No such file or
directory`:**
The `worker` service's workspace volume must be a real host bind mount at an
identical path on both sides (`docker-compose.yml`), not a named Docker
volume — the worker launches sandbox containers as *siblings* via the mounted
`docker.sock`, so any `-v` path it passes is resolved by the **host** Docker
daemon, not the worker container's own filesystem view.

**Sandbox execution fails with `Permission denied`:**
The worker writes job source files as root; the sandbox image runs as a
non-root `sandbox` user. `apps/worker/src/workspace/workspaceManager.ts`
writes files as `0o644`/directories as `0o755` for exactly this reason —
if this regresses, check that hasn't been tightened back down.

**Web UI returns nginx 404s on `/api/...` calls:**
The Vite dev-server proxy in `vite.config.ts` only applies to `npm run dev`.
The production nginx image needs its own reverse-proxy config
(`apps/web/nginx.conf`) forwarding `/api` and `/metrics` to the `api`
service — check it's being copied into the image in `apps/web/Dockerfile`.
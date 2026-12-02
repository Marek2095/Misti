# MST-003 · Run both apps in Docker

**Epic:** Foundation · **Type:** Chore · **Estimate:** 2 sessions
**Pattern:** Containers, multi-stage images, configuration by environment
**Depends on:** MST-002

## User story

As a developer, I want the API and the web app to run in Docker containers that talk to
each other, so that what runs on my laptop is exactly what will run on the server.

## What you will learn

- What an **image** and a **container** are, and how a `Dockerfile` builds an image.
- **Multi-stage builds:** build with every tool, ship only what is needed to run.
- How to build one app of an npm-workspaces monorepo in Docker.
- **Docker Compose:** several containers, one command, and a private network between
  them.
- "Build once, run anywhere": the same image, configured from outside.

## The board

```
misti/
├── .dockerignore                 what never enters an image
├── compose.yaml                  local: api + web, one command
└── apps/
    ├── api/Dockerfile            → image misti-api
    └── web/
        ├── Dockerfile            → image misti-web
        └── next.config.ts        (edit: standalone output)
```

```
your browser ──► localhost:3000 ──► [ web container ] ──► http://api:3001 ──► [ api container ]
                                    └──────────── Compose network: "api" is a hostname ─────┘
```

Inside the Compose network, a container reaches another by its **service name**. The
web app calls `http://api:3001`, not `localhost`: inside a container, `localhost` is the
container itself.

## Acceptance criteria

- [ ] `docker compose up --build` starts both apps, and http://localhost:3000 shows
      `Misti` and `API: ok`.
- [ ] `docker compose stop api` → reload → `API: down`, without crashing.
- [ ] Both images are multi-stage, run as a non-root user, and contain no `.env` file
      and no dev dependencies.
- [ ] The web image gets the API's URL at **run time** (`API_URL`), not at build time.
- [ ] The API container has a health check, and the web container starts only once the
      API is healthy.

**Before you start:** Docker Engine and the Compose plugin must be installed on your
laptop. `docker compose version` must print a version.

---

## Step 0 · Branch

```bash
git switch main
git pull
git switch -c chore/MST-003-docker-local
```

---

## Step 1 · `.dockerignore`

**File:** `.dockerignore` (at the root)

**Why this file exists:** when Docker builds an image, it first sends a folder, the
**build context**, to the build engine. Both Dockerfiles use the repository root as
context, because the lockfile lives there. This file keeps out what must never enter
an image: dependencies (they are installed inside), build output, secrets, and Git's
history.

```gitignore
**/node_modules
**/dist
**/.next
**/coverage
**/*.tsbuildinfo
**/.env
**/.env.*
!**/.env.example
.git
docs
```

**Block by block**

- `**/` means "in any folder": `apps/api/node_modules` and `apps/web/.next` are both
  covered.
- `**/.env` and `**/.env.*`: secrets never travel into an image. Configuration comes
  from the environment when the container runs.
- `docs`: documentation is not needed to run the apps. A smaller context builds faster.

---

## Step 2 · Standalone output for Next.js

**File:** `apps/web/next.config.ts`. Add the two lines marked `// new`, plus the
`path` import, and keep whatever create-next-app already put there:

```ts
import path from 'node:path';
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  cacheComponents: true,
  output: 'standalone', // new
  outputFileTracingRoot: path.resolve(process.cwd(), '../..'), // new
};

export default nextConfig;
```

(If the generated file had other options, such as `partialPrefetching`, keep them.)

**Block by block**

- `output: 'standalone'`: `next build` also writes `.next/standalone`, a folder with a
  tiny `server.js` and **only** the `node_modules` files the app really uses. The image
  copies that folder instead of all of `node_modules`, so it is much smaller.
- `outputFileTracingRoot`: in a monorepo, dependencies live in the **root**
  `node_modules`. This tells Next.js to look for them from the repository root.
  `process.cwd()` is `apps/web` when the web app's scripts run, so `'../..'` is the root.

Also make sure `apps/web/public/` exists, because the Dockerfile copies it. If it does
not, create it with an empty file inside so Git keeps it:

```bash
mkdir -p apps/web/public && touch apps/web/public/.gitkeep
```

---

## Step 3 · The API's Dockerfile

**File:** `apps/api/Dockerfile`

**Why this file exists:** it is the recipe for the API's image. It has several
**stages**: the first ones install everything and compile, and the last one starts
clean and copies only what is needed to run. Compilers, tests, and dev tools never reach
production.

```dockerfile
# syntax=docker/dockerfile:1

# ---- 1. Every dependency, to compile ----
FROM node:26-alpine AS deps
WORKDIR /repo
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN npm ci -w apps/api

# ---- 2. Compile TypeScript to JavaScript ----
FROM deps AS build
COPY apps/api apps/api
RUN npm run build -w apps/api

# ---- 3. Production dependencies only ----
FROM node:26-alpine AS prod-deps
WORKDIR /repo
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN npm ci -w apps/api --omit=dev && mkdir -p apps/api/node_modules

# ---- 4. The image that runs ----
FROM node:26-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /repo
COPY --from=prod-deps /repo/node_modules ./node_modules
COPY --from=prod-deps /repo/apps/api/node_modules ./apps/api/node_modules
COPY apps/api/package.json ./apps/api/
COPY --from=build /repo/apps/api/dist ./apps/api/dist
WORKDIR /repo/apps/api
USER node
EXPOSE 3001
CMD ["node", "dist/main.js"]
```

**Block by block**

- `FROM node:26-alpine`: the base image. Node.js 26, the same version as `.nvmrc`, on
  Alpine Linux, which is small.
- `AS deps`, `AS build`...: each `FROM` starts a **stage** with a name. Later stages copy
  files from earlier ones with `COPY --from=<stage>`.
- **Package files first, code later:** Docker caches every step. If only your code
  changes, the `npm ci` step is reused from the cache, and the build takes seconds
  instead of minutes.
- `COPY apps/web/package.json`: the lockfile describes **every** workspace, so npm
  needs every workspace's `package.json` to check that the lockfile matches. Only the
  file is copied, not the web app's code.
- `npm ci -w apps/api`: `ci` installs **exactly** what the lockfile says (unlike
  `install`, it never changes it), and `-w apps/api` installs only the API's
  dependencies.
- `--omit=dev`: stage 3 leaves out the compiler, test tools, and linters.
- `mkdir -p apps/api/node_modules`: npm puts most packages in the root `node_modules`
  but may leave some in `apps/api/node_modules`. The folder is created in case it is
  empty, because `COPY` fails if its source does not exist.
- `COPY apps/api/package.json`: it holds `"type": "module"`. Without it, Node.js would
  not know that `dist/*.js` are ES modules.
- `USER node`: the official image includes a user without privileges. If someone breaks
  into the app, they are not `root` in the container.
- `EXPOSE 3001`: documents the port. It does not open anything by itself.
- `CMD`: the command the container runs when it starts.

---

## Step 4 · The web app's Dockerfile

**File:** `apps/web/Dockerfile`

**Why this file exists:** the same idea for Next.js. The last stage only needs the
standalone output from Step 2.

```dockerfile
# syntax=docker/dockerfile:1

# ---- 1. Every dependency ----
FROM node:26-alpine AS deps
WORKDIR /repo
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/
COPY apps/web/package.json apps/web/
RUN npm ci -w apps/web

# ---- 2. Build the app ----
FROM deps AS build
ENV NEXT_TELEMETRY_DISABLED=1
COPY apps/web apps/web
RUN npm run build -w apps/web

# ---- 3. The image that runs ----
FROM node:26-alpine AS runtime
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0
WORKDIR /app
COPY --from=build --chown=node:node /repo/apps/web/.next/standalone ./
COPY --from=build --chown=node:node /repo/apps/web/.next/static ./apps/web/.next/static
COPY --from=build --chown=node:node /repo/apps/web/public ./apps/web/public
USER node
EXPOSE 3000
CMD ["node", "apps/web/server.js"]
```

**Block by block**

- `NEXT_TELEMETRY_DISABLED=1`: Next.js sends anonymous usage data unless told not to.
- No `API_URL` anywhere: the build does not need it, thanks to `await connection()`
  (MST-002). The URL arrives when the container runs, so **one image** works on your
  laptop and on the server.
- `.next/standalone` → `./`: in a monorepo, the standalone folder copies the repository
  layout, so `server.js` lives at `apps/web/server.js`.
- `.next/static` and `public`: standalone does not include them (a CDN often serves
  them). They go next to `server.js`, where it looks for them.
- `--chown=node:node`: the files belong to the user that runs the app.
- `HOSTNAME=0.0.0.0`: listen on every network interface. With `localhost`, only the
  container itself could reach the app.

---

## Step 5 · `compose.yaml`

**File:** `compose.yaml` (at the root)

**Why this file exists:** it describes both containers, how they are built, how they are
configured, and in which order they start. One command starts everything.

```yaml
services:
  api:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    environment:
      PORT: "3001"
    ports:
      - "127.0.0.1:3001:3001"
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3001/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s

  web:
    build:
      context: .
      dockerfile: apps/web/Dockerfile
    environment:
      API_URL: http://api:3001
    ports:
      - "127.0.0.1:3000:3000"
    depends_on:
      api:
        condition: service_healthy
```

**Block by block**

- `build.context: .` + `dockerfile`: build from the repository root (Step 1), with each
  app's recipe.
- `environment`: the configuration, given at **run time**. This is the job your `.env`
  files do outside Docker.
- `API_URL: http://api:3001`: `api` is the service name, and Compose turns it into a
  hostname on the private network.
- `ports: "127.0.0.1:3000:3000"`: "host port 3000 → container port 3000, reachable
  **only from this machine**". Without `127.0.0.1`, the port opens on every network your
  laptop is on. MST-005 explains why that matters even more on a server.
- `healthcheck`: every 10 seconds Docker calls `/health` from inside the container.
  `wget` comes with Alpine, and `127.0.0.1` avoids any doubt about IPv6. Three failures
  in a row mark the container `unhealthy`.
- `depends_on ... condition: service_healthy`: the web container waits until the API
  answers its health check. It does not start just because the API's process exists.

---

## Step 6 · Run it and check it

```bash
docker compose up --build
```

**What happens:** Compose builds both images (the first build takes a few minutes and
later builds use the cache), starts the API, waits until it is healthy, then starts
the web app.

Checks, in another terminal:

```bash
docker compose ps                     # api is "healthy", web is "running"
curl -i http://localhost:3001/health  # 200 {"status":"ok"}
```

1. Open http://localhost:3000: `Misti` and `API: ok`.
2. `docker compose stop api` → reload → `API: down`. Then `docker compose start api`.
3. `docker compose exec api whoami` → `node`, not `root`.
4. `docker compose exec api ls -a /repo/apps/api` → no `.env`, no `src`: only `dist`,
   `node_modules`, and `package.json`.
5. `docker images` → note the size of both images in the pull request.

Stop everything with `docker compose down`.

---

## Step 7 · README and pull request

Add to the root `README.md`, under "How to run":

```markdown
### With Docker

    docker compose up --build     # web: http://localhost:3000 · api: http://localhost:3001
```

```bash
git add .
git status
git commit -m "chore: add Dockerfiles and local Compose setup"
git push -u origin chore/MST-003-docker-local
```

Open the pull request and merge it (Squash and merge).

---

## Out of scope

CI (MST-004), the server (MST-005), hot reload inside containers (you keep using
`npm run dev` to code), a database.

## After finishing: interview questions

1. Image and container: what is the difference?
2. Why multi-stage? What would the API's image contain with a single stage?
3. Why copy `package.json` and `package-lock.json` before the code?
4. Inside the web container, why `http://api:3001` and not `http://localhost:3001`?
5. Why must the web image not contain the API's URL?

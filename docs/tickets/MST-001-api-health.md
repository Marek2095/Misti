# MST-001 · API skeleton: `GET /health`

**Epic:** Foundation · **Type:** Story · **Estimate:** 1–2 sessions
**Pattern:** Framework scaffold, configuration from the environment, unit and e2e tests
**Depends on:** MST-000

## User story

As the web app, and later the deploy pipeline, I want an endpoint that says whether the
API is alive, so that "the API is down" can be told apart from any other failure.

## What you will learn

- How to create a NestJS app inside a monorepo without breaking it.
- How NestJS is organized: modules, controllers, and the app's entry point.
- How configuration comes from the environment (`PORT`) and from `.env` files.
- The difference between a unit test and an e2e test.

## The board

```
misti/
├── apps/
│   └── api/                       NestJS → http://localhost:3001
│       ├── src/
│       │   ├── main.ts            starts the server
│       │   ├── app.module.ts      the root module
│       │   └── health/            screaming folder: what it does, not which framework
│       │       ├── health.controller.ts
│       │       ├── health.controller.spec.ts
│       │       └── health.module.ts
│       ├── test/
│       │   └── health.e2e-spec.ts
│       └── .env.example
├── package.json                   root scripts: test, typecheck, lint, build
└── package-lock.json              one lockfile, at the root
```

```
GET /health ──► 200 { "status": "ok" }
```

## Acceptance criteria

- [ ] `apps/api` is a NestJS app and an npm workspace. There is still exactly **one**
      Git repository and **one** `package-lock.json`, both at the root.
- [ ] `GET /health` answers `200` with the body `{ "status": "ok" }`.
- [ ] The port comes from the `PORT` environment variable and defaults to `3001`. With
      `PORT=4000` in `apps/api/.env`, the API listens on `4000`.
- [ ] `apps/api/.env.example` lists every variable the API reads.
- [ ] A unit test and an e2e test for `/health` pass.
- [ ] From the root: `npm test`, `npm run test:e2e`, `npm run typecheck`,
      `npm run lint`, and `npm run build` pass.

---

## Step 0 · Branch

```bash
git switch main
git pull
git switch -c feat/MST-001-api-health
```

---

## Step 1 · Generate the API with the Nest CLI

From the root of `misti/`:

```bash
npx @nestjs/cli@12 new api --directory apps/api --skip-git --skip-install \
  --package-manager npm --no-observe --skip-skills
```

**Flag by flag**

- `npx @nestjs/cli@12`: runs the NestJS 12 command-line tool without installing it
  globally.
- `new api --directory apps/api`: creates an app called `api` inside `apps/api`.
- `--skip-git`: **important**. Without it, the CLI runs `git init` inside `apps/api`,
  and you end up with a repository inside your repository.
- `--skip-install`: **important**. Without it, the CLI runs `npm install` inside
  `apps/api` and writes a second `package-lock.json` there. The install happens at the
  root instead (Step 2).
- `--package-manager npm`: the CLI does not ask which package manager to use.
- `--no-observe`: skips `@nestjs/observe`, a paid monitoring service you do not need.
- `--skip-skills`: skips files meant for AI coding agents.

The CLI's defaults are what you want: TypeScript in **strict mode**, **ES modules**, and
**Vitest** for tests. If it still created `AGENTS.md` or `CLAUDE.md` in `apps/api`,
delete them: they are instructions for AI agents, and this project's rules live in
`docs/`.

---

## Step 2 · Install from the root

```bash
npm install
```

**Why:** npm reads `"workspaces": ["apps/*"]` from the root `package.json`, finds
`apps/api/package.json`, and installs its dependencies. Most of them land in the root
`node_modules`, and **one** `package-lock.json` is written at the root.

**Check:**

```bash
ls apps/api/package-lock.json   # must say: No such file or directory
ls package-lock.json            # must exist
```

---

## Step 3 · Remove the "Hello World" example

The CLI generated an example. Delete it, because `/health` replaces it:

```bash
rm apps/api/src/app.controller.ts apps/api/src/app.service.ts \
   apps/api/src/app.controller.spec.ts apps/api/test/app.e2e-spec.ts
```

**Why:** dead example code confuses whoever reads the project next, starting with you in
two weeks. Steps 4 to 7 write everything the app needs.

---

## Before you write code: one rule about imports

The API is an **ES module** project. In ES modules, Node.js needs the full file name in
every relative import, and TypeScript expects the name of the **compiled** file. So you
write `.js` even though the file on disk is `.ts`:

```ts
import { HealthModule } from './health/health.module.js'; // the file is health.module.ts
```

If you forget the `.js`, the typecheck fails with a message about "relative import paths
need explicit file extensions".

---

## Step 4 · The health controller, with its unit test

**File:** `apps/api/src/health/health.controller.ts`

**Why this file exists:** a **controller** receives HTTP requests and answers them. This
one has a single job: answer "I am alive". Load balancers, Docker (MST-003), and the
deploy pipeline (MST-005) will call it to know whether the API is up.

```ts
import { Controller, Get } from '@nestjs/common';

export interface HealthStatus {
  status: 'ok';
}

@Controller('health')
export class HealthController {
  @Get()
  check(): HealthStatus {
    return { status: 'ok' };
  }
}
```

**Block by block**

- `HealthStatus`: the shape of the answer, written down as a type. `'ok'` is a
  *literal type*: the only string allowed is exactly `ok`.
- `@Controller('health')`: a **decorator**. It tells NestJS that this class handles
  every route that starts with `/health`.
- `@Get()`: this method answers `GET /health`. Without an argument, it uses the
  controller's path as is.
- `return { status: 'ok' }`: NestJS turns the returned object into JSON, with status
  `200` by default.

**File:** `apps/api/src/health/health.controller.spec.ts`

```ts
import { HealthController } from './health.controller.js';

describe('HealthController', () => {
  it('reports that the API is up', () => {
    const controller = new HealthController();

    expect(controller.check()).toEqual({ status: 'ok' });
  });
});
```

**Block by block**

- A **unit test** checks one piece alone. Here it creates the controller with `new`, with
  no NestJS, no server, and no HTTP, so it runs in milliseconds.
- `describe`, `it`, `expect` need no import: the Vitest config that NestJS generated
  turns on `globals`.
- `toEqual`: compares the content of two objects. `toBe` would compare whether they are
  the *same object* in memory, and they are not.

---

## Step 5 · The health module

**File:** `apps/api/src/health/health.module.ts`

**Why this file exists:** NestJS groups code into **modules**. Each feature gets its own
module (`HealthModule` now, `AuthModule` in MST-006), and the root module imports them.
That keeps features separate, like the screaming folders in `docs/spec.md`.

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health.controller.js';

@Module({
  controllers: [HealthController],
})
export class HealthModule {}
```

**Block by block**

- `@Module({ controllers: [...] })`: "this module owns these controllers". NestJS
  registers their routes when the module is imported.
- The class is empty: in NestJS, a module is configuration expressed through the
  decorator.

---

## Step 6 · Configuration and the root module

```bash
npm install @nestjs/config -w apps/api
```

**Why:** `@nestjs/config` is NestJS's official way to read `.env` files. Node.js does not
read them on its own. `-w apps/api` adds the package to the API's `package.json`, not
to the root.

**File:** `apps/api/src/app.module.ts` (replace the whole file)

**Why this file exists:** it is the **root module**, the one `main.ts` starts. It
imports every feature module and the global configuration.

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { HealthModule } from './health/health.module.js';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), HealthModule],
})
export class AppModule {}
```

**Block by block**

- `ConfigModule.forRoot()`: reads the `.env` file from the folder where the process was
  started (`apps/api` when you run the API's scripts) and loads its variables.
- `isGlobal: true`: every other module can read the configuration without importing
  `ConfigModule` again.
- Variables that already exist in the environment **win** over the `.env` file. In
  Docker (MST-003) and on the server (MST-005), there is no `.env` file: the values come
  from the environment.
- `HealthModule`: the feature from Step 5.

---

## Step 7 · The entry point

**File:** `apps/api/src/main.ts` (replace the whole file)

**Why this file exists:** it is where the API starts. It builds the app from the root
module and opens the port.

```ts
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';

const DEFAULT_PORT = 3001;

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);
  const config = app.get(ConfigService);
  await app.listen(config.get<string>('PORT') ?? DEFAULT_PORT);
}

await bootstrap();
```

**Block by block**

- `NestFactory.create(AppModule)`: builds the whole app (modules, controllers,
  dependencies) from the root module.
- `app.get(ConfigService)`: asks NestJS for the configuration service, the one that
  `ConfigModule` filled with the `.env` values.
- `config.get<string>('PORT') ?? DEFAULT_PORT`: use `PORT` if it is set, otherwise
  `3001`. `??` only falls back on `undefined` or `null`, never on an empty string or
  `0`.
- `DEFAULT_PORT = 3001`: the web app takes `3000`, so the API takes the next port.
- `await bootstrap()` at the top level: allowed in ES modules. If the app fails to
  start, the process stops with the error instead of hiding it.

---

## Step 8 · `.env.example`

**File:** `apps/api/.env.example`

**Why this file exists:** it lists every variable the API reads, with safe example
values. A new developer copies it to `.env` and edits it. Every later ticket that adds a
variable adds it here too.

```bash
# Port the API listens on. Defaults to 3001.
PORT=3001
```

**Check:** try the configuration by hand.

```bash
cp apps/api/.env.example apps/api/.env
npm run start:dev -w apps/api
```

In another terminal: `curl -i http://localhost:3001/health`. You should see `200` and
`{"status":"ok"}`. Now change `PORT=4000` in `apps/api/.env`, restart the API, and
`curl -i http://localhost:4000/health`. Then set it back to `3001`.

**Why `apps/api/.env` is not committed:** `.gitignore` ignores it (MST-000). Check it:
`git status` must not list it.

---

## Step 9 · The e2e test

**File:** `apps/api/test/health.e2e-spec.ts`

**Why this file exists:** the unit test proved the controller alone. This test starts the
**whole app** and sends a real HTTP request, so it proves the routing, the module
wiring, and the JSON answer together. "e2e" means end to end.

```ts
import { INestApplication } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import request from 'supertest';
import { App } from 'supertest/types.js';
import { AppModule } from './../src/app.module.js';

describe('Health (e2e)', () => {
  let app: INestApplication<App>;

  beforeEach(async () => {
    const moduleFixture = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterEach(async () => {
    await app.close();
  });

  it('GET /health answers 200 with status ok', () => {
    return request(app.getHttpServer()).get('/health').expect(200).expect({ status: 'ok' });
  });
});
```

**Block by block**

- `Test.createTestingModule({ imports: [AppModule] })`: builds the real app, exactly as
  `main.ts` does, but without opening a port.
- `app.init()`: starts it in memory.
- `request(app.getHttpServer())`: **supertest** sends HTTP requests straight to that
  in-memory server, with no real network involved.
- `.expect(200).expect({ status: 'ok' })`: checks the status and the whole body.
- `afterEach(... app.close())`: shuts the app down after each test, so tests do not
  leak into each other.

---

## Step 10 · Scripts

**File:** `apps/api/package.json`: add one line to `"scripts"`:

```json
"typecheck": "tsc --noEmit"
```

**Why:** `tsc --noEmit` checks every type in the project (including the tests) without
writing any output. `nest build` only compiles `src/`.

**File:** `package.json` (root): add the `scripts` block:

```json
{
  "name": "misti",
  "private": true,
  "workspaces": ["apps/*"],
  "engines": {
    "node": "26.x"
  },
  "scripts": {
    "build": "npm run build --workspaces",
    "lint": "npm run lint --workspaces",
    "typecheck": "npm run typecheck --workspaces",
    "test": "npm run test -w apps/api",
    "test:e2e": "npm run test:e2e -w apps/api"
  }
}
```

**Block by block**

- `--workspaces`: runs the script in **every** app that has it. When the web app arrives
  in MST-002, `npm run typecheck` checks both apps without any change here.
- `-w apps/api`: runs the script in that app only. `test` stays API-only for now.
- These root scripts are what CI (MST-004) will run. Whatever works here works there.

**Check (from the root):**

```bash
npm test            # 1 unit test passes
npm run test:e2e    # 1 e2e test passes
npm run typecheck
npm run lint
npm run build
```

---

## Step 11 · README and pull request

Add to the root `README.md`, under "How to run":

```markdown
### API

    cp apps/api/.env.example apps/api/.env
    npm install
    npm run start:dev -w apps/api     # http://localhost:3001/health
```

Commit, push, open the pull request, and merge it (Squash and merge):

```bash
git add .
git status          # check: no .env, no node_modules, no apps/api/package-lock.json
git commit -m "feat(api): add NestJS API with health endpoint"
git push -u origin feat/MST-001-api-health
```

---

## Out of scope

Database, CORS, validation, Swagger, Docker, the web app.

## After finishing: interview questions

1. Unit test or e2e test: what does each one prove? Why have both for something as small
   as `/health`?
2. Why read the port from the environment instead of writing `3001` in the code?
3. Why `--skip-git` and `--skip-install` inside a monorepo?
4. In production, health checks often come in two flavors: liveness and readiness. What
   question does each one answer?

# Misti Core: Practice Edition

> Adapted from the original spec ([`reference/original-spec-2026-11-06.md`](reference/original-spec-2026-11-06.md)).
> The original calls the project JARVIS; its name is now **Misti**.
> The original is a reference, not a contract. This edition moves the stack to TypeScript
> (Next.js + NestJS) wherever that is reasonable. Technologies change, so this document
> changes too.

## 1. Two goals

1. **Product:** a personal assistant that manages your authorized projects on your
   computer, and that you can reach from your phone.
2. **Practice:** every feature is a ticket that trains one pattern, as a job would.
   Tickets are step-by-step guides: the code comes with the reason for every file and
   every block.

When the two goals conflict, **practice wins** in this edition. Example: PostgreSQL
instead of SQLite, because PostgreSQL is what job tests usually ask for.

## 2. What changes from the original spec

| Piece                  | Original           | This edition                           | Why                                                         |
| ---------------------- | ------------------ | -------------------------------------- | ----------------------------------------------------------- |
| Core and orchestration | Rust               | **NestJS** (TypeScript)                | Job stack; hexagonal practice                               |
| Server API             | Axum               | **NestJS** (HTTP, WebSocket later)     | Same                                                        |
| Desktop app            | Tauri + React      | **Next.js** web panel, in the browser  | Tauri needs Rust; Next.js uses the same React skills        |
| Mobile app             | Flutter            | **Next.js** as an installable PWA      | One codebase for panel and phone                            |
| Database               | SQLite             | **PostgreSQL** (Docker)                | Most common in job tests                                    |
| Raspberry client       | Rust               | **Node.js + TypeScript** (later phase) | Node.js runs on ARM64                                       |
| Local LLM              | Ollama / llama.cpp | Unchanged, behind a port               | Ollama has an HTTP API; nobody rewrites an inference engine |
| Speech to text         | whisper.cpp        | Unchanged, behind a port               | C/C++ engine; TypeScript only talks to it                   |
| Text to speech         | Piper              | Unchanged, behind a port               | Same                                                        |
| Wake word              | openWakeWord       | Unchanged, later phase                 | Same                                                        |
| Coding agent           | OpenCode / Claude  | Unchanged, behind a port, later phase  | Same                                                        |
| Remote access          | Tailscale          | Unchanged                              | Infrastructure, not code                                    |

**The rule:** TypeScript owns every decision: permissions, catalog, tasks, audit, jobs.
Engines that are not TypeScript do their one job behind a port and decide nothing. This
keeps the original principle: *the software verifies permissions, not the model*.

## 3. Architecture

### Monorepo

```
misti/
├── apps/
│   ├── api/      NestJS: the core (port 3001)
│   └── web/      Next.js: panel and phone PWA (port 3000)
├── packages/     shared code, only when two apps really need the same thing
└── docs/
```

### Environments

| Environment | Where                   | How code gets there                    |
| ----------- | ----------------------- | -------------------------------------- |
| Local       | Your computer           | `npm run dev`                          |
| Server      | Contabo VPS, over HTTPS | Every merge to `main`, from MST-005 on |

The server is where you test Misti for real. Its limits are in §6 (Open decisions).

### Hexagonal (ports and adapters), with screaming folders

The top-level folders of the API say **what Misti does** (auth, projects, tasks), not
which framework it uses.

```
            ┌──────────────── adapters (in) ────────────────┐
            │  HTTP controllers · WebSocket · CLI           │
            └───────────────────────┬───────────────────────┘
                                    ▼
                  ┌──────────────────────────────────┐
                  │  application: use cases          │
                  │    ┌──────────────────────────┐  │
                  │    │  domain: entities, rules,│  │
                  │    │  value objects           │  │
                  │    └──────────────────────────┘  │
                  │  ports: interfaces it needs      │
                  └─────────────────┬────────────────┘
                                    ▼
            ┌──────────────── adapters (out) ───────────────┐
            │ PostgreSQL · password hasher · Ollama · clock │
            └───────────────────────────────────────────────┘
```

The arrows show how a **request travels**: in through a controller, out through an
adapter. **Dependencies** go the other way, always inward:

- The domain depends on nothing: no NestJS, no Next.js, no database.
- Use cases depend on the domain and on **ports** (interfaces they declare).
- Input adapters (controllers) call the use cases.
- Output adapters (PostgreSQL, the hasher) implement the ports the use cases declare.
- The core never imports an adapter.

```
apps/api/src/
├── auth/
│   ├── domain/
│   ├── application/
│   └── infrastructure/
├── projects/
├── tasks/
├── audit/
└── shared/
```

## 4. Beta 1, practice cut

The original acceptance scenario stays the goal: *from mobile data, say "open project X";
the computer opens it in VS Code and confirms on the phone.*

It is built in layers, and each layer works on its own:

1. **Typed command** from the web panel → API → action → confirmation. No voice, no AI.
2. The same, **from the phone** (PWA).
3. **Command interpreter as a port:** first a fixed-rules adapter (`abre <proyecto>`),
   then an Ollama adapter. The use case does not change.
4. **Voice:** push-to-talk on the phone → speech-to-text adapter.

## 5. Backlog

Feature tickets are written **one at a time**, in full, when the previous one is done.
The exception is the Foundation epic: infrastructure is known in advance, so its tickets
are written together, as a team plans its first sprint. This backlog is a direction, not
a promise: it changes as we learn.

### Foundation: a walking skeleton

The thinnest Misti that is built, tested, and deployed end to end. Every feature after
it lands on a pipeline that already works.

| Ticket  | What                                                                                     | Pattern it trains                                |
| ------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------ |
| MST-000 | [Repository and workspace](tickets/MST-000-repository.md)                                | Version control workflow, monorepo layout        |
| MST-001 | [API skeleton: `GET /health`](tickets/MST-001-api-health.md)                             | Framework scaffold, config from the environment  |
| MST-002 | [Web skeleton: show the API's health](tickets/MST-002-web-health.md)                     | Front ↔ back, failure states, server rendering   |
| MST-003 | [Run both apps in Docker](tickets/MST-003-docker-local.md)                               | Containers, multi-stage images                   |
| MST-004 | [CI: check every pull request, publish images](tickets/MST-004-ci-and-images.md)         | Continuous integration, least privilege          |
| MST-005 | [Prepare the VPS and deploy on every merge](tickets/MST-005-vps-and-deploy.md)           | Server hardening, continuous delivery            |

### Features

| Ticket  | What                                                        | Pattern it trains                                               |
| ------- | ----------------------------------------------------------- | --------------------------------------------------------------- |
| MST-006 | [Register and log in, with hashed passwords](tickets/MST-006-register-and-log-in.md) | Entity, use case, ports (repository, hasher), in-memory adapter |
| MST-007 | Save users in PostgreSQL (also on the server, with backups) | Repository adapter; the use case does not change                |
| MST-008 | Sessions: stay logged in, log out, expire                   | Guards, cookies or tokens                                       |
| MST-009 | Login page and protected panel in Next.js                   | Container/presentational, forms, error states                   |
| MST-010 | Register a project in the catalog (validate the folder)     | Value objects, domain validation                                |
| MST-011 | List and view projects                                      | Query use cases, DTOs                                           |
| MST-012 | Permissions per project                                     | Domain policies                                                 |
| MST-013 | Archive a project, with confirmation                        | State change + confirmation rule                                |
| MST-014 | Audit log of every action                                   | Domain events                                                   |
| MST-015 | Open a project in VS Code                                   | Port for the operating system; safe process execution           |
| MST-016 | Typed commands: `abre X`                                    | Interpreter port, fixed-rules adapter                           |
| MST-017 | Tasks: create, list today's                                 | A new module with known patterns, faster                        |
| MST-018 | Devices: register, revoke a lost phone                      | Security rules                                                  |
| MST-019 | Long jobs with states                                       | State machine                                                   |
| Later   | Ollama adapter, PWA, voice, Raspberry sync, coding agent    | Adapters for engines that are not TypeScript                    |

## 6. Open decisions

Each one is decided in the ticket that needs it, not before:

- **ORM** (Prisma, TypeORM, Drizzle): MST-007.
- **Sessions** (cookie session or JWT + refresh token): MST-008.
- **Where the core runs.** The original spec runs the core on your own computer, because
  it opens VS Code and reads your project folders there (original spec, sections 4 and
  11). An API on the VPS can do neither. Decide in MST-010, the first ticket that touches
  your folders: the API moves to your computer, or it stays on the VPS and a small agent
  on your computer does the local work.
- **Exposure.** The original spec publishes no public endpoint: the phone reaches the
  core through a private network (Tailscale). From MST-005 the VPS is public over HTTPS.
  Decide before login reaches the server (MST-006): public behind strong authentication,
  or private behind Tailscale.
- **The original spec's hardware and AI risks** (Mac RAM, model choice, code sandbox):
  outside the practice. They need a separate diagnosis.

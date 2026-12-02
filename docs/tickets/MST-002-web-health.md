# MST-002 · Web skeleton: show the API's health

**Epic:** Foundation · **Type:** Story · **Estimate:** 1–2 sessions
**Pattern:** Front ↔ back, failure states, server rendering · **Depends on:** MST-001

## User story

As a user, I want the home page to tell me whether the API is up, so that I know at a
glance whether Misti can work right now.

## What you will learn

- How to create a Next.js app inside the monorepo.
- **Server Components:** React components that run on the server, where they can call
  the API directly.
- How to render a page on **every request** instead of once at build time.
- How to handle failure: the API is down, slow, or answers an error.
- How to run two apps with one command.

## The board

```
misti/
├── apps/
│   ├── api/                       NestJS  → http://localhost:3001
│   └── web/                       Next.js → http://localhost:3000
│       ├── app/
│       │   ├── layout.tsx         the HTML frame of every page
│       │   └── page.tsx           the home page
│       ├── components/
│       │   └── api-status.tsx     shows "API: ok" or "API: down"
│       ├── lib/
│       │   └── api-health.ts      asks the API, never crashes
│       └── .env.example
└── package.json                   npm run dev starts both apps
```

```
 browser ──► web (Next.js server, :3000) ──► api (NestJS, :3001)   GET /health
             "API: ok"                   ◄── 200 { "status": "ok" }
             "API: down"                 ◄── no answer, an error, or too slow
```

The call to the API happens **on the Next.js server**, not in the browser. That is why
there is no CORS problem: CORS only applies to requests that a browser makes.

## Acceptance criteria

- [ ] `apps/web` is a Next.js app and an npm workspace. Still one Git repository and one
      lockfile.
- [ ] The home page shows the title `Misti` and `API: ok` while the API runs.
- [ ] It shows `API: down` while the API is stopped, **without crashing**, and when the
      API answers an error status.
- [ ] The API's URL comes from the `API_URL` environment variable.
- [ ] **In production mode too:** after a build, stopping and starting the API changes
      the page on reload. The status is never frozen at build time.
- [ ] From the root: `npm run dev` starts both apps; `npm run typecheck`, `npm run lint`,
      and `npm run build` cover both.

---

## Step 0 · Branch

```bash
git switch main
git pull
git switch -c feat/MST-002-web-health
```

---

## Step 1 · Generate the web app

From the root of `misti/`:

```bash
npx create-next-app@16 apps/web --ts --app --eslint --no-tailwind --no-src-dir \
  --import-alias "@/*" --use-npm --skip-install --disable-git --empty \
  --no-agents-md --no-agent-feedback --no-react-compiler --yes
```

**Flag by flag**

- `--ts --app`: TypeScript and the **App Router** (the `app/` folder), Next.js's current
  way to build pages.
- `--eslint`: the linter. `--no-tailwind`: no CSS framework; design comes later.
- `--no-src-dir`: `app/` lives directly in `apps/web`, not in `apps/web/src`.
- `--import-alias "@/*"`: lets you write `@/lib/api-health` instead of
  `../../lib/api-health`.
- `--skip-install --disable-git`: the same two monorepo rules as MST-001. No nested
  lockfile, no nested repository.
- `--empty`: a minimal app, with no demo page to delete.
- `--no-agents-md --no-agent-feedback --no-react-compiler`: skips AI-agent files and an
  optional compiler. Fewer moving parts while you learn.
- `--yes`: accepts the defaults for everything else. One default matters:
  **Cache Components** is on (`cacheComponents: true` in `next.config.ts`). Step 6 shows
  what it changes.

---

## Step 2 · Keep `.env.example` in Git

create-next-app wrote its own `apps/web/.gitignore`, and it ignores every `.env*` file,
including `.env.example`. Add this line **at the end** of `apps/web/.gitignore`:

```gitignore
!.env.example
```

**Check:** after Step 7, run `git check-ignore -v apps/web/.env.example`. It must print
**nothing**: nothing ignores the file.

---

## Step 3 · Install and add `concurrently`

```bash
npm install
npm install --save-dev concurrently
```

**Why:**

- `npm install` at the root installs the web app's dependencies into the same root
  `node_modules` and the same lockfile as the API.
- `concurrently` runs several commands at once in one terminal. npm runs scripts one
  after another, and a dev server never ends, so without it the second app would never
  start. Run without `-w`, the install adds it to the **root** `package.json`, because
  it belongs to the monorepo, not to one app.

---

## Step 4 · The layout

**File:** `apps/web/app/layout.tsx` (replace the whole file)

**Why this file exists:** the **root layout** is the HTML frame (`<html>`, `<body>`)
that wraps every page. The `metadata` object fills the `<head>`, including the browser
tab's title.

```tsx
import type { Metadata } from 'next';
import type { ReactNode } from 'react';

export const metadata: Metadata = {
  title: 'Misti',
  description: 'A personal assistant for your projects.',
};

export default function RootLayout({ children }: Readonly<{ children: ReactNode }>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**Block by block**

- `import type`: these imports are only types. They disappear from the compiled code.
- `export const metadata`: Next.js reads this export and writes the `<title>` and
  `<meta name="description">` for you.
- `children`: the page currently being shown. The layout wraps it.
- `Readonly<...>`: the component promises not to modify its props.

If create-next-app left any `.css` file in `apps/web/app/`, delete it: this layout no
longer imports it. Keep `favicon.ico` if it exists.

---

## Step 5 · Asking the API: `lib/api-health.ts`

**File:** `apps/web/lib/api-health.ts`

**Why this file exists:** it holds the **data access**, the one function that talks to
the API. The component (Step 6) only displays. If the API's address or format changes,
only this file changes. Its most important promise: **it never throws**. Whatever goes
wrong, it answers `'down'`.

```ts
export type ApiHealth = 'ok' | 'down';

const TIMEOUT_MS = 2000;

export async function fetchApiHealth(): Promise<ApiHealth> {
  const apiUrl = process.env.API_URL;
  if (!apiUrl) {
    return 'down';
  }

  try {
    const response = await fetch(`${apiUrl}/health`, {
      signal: AbortSignal.timeout(TIMEOUT_MS),
    });
    if (!response.ok) {
      return 'down';
    }
    const body: unknown = await response.json();
    return isHealthy(body) ? 'ok' : 'down';
  } catch {
    return 'down';
  }
}

function isHealthy(body: unknown): boolean {
  return typeof body === 'object' && body !== null && 'status' in body && body.status === 'ok';
}
```

**Block by block**

- `ApiHealth = 'ok' | 'down'`: only two possible answers. The type makes a third one
  impossible.
- `process.env.API_URL`: read on the **server**, at request time. The variable has no
  `NEXT_PUBLIC_` prefix, so it never reaches the browser. That matters in MST-003,
  where the same Docker image must work with different URLs.
- `AbortSignal.timeout(TIMEOUT_MS)`: if the API takes more than 2 seconds, `fetch`
  gives up. Without it, a hung API would leave the page waiting forever.
- `try { ... } catch { return 'down'; }`: when the API is stopped, `fetch` does not
  return a response, it **throws** (connection refused). The `catch` turns every failure
  (no connection, timeout, invalid JSON) into `'down'`.
- `if (!response.ok)`: `fetch` does **not** throw on `500` or `404`; it returns a
  response with `ok === false`. That case needs its own check.
- `body: unknown` + `isHealthy`: the body comes from outside, so the code checks its
  shape instead of trusting it. `'status' in body` lets TypeScript know `body.status`
  exists.

---

## Step 6 · The component: `components/api-status.tsx`

**File:** `apps/web/components/api-status.tsx`

**Why this file exists:** it shows the status. It is an **async Server Component**: it
runs on the Next.js server, can `await` data, and sends finished HTML to the browser.

```tsx
import { connection } from 'next/server';
import { fetchApiHealth } from '@/lib/api-health';

export async function ApiStatus() {
  await connection();
  const health = await fetchApiHealth();
  return <p>API: {health}</p>;
}
```

**Block by block**

- `async function ApiStatus()`: Server Components can be `async`. Client components
  cannot.
- `await connection()`: **the key line of this ticket.** It tells Next.js "everything
  after this line depends on the real request, so do not run it at build time". Without
  it, Next.js could run `fetchApiHealth` once during `next build`, when the API is not
  running, and serve `API: down` forever. It also makes `process.env.API_URL` be read
  when the request arrives, not when the app is built.
- `@/lib/api-health`: the import alias from Step 1. Next.js resolves imports itself, so
  there is no `.js` here, unlike the API.

---

## Step 7 · The page and `.env.example`

**File:** `apps/web/app/page.tsx` (replace the whole file)

**Why this file exists:** `page.tsx` inside `app/` **is** the route `/`. The file's
location decides the URL.

```tsx
import { Suspense } from 'react';
import { ApiStatus } from '@/components/api-status';

export default function HomePage() {
  return (
    <main>
      <h1>Misti</h1>
      <Suspense fallback={<p>API: checking…</p>}>
        <ApiStatus />
      </Suspense>
    </main>
  );
}
```

**Block by block**

- The title is static: Next.js can prepare it at build time and send it at once.
- `<Suspense fallback={...}>`: while `ApiStatus` waits for the API, the browser already
  shows the title and "API: checking…". When the answer arrives, Next.js **streams** the
  real status into its place. With Cache Components on, Next.js *requires* this
  boundary around request-time data, and the build fails without it.
- `export default`: Next.js finds the page through its default export.

**File:** `apps/web/.env.example`

```bash
# Where the Next.js server finds the API. Server-only: never sent to the browser.
API_URL=http://localhost:3001
```

```bash
cp apps/web/.env.example apps/web/.env
```

**Why:** Next.js loads `apps/web/.env` on its own. In Docker (MST-003), the value will
be different, and no code changes.

---

## Step 8 · Scripts

**File:** `apps/web/package.json`: add one line to `"scripts"`:

```json
"typecheck": "next typegen && tsc --noEmit"
```

**Why:** `next typegen` generates the types that Next.js normally creates during `dev` or
`build`. Then `tsc --noEmit` checks every file. On a fresh machine (like CI), the
typecheck works without building first.

**File:** `package.json` (root): add a `dev` script next to the others:

```json
"dev": "concurrently --names api,web --prefix-colors blue,green \"npm run start:dev -w apps/api\" \"npm run dev -w apps/web\""
```

**Block by block**

- `concurrently "A" "B"`: starts both commands at the same time.
- `--names api,web --prefix-colors blue,green`: every log line starts with `[api]` or
  `[web]` in its own color, so you can tell who said what.
- The existing root scripts (`build`, `lint`, `typecheck`) use `--workspaces`, so they
  now cover the web app automatically.

---

## Step 9 · Check every failure state

```bash
npm run dev
```

1. Open http://localhost:3000. You should see `Misti` and `API: ok`.
2. **API stopped:** stop everything (Ctrl+C), then run only the web app:
   `npm run dev -w apps/web`. Reload: `API: down`, and no crash.
3. **API answers an error:** in `apps/api/src/health/health.controller.ts`, make `check()`
   throw `new InternalServerErrorException()` (import it from `@nestjs/common`). Run
   `npm run dev`, reload: `API: down`. **Undo the change.**
4. **Production mode:** stop everything, then:

   ```bash
   npm run build -w apps/web
   npm run start -w apps/web          # the built app, on :3000
   ```

   In another terminal, start the API (`npm run start:dev -w apps/api`): reload →
   `API: ok`. Stop the API: reload → `API: down`. If the status never changes, the page
   was frozen at build time: check `await connection()` in Step 6.

**Check (from the root):**

```bash
npm run typecheck
npm run lint
npm run build
npm test
```

---

## Step 10 · README and pull request

Replace the "How to run" section of the root `README.md`:

```markdown
## How to run

    npm install
    cp apps/api/.env.example apps/api/.env
    cp apps/web/.env.example apps/web/.env
    npm run dev          # web: http://localhost:3000 · api: http://localhost:3001
```

```bash
git add .
git status          # check: no .env files, no apps/web/package-lock.json
git commit -m "feat(web): add Next.js app that shows the API health"
git push -u origin feat/MST-002-web-health
```

Open the pull request and merge it (Squash and merge).

---

## Out of scope

UI design, login, web tests, Docker.

## After finishing: interview questions

1. Why keep the API in its own NestJS app instead of using Next.js route handlers?
2. Does the call to `/health` run in the browser or on the Next.js server? How do you
   know? What would change if it ran in the browser?
3. What is CORS, and why did you not need it here?
4. What does `await connection()` prevent? What would the production build show without
   it?
5. `fetch` throws when the API is stopped, but not when it answers `500`. Why does
   `fetchApiHealth` need both the `catch` and the `response.ok` check?

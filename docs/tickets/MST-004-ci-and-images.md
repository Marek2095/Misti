# MST-004 · CI: check every pull request, publish images from `main`

**Epic:** Foundation · **Type:** Chore · **Estimate:** 1–2 sessions
**Pattern:** Continuous integration, artifacts, least privilege · **Depends on:** MST-003

## User story

As the reviewer of every pull request, I want lint, typecheck, tests, and build to run
automatically, and every merge to `main` to produce ready-to-deploy images, so that
nothing broken reaches `main` and the server always gets a tested version.

## What you will learn

- **CI (continuous integration):** a machine checks every change, the same way, every
  time.
- How a GitHub Actions workflow is built: triggers, jobs, steps, and `needs`.
- How to publish Docker images to **GitHub Container Registry (GHCR)**, tagged with the
  commit they came from.
- **Least privilege:** each job gets only the permissions it needs.

## The board

```
pull request to main ──► job: check ─────────────────────────────► ✔ / ✘ on the PR
                         lint · typecheck · test · e2e · build

push to main (merge) ──► job: check ──► job: publish (api, web) ──► ghcr.io/<you>/<repo>-api:sha-<commit>
                                        only if check passed        ghcr.io/<you>/<repo>-web:sha-<commit>
                                                                    (MST-005 adds: deploy)
```

```
misti/
└── .github/
    └── workflows/
        └── ci.yml
```

## Acceptance criteria

- [ ] Every pull request to `main` runs lint, typecheck, unit tests, e2e tests, and
      build, and any failure turns the run red.
- [ ] The workflow uses the Node.js version from `.nvmrc`.
- [ ] A new push to a pull request cancels that pull request's run that is still going.
- [ ] Every push to `main` publishes both images to GHCR, tagged `sha-<full commit>`,
      only after the checks pass.
- [ ] The workflow's token is read-only, except where publishing needs to write packages.
- [ ] Proof: this ticket's pull request links one red run (a typecheck broken on purpose)
      and one green run.
- [ ] The root `README.md` shows the CI badge.

---

## Step 0 · Branch

```bash
git switch main
git pull
git switch -c ci/MST-004-ci-and-images
```

`ci` is the Conventional Commits type for changes to the CI configuration.

---

## Step 1 · The workflow, part 1: checking

**File:** `.github/workflows/ci.yml`

**Why this file exists:** GitHub runs every YAML file in `.github/workflows/` when its
trigger happens. This one runs the same checks you run by hand, on a clean machine, for
every pull request. It is your quality gate: if it is red, you do not merge.

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run test:e2e
      - run: npm run build
```

**Block by block**

- `on:`: the **triggers**. Pull requests targeting `main`, and pushes to `main` (a merge
  is a push).
- `permissions: contents: read`: the token GitHub gives this workflow can only **read**
  the code. If a compromised dependency ran code here, it could not push commits or
  change your repository.
- `concurrency`: runs with the same `group` (same workflow, same branch) wait in line.
  `cancel-in-progress` is `true` only for pull requests: if you push again, the old run
  is pointless and gets cancelled. On `main` it is `false`, because MST-005 will add a
  deploy, and a deploy must never be cut in half.
- `runs-on: ubuntu-latest`: every run gets a brand-new virtual machine. Nothing from your
  laptop exists there: no `.env`, no `node_modules`, nothing globally installed.
- `actions/checkout@v7`: downloads the repository's code at the commit being checked.
- `actions/setup-node@v7` with `node-version-file: .nvmrc`: installs the same Node.js as
  your laptop and the Docker images. `cache: npm` keeps npm's download cache between
  runs, so installs get faster.
- `npm ci`: installs **exactly** what `package-lock.json` says. If `package.json` and
  the lockfile disagree, it fails instead of quietly changing the lockfile, as
  `npm install` would.
- The five `run` steps are your root scripts (MST-001, MST-002). Each one fails the job
  if its command fails.

---

## Step 2 · See it work, and see it fail

```bash
git add .github/workflows/ci.yml
git commit -m "ci: check lint, types, tests and build on pull requests"
git push -u origin ci/MST-004-ci-and-images
```

Open the pull request. Under it, the **CI / check** run appears and turns green within a
few minutes. Click **Details** to see each step's log.

Now break it on purpose. In `apps/api/src/health/health.controller.ts`, change
`return { status: 'ok' };` to `return { status: 'okay' };`. The type `'ok'` does not
allow it:

```bash
git commit -am "test: break the typecheck on purpose"
git push
```

The run turns **red** at the typecheck step. Copy the run's URL into the pull request
description. Then undo the change:

```bash
git revert --no-edit HEAD
git push
```

Green again: copy that URL too. You have just seen the gate do its job.

**Why `git revert` and not deleting the commit:** `revert` adds a new commit that undoes
the old one. The history stays honest, and nothing is rewritten on a branch already on
GitHub.

---

## Step 3 · The workflow, part 2: publishing images

**File:** `.github/workflows/ci.yml`: add this job at the end, under `jobs:`, at the
same indentation as `check:`:

```yaml
  publish:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: check
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    strategy:
      matrix:
        app: [api, web]
    steps:
      - uses: actions/checkout@v7

      - uses: docker/setup-buildx-action@v4

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository }}-${{ matrix.app }}
          tags: type=sha,format=long

      - uses: docker/build-push-action@v7
        with:
          context: .
          file: apps/${{ matrix.app }}/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=${{ matrix.app }}
          cache-to: type=gha,mode=max,scope=${{ matrix.app }}
```

**Block by block**

- `if: ... refs/heads/main`: pull requests only get checked. Images are published only
  for what reached `main`.
- `needs: check`: the job starts only if `check` passed. If `check` fails, `publish` is
  skipped. A broken commit never becomes an image.
- `permissions: packages: write`: only this job may write to the registry. The
  workflow-level `contents: read` from Step 1 still applies to everything else.
- `strategy.matrix.app: [api, web]`: GitHub runs this job **twice**, once per app, in
  parallel. `${{ matrix.app }}` is `api` in one copy and `web` in the other.
- `setup-buildx-action`: enables BuildKit, Docker's modern builder, which the cache
  below needs.
- `login-action` with `secrets.GITHUB_TOKEN`: GitHub creates this token for every run and
  destroys it when the run ends. There is no password of yours anywhere.
- `metadata-action`: computes the image's name and tags. `type=sha,format=long` tags it
  `sha-<the full commit hash>`. It also lowercases the name, which registries require,
  and adds labels that link the image to your repository.
- `build-push-action`: builds with the same Dockerfiles and the same context as
  `compose.yaml` (MST-003), then pushes the image.
- `cache-from` / `cache-to: type=gha`: stores Docker's layer cache in GitHub's cache, one
  per app (`scope`). Builds that only change code reuse the `npm ci` layer.

**Why tag with the commit:** `sha-3f2a…` always means the same code. A tag like `latest`
changes meaning with every push, and nobody can tell which version is running. In
MST-005 the server deploys an exact `sha-…`, and rolling back means choosing the
previous one.

---

## Step 4 · The badge, the merge, and the images

Add the badge under the title of the root `README.md` (replace `<you>` and `<repo>`):

```markdown
[![CI](https://github.com/<you>/<repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/<you>/<repo>/actions/workflows/ci.yml)
```

**Why:** anyone who opens the repository sees at a glance whether `main` is healthy.

```bash
git add README.md .github/workflows/ci.yml
git commit -m "ci: publish Docker images to GHCR from main"
git push
```

Merge the pull request (Squash and merge). The merge is a push to `main`, so the whole
workflow runs: `check`, then both `publish` jobs.

**Check:** on your GitHub profile or repository page, open **Packages**. You should see
`<repo>-api` and `<repo>-web`, each with a `sha-…` tag equal to the merge commit's hash.
New packages are **private** by default, which is what you want. The server will log in
to pull them (MST-005).

**About cost:** private repositories on GitHub Free have a monthly quota of Actions
minutes and package storage. Look at Settings → Billing once in a while; Docker builds
are the biggest consumer.

---

## Out of scope

Deploying (MST-005), browser tests, coverage thresholds, required status checks (they need
branch protection: see MST-000).

## After finishing: interview questions

1. CI and CD: what is the difference? Which part of each does this workflow do?
2. Why `npm ci` in CI instead of `npm install`?
3. Why does the workflow get a read-only token by default? What could a compromised
   dependency do with a token that can write?
4. What does `needs: check` guarantee about every image in the registry?
5. Why tag images with the commit hash instead of `latest`?

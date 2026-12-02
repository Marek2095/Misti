# How we work

Misti is built ticket by ticket, as at a job. What Misti is and where it is going:
[`spec.md`](spec.md).

Every ticket is a **step-by-step guide**: what to do, the code, and why each file and each
block of code exists. You learn by reading the explanation and building it yourself.

## The loop (one ticket)

1. **Read** the whole ticket once before touching anything: the story, the board, and the
   steps.
2. **Build** it step by step. Type the code instead of pasting it: typing makes you read
   every line. Run each step's check before moving on.
3. **Stuck?** Every step says what you should see. If you see something else, send your
   mentor the exact error message.
4. **Open a pull request on GitHub** from a branch named after the ticket (for example
   `chore/MST-000-repository` or `feat/MST-006-login`). Write
   [Conventional Commits](https://www.conventionalcommits.org/) messages. Then tell your
   mentor, who reviews it as a senior would.
5. **Fix** the review comments in the same branch, then merge the pull request yourself.
6. **Answer** the ticket's interview questions out loud. If one stumps you, reread the
   step that explains it.
7. **Log it** in [`PROGRESS.md`](PROGRESS.md), including the pattern you learned.

## Rules

- One ticket at a time.
- 1 hour 30 minutes a day. A session that ends with nothing working still counts: write
  down where you stopped.
- Official docs (NestJS, Next.js, Docker, PostgreSQL) are linked when a step needs more
  depth. Reading them is optional, and it is part of the job.

## Definition of done (every ticket)

- [ ] Every acceptance criterion is checked.
- [ ] Tests pass.
- [ ] Typecheck passes.
- [ ] CI is green on the pull request (from MST-004 on).
- [ ] The mentor's review comments are fixed.
- [ ] Merged into `main` through a pull request.
- [ ] Deployed to the VPS by the pipeline, and checked there (from MST-005 on).

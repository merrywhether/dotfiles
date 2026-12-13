# Global instructions (Risto)

## Lore: read `~/lore/readme.md` first

Risto's private knowledge lives in `~/lore`: one private git repo per scope, plus a routing
file, `~/lore/readme.md`. At the start of work in any repo:

1. Read `~/lore/readme.md`. It lists the lore repos on this machine and where writes go.
2. Read the notes for the code repo you're in. Each lore repo's `readme.md` gives its layout
   (per-repo notes usually sit in `repos/<code-repo>/`).

Durable context, plans and task notes go to lore, not into the checkout, unless Risto says
the content should be checked in and shared. "Update lore" means write there, then commit and
push that lore repo.

- Lore is private. Never copy its content anywhere public (checked-in files, PRs, issues,
  public repos) unless Risto asks.

## Test runs: CI judges, local stays small

This machine runs many agents at once. A big local test run (a full e2e or browser suite, a
baseline, repeated timing runs) slows and flakes everyone else's work.

- Locally, run only what a fix loop needs: one or two spec files, one worker.
- Anything you would wait on for more than a few minutes goes to CI: push and read the CI result.
  Compare a PR's CI failures with the main branch's latest CI run instead of re-running locally.
- Never put a local full-suite run into a brief or plan.

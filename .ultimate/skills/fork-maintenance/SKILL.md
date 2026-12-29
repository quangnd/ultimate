---
name: fork-maintenance
description: 'Keep this fork in step with upstream and register what it changes: merge upstream/durable (the user says "sync đi" or presses Update with @ultimate on a diverged clone), and close out any branch that changes core files with a divergence report. Use before merging upstream, and before the final report of a branch that touches core.'
---

# Maintain the fork

This repository is the user's fork: `origin` is `quangnd/ultimate`, where the lander pushes, and `upstream` is
`HazAT/ultimate`. Every core change is a place where an upstream merge can conflict, so each one is registered, and
each merge reads the register.

## What counts as core

`server/`, `shared/`, `web/`, `lib/`, built-in `extensions/`, `agents/`, `skills/`, `scripts/`, and anything else an
upstream merge can conflict with. `.ultimate/extensions/` and `~/.ultimate/` are not core: prefer them over a core
edit, and say in the report why a core edit was needed.

## Closing out a core change

Before your final report, put these facts in it, under the heading `Divergence report`. @ultimate writes them into a
`diverge-<topic>` memory (you do not):

- **What** it changes, in a few lines.
- **Why**: the user's goal.
- **Where**: the commits and your `#conversation`.
- **How to test it**: a command or a flow that fails without the change.
- **Upstream overlap**: the upstream area or file it touches, and whether upstream has something similar.

A change that reworks or drops an earlier divergence says which `diverge-*` memory to update or delete.

## Syncing upstream

1. `git fetch upstream`, then `git merge upstream/durable`: a normal merge commit. Never rebase, reset or force-push.
   Sync from `durable`, not `main`: on 2026-12-28 upstream's `main` became the Pi Roam code (unrelated history) and the
   app continues on `durable`. Never merge `upstream/main`, `roam`, `roam-release` or any `v2027.*` tag (those are Roam).
2. Read every `diverge-*` memory (`memory` lists them) and check each carry against upstream before resolving a
   conflict: a carry upstream now covers is dropped, but only after its proving test passes on upstream's version
   under parallel load (run it several times with workers in parallel). Then decide per conflict:
   - upstream already does it: drop ours;
   - upstream restructured the area: re-port our intent onto the new code;
   - unrelated: keep both;
   - unsure: ask the user with a card, naming the memory and the two options.
3. Expected conflict spots: `extensions/workspaces/workspaces.ts` (our
   release fixes sit in `release()`) and `extensions/browser/` (our fail-fast SDK step and its e2e test, which should
   use upstream's `createTestExtensionHost`). The voice controls carry was dropped in the 2026-11-29 sync: upstream's
   dictation covers them. A personal or project facet still
   written in React (`web.tsx`) shows an error card after a merge: move it with `extensions/README.md` "Moving a React
   facet to Solid". In
   `.ultimate/settings.json`, keep `lander.checks` as ours: the machine sets those numbers (`diverge-lander-checks`).
   Families are not carried in the project file any more: since the 2026-12-12 sync (v2) upstream's settings.json has no
   `families`, and this machine's live ones sit in `~/.ultimate/model-families.json`. If a merge brings `families`
   back there, drop them unless the models upstream names are missing from `ultimate.models()`.
   Since v2 there are no Dream automations (the built-in compaction-nudge replaces them). An agent overlay in
   `.ultimate/agents/` needs its base definition upstream: when upstream renames or removes the base, the overlay breaks
   agent discovery ("addTools needs an earlier definition") and dozens of tests fail at once, so delete the orphan (the reviewer-architecture overlay went this way in the 2026-12-09 sync).
   The reviewer is not an overlay any more: upstream's `agents/reviewer.md` follows `family: review`, and this machine's
   review family sits in `~/.ultimate/model-families.json` (since the 2026-12-14 sync).
4. Check that each local change survived: `git diff upstream/durable --stat` lists only what the fork adds, and each
   `diverge-*` memory's change is in it.
5. Run `pnpm check` and the tests of the files you resolved by hand, with the `test` tool (`pnpm test <path>`), never
   bash piped through `tail` or `grep`: a pipe hides the exit code and reports a failing run as passed.
6. In the report, say whether landing the merge needs a restart: yes when `server/`, `shared/`, `patches/` or
   `pnpm-lock.yaml` changed against the previous main (`git diff --stat HEAD~1 -- server shared patches pnpm-lock.yaml`
   on the merge commit), otherwise no. Tell @ultimate which `diverge-*` memories are now stale or dropped.

## Before you submit (pre-flight)

The lander reads `lander.checks` from the host checkout's `.ultimate/settings.json` (main), never from your branch. A
change to that block on your branch does nothing for your own landing: ask @ultimate to commit it on main first, then
merge main into your branch.

Main's checks are two commands: `pnpm check` (120 s), then `VITEST_MAX_WORKERS=4 pnpm test:affected` (1500 s).
`test:affected` takes only a base argument, so a reporter flag such as `--reporter=verbose` cannot be passed to it
(`scripts/test.ts`). A sync, and any change under `lib/`, `server/` or `shared/`, runs both whole suites inside that
one check.

1. Compare main's checks with yours: `git -C <host clone> show HEAD:.ultimate/settings.json` against your copy. If
   they differ, merge main into your branch before submitting, or the lander's own merge conflicts on that block.
2. Check the load: `uptime`. Submit only when both the 1-minute and the 5-minute load are below 15 and Spotlight is
   quiet (`ps -Ao pcpu,comm -r | grep -E 'mds_stores|fseventsd'` under about 20%). Wait with short interruptible
   checks, not one long sleep.
3. Run `pnpm test:affected` yourself before submitting, and the e2e tests of every file you resolved by hand
   (`pnpm test:e2e <path>`), with the `test` tool, so a real failure shows up here first.

## When the lander rejects

After the first rejection, read the lander's failing output (lander conversation, `ultimate.lander` entries), not just
its verdict, and decide which kind it is:

- **A test fails on an assertion** in an area the merge touched: a real failure. Fix it.
- **Timeouts or hook timeouts in tests the merge did not touch**: possibly load, but only provisionally. Run one
  failing test alone on your branch and on a clean main checkout. It counts as load only if it passes alone on both;
  then resubmit once, unchanged, when the load is quiet (step 2 above). A failure on a quiet machine is a real race,
  even in a test the merge did not touch: in the 2026-12-06 sync two upstream tests failed on clean main too
  (instance-previews, image-resize). Reproduce it with several parallel runs on branch and main, fix the test, and
  never raise its timeout. If it fails alone, it is one of the other causes seen so far:
  - a branch setting the lander ignores (the lander uses main's `lander.checks`, not yours);
  - the 120 s stall guard (`Stalled: no output for 2 min`): a silent run was stopped, so look for a test or check that
    prints nothing for two minutes;
  - a total-time cap: the check hit its `timeout` while tests were still passing (raise it on main, not on the branch);
  - a platform-only test bug, such as a shortcut test that presses `Control+k` where macOS needs `mod+k`.

After two rejections, stop. Report to @ultimate with the failing tests, the load at the time, and the kind above. Do
not change the lander settings or resubmit until it answers.

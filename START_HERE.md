# Start here: GoSaaS FSCR

This repo is **Oracle's official FSCR** (Fusion Setup Configuration Registry, upstream
`oracle/Fusion-Setup-Configuration-Registry`) **plus GoSaaS's gap skills** for the setup tasks
FSCR did not cover yet. Oracle's files are unchanged. GoSaaS added only:

| Path | What it is |
|---|---|
| `gaps-filled/` | GoSaaS skills for 935 "gap" tasks, one folder per task, with a `STATUS.md` card and evidence |
| `GOSAAS_INDEX.md` | every gap task by module: our status and **which skill to use** |
| `gosaas/index.json` | the same for AI agents, plus every Oracle task skill |
| `gosaas/build_index.py` | rebuilds the two index files |
| `START_HERE.md`, `CLAUDE.md`, `.gitignore` | this guide, rules for Claude, and files kept out of git |

## Which skill to use for a task

1. **GoSaaS skill marked tested** (`gaps-filled/...`): use it first. It was run against a live Oracle
   Fusion test environment, read back and checked. Oracle's skill, if any, is the fallback.
2. **Oracle skill**: when we did not test ours (written, failed, screen-only or open).
3. **GoSaaS skill marked written**: not tested. Read its `STATUS.md` card first.
4. **Screen-only**: no API route was found; do it on the Oracle screen (see the module's `screen-only.csv`).
5. **None**: still a gap.

`GOSAAS_INDEX.md` and `gosaas/index.json` already apply this rule to every task.

## Get going (about 15 minutes)

1. Install **Git** and **Python 3.12** (tick "Add to PATH"). On Windows also turn on long paths:
   `git config --global core.longpaths true`.
2. Clone this repo and open the folder.
3. Ask the repo owner for the **sign-in file** `fscr-signin-values.txt`. Put it in the repo root. It is
   in `.gitignore`: never commit it, never paste its values into a chat.
4. Stop git from tracking your filled sign-in settings:
   `git update-index --skip-worktree core/auth/fusionEnv.properties`
5. Open **Claude** (Claude Code, or the Claude desktop app's Code tab) in this folder and say:
   `Set up FSCR sign-in from fscr-signin-values.txt`.
   Claude fills `core/auth/fusionEnv.properties`, enrolls the trust and opens the Oracle sign-in page in
   your browser. You sign in there yourself.
6. Then ask for a task, for example: `Do the setup task Manage Payment Terms` or
   `Which skill do I use for AP_MANAGE_INTEREST_RATES?`. Claude looks it up in `gosaas/index.json`.

## Rules for test data

- Name every record you create with your own prefix, for example `FSCRT_<your initials>_`.
- Only create new test records. Never change or delete existing data unless a skill says it is a
  test-and-restore step.
- Real company or customer names never go into the test environment or this repo.

## Updates

The repo owner pulls Oracle's new releases (`git pull oracle main`), copies in new gap skills and runs
`python gosaas/build_index.py`. You just run `git pull`.

## Licence

Oracle's FSCR is under the Universal Permissive License 1.0 (`LICENSE.txt`). GoSaaS's additions are
offered under the same licence.

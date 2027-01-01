# PILOT.md

What a plane can and cannot do in this repo. The node quotes this page whole into the planner, worker and reviewer
briefs, so it stays short. `CLAUDE.md` here is not about this repo: it holds the instructions for the whole org.

## Flight code

This repo's flights are coded `GIT` and the issue number: the flight on issue 31 is `GIT31`, on branch `flight/git31`.
A further flight on the same issue takes a letter, a to e (`GIT31a`).

## What is here, and who reads it

- `CLAUDE.md` is loaded into every session that runs under the org root, through the `.github` clone there. Keep it
  short and true for every repo; detail goes into a page under `docs/`, with one line in `CLAUDE.md` that says when to
  read it.
- `docs/` are the org's shared pages. Other repos link to them by path and pilot hands `docs/ui-changes.md` to its UI
  legs, so a page is not renamed or moved without a flight in each repo that names it.
- `profile/README.md` is the org's public page on GitHub. `SPONSORS.md` and `.github/FUNDING.yml` are public too, and
  GitHub shows the funding links on every repo of the org that has none of its own. Their wording is the owner's:
  change only what the issue asks.
- `scripts/check-pins.py` and the workflows `check-pins.yml` and `check-pins-org.yml` check the NuGet pins of the
  org's repos (`docs/pinning.md`). Repos call `check-pins.yml` at `@main`, so a change to it or to the script reaches
  them the moment it merges. Keep its inputs working.

## What a plane can and cannot do

- A plane is a git worktree at `<repo>/.claude/worktrees/<code>` on `flight/<code>`. Work and commit only there. Do not
  push, open a PR or merge; the controller lands the flight. Leave nothing uncommitted, and put scratch output
  outside the plane.
- **A flight here changes this repo only.** Most issues labelled `framework` track work across several repos. The code
  for one is a flight in the repo that holds it: `pilot follow-up <owner/name> --title ...`, never `gh issue create`.
  Only the page that describes the result is changed here, once it is true.
- **Every statement about another repo is read, not remembered.** Read it on that repo's default branch
  (`git -C <clone> fetch`, then `git -C <clone> show origin/HEAD:<path>`, or `gh api`), never from the files of a
  sibling clone, which may be behind or on another branch. Say in the leg's report what was read, and where. In Git Bash
  on Windows a path that starts with a dot (`origin/HEAD:.github/...`) needs `MSYS_NO_PATHCONV=1` before the command.
- A plane does not write to a sibling clone, and does not change a setting of the org or of a repo.

## Build and check

There is nothing to build, and no CI runs on a change to the docs. The review is the only other reader, so a leg's own
check has to prove its change. From the repo root:

```bash
git diff --check origin/main...HEAD
python scripts/check-pins.py <path to a repo's Directory.Packages.props> --only SharpAstro
```

- For a page: the first command, then open every link and path the change adds, and look up every name, number and
  command it states.
- For the script: the second command on a real props file. Exit code 1 is a finding about that repo, 2 means the
  checker itself failed. A PR that changes the script or `check-pins-org.yml` also runs it on every props file in the
  org; one that changes only `check-pins.yml` runs nothing.
- For a workflow: that command reads no workflow file, so run the bash of each changed `run:` step. Put it in a file in
  a folder outside the plane, beside the files it reads (`check-pins.yml` reads the script at `.org-ci/scripts/` and a
  props file), and run it with `bash -e`, as Actions does, with the step's `env` (there `PROPS`, `ONLY`,
  `FAIL_ON_MAJOR`) set, and `GITHUB_STEP_SUMMARY` and `GITHUB_OUTPUT` each naming a file (the `find` step of
  `check-pins-org.yml` writes to both), once for each exit path the change touches. Git Bash on Windows has no
  `python3`: first `python3() { python "$@"; }; export -f python3`. Name in the report what of the YAML was not run
  (triggers, inputs, expressions, checkouts).

## How a flight merges

- main has no merge queue, but its ruleset requires **linear history** and refuses force pushes, so a PR lands by
  squash or rebase, never as a merge commit. Take main by a merge (`git fetch origin`, `git merge origin/main`), never
  a rebase, and never push with `--force`. A merge that resolved a conflict cannot be rebased onto main; say so in the
  leg's report, so the PR lands squashed.
- Nothing is released from here. A merged change to `CLAUDE.md` or `docs/` reaches a machine's sessions when its
  `.github` clone is pulled.

## Writing

No em-dashes, and no `--` in their place: a full stop, a comma, a semicolon or parentheses. This holds for prose,
comments and commit messages. Some older lines still have them; leave those unless the flight changes the line.
Wrap prose at about 120 characters.

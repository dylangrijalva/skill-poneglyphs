---
name: sync-upstream
description: Bring a GitHub fork up to date with the repo it was forked from - update the local default branch, sync the fork's default branch on GitHub, merge it into a feature branch, resolve conflicts, run the project's checks, and push. Use when the user asks to update, sync, or catch up their fork or branch with upstream / the original repo.
argument-hint: "[branch] [--no-push]"
context: fork
agent: general-purpose
---

# Sync a fork with its upstream

Arguments: `$ARGUMENTS`. The first word that isn't a flag is the feature branch to update. `--no-push` means stop before pushing.

## Hard rules

- Never force-push, never `gh repo sync --force`, never skip hooks (`--no-verify`), never rewrite published history.
- Never push to the upstream repo.
- If any step would discard commits that exist only locally or only on the fork, stop and report.
- The repo's own instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) override this skill's defaults for checks, formatting, and commit rules.

## 1. Work out the layout

Run `git remote -v` and get each GitHub remote's `owner/repo`. For each one, run `gh api repos/<owner>/<repo> --jq '{fork, parent: .parent.full_name, default_branch}'`.

- **Fork remote:** the remote whose repo has `fork: true` and is owned by the user (`gh api user --jq .login`).
- **Upstream remote:** the remote whose `owner/repo` is the fork's `parent`. Remote names vary (`upstream`, `origin`, anything else), so match by URL, not by name. If no remote points to the parent, add one: `git remote add upstream https://github.com/<parent>.git`. Say so in the report.
- **Default branch:** the parent's `default_branch` (`main`, `master`, ...). Below it is called `<default>`.
- If the repo isn't a fork, or no single fork/parent pair is clear, stop and report what you found.
- **Feature branch:** the argument if given. Otherwise the current branch, if it isn't `<default>`. If you are on `<default>` with no argument, do steps 2–4 only and list the user's other local branches in the report.

Clones may be shallow, so `git merge-base` against old refs can wrongly report "no common ancestor". For how two refs relate, ask GitHub: `gh api repos/<parent>/compare/<default>...<fork-owner>:<fork-repo>:<ref> --jq '{status,ahead_by,behind_by}'`.

## 2. Preflight and fetch

- `git status --short` and record the current branch. If tracked files are modified, stop and report: don't stash or discard them. Untracked files may stay. Before switching branches, check that none of them would be overwritten by files tracked on the target branch.
- `git fetch <upstream-remote>` and `git fetch <fork-remote>`, one remote per command.

## 3. Local default branch

Run `git switch <default> && git merge --ff-only <upstream-remote>/<default>`. If it can't fast-forward, local `<default>` has its own commits: stop and report. If the branch doesn't exist locally, create it to track upstream.

## 4. Fork's default branch on GitHub

Check the compare API for the fork's `<default>`. If `ahead_by` is 0, run `gh repo sync <fork-owner>/<fork-repo> --branch <default>`, re-check until it reports `identical`, then fetch the fork remote. If `ahead_by` > 0, stop and report the extra commits.

## 5. Merge into the feature branch

`git switch <branch>`. Note any commits not yet on the fork (`git log --oneline <fork-remote>/<branch>..<branch>`, if that ref exists). Then run `git merge <upstream-remote>/<default> --no-edit`.

## 6. Resolve conflicts

For each file in `git diff --name-only --diff-filter=U`:
- Compare each side to the merge base, ignoring whitespace: `git diff -w $(git merge-base HEAD <upstream-remote>/<default>) HEAD -- <file>` and the same with the upstream ref. Huge conflicts are often just re-indentation around a small real change.
- If one side's change is small, take the other side's whole file (`git show <ref>:<file> > <file>`), reapply the small change, and run the project's formatter on the file.
- If upstream deleted something the branch still has, keep it deleted unless branch code still uses it. Grep to check.
- For lockfiles (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `Cargo.lock`, `poetry.lock`, ...), take upstream's version and regenerate it with the project's package manager instead of hand-merging.
- Validate structured files (JSON, YAML, TOML) by parsing them, and confirm no `<<<<<<<` markers remain.
- If both sides changed the same logic in incompatible ways, run `git merge --abort` and report the conflict instead of guessing.
- `git add` the resolved files and run `git commit --no-edit`, letting hooks run.

## 7. Run the project's checks

Find how this project checks changes. Look first at the repo's agent or contributor docs, then at `package.json` scripts, `Makefile`, `justfile`, `Cargo.toml`, `pyproject.toml`, or CI workflows. Prefer a documented "check changed files" or pre-push gate over the full suite. Install dependencies first if the merge changed them. Run the checks *after* the merge is committed, so diff-based checks compare against upstream and cover only the branch's own changes.

Fix failures the merge caused, commit, and rerun once. For failures that also happen on upstream's `<default>` or in code the branch doesn't touch, report them instead of fixing them. If the project has no discoverable checks, say so.

## 8. Push

Unless `--no-push` was given or checks still fail, run `git push <fork-remote> <branch>` (a plain push only; add `-u` if the branch has no upstream yet). If it's rejected because the fork moved, fetch and merge `<fork-remote>/<branch>`, then repeat steps 6–7. Don't force.

## 9. Finish

Return to the branch the user started on, if it was different.

## Report

Write for someone who may be new to git: plain language, without jargon like "fast-forward" or "merge base". Cover:
- Which repo is the original and which is the user's copy, as detected.
- Whether the local default branch, the fork's default branch, and the feature branch are now up to date, and how many new commits came in.
- Each conflict, in one sentence: what clashed and what was kept.
- Check results, and anything pushed (including earlier unpushed commits that went up with it).
- Anything stopped or left for the user to decide, with the reason.

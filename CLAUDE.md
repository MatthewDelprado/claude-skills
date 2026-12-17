# claude-skills — repo rules

## No workplace specifics

This repo is public and installed on both personal and work machines. Never name a workplace in it: no employer or client names, internal product or team names, work email addresses, work GitHub account handles, internal URLs, or internal tool names.

This covers everything that lands in the repo or its history: skill files, the README, manifests, commit messages, PR titles and descriptions, and commit author emails. Say "a work machine" or "the work repo" instead.

Workplace-specific behaviour belongs in that workplace's own repo, as a config override (`.claude/close-out.md`, `.claude/session-title.md`), never here.

## Agents don't merge PRs here

Open the PR and stop. Don't run `gh pr merge`, enable auto-merge, or merge any other way, even when asked to "merge it": say that the user merges, and link the PR. GitHub makes the merging account the author of a squash commit, and a work machine's `gh` is logged in as a work account, so an agent merge puts a work identity on `main` however carefully the branch's own commits were made. The user merges in the browser signed in as the personal account, or from a personal machine. Before merging in the browser, check that the merge dialog's commit email is the personal address.

## Known history

A few early commits predate the no-workplace-specifics rule and carry a work author identity. They were left in place on purpose: rewriting `main` would break every clone and the installed plugin. Two later squash merges, `a85762a` (#31) and `0fd1d91` (#33), also carry one: an agent merged them with `gh` from a work machine, which is why agents no longer merge here. They were left in place for the same reason. A third, `afbe607` (#35), was merged by hand in the browser and still carries one, because GitHub takes a web merge's author email from the merging account. It was left in place too. Reviewers should not flag the commits already on `main` as of this note; any new commit with a work identity must still be flagged. New commits must not repeat it: on a work machine, check `git config user.email` before committing here.

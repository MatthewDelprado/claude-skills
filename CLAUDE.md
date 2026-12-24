# claude-skills — repo rules

## No workplace specifics

This repo is public and installed on both personal and work machines. Never name a workplace in it: no employer or client names, internal product or team names, work email addresses, work GitHub account handles, internal URLs, or internal tool names.

This covers everything that lands in the repo or its history: skill files, the README, manifests, commit messages, PR titles and descriptions, and commit author emails. Say "a work machine" or "the work repo" instead.

Workplace-specific behaviour belongs in that workplace's own repo, as a config override (`.claude/close-out.md`, `.claude/session-title.md`), never here.

## PRs are opened and merged from the personal account

GitHub makes the account that **opened** a PR the author of its squash commit, whoever merges it and however carefully the branch's own commits were made. A work machine's `gh` is logged in as a work account, so a PR opened there puts a work identity on `main` when it merges.

- **Opening:** open a PR only when `gh api user --jq .login` is `MatthewDelprado`, the personal account that owns this repo. Otherwise push the branch and stop: give the user the compare link (`https://github.com/MatthewDelprado/claude-skills/compare/<branch>?expand=1`) to open it in the browser, signed in as the personal account. If a PR here was already opened by another account, don't merge it: close it and reopen it on the same branch from the personal account.
- **Merging:** agents don't merge. Don't run `gh pr merge`, enable auto-merge, or merge any other way, even when asked to "merge it": say that the user merges, and link the PR. This keeps the work account off the PR's "merged by" line too.

## Known history

A few early commits predate the no-workplace-specifics rule and carry a work author identity. They were left in place on purpose: rewriting `main` would break every clone and the installed plugin. Three later squash merges, `a85762a` (#31), `0fd1d91` (#33) and `afbe607` (#35), also carry one, because a work account opened those PRs. #35 was merged by the personal account and still got the work identity, which showed that the opener, not the merger, sets the author. They were left in place for the same reason. Reviewers should not flag the commits already on `main` as of this note; any new commit with a work identity must still be flagged. New commits must not repeat it: on a work machine, check `git config user.email` before committing here.

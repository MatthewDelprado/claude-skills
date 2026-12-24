# close-out config — claude-skills

## Session summary
- Path: none. The PR description and issue comments are the record; this public repo keeps no session notes.

## Git
- Every change lands through a PR, squash-merged. Never push to `main`. Commit close-out's own changes on a branch, push it and open a PR.
- PRs here are opened from the personal account only, and agents never merge them (see `CLAUDE.md`). Before `gh pr create`, check `gh api user --jq .login` is `MatthewDelprado`; if not, push the branch and put the compare link in the report instead. No `gh pr merge`, no auto-merge: link the PR and leave the merge to the user. This overrides any merge the close-out skill describes, such as Step 7's landing or an Extra step. Step 1's merged-branch cleanup still runs on PRs the user has merged.

## Docs
| File | Check |
|---|---|
| `README.md` | When a session adds a skill or changes what one does: every folder in `skills/` has a row in the skills table, and each row still describes what that skill does. |

## Gates
### check.py
- **When:** always, before pushing
- **On fail:** stop
- `python3 scripts/check.py` (CI runs the same check)

### No workplace specifics
- **When:** always, before committing
- **On fail:** stop
- `git config user.email` is the personal address, not a work one.
- The diff, commit messages and any PR title or body name no employer, client, internal product or team, work email, work GitHub handle, internal URL or internal tool (see `CLAUDE.md`).
- Every PR this session opened was opened by the personal account (`gh pr view <n> --json author`), and no agent merged one. A squash commit's author comes from the PR's opener, so a work-opened PR must be closed and reopened from the personal account before anyone merges it. If one has already merged, check its commit's author email on `main`. If it's a work one, flag it by hash in the report and add it to `CLAUDE.md`'s known history in this run's PR. Don't revert or rewrite it.

## Issues
- Repo: `MatthewDelprado/claude-skills`. No in-progress label, so claims are a comment only.
- Every issue filed gets two labels: the skill's name (for example `close-out`, `show-me`; create it if missing) and a type: `feedback`, `enhancement` or `bug`.

## Extra steps
### After Step 7 — Update the local plugin
If a PR merged to `main` this session (the user merges; agents don't), run `claude plugin marketplace update dp-skills`, then `claude plugin update dp@dp-skills`, and say a restart is needed to load it.

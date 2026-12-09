# close-out — improvement proposals

Proposals from Step 6 runs. Each `## ` heading is one theme; add new evidence to an existing theme rather than opening a duplicate (see Step 6's dedupe rule).

## Work done in another repo or a scratch clone isn't checked

**Seen:** 2026-10-19. The session's real work was in a different repo from the one close-out ran in, edited through a temporary clone in the session's scratchpad. Step 1 only inspects the current repo, so it reported a clean tree with nothing to land, and none of the steps looked at the other repo. The scratch clone was also wiped when the session restarted partway through, so a commit left there unpushed would have been lost without any warning.

**Proposal:** add to Step 1:

- List every repo this session wrote to (from the conversation: `git -C <path>` commands, clones, `gh` PRs against another `--repo`), not only the current one.
- For each one, check for uncommitted changes, unpushed commits (`git -C <path> status -sb`), and branches or PRs the session opened that are still open. Report each, and treat work held only in a scratch or temp directory as at risk.
- Check the author email on this session's commits in each repo (`git -C <path> log --format="%ae" <range>`) against that repo's expected identity, if its config or CLAUDE.md names one. A machine's global git identity can be wrong for a repo it shares with other machines.

## Setup run from a side session lands the config on a side branch

**Seen:** 2026-11-18, in a work repo. Close-out ran in a side session: a worktree on its own branch, started by an orchestrator session that merges on the user's word. The repo had no `.claude/close-out.md`, so setup ran its full interview there. The new config was committed only to that side branch. Until the orchestrator merges it, other sessions (the main checkout, other side sessions) see no config and would run setup again, possibly with different answers.

**Proposal:** add to `setup.md`, before step 3 ("Ask"):

- If the run is in a worktree on a branch that isn't the repo's working branch (or the session was started by another session), say so before the first question. Recommend running setup from the main or orchestrator session instead, or carrying on with a note that the config only reaches other sessions once this branch merges.
- If setup goes ahead there, the closing report names the branch holding the config and tells the orchestrator (or parent session) to merge it, so no second setup runs in the meantime.

## Proposed rule changes go to the user with only one view behind them

**Seen:** 2026-11-21, in a personal repo. The ways-of-working reflection proposed a new `CLAUDE.md` rule: regenerate a generated file after every merge, since two merges had left it stale. The user asked for a council before deciding. Three subagents ran in parallel: one for the rule, one sceptic, one on placement. Two backed a reworded rule. The sceptic found that a test already names the fix and that both misses came from branches cut before the generator existed. That settled it: no rule. The user then asked for a council on every change close-out proposes, and it was added to that repo's `.claude/close-out.md`.

**Proposal:** add to Step 6, after "Route each finding", and apply it to any extra step that proposes rules:

> **Council before proposing.** If this run has a proposed change to put to the user (a Step 6 proposal, a config diff, a new rule for `CLAUDE.md` or a skill), run the `council` skill on it before asking. Give it the exact wording, the evidence and the files to read, but not your own verdict, with `POSITIONS="add it as worded, add it reworded or somewhere else, don't add it"`. Brief the "don't add" advocate to check whether a test, a failure message or an existing rule already covers it, or whether it was a one-off, and the "reworded or elsewhere" advocate to check who actually trips on it and whether this is the right file, trigger and wording. Show council's verdict and what would flip it, then ask.
>
> If `council` isn't installed, run the same three positions as parallel subagents yourself, each replying in under 150 words, and show their verdicts in a short table with a recommendation.

Skip the council when the run proposes nothing, and for a pure fact fix (a stale path or name), where there is nothing to weigh. Council's own "is this actually a hard decision?" check also skips it when one answer is obvious.

*(Updated 2026-12-09: the `council` skill landed after this proposal was first written, so the proposal now calls it instead of describing its own three reviewers.)*

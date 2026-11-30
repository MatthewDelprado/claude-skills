---
name: lost
description: Zoom out and reorient when a session has got deep or long. Restates the goal as an outcome, shows where the work stands against what "done" means, lists what's left in order with who does each step, and ends on one clear next step or decision, with preview links to anything that needs a look. Trigger on "lost", "/lost", "I'm lost", "where are we", "where are we at", "reframe where we are", "what's the goal again", "zoom out", "remind me what we're doing". Not for re-explaining the last message (bro) or stepping through the remaining work one prompt at a time (whats-next).
---

# lost

The user has lost the thread. Give them the map: where we're going, where we are, the route from here, and the one thing to do next. Re-orient; don't do new work.

Works in any repo, on any kind of session (code, design, research, admin).

## Gather first, silently

Build the picture from what actually happened, not from memory of the plan:

- The goal: the issue, ticket, plan or brief the session is working towards, and its "done when" criteria if it has them.
- The state of each piece: merged, open, drafted, blocked, not started. Check it (`gh pr view`, the issue, the file) rather than recalling it.
- Anything we've wandered into that isn't the goal.
- Review links: preview deploys, Storybook or Chromatic stories, published pages and artifacts, rendered docs, the issue itself. Look in PR checks and deploy comments (`gh pr checks`, `gh pr view --comments`) and in this session's own output.

Never ask what a lookup would answer.

## The shape

Always these parts, in this order. Leave out a part only where it says so.

1. **The goal (`<issue>` if there is one):** two or three sentences, as an outcome, ending with what "working" looks like. Not a task list.
2. **Where we are:** a table, one row per "done when" criterion, with a state of ✅ Done, 🟡 Nearly done or ⬜ Not started, plus a short line of evidence (a PR, a count, a date, a preview link). If there are no written criteria, derive 3–5 milestones from the goal.
3. **⚠️ We've drifted** (only if we have): one or two sentences on what we've been doing that isn't the goal, and what it's costing.
4. **What's left, in order:** numbered, blockers first. Each item says what it is, why it matters if that isn't obvious, who does it (me, you, or another team) and roughly how big it is.
5. **Optional, later** (only if there is any): one line for things that aren't needed to reach the goal.
6. **Next:** exactly one step or one decision. See below.

Aim for about 150–400 words. The table carries the most value, so keep it even when everything else is short. When only one step is left, collapse to three lines: the goal, where we are, next.

## The goal isn't written down

If nobody ever stated the goal, infer it from the session and label it **The goal (inferred, please check):**. Then the Next is almost always to confirm it, since everything else depends on it.

## Links

Link to what the user would look at, not the code: a preview, a story, a published page, a rendered doc, the issue. A PR is linked only as the place to approve or merge, never as "go read the diff". Put each link where it's relevant: in the table's evidence, on the step that needs it, and in Next.

- No preview exists yet: say so ("no preview yet; it goes up after step 2").
- Never build a URL from a pattern or a guess. If you can't confirm a link, leave it out and say where to find it. A link that looks right but goes nowhere is worse than none.

## Next

The last block, always labelled **Next:**, holds one thing, never a list:

- **An action:** what happens, who does it, and what to check when it's done, with the link. If it's yours, say you're starting unless they stop you, then start.
- **A decision:** the question, the options, your pick and the reason in one line. If the decision has two to four clear answers and `AskUserQuestion` is available, ask it there too, with your pick first, so they can answer in one click.

Pick the step that decides whether the goal works, or that unblocks the most. If the user has to act before anything else can move, that's the Next.

## Worked examples

`references/examples.md` has four: a feature mid-way, a session that drifted, one with no stated goal, and one that's nearly done. Match their length and tone.

## Related skills

- `bro` re-explains the last message in plain words. Use it when the message is the problem, not the bigger picture.
- `whats-next` walks the remaining work one prompt at a time. It's a natural follow-on once `lost` has set out the route.

## Anti-patterns

- Retelling the session's history instead of stating where things stand.
- Recalling states from memory when one command would check them.
- Ending on two next steps, or on "let me know how you'd like to proceed".
- Linking a diff or source file for something that has a preview.
- A guessed or made-up URL.
- Padding the table with criteria nobody cares about, or skipping it.
- Doing the next step's work inside the reply, beyond starting an action that's yours.

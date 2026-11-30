# lost: worked examples

Four made-up sessions, each a different shape. The URLs are placeholders; real runs use only links they've confirmed.

---

## 1. A feature mid-way

**The goal (#41):** people can export any report as a CSV from the reports page, and the file opens cleanly in Excel and Google Sheets. It's done when a non-technical user can export the monthly report without help.

**Where we are**

| #41 "done when" | State |
|---|---|
| Export button on every report | ✅ Done. [See it on the preview](https://preview-44.example.app/reports). |
| CSV matches the screen, including filters | 🟡 Nearly done. Dates come out as text in Excel. [Sample export](https://preview-44.example.app/reports/monthly/export.csv). |
| Large reports (10k+ rows) don't time out | ⬜ Not started. No preview yet. |

**What's left, in order**

1. **Fix the date format.** Small, and I'll do it.
2. **Stream large exports.** Medium; it needs a 10k-row fixture to test against.
3. **Have one person try it.** Only you can: hand someone non-technical the [preview](https://preview-44.example.app/reports/monthly) and watch.
4. **Close #41.**

**Optional, later:** an XLSX export. It was mentioned once, but #41 doesn't need it.

**Next:** I'll fix the date format now. Once it's live, open the [sample export](https://preview-44.example.app/reports/monthly/export.csv) in Excel and check the dates show as dates.

---

## 2. A session that drifted

**The goal (#58):** the `checkout` test stops failing at random in CI, so a red build means a real problem again.

**Where we are**

| #58 "done when" | State |
|---|---|
| The cause of the flake is found | 🟡 Probably. The test depends on a clock that ticks over midnight UTC. Not confirmed. |
| The test passes 50 runs in a row | ⬜ Not started. |

**⚠️ We've drifted.** The last hour went on tidying the test helper file. It's fine work, but it isn't #58, and it has tripled the diff.

**What's left, in order**

1. **Move the helper refactor to its own branch**, so it doesn't hold up the fix. One command.
2. **Pin the clock in the test** and run it 50 times. I can do both.
3. **Open a PR for #58 on its own.**

**Optional, later:** the helper refactor as its own PR.

**Next:** decide whether the helper refactor moves to its own branch (my pick: it keeps #58 small and quick to review) or stays in this PR. Nothing to preview; this is a test-only change.

---

## 3. No goal was ever stated

**The goal (inferred, please check):** you seem to be deciding whether to move this repo's build from Webpack to Vite. Nobody has said so outright.

**Where we are**

| What a decision needs | State |
|---|---|
| Does the app build under Vite? | ✅ Yes, on a test branch, apart from two plugins. [Test build](https://vite-trial.example.app). |
| Is it faster? | 🟡 Partly. Dev start-up went from 41s to 3s. Production build not timed. |
| What breaks? | ⬜ Unknown. Nobody has checked the two unsupported plugins. |

**What's left, in order**

1. **Confirm the goal.** Only you can: real migration, or just exploring?
2. **Time the production build.** I can do it.
3. **Find replacements for the two plugins**, or confirm there are none.
4. **Make the call:** migrate, or drop it.

**Next:** decide whether this is a real migration or just exploring. Everything else depends on it, and if it's exploring we stop after step 2. The [test build](https://vite-trial.example.app) is up if you want to see it working first.

---

## 4. Nearly done (the short form)

**The goal (#72):** the README install steps work on a fresh machine.

**Where we are:** ✅ the steps are rewritten and tested on a clean container. Only the merge is left.

**Next:** merge [#73](https://github.com/example/repo/pull/73). The [rendered README](https://github.com/example/repo/blob/readme-fix/README.md) is what changed.

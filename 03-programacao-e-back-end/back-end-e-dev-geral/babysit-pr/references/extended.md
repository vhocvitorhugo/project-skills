# Conteúdo modularizado


Resolve only what is actually closed: fixed and pushed, rejected with evidence, or deferred with an
issue filed. Never resolve a thread whose question you have not answered. Resolution claims the loop
is closed, and a false claim is worse than an open thread.

## Non-blockers: one batched ask per round

Don't interrupt per finding, and don't silently decide. Once per round, after the blockers are
handled, bring the non-blocking findings as one list with a recommendation each (fix now, open an
issue, or reject) and let the user choose:

> Round 2 on PR #123. 1 blocker fixed and pushed (`a1b2c3d`). Three non-blocking findings left:
> 1. debate-review: extract the duplicated fixture in `test_foo.py`. Recommend issue, touches
>    files outside this change
> 2. Codex: `Counter` comparison could use `==` directly. Recommend fix now, one line
> 3. Greptile: docstring missing on the new helper. Recommend fix now, trivial
> Fix 2 and 3 in the next push, issue for 1?

Whatever they decide, close each thread the same way as any other finding. Anything deferred gets a
real issue with enough context to act on months later: a link back to the thread, the file, and why
it was deferred. Not just a title.

## Re-trigger within a fixed budget

One invocation gets the initial harvest plus at most two consolidated repair pushes and two
re-review cycles unless the user explicitly asks to continue. After each push you start the next
round yourself. How depends on the reviewer, because they are triggered in three different ways:

- debate-review is a local script, not a bot, and it works on both forges. You run it, it does the
  whole review while you wait, and it exits once the review is posted. Nothing to mention, nothing
  to poll:

  ```bash
  node "<debate-review skill-dir>/scripts/review-pr.mjs" <pr-url>
  ```

  (`<debate-review skill-dir>` is wherever that skill is installed, `~/.agents/skills/debate-review`
  on a standard install.) Only use it if separately installed, reviewed and authorized (it may call paid models and post publicly). Run it through supported background tooling, keep working, and harvest when the command
  exits. It prints the review URL; exit code 3 means this head was already reviewed. It reviews
  exactly one head sha per run, so a run after a push always produces a fresh round. A run takes
  10 to 20 minutes.
- Codex is a GitHub app (there is no GitLab equivalent). Mention `@codex review` in a PR comment,
  then wait. It answers 8 to 15 minutes later, against whatever head was current when it ran. Check
  `commit_id` on its review before believing it covers your push.
- Greptile and similar bots re-review every push on their own. Don't summon them; handle their
  findings when they show up.

For a bot you are waiting on, wait at most 10 minutes past its usual window. If it is silent or
rate-limited, mark that reviewer unavailable; do not wait out a cooldown. The one exception is the
merge-gate reviewer at the merge gate, which has no timeout (see "Before merge"). Even a final
test-only, documentation-only, or nit-only push gets a round. The merge gate below is meaningless if
the last push went unreviewed.

Run the repository's required gate once per consolidated repair push; never rerun an already-passing
gate for the same SHA. If the user says "stop", "enough", or "push whatever you have", cancel active
polls and long gates, run the smallest relevant check that can finish promptly, publish the safe
work, disclose any incomplete gate, and do not trigger another review round.

Rounds should shrink. If round three is as large as round one, something systematic is wrong. Say
so rather than grinding. Findings that recur in the same shape usually mean the fix addressed a
symptom instead of the cause, which is worth surfacing.

At the budget boundary, stop and hand off the exact remaining findings, unresolved threads, last
reviewed SHA, and unavailable reviewers. Never describe an unreviewed head as clean.

## Before merge

Follow the repository’s current required checks, protections and maintainer/review policy; a bot response is not universal merge authority. This skill’s suggested review coverage is an explicit clean round from the configured reviewer on the exact merge
candidate, the final head sha. Which reviewer that is depends on the repo.

When the repository requires Codex and triggering it is authorized, mention `@codex review` after the final push and wait within the agreed budget. A
clean round is Codex saying so in plain words ("no findings", "good job") against the final head. No
reply yet is not a pass. Codex answers 8 to 15 minutes after a push, and merging inside that window
is how a real finding lands minutes after the merge.

Where debate-review is the reviewer (on GitLab it is usually the only one), run it on the final head.
A clean round is all three of: its round body present in `.reviews` with `debate_head` equal to the
final head sha, `debate_agreed` and `debate_contested` both zero, and no unresolved reviewer threads.
If the body is missing (a run can fail after posting inline comments), the gate has not been met;
re-run it, don't infer.

Either way, a finding is a new round, not a merge. Silence well past the usual window is something
to report to the user, not approval.

Re-harvest and re-read the PR's most recent comments before proposing a merge. A watcher settled
into a quiet interval can miss a late round, and a comment posted after your last check is exactly
the one that gets merged over.

Then ask the user whether to merge. Never merge on your own initiative. Report: rounds run,
blockers fixed with their SHAs, findings rejected and why, issues filed, unresolved threads
remaining (ideally zero), and CI state. The merge decision is theirs; everything leading to it was
yours.

## When to stop and speak up

Some situations are not yours to grind through:

- A bot finding that is right but demands a change well beyond this PR's scope.
- Two bots contradicting each other on the same line, when code, tests, and the stated contract
  cannot settle it.
- The same finding recurring after a retry. The first recurrence gets a re-verified root cause and
  one more attempt inside the repair budget; a second means your model of the bug is wrong.
- A human reviewer's comment, always.
- CI failing for infrastructure reasons rather than code.
- The two-repair-cycle budget is exhausted.
- The user asks to stop, push the current work, or end the babysit loop.


## Limitations

- Requires authenticated `gh`/`glab`, `jq` and bash; harvests threads and reviews.
- Docs-only import — executable helper (`scripts/threads.sh`) not included; see upstream for full runtime. Fixes are to PR branch only, never merges.

> Adapted from [amElnagdy/review-skills](https://github.com/amElnagdy/review-skills) (MIT) — docs-only, runtime not bundled.

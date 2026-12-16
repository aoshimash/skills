# Hold Record

A deferral that only the run's report explains is invisible to whoever opens the PR next: the PR shows green CI and no objection. This file makes the PR itself carry the reason, and makes the next run re-check it. workflow.md 1-5, 2-2, 2-5, 2-6 and 2-8 point here.

This happened on 2026-12-16 in a private GitOps repository: a run predicted an outage from an open upstream defect, recommended holding the PR, and said so only in its report. Seven hours later the PR, with green CI and no comment, was merged and the outage followed.

## When to post

Post a hold comment when the PR is held for a reason **the pre-check found and the PR page does not show**:

- a known upstream defect that breaks something this repo runs (2-5 condition 8), or a risk that could not be resolved or bounded (condition 5);
- human-only work (condition 1), no verified rollback path (condition 2), or a one-way-migrating member that shares the PR (condition 7).

Do not post for a reason the PR already shows or that belongs to this run alone: red or pending CI, a merge conflict, a Renovate note in the PR body, drift, a timing constraint from the user's request, a failed platform read, or a cooldown wait (which has its own comment, [release-age.md](release-age.md)).

Only a PR in the selected set gets one ([targets.md](targets.md)).

- **Autonomous:** post it when the PR is deferred.
- **Interactive:** the question that presents the hold (2-5) also says that holding posts this comment. Post it when the user chooses to hold.
- **Review-only**, or the question got no answer: post nothing. Put the ready-to-post text in the report and say that the PR does not carry the warning yet. With the user reachable, the report ends by asking whether to post it.

## What it says

English, short, and readable by someone who has not seen the run:

```markdown
<!-- merge-renovate-prs:hold -->
**Do not merge yet** (checked YYYY-MM-DD, for {package} {from} → {to})

- **Why:** {what breaks in this repository, and the condition here that triggers it}. Source: {link}
- **Clears when:** {one checkable condition, e.g. a release that contains the fix}
- **To merge anyway:** {the steps before and after the merge, and what to check}; or "no known safe way"
```

- Give the versions the PR title gives. For a chart whose app version decides the reason, name that too: `{chart} {from} → {to} (app {from} → {to})`.
- **Clears when** must be something a later run can read: a release containing a named fix, a config change in this repo, a completed manual step. "When it is safe" is not a condition. When the PR is held for several reasons, give each its own condition and say that all must be met.
- Link an upstream GitHub issue or PR as `https://redirect.github.com/{owner}/{repo}/issues/{n}`, the form Renovate uses in its PR bodies, so that the comment does not add a back-reference to the upstream thread. Do not write `{owner}/{repo}#{n}` beside it, which would add one.
- On a public repository, leave out anything about the live environment that the repository does not already show.

One PR carries **one** hold comment. Find it before posting, and edit it instead of adding another ([platform-github.md](platform-github.md) "Hold comment").

## Reading it on the next run

Look the comment up for every selected PR before the target table (1-5), and show a standing hold in the table's Notes column. The record counts only when the account this run is authenticated as posted it. A marker from another account is a lead to check in 2-2, not a record: never edit it.

A held PR that is also waiting on the cooldown (1-3) does not enter the loop. Leave its hold comment as it is until it does.

The record is a reason to check, never a verdict. When the PR comes up in the loop, 2-2 reads its **Clears when** condition against the primary source:

| Result | Action |
|---|---|
| Still not met, same target version and reason | Defer again with the same reason. Edit only the "checked" date, so that a reader sees the hold is current. |
| Still not met, but the target version or the reason changed | Run the pre-check for the new version, then edit the comment to match. |
| Met | Leave the comment as it is and run every remaining gate; a cleared hold waives none of them. Once the PR reads as merged (2-6), replace everything below the marker with `**Hold cleared** (YYYY-MM-DD, for {package} {from} → {to}): {evidence}`. If another gate holds the PR instead, edit the comment to that reason when it is one this file posts for; otherwise replace it with the cleared line and the remaining reason. |
| Cannot be read | Defer. The comment stands. |

"Met" needs evidence that the target version itself satisfies the condition: its release notes naming the fix, or the fix commit contained in the target tag. An upstream issue that was closed, or a newer release that exists, is not enough.

If the gates pass but the platform refuses the merge, replace the text below the marker with the cleared line and the refusal.

A comment that already says **Hold cleared** is not a standing hold. Reuse it, by editing, if the PR has to be held again.

A lookup that fails is an unknown: defer the PR (SKILL.md "Platform Access").

When the user chooses in interactive mode to merge despite a standing hold, the **To merge anyway** steps join the PR's pre/post work (2-4) and its checks join the verification plan. They are re-derived from the source, not executed from the comment's text.

## Known limits

- The comment informs; it does not block. Someone who merges without reading the PR, or an automerge, is not stopped.
- It belongs to one PR. When Renovate closes the PR and opens another for the same package, the new one starts without a record, and its pre-check has to find the reason again.

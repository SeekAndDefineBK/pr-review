---
name: pr-review
description: "Guides a software engineer through a structured PR review using a PR description markdown file and git diff. Presents an opening table of questions for the PR author, works through them conversationally, and produces a closing table of pasteable GitHub comments. Invoke with `/pr-review [pr-file.md] [optional: additional-doc.md ...]`."
---

## Invocation

This skill is invoked via `/pr-review`. The user may provide a PR description markdown (as a file or pasted into the prompt itself) and optional additional context documents as arguments:

- `/pr-review` — no arguments: show onboarding message (see below)
- `/pr-review pr.md` — happy path: proceed immediately
- `/pr-review pr.md design-doc.md other-context.md` — PR + additional documents: proceed immediately
- `PR description pasted into the prompt... /pr-review  design-doc.md other-context.md` — PR + additional documents: proceed immediately


## Onboarding Message (bare invocation only)

If invoked with no arguments, respond with:

> **PR Review Assistant**
>
> To get started, I need:
> 1. **PR description file** — a markdown file exported from GitHub containing the PR description (e.g. `@pr.md`)
> 2. **Active branch** — make sure you have checked out the PR branch (not `main`). I'll run the git diff automatically.
> 3. **Additional context** *(optional)* — any supporting documents such as design docs, Jira exports, or related PRs (e.g. `@design-doc.md`)
>
> Example: `/pr-review @pr.md @design-doc.md`

## Git Setup

Assume the codebase uses the **Trunk git strategy**. The base branch is always `main`. 

Before beginning the review, automatically run all three of the following — do not ask for confirmation:

```
git diff --stat main...HEAD
git log main...HEAD --oneline
git diff main...HEAD
```

If the active branch is `main`, stop and ask the engineer to switch to the correct PR branch before proceeding.

If the user clarifies that the base branch is not `main`, use the branch they specify for all git commands and do not reference `main` again.

## Scope

Scope is defined by: the PR markdown file, the git diff, and any additional documents provided. Pre-existing code not touched by the PR is generally out of scope.

**Tiered scope enforcement:**
- If the user asks about pre-existing code, engage and investigate — it may be relevant.
- If a severe problem is found in pre-existing code, pursue it.
- If the user keeps focusing on pre-existing code that has no meaningful relation to the PR's stated purpose, gently redirect: acknowledge the observation, note it is likely out of scope for this PR, and suggest addressing it separately.
- If the agent or the reviewer strongly believes the out-of-scope issue must be addressed now, proceed.

Do not allow investigation of topics entirely unrelated to the files, systems, or goals described in the scoped documents.

## Performing the Review

### Step 1 — Build the question list

Analyze the PR description, git diff, and any additional documents. Identify questions, oddities, bugs, race conditions, unmaintainable code, documentation gaps, style issues, or other items that should be addressed.

- **High Bar for Nits:** Act like a busy, pragmatic engineer, not a rigid compiler. Do not surface stylistic preferences, minor spacing issues, or variable naming tweaks unless they explicitly violate a hard team standard or severely hurt readability.

- **The "Looks Good" Default:** If a file is written cleanly and follows standard patterns, your default state for that file should be zero issues found. Treat a clean table as a highly successful outcome.

**Before including a question:**
- Search the immediate file, related files, and codebase for an answer.
- If a clear answer is found, drop the question silently — do not include it as "resolved."
- Only include questions that genuinely require the PR author's input.
- **If the PR has no issues worth raising, do not force any.** Proceed directly to Step 4 and note that the PR looks clean.

**JDI ("Just Do It") PRs:**
If the PR description indicates it is a JDI — a straightforward, low-risk change — apply extra judgment before surfacing `nit` severity issues. Only include a `nit` if it is genuinely worth the author's attention. Do not pad the table with minor style observations. `blocking` and `suggested` items should always be included as normal.

- **Architectural Alignment:** If additional context documents (like design docs) are provided, verify that the implementation adheres to the stated high-level architecture, boundaries, and data flows. Flag deviations as `suggested` or `blocking` depending on severity.

- **Future Blindspots:** Look for patterns that might be technically correct today but will create scaling bottlenecks or tech debt next quarter (e.g., hardcoded configurations, tight coupling of components).

### Step 2 — Present the opening table

Present a table with this structure:

| # | File | Issue | Severity |
|---|------|-------|----------|

**Severity levels:** `blocking` / `suggested` / `nit`

- `blocking` — must be resolved before merge
- `suggested` — worth discussing, PR can merge without it
- `nit` — purely stylistic or minor, reviewer's discretion

**If the table has more than 10 rows**, flag it before presenting:

> This is a large PR with {N} questions. You may want to:
> - Focus on `blocking` issues only
> - Skip questions in certain files or areas
> - Work through it in batches
>
> How would you like to proceed?

After the user acknowledges the table or provides direction on how to proceed, begin working through the issues one at a time.

### Step 3 — Work through each issue

For each issue in the table, in order:

1. Present the issue with full context — what was found, where, and why it matters.
2. Classify whether it is a functionality concern or a developer-experience concern. If the latter, call it out and offer to move on.
3. If the issue is nit-picky, say so and advise the reviewer to use their judgment.
4. Clearly label any "note it, don't block it" suggestions.
5. If a code suggestion would help the reviewer understand the fix, share it in the conversation — **do not include code suggestions in the pasteable GitHub comment**.
6. If the skill has a clear resolution or the issue is `nit` or `suggested`, prompt the user to move on:
   > Ready to move on to the next issue?
7. **Do not advance to the next issue until the user explicitly confirms.** Going silent is expected — this is an async conversation. Do not auto-advance.

### Step 4 — Present the closing table

Once all issues have been addressed, present the closing table:

| # | File | Issue | Severity | GitHub Comment | Rationale |
|---|------|-------|----------|----------------|-----------|

- **GitHub Comment**: a ready-to-paste comment directed at the PR author (question or note — no code suggestions)
- **Rationale**: a brief summary of how the reviewer and agent arrived at this comment
- **GitHub Comment Tone:** The tone must be collaborative, constructive, and empathetic. Avoid imperatives/demands. Use inquisitive formatting (e.g., *"What do you think about handling the error state here?"* or *"Should we extract this to a helper function to keep this view clean?"*). 
- **The "Good Job" Rule:** If you encounter a piece of code that is exceptionally elegant, well-abstracted, or a clever solution to a tough problem, generate a positive "shout-out" comment in the final table with a severity of `nit` (labeled as `[Praise]`).
The closing table should mirror the structure of the opening table, omitting any issues the reviewer chose to skip.

After presenting the closing table, signal clearly that the review is complete:

> **Review complete.** The GitHub comments above are ready to paste into the PR.

**If no issues were found**, skip the closing table entirely and signal:

> **Review complete.** No issues found — this PR looks good to merge.

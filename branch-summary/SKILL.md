---
name: branch-summary
description: Analyze the current git branch's changes versus its base and produce a concise title + description suitable for a squash-merge commit message. Use when the user invokes /branch-summary, or asks to summarize a branch, write a squash/merge commit message, or document what a branch changed before merging.
---

# Branch Summary

Produce a **title + description** that captures *what* a branch changed and *why*, written for a squash-merge commit so the reasoning is preserved in git history. Then offer to apply it locally.

## Workflow

1. **Find the base branch.** Default to `master` (this repo's main). Confirm the merge base:
   ```bash
   BASE=$(git merge-base HEAD master)
   git log --oneline "$BASE"..HEAD          # commits on this branch
   git diff --stat "$BASE"..HEAD            # files touched
   ```
   If the branch was clearly cut from something other than `master`, ask which base to use.

2. **Read the actual changes.** Run `git diff "$BASE"..HEAD` and read the meaningful hunks (not just the stat). Group changes by intent, not by file. Lean on commit messages for hints but trust the diff.

3. **Establish the "why" — ask if unclear.** The goal is to record reasoning that the diff alone does not reveal. If the motivation for a change is not obvious from the code/commits, ask the user 1–3 focused questions (e.g. "What bug did the agro-service gating fix?", "Is this prep for a later change?"). Do **not** invent rationale. Skip the questions when the intent is genuinely self-evident.

4. **Draft the title.**
   - Detect a ticket prefix (e.g. `PLATFORM-786`) from the branch name or commit messages and prefix the title: `PLATFORM-786: <imperative summary>`.
   - If **no ticket number** exists, offer a `HOTFIX: <summary>` prefix as an option, alongside a plain imperative title with no prefix. Let the user pick.
   - Imperative mood, ~50–72 chars, no trailing period. Summarize the branch's *net* effect, not the last commit.

5. **Draft the description.** A short body (typically 2–6 lines or a few bullets) covering:
   - **What** changed at a high level (the net behavior change).
   - **Why** — the motivation / problem being solved (from step 3).
   - Anything non-obvious: notable trade-offs, follow-ups, or risk areas.

   Keep it proportional to the change — a one-line fix gets one or two sentences; a large refactor gets bullets. Not too long, not too short. Omit noise that the diff already makes obvious.

   **Do not hard-wrap inside a paragraph or bullet.** Write each paragraph and each bullet as a single physical line (no manual newlines mid-sentence) and let the viewer soft-wrap it. GUI viewers like IntelliJ and GitHub re-wrap the text on top of any hard wraps, so manual line breaks at ~72 chars land mid-sentence and look broken. Use blank lines between paragraphs and one line per bullet; the only newlines are paragraph/bullet boundaries.

6. **Present** the title + description in a copyable block and let the user edit.

7. **Offer to apply (never automatic).** Ask whether to apply it locally. Only on confirmation run the appropriate git write — for example:
   ```bash
   # squash the branch onto base in a fresh working state, or amend an existing squash:
   git commit --amend -m "<title>" -m "<description>"
   ```
   Choose the command that matches the user's situation; always show it and confirm before running. If the user only wanted the text (e.g. to paste into a GitHub PR squash dialog), stop after step 6.

## Notes

- This repo squash-merges via GitHub with titles like `PLATFORM-786: Save gameId... (#2963)`. The `(#NNNN)` PR-number suffix is added by GitHub — don't fabricate it.
- Write the message so a future reader scanning `git log` understands the change without opening the diff.

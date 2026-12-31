---
name: code-guard
description: Quickly reviews the current code changes for bugs and quality problems without modifying them. Use when the user asks to review a diff or pending changes, or when the `commit-n-push` skill needs a review.
argument-hint: "[staged, all, files, branch, or commit]"
disallowed-tools: Edit Write NotebookEdit
---

# Code Guard

## Goal

Find the problems worth fixing in the current changes before they are committed, and explain how to solve each one.

## Rules

- Stay read-only. Do not create, edit, or delete files. Use the terminal only to inspect the changes and the code, never to modify files or the state of Git, such as staging, stashing, or switching branches. If `commit-n-push` started the review, it can continue with its own steps when the review ends.
- Do not fix anything during the review, even if the user asks for both in the same message. Leave the fixes for the next message.
- Review the changes, not the whole project. Read other code only to understand their effect.
- Report problems that the changes cause or make worse. Mention an older problem only if it is serious and affects them.
- Report only problems supported by the code. If something depends on an assumption, say so.
- Do not report personal preferences or issues the project's formatter or linter already handles.
- Never repeat secret values found in the code. Give only their location.

## Process

### 1. Get the changes

Choose what to review:

- **Staged changes:** when there are any and the user does not ask for something else, review only those with `git diff --cached`. Read the staged version of a file with `git show :path/to/file`, because the file on disk may include changes that are not staged.
- **Files, a branch, or a commit:** when the user names them, review only that. Compare a branch with the point where it separated from the main branch.
- **All uncommitted changes:** when nothing is staged or the user asks for all of them, use `git status`, `git diff HEAD`, and read untracked files that are not ignored. If the repository has no commits yet, review the staged and untracked files.

Skip generated files, dependencies, and lock files unless something in them looks wrong. If there are too many changes to review in detail, start with the riskiest ones, such as security, data, and shared code, and say what was not reviewed.

Start the report by saying what was reviewed. If a file has both staged and unstaged changes, mention it.

If there is nothing to review, say so and stop.

### 2. Understand the intent

Use the user's request, the project's `CLAUDE.md`, and the surrounding code to understand what the changes should do. Check the code that calls or depends on what changed.

### 3. Look for problems

- **Bugs:** wrong logic, unhandled cases or errors, broken callers
- **Security:** exposed secrets, unvalidated input, missing access checks
- **Architecture:** mixed responsibilities, unnecessary coupling, broken module boundaries
- **Performance:** repeated or unbounded work with a realistic cost
- **Maintainability:** duplicated, dead, or hard-to-follow code, outdated documentation
- **Tests:** new or changed behavior without a test

Before reporting a problem, read the code around it and identify when it causes harm. For a bug, find a specific case that fails. Check that it is not already handled elsewhere. Remove any that do not hold up.

### 4. Report the findings

Write the full report in the chat. Do not save it to a file.

Order findings by severity:

- **Critical:** causes data loss, a security hole, or a broken main function
- **Major:** likely bug or serious design problem
- **Minor:** worth improving, but safe to commit

A missing test is Minor unless the untested behavior could cause a Critical or Major problem. Report a problem that repeats in several places once, with all its locations.

Use this format for each finding:

**[Severity] `path/to/file:line` - Short title**
- Problem: what is wrong and when it causes harm.
- Solution: a specific fix, with a short code example if it helps.

Use line numbers from the reviewed version of the file. For deleted code, say that the line is from the previous version.

End with one result:

- **Ready:** no Critical or Major findings
- **Needs changes:** at least one Critical or Major finding

If there are no findings, say so without inventing any. Mention anything that could not be reviewed. Do not apply the solutions; tell the user they can ask for them in the next message.

---
name: commit-n-push
description: Reviews the changes, runs the available checks, creates a commit, and pushes it. Runs only when the user calls it.
argument-hint: "[files or context]"
disable-model-invocation: true
---

# Commit and push

## Goal

Review and check the changes, then create a commit to the project repository.

## Rules

- Follow the commit rules in `CLAUDE.md`. If there are none, follow recent commit messages. If there are no examples, use this format: `(<type>) <scope>: <description>`.
- Never hide, ignore, or work around an error. Do not use `--no-verify`, disable checks, or weaken tests.
- Do not fix problems during this process. Report them and stop.
- After creating the commit, push it to the configured GitHub remote if the connection is available. If the push fails, report the error and stop.
- Do not add `Co-authored-by` trailers to commit messages.

## Process

### 1. Check the changes

Use `git status` and the diff to identify what would be committed. If there is nothing to commit, say so and stop. Also stop if there are unresolved conflicts.

If the user already staged changes, commit exactly those, in a single commit. Do not stage anything else, including the unstaged changes of a partially staged file, unless the user asks. If the staged changes include something sensitive or generated, tell the user and stop.

If nothing is staged, choose the files that belong in the commit. Leave out files that seem unrelated, generated, or sensitive, and tell the user. If the changes have different purposes, create separate commits.

### 2. Review the code

Choose how to review the code:

- `code-guard`: the custom review skill from builder-skills
- `code-review`: the review skill included with Claude Code
- `Nothing`: no code review

Look for a `Commit review skill` line in the project's `CLAUDE.md` and use the option it names. If there is no such line, ask the user which option to use, explain that `Nothing` commits and pushes without a code review, wait for the answer, and add this line to the commit rules, creating the file if needed:

- Commit review skill: `<chosen option>`

Do not ask again in this project. Change the line only when the user explicitly asks. Tell the user when you add or change it, and leave that edit out of the current commit unless they ask to include it.

If the choice is `Nothing`, skip the rest of this step and continue with step 3. Do not ask whether to commit and push without a review. Mention in the final report that the code was not reviewed.

Otherwise, run the chosen skill on the changes to be committed and wait for its findings:

- **With `code-guard`:** if the user staged the changes, ask it to review only the staged ones.
- **With `code-review`:** give it the paths of the files to be committed, without `--fix`. It may also report on unstaged changes or earlier commits, so consider only findings about the changes to be committed.

If the chosen skill is not available, do not switch to the other one. Always tell the user that the code has not been reviewed, and ask whether to commit and push anyway. Wait for the answer, and continue only if the user says yes.

If the review reports a **Critical**, **Major**, or **Important** finding, or any other likely bug, show the findings and stop. If there are only minor findings, continue and include them in the final report.

### 3. Run the checks

Find the checks the project already defines in its documentation, scripts, and CI configuration, such as tests, linter, type check, and build. Run the ones relevant to the changes, using modes that do not modify files. Do not install tools or run commands that deploy, publish, or change external data.

If a check fails, show the command and the important part of the error, and stop, even if the failure seems older than these changes. If a check cannot run or none exist, say so clearly. Never present it as passed. If there are changes that will not be committed, say that the checks ran with them present.

### 4. Create the commit

Confirm that the changes are the same ones that were reviewed and checked. If they are different, repeat the process from step 1.

If the user staged the changes, do not run `git add`. Otherwise, stage only the files chosen in step 1. Run `git commit` without `-a` or file paths, because those would include unstaged changes. Create the commit with the message that follows the rules above. If a Git hook fails or modifies files, report it and stop.

Push the commit to the configured GitHub remote. If no GitHub remote is configured or the connection is unavailable, report that the commit was not pushed.

Tell the user the commit hash and title, and any changes left uncommitted.
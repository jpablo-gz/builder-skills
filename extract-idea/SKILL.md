---
name: extract-idea
description: Helps clarify and document the user's intended product idea before technical planning or implementation. Use when the user wants to explore, define, validate, or change an idea for a product, app, website, service, or project.
disable-model-invocation: true
---

# Extract Idea

## Goal

Create a clear `idea.md` that captures the product the user wants to build and guides future planning or implementation.

## Rules

- Treat the user's stated goal, preferences, and limits as the source of truth.
- Do not present guesses, suggestions, or research findings as decisions the user made.
- Offer useful improvements, but let the user decide whether to adopt them.
- If an idea seems impractical, explain the specific limit and suggest options that preserve the user's main goal.
- Do not include competitor research or unaccepted suggestions in `idea.md`.
- Keep product definition separate from technical implementation planning.

## Process

### 1. Understand the idea

Read the user's messages and relevant project files, including `idea.md` if it exists.

Identify what the user has said about:

- What they want to create
- Who it is for
- What problem or need it addresses
- What users should be able to do
- The result the user wants
- Important features, examples, preferences, and limits

Do not ask the user to repeat information they have already given.

### 2. Clarify important gaps

Ask a question when missing or conflicting information could change:

- The product's main purpose or result
- Who the product is for
- What users need to do with it
- What must be included in the first version
- A stated limit, preference, or requirement

If the answer would not change the product description or first-version scope, do not delay the work for it. Leave the detail open if it may matter later.

Ask clear, focused questions. If an answer is broad, ask for an example. If two details conflict, explain the conflict briefly and ask which one the user wants.

### 3. Suggest improvements and research options

When you see a useful improvement, explain what you suggest, why it may help, and any important cost or trade-off. Let the user decide whether to adopt it.

If a relevant product or alternative could help the user make a decision, research it when web access is available. Share useful findings and sources with the user. Do not add the research to `idea.md` or change the idea based on it unless the user chooses to do so.

If web research is unavailable, say that you have not checked external sources. Do not make up findings.

### 4. Confirm the intended product

Before creating a new `idea.md`, summarize the idea in plain language. Include the intended user, the need, what the product does, and the result it should provide.

Ask for correction when an important part is unclear or your interpretation could change the product. If the user's intent is clear, do not ask for approval just to repeat it. If the user asks you to write the file immediately, proceed and mark important unknowns.

### 5. Check feasibility and first-version scope

Use the limits the user has shared. If a missing limit could change the recommendation, ask about it. Otherwise, mark it as unknown.

If the full idea seems difficult to achieve within those limits, explain why and offer one or more smaller options that preserve the main goal. Do not remove an important part of the idea without the user's agreement.

Separate what the first version needs to deliver the main result from ideas that can wait. Label estimates as estimates and state what they depend on.

### 6. Create or update `idea.md`

Save `idea.md` in the project root unless the user chooses another location.

If the file exists, read it first. Apply clear changes the user requests without asking for confirmation again. If a new message clearly changes the intended product, update the file. If it is unclear whether the user wants a lasting change, ask before editing.

Remove outdated details when the user changes direction. Adapt the sections below to the product. Include only sections that help explain this idea. Do not invent details to fill a section.

Use this template for `idea.md`:

# Project Idea

## Product goal
What the product is, who it is for, and what result it should provide.

## User and need
Who will use it, what they need, and the situation they are in.

## Intended experience
What users should be able to do and how the product should help them.

## First version
The features and user flows needed to deliver the main result.

## Later ideas
Features the user wants to consider after the first version.

## Requirements and limits
Important preferences, constraints, and things the product must or must not do.

## Open questions
Important details the user has not decided yet.

### 7. Completion check

Before finishing, make sure:

- The file matches the user's current idea and latest explicit changes.
- The product goal, intended users, and expected result are clear enough to guide future planning or building.
- Important gaps are answered or marked as open.
- The first version still delivers the main result the user wants.
- The file contains no unsupported facts or unaccepted suggestions.
- The file describes the product and user experience without planning code or technical implementation.

When the brief meets these points, save it and briefly tell the user what changed. Do not keep asking for confirmation when the user's intent is clear.
---
name: tech-plan
description: Turns a defined product idea into a technical plan before construction begins. Use when the user wants to choose tools, design the architecture, or plan how to build a product, app, website, service, or project from `idea.md` or a described idea.
disable-model-invocation: true
---

# Tech Plan

## Goal

Create a clear `tech-plan.md` that explains which tools to use, where and how to use them, what each one provides, and in what order to build the first version.

## Rules

- Treat `idea.md` and the user's stated preferences and limits as the source of truth for the product.
- Do not edit `idea.md` or change the product to fit a technology. If something is not viable, explain why, offer options, and let the user decide.
- Let the user approve choices that are hard to change later, such as the language, framework, database, or hosting. Decide smaller choices yourself and explain them briefly.
- Prefer the simplest option that delivers the first version and respects what matters most to the user. Every tool must serve a need in it.
- Keep interview answers, research findings, sources, and rejected alternatives out of `tech-plan.md`. Share them with the user to help them decide. The file contains only the final plan.
- Do not present guesses as facts. Label estimates and say what they depend on.
- Do not write product code, install anything, or create accounts.
- Never put passwords, keys, or other secrets in the plan.

## Process

### 1. Understand the product and project

Read `idea.md` if it exists, the user's messages, and any existing `tech-plan.md`. If the project already has code, check its languages, tools, and structure, and build on them unless there is a clear reason to change.

If there is no `idea.md`, work from the idea the user describes. Ask only what is needed to know who the product is for, what it must do, and what belongs in the first version. If the idea is still too unclear to plan, suggest using `extract-idea` first.

Do not ask the user to repeat information they have already given.

### 2. Interview the user

Before discussing tools, find out how the user wants to approach this project and where they want to put the most effort. Priorities change between projects, so do not assume them from earlier ones.

Choose the topics that could change the plan, such as:

- **Direction:** a quick test, a personal project, a portfolio piece, or a product meant to grow
- **Design:** a distinctive, polished interface or a simple, functional one
- **Focus:** what must be excellent, and what only needs to work
- **Pace:** launching soon or spending more time on a stronger base
- **Involvement:** learning and controlling the details, or relying on ready-made services
- **Future:** what the user would like the project to become

Ask a few questions at a time, starting with direction and focus, and use the answers to choose the next ones. Offer concrete options and explain what each would mean for the project. If the user is unsure, recommend one and explain why.

If everything seems important, or two priorities conflict, explain the trade-off and ask which comes first. Finish with a short summary of the direction and let the user correct it.

If `tech-plan.md` already exists, do not repeat the interview. Ask only about what the requested change could affect.

If the user asks to skip the interview, continue with reasonable assumptions and tell them what they are.

### 3. Clarify technical gaps

Ask a question when the answer could change an important technical choice, such as:

- Open questions in `idea.md` that affect the architecture
- Platforms and devices to support
- Budget for services and hosting
- The user's technical experience and preferred tools
- Expected number of users
- Sensitive data or legal requirements
- Required integrations or deadlines

Ask only what matters for this product. If the user does not know an answer, use a reasonable assumption and tell them what it is.

### 4. Research the options

When web access is available, check current official documentation for the tools and services that could support the first version. Confirm the details that affect the choice, such as versions, maintenance, compatibility, pricing, usage limits, and licenses.

Share the findings that matter for the decisions with the user, including links. Separate sourced facts from your judgment.

If web research is unavailable, tell the user which facts may be outdated. Do not make up findings.

### 5. Agree on the main decisions

For each choice that is hard to change later, give the user:

- Your recommendation and why it fits this product and what matters most to the user
- One realistic alternative
- The main trade-off between them

Present related decisions together and wait for the user's answer before writing the plan. Do not ask again about choices the user has already made. If a choice conflicts with a requirement, explain the conflict.

If the user asks you to decide or to write the file immediately, use your recommendations and tell them which important choices they have not confirmed.

### 6. Design the plan

Work out how the chosen tools fit together:

- Connect each first-version feature to the parts and tools that deliver it.
- Define what data is stored, where, and who can access it.
- Decide what happens when an external service fails or reaches a limit.
- Divide construction into stages ordered by their dependencies. Give each stage a result that can be checked. Do not break stages into detailed tasks.
- Place the riskiest uncertainty early, with a small test that could resolve it.

Mention later ideas only when they affect a decision that must be made now.

### 7. Create or update `tech-plan.md`

Save `tech-plan.md` next to `idea.md`, or in the project root if there is no `idea.md`, unless the user chooses another location.

If the file exists, read it first. Apply clear changes the user requests, update every section they affect, and remove outdated details. If it is unclear whether the user wants a lasting change, ask before editing.

Adapt the sections below to the product. Include only sections that help build it. Do not invent details to fill a section.

Use this template for `tech-plan.md`:

# Technical Plan for <product name>

## Summary
The technical approach in a few sentences.

## Tools
For each tool: what it is, where it is used, how it is used, what it provides to the product, and its expected cost.

## Architecture
The main parts of the system, what each one does, and how they communicate. Include a simple diagram if it helps.

## Features
How each first-version feature will be built, and which parts and tools it uses.

## Data
What is stored, where, and how it is related.

## External services
APIs and services, the accounts they need, their limits, and what happens if they fail.

## Security and privacy
Sign-in, permissions, secrets, and handling of sensitive data.

## Project structure
The main folders and what belongs in each one.

## Testing and deployment
What to test, how to test it, and where and how the product will be published.

## Build order
Stages in order, what each one depends on, and how to know it is finished.

## Decisions
Important choices not covered above, with a short technical reason for each. Explain what the choice provides, not what the user answered.

## Risks
What could affect construction, anything still undecided, and what to test first.

### 8. Completion check

Before finishing, make sure:

- Every first-version feature is covered, and every tool has a clear purpose.
- The plan respects the user's requirements, limits, and latest decisions.
- The choices put the most effort where the user wants it.
- The file contains only the final plan, without interview answers, research findings, sources, or rejected alternatives.
- The tools are compatible with each other and with any existing code.
- The user has confirmed the hard-to-change decisions or knows which ones are unconfirmed.
- Estimates are labeled.
- Each build stage has a checkable result and comes after what it depends on.
- Another person or agent could start the first stage without guessing an important decision.
- `idea.md` has not been changed.

When the plan meets these points, save it and briefly tell the user the main decisions, anything still open, and the first build stage. Do not start building unless the user asks.

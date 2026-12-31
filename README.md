<img src="assets/bs-banner.png" width="100%" alt="builder skills banner"/>

<p align="center">
    A growing toolbox of skills for AI I make for the way I build things.
</p>

<img src="assets/bs-line.png" width="100%"/>

<h1 align="center"> Skills </h1>

### - [extract-idea](skills/extract-idea/SKILL.md)

Helps shape a product idea into a clear guide before technical planning begins. It clarifies the intended users, their needs, the product experience, and what belongs in the first version. It can suggest improvements and research alternatives, while leaving decisions with the user. The resulting `idea.md` records the user's chosen direction and stays focused on the product itself.

### - [tech-plan](skills/tech-plan/SKILL.md)

Turns a product idea into a technical plan before construction begins. It interviews the user to learn what matters most in the project, researches current tools, and recommends options, while leaving the main decisions with the user. The resulting `tech-plan.md` contains only the final plan: which tools to use, where and how to use them, and in what order to build the first version. It works especially well with [extract-idea](skills/extract-idea/SKILL.md), because it builds the plan from the same `idea.md` that skill creates.

### - [architect-guard](skills/architect-guard/SKILL.md)

Reviews how a whole project or technical plan is designed. It looks at technical decisions, module separation, coupling, scalability, and unnecessary complexity, then explains the problems by impact and what to improve first. The review ends with **Solid** or **Needs changes**. Use it to check `tech-plan.md` before building, after finishing an important stage, or before adding something big. Small projects may not need it.

> **Note:** this skill only reviews and never changes your code or plan. To apply its suggestions, ask for them in a new message after the review ends.

### - [code-guard](skills/code-guard/SKILL.md)

Reviews code changes before they are committed. It looks for bugs and problems with security, architecture, performance, maintainability, and missing tests. Each finding includes the file and line, an explanation, and a suggested solution, and the review ends with **Ready** or **Needs changes**.

> **Note:** this skill only reviews and never changes your code. To apply its suggestions, ask for them in a new message after the review ends.

### - [commit-n-push](skills/commit-n-push/SKILL.md)

Reviews the current changes, runs the checks the project already has, and creates a commit that follows the rules in `CLAUDE.md`. It stops and reports the problem if the review finds something serious or a check fails. It works best with the [code-guard](skills/code-guard/SKILL.md) skill installed.

> **Note:** this skill automatically pushes the commit to the project's GitHub repository, without asking for confirmation first. If you do not want this, edit the skill to fit your needs before using it.

<img src="assets/bs-line.png" width="100%"/>

<h1 align="center"> How they work together </h1>

Use `extract-idea` and `tech-plan` once to define the project, then use `code-guard` and `commit-n-push` with every change you build. Use `architect-guard` to review the design before building and after important stages.

```mermaid
flowchart TD
    A["<b>extract-idea</b><br/>Define the product"]
    B["<b>tech-plan</b><br/>Choose tools and build order"]
    C["<b>architect-guard</b><br/>Review the design (optional)"]
    D(["<b>Build</b><br/>One change at a time"])
    E["<b>code-guard</b><br/>Review the changes"]
    F["<b>commit-n-push</b><br/>Run checks, commit, and push"]

    A -->|idea.md| B
    B -->|tech-plan.md| C
    C -->|Plan needs changes| B
    C -->|Solid| D
    D --> E
    E -->|Needs changes| D
    E -->|Ready| F
    F -->|Next change or failed check| D
    F -.->|Stage finished| C

    classDef green fill:transparent,stroke:#2da44e,stroke-width:2px
    class A,B,C,D,E,F green
    linkStyle default stroke:#2da44e,stroke-width:2px
```

- You can start at any step.
- If <b>architect-guard</b> finds problems in the code after a stage, fix them in **Build**.
- If you want to keep something <b>architect-guard</b> reports, record the decision in `tech-plan.md`, or in `idea.md` if it changes the product, so it is not reported again.
- <b>commit-n-push</b> can run <b>code-guard</b> for you, so you do not need to call it separately.

<img src="assets/bs-line.png" width="100%"/>

<h1 align="center"> Claude configurations </h1>

### - [CLAUDE.md](CLAUDE.md)

Reusable rules for **Claude Code**. Copy the file to the root of any repository to use them.

- **Git commits:** Claude commits and pushes only when you call [commit-n-push](skills/commit-n-push/SKILL.md). It sets a consistent title format and commit types, and keeps files that should never be committed in `.gitignore`.
- **Code standards:** short rules for clean code, modular architecture, maintainability, scalability, error handling, security, testing, and documentation. Claude follows the project's existing conventions and keeps changes focused on the task.

<img src="assets/bs-line.png" width="100%"/>

<h1 align="center"> License </h1>

Unless a file says otherwise, the skills and documentation in this repository are licensed under [CC BY 4.0](LICENSE). You may copy, share, and adapt them, including for commercial use, as long as you credit the creator, link to the license, and say whether you made changes.

Suggested credit: “Based on **builder-skills** by **jpablo-gz** ([github.com/jpablo-gz/builder-skills](https://github.com/jpablo-gz/builder-skills)), licensed under CC BY 4.0. Changes: [describe changes or say none].”

<img src="assets/bs-line.png" width="100%"/>

<br>


<p align="center">
  <em>Let´s build :)</em>
  <br>
  <img src="assets/clawd-img.png" width="200" alt="Clawd">
</p>
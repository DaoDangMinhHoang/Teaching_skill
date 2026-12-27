# Teaching skill (`/teach`)

This is my favorite way for an AI to teach me: structured like a clear university lecture that builds intuition from small examples before formal theory. `/teach` gives AI agents (Antigravity, Claude Code, Cursor, Codex) this exact teaching workflow for any subject, including mathematics, natural sciences, programming, engineering, economics, humanities, and languages.

By default, it delivers a complete, coherent lesson right away: clear learning outcomes, intuition built from small concrete examples before formal definitions or theorems, minimal counterexamples exposing common pitfalls, spoiler-hidden self-checks, step-by-step guided practice with independent answer verification, and boundary-case exploration. It teaches automatically in whatever language you write to it while preserving standard technical terms, notation, and identifiers where helpful.

When you prefer interactive questioning or targeted practice over a full lecture, you can switch at any time into Socratic tutoring, 3-tier problem sets, multiple-choice quizzes, exam review plans, or standalone interactive HTML lessons.

## Default lesson flow

1. Learning outcomes and prerequisite bridge: what you will be able to explain or solve, reconnecting only the prerequisites needed right now.
2. Theory through small concrete examples: question or motivation, small traceable example, step-by-step reasoning, formal theorem/formula/rule, and comparison tables for easily confused methods.
3. Common pitfalls: a realistic mistake on a minimal case (a violated assumption, sign/domain error, false analogy, or logic bug), why it fails, and the verified fix.
4. Self-check: short predict, method-selection, or spot-the-error prompts with collapsible answers (`<details>`) so you think before revealing the solution.
5. Guided practice: a complete worked problem, proof, analysis, or build explaining why each step is chosen and verifying the result (for example, differentiating an antiderivative, checking units, or testing inputs).
6. Boundary cases and transfer variant: behavior at limiting or edge cases, plus a small variation to try on your own.

The skill adapts naturally across disciplines (calculus and quantitative sciences, programming and codebase walkthroughs, conceptual subjects, and attached PDF textbooks or lecture slides with section and page citations).

## Installation

Install with `npx skills` (works across Antigravity, Claude Code, Cursor, and Codex):

```bash
npx skills add https://github.com/DaoDangMinhHoang/Teaching_skill --skill teach
```

Install with the Antigravity CLI:

```bash
agy plugin install https://github.com/DaoDangMinhHoang/Teaching_skill
```

Ask your agent to install it directly: paste `https://github.com/DaoDangMinhHoang/Teaching_skill` into chat and say:

> Install the `teach` skill from this repository into my global skills directory.

Manual installation: download or clone this repository and copy `skills/teach` into:
- Windows: `C:\Users\<Your-Username>\.gemini\config\skills\teach`
- macOS / Linux: `~/.gemini/config/skills/teach`
- Per-project (shared with teammates): `<repo-root>/.agents/skills/teach`

Start a new conversation after installing so `/teach` appears in the slash command menu.

## Usage

Run `/teach` with any subject, chapter, problem topic, or repository question:

```text
/teach integration by parts in calculus and when to choose it over substitution
/teach eigenvalues and eigenvectors from geometric intuition to computation
/teach Chapter 4 from the attached PDF with worked exercises
/teach how authentication middleware works in this repository
```

Steer or switch modes at any point with plain keywords:

- `eli10` or `easier`: plain everyday examples and short sentences.
- `theory` or `harder`: axioms, first principles, formal derivations/proofs, and edge cases.
- `socratic`: one probing question per turn instead of a continuous lecture.
- `example` or `code`: one realistic end-to-end walkthrough varying one condition at a time.
- `test` or `quiz`: 3-tier escalating problems (`3/10`, `6/10`, `9/10` one at a time) or equal-length multiple-choice questions.
- `html`: self-contained interactive HTML lesson (such as a visual graph explorer or quiz) or print-friendly cheat sheet.
- `exam` or `course`: syllabus triage, mistake classification (`conceptual`, `procedural`, `execution`), and spaced review intervals.
- `roadmap` (`0.x` prerequisites and `1.x` core units), `map` / `progress`, `next`, `tell me`, `save` / `resume`.

## Repository layout

```text
Teaching_skill/
├── LICENSE
├── plugin.json
├── README.md
└── skills/
    └── teach/
        └── SKILL.md
```

# Teaching skill (`/teach`)

`/teach` turns coding agents (Antigravity, Claude Code, Cursor, Codex) into a 1-on-1 lecturer and Socratic tutor. It checks what you already know, maps a curriculum from missing prerequisites (`0.x`) to core subskills (`1.x`), teaches one concept per turn with everyday analogies and worked examples, and stops after a single check question so you actively reason through the material.

It adapts ideas from six open-source teaching skills and tutor prompts: `teach` (Matt Pocock), `socratic-tutor` (Jane Street), `coding-tutor` (Every), `Mr. Ranedeer v2.7`, `Elite Course Mastery Tutor`, and `Adaptive AI Tutor`. The tutor responds automatically in whatever language you write to it.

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

Run `/teach` with any subject or goal:

```text
/teach dynamic programming for coding interviews
/teach React useEffect using files in this repository
/teach linear algebra eigenvalues from intuition to proofs
```

Switch teaching styles or steer the lesson at any point with short plain keywords:

- `eli10` or `easier`: switch to plain everyday metaphors without heavy jargon.
- `theory` or `harder`: derive from first principles with formal definitions, equations, and diagrams.
- `socratic`: learn strictly through one probing question at a time.
- `code` or `example`: walk through real-world scenarios or anchor examples to files in your open codebase.
- `test` or `quiz`: take a 3-tier assessment (`3/10`, `6/10`, `9/10` one question at a time) or anti-guessing multiple-choice questions.
- `html`: generate a self-contained Tufte-style HTML lesson and printable cheat sheet (`./lessons/`, `./reference/`).
- `exam` or `course`: track a full syllabus with a mistake log and Fibonacci spaced repetition intervals.
- `map` (show ASCII `0-5` skill progress), `roadmap`, `next`, `tell me` (skip questioning and explain directly), `save` / `resume`.

## Repository layout

```text
Teaching_skill/
├── plugin.json
├── README.md
└── skills/
    └── teach/
        ├── SKILL.md
        └── references/
            ├── course-and-exam-mastery.md
            ├── interactive-html-and-code.md
            └── modes-and-testing.md
```

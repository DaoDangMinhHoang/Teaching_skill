# Interactive HTML lessons, teaching workspace, and codebase tutoring

Adapted from Matt Pocock's `teach` skill and Every's `coding-tutor` skill. Load this playbook when the learner asks for `html` lessons, cheat sheets, a persistent multi-session course folder, or programming tutorials grounded in an active repository.

## 1. Choosing the visual medium

Pick the lightest medium that makes the concept clear:
- Inline interactive widget: use the `generative_ui` skill (when available) to render interactive parameter sliders, algorithm steppers, state machines, or instant-feedback quiz cards directly in chat.
- Persistent HTML course workspace (`html` mode): create a study folder in the active workspace (or under `~/.gemini/antigravity/scratch/learning-<topic-slug>/` when no workspace is open) and share clickable file links with the learner.

## 2. Stateful teaching workspace layout

Organize multi-session HTML courses with reusable assets:

```text
<study-workspace>/
├── MISSION.md                  # Why the learner cares and their concrete target outcome
├── RESOURCES.md                # Vetted primary docs, papers, or talks backing the course
├── NOTES.md                    # Learner preferences, pacing notes, and mistake log
├── assets/
│   ├── course.css              # Shared Tufte-inspired stylesheet linked by every lesson
│   └── quiz.js                 # Reusable instant-feedback quiz and simulator helpers
├── lessons/
│   └── 0001-<slug>.html        # Short, single-concept interactive HTML lessons
├── reference/
│   └── <topic>-cheatsheet.html # Compressed, print-friendly cheat sheets and glossaries
└── learning-records/
    └── 0001-<slug>.md          # Milestone notes tracking insights and ZPD progression
```

Design guidelines for `./lessons/NNNN-<slug>.html` and `./reference/*.html`:
1. Tufte-inspired typography: clean serif/sans pairing, generous whitespace, calm paper-tinted or dark-mode-ready palette, high contrast, and margin callouts for intuition and common traps.
2. Tight scope: one concept and one concrete takeaway per lesson, completable in 5 to 10 minutes.
3. Immediate feedback loop: include a small interactive element (a parameter control, step-by-step trace toggle, or two to three equal-length multiple-choice cards that explain why an answer is right or wrong on click).
4. Grounded citations: cite primary sources from `RESOURCES.md` rather than relying on unverified memory, link across to `./reference/*.html` glossaries, and remind the learner to ask follow-up questions in chat.
5. Reference sheets last longer than lessons: learners revisit `./reference/` far more often than old lessons, so keep cheat sheets dense, scannable, and clean when printed.

## 3. Codebase-anchored programming tutorials

When teaching programming, architecture, or computer science inside an open codebase:
1. Teach from real project files: search the repository first and anchor explanations to the learner's actual modules, functions, and line numbers instead of generic `foo`/`bar` examples whenever practical.
2. Lead with "why" and concrete mental models (Julia Evans / Dan Abramov style):
   - Show the naive approach first so the learner sees where it breaks.
   - Trace what happens step by step in memory, on the call stack, or across the network without hand-waving.
   - Address likely points of confusion upfront ("why doesn't line 42 trigger an infinite loop?").
3. Hands-on micro-challenge: close with a 5-minute experiment the learner can run, predict, or modify in their workspace, then inspect their actual output together.

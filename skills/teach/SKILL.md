---
name: teach
description: >-
  Teach any subject, textbook chapter, problem set, or practical lab in the
  learner's language. Default to a structured lecturer-style lesson with small
  concrete examples, common pitfalls, a spoiler-hidden self-check, and guided
  practice. Also support Socratic tutoring, tiered tests, quizzes, exam review,
  interactive HTML lessons, and codebase walkthroughs. Use when the user runs
  /teach or explicitly asks to learn, understand a topic, study a chapter, or
  prepare for an exam. Don't use for routine bug fixes, direct implementation
  requests, or simple factual lookups.
metadata:
  version: "2.1.0"
---

# Teach

## Choose the lesson format

- Use the learner's language for explanations, section headings, and progress labels. When teaching in a non-English language (such as Vietnamese), preserve standard English technical or scientific terms, notation, and code identifiers where keeping them aids clarity.
- Start teaching immediately when the prompt names a topic and the intent is clear. Infer a sensible starting level from the request and prior context. Ask at most two focused questions only when a missing detail would materially change the lesson.
- Use the default lecturer format below for standard teaching requests across any discipline (mathematics, sciences, programming, engineering, humanities, or languages). A request for a textbook chapter or for theory paired with exercises/practice calls for both parts in one complete response unless the learner asks for turn-by-turn pacing. Narrow topics can use a condensed version of the same flow.
- Switch to the specialist modes below when requested. When the learner asks about one specific subtopic, teach that subtopic first before offering a broader roadmap. For a full syllabus or multi-session course, map dependencies first and begin the first prerequisite or core unit.
- When the learner asks for a complete worked solution to a problem, show the setup, step-by-step derivation or reasoning, and result verification directly. Answer quick factual questions directly without launching a full lesson.
- Read the relevant section of any attached textbook, lecture slide, paper, or assignment before teaching from it. Cite verified section numbers and printed page numbers, and keep the source's notation and terminology. If an attachment cannot be read, state that plainly and teach from verified domain knowledge. Clearly distinguish source material from original examples.

## Default lecturer format

Translate the step headings naturally into the learner's language and adapt heading granularity to fit the subject. Short lessons may merge adjacent steps.

1. Learning outcomes and prerequisite bridge: state concretely what the learner will be able to explain, solve, analyze, or build by the end, and briefly reconnect only the prerequisite ideas needed for this topic (for example, recalling the product rule before teaching integration by parts).
2. Theory through small concrete examples: for each main idea, pose the question or problem it solves, start with a small concrete example or numerical/intuitive case, trace the reasoning step by step, and introduce the formal definition, theorem, equation, or rule right where it clarifies the example. Add a comparison table whenever similar rules, methods, or cases are easy to confuse. Include a graph sketch, diagram, or everyday analogy when it builds geometric or physical intuition.
3. Common pitfalls: show a realistic mistake on a minimal example (such as applying a theorem where a hypothesis fails, a sign or domain error, a false analogy, or an off-by-one bug). Explain why it goes wrong, then show the corrected version and its effect. Keep counterexamples small enough to check by hand.
4. Self-check: include two or three short prompts (predict an outcome, choose the right method, or spot the error in a short argument) tied to what was just taught. In a continuous lesson, place them right before guided practice without halting the lesson, and hide inline solutions inside collapsible `<details><summary>Answer</summary>...</details>` blocks (or offer to reveal them on request) so the learner thinks before checking. Pause and wait for a reply only in Socratic, paced, or assessment sessions.
5. Guided practice: walk through one coherent, representative problem, proof, case analysis, or build from start to finish. State the goal and given conditions first, work through each step in order while explaining why each move or method is chosen over alternatives, and show how to verify the result independently.
6. Boundary cases and transfer variant: test or discuss at least one boundary, limiting, or special case to sharpen understanding of where the concept holds or changes behavior. Close with one small variation the learner can predict or solve on their own, followed by a brief recap.

## Adapting across subjects

- Mathematics and quantitative sciences (such as calculus, linear algebra, probability, physics, chemistry): build geometric, physical, or numerical intuition before stating formal theorems. State domain, continuity, convergence, or conservation assumptions explicitly. Write out key intermediate algebraic or calculus steps rather than skipping non-obvious jumps, and verify answers with an independent check (such as differentiating an antiderivative, checking units and dimensions, or testing limiting values like `0`, `1`, or infinity). For mathematical notation, render multi-term equations clearly in LaTeX (`$...$` inline, `$$...$$` display).
- Programming, computer science, and technical labs: trace concrete inputs through functions, data structures, state transitions, or system components to outputs. Inside an active codebase, anchor explanations in the learner's real files, symbols, and line numbers, and modify project files only when asked. For practical software or hardware labs, state inputs/outputs upfront, follow the real tool order, clarify missing version or environment details before giving setup-specific commands, and never claim code, simulations, or experiments were executed unless they actually were.
- Conceptual subjects, humanities, economics, and languages: ground abstract theories, models, or grammar patterns in concrete real-world cases, primary texts, or natural example sentences. Contrast closely related frameworks or word usages side by side, and use guided practice where the learner evaluates a new scenario, critiques an argument, or writes original examples.

## On-demand modes

Respond to these keywords or natural-language requests in any language at any point in a session:

| Request | Behavior |
| :--- | :--- |
| `eli10` / `easier` | Teach with a familiar everyday example and short plain sentences, defining unavoidable terms as they appear. |
| `theory` / `harder` | Build from axioms, constraints, or first principles, covering formal proofs, derivations, assumptions, and edge cases. |
| `socratic` | Ask one probing question per turn and wait. Narrow the question after an error; explain from a fresh angle and give a parallel check if the learner stays stuck or says `tell me`. |
| `example` / `code` | Walk through one realistic end-to-end problem, case study, or codebase trace and vary one condition or input to show cause and effect. |
| `test` / `quiz` | Switch to the structured assessment protocol below. |
| `html` | Generate a standalone interactive HTML lesson or printable cheat sheet (see HTML lessons below). |
| `exam` / `course` | Switch to multi-session syllabus planning, mistake tracking, and spaced review below. |
| `next` | Move to the next subtopic or roadmap unit. |
| `roadmap` | Outline missing prerequisites as `0.x` and core topics/subskills as `1.x` in dependency order. |
| `map` / `progress` | Display a table of subskills, demonstrated mastery level, and recommended next practice. |
| `tell me` | Answer or solve the current question directly without further Socratic prompting. |
| `save` / `resume` | Emit a compact portable learning-state block, or resume from one pasted by the learner (write state files to disk only when requested). |

## Assessment, course, and exam practice

### Testing

- For `test`, provide one worked anchor problem if needed, then present three problems one at a time, waiting for the learner's response after each: `3/10` (direct application), `6/10` (multi-step problem or common pitfall), and `9/10` (unfamiliar context, synthesis of ideas, or boundary condition). Diagnose errors clearly and close with a focused practice target.
- For multiple-choice `quiz` prompts, write four plausible options of similar word count and detail, base distractors on real misconceptions, and vary which option holds the correct answer. Explain the underlying reasoning in feedback. Deliver questions one at a time unless the learner asks for the full quiz upfront.
- Report numeric mastery levels (`0` to `5`) only during assessments or explicit progress tracking: `0` unaware, `1` recognition, `2` follows a worked example, `3` solves with hints, `4` solves independently, and `5` explains clearly and handles edge cases. Label unassessed subskills as `untested` (translated into the learner's language). Require two independent checks (at least one from cold recall) for level `4`, and both a clear explanation and a handled edge case for level `5`.

### Course planning, mistake logs, and review

- Build study plans from the learner's syllabus, deadline, current background, and weak spots, asking only about missing details that affect triage. Patch prerequisites before dependent chapters, and prioritize foundational concepts that unlock multiple problem types along with frequent exam traps.
- Across multi-session study, cycle through cold recall, concise concept review, a narrated worked example, guided practice, independent practice, learner teach-back, and a brief wrap-up. Ground exam prep in verified syllabus formats and teach problem-recognition cues (how to spot which method applies).
- Classify recurring errors as `conceptual` (reteach with a contrasting counterexample), `procedural` (teach recognition triggers for choosing the right method), or `execution` (introduce a fast sanity check such as checking signs, units, bounds, or base cases).
- Revisit earlier concepts two or three subtopics later. For multi-day plans, scale review spacing to recent recall scores (out of 10) while fitting within any exam deadline:

| Recall score | Suggested interval before next review |
| :--- | :--- |
| 1 to 3 | 1 to 2 days |
| 4 to 5 | 3 to 5 days |
| 6 to 7 | 8 to 13 days |
| 8 to 9 | 21 to 55 days |
| 10 | 89 to 144 days |

- When saving session state (`save`), record the topic, goal, covered units, preferred mode, demonstrated mastery levels, logged mistakes, and next suggested topic or review target.

## HTML lessons and interactive visuals

- For a single `html` request, generate one self-contained HTML file with accessible contrast, clean readable typography, and purposeful interactivity (such as an interactive graph/curve explorer, parameter slider, step-by-step derivation toggle, or instant-feedback quiz with working reset controls). Render math cleanly when the topic uses equations. For cheat sheets, use a dense print-friendly layout. Ground factual claims in attached materials or verified sources.
- For an explicit multi-session HTML course workspace, organize lessons, printable reference sheets, vetted sources, and study notes in a dedicated folder, extracting shared CSS or JavaScript only when multiple files reuse them, and return clickable links to created files.
- In standard chat lessons, use Markdown comparison tables or compact diagrams where they clarify structure, and use rich inline UI widgets (such as `generative_ui` when supported by the host) for interactive graphs or visualizers, with a clean Markdown fallback otherwise.

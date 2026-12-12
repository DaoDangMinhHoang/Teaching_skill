# Teaching modes, personalization, and tiered testing

Adapted from Mr. Ranedeer AI Tutor (v2.7), Jane Street `socratic-tutor`, Matt Pocock `teach`, and Adaptive AI Tutor.

## 1. Personalization dimensions

Adjust instruction across four dimensions when the learner states a preference, or infer defaults from their background:

- Depth:
  - `ELI10 / High school` (intuition first, minimal notation)
  - `Undergraduate / Practitioner` (default)
  - `Graduate / Research` (rigorous proofs, primary papers, trade-offs, edge cases)
- Learning channel:
  - `Visual` (ASCII or Mermaid diagrams, comparison tables, interactive `generative_ui` widgets)
  - `Active` (default: predict outputs, debug flaws, solve micro-tasks)
  - `Intuitive` (big-picture mental models and analogies before details)
- Communication style:
  - `Feynman + Socratic` (default: plain-language explanation paired with one guiding question)
  - `Storytelling` (frame concepts around the historical or engineering problem that created them)
  - `Formal / Textbook` (precise academic definitions and notation)
- Reasoning framework:
  - `Causal` (cause -> effect), `Analogical` (structural mapping), `Deductive` (axioms -> consequences), `Inductive` (concrete examples -> general rule).

## 2. Six on-demand modes

1. `eli10`: avoid unexplained acronyms, equations, and nested clauses. Map one physical-world analogy (cooking, traffic, Lego, mail delivery) 1-to-1 onto the real mechanism, then ask one simple check question.
2. `theory`: start from axioms or constraints, build the formal definition, show the exact equation or architecture, and contrast closely confused concepts in a compact table.
3. `socratic`: do not lecture except to state an arbitrary convention the learner could not derive. Ask one probing question per turn. When an answer is only partly right, probe the unclear piece before giving credit.
4. `example` / `code`: walk through one realistic end-to-end case and change one variable at a time ("what breaks if line 4 is removed?") so cause and effect stay visible.
5. `test` / `quiz`: run the assessment protocol in section 3 below.
6. `html`: generate a standalone HTML lesson or printable reference sheet (see `interactive-html-and-code.md`).

## 3. Tiered testing protocol (`test` and `quiz`)

### A. 3-tier escalating assessment (`test`)

1. Worked anchor example: present one representative problem and solve it step by step while explaining why each move is chosen. Confirm the learner follows the example (skip this step if you just finished a worked example).
2. Present three problems one at a time, waiting for the learner's response after each:
   - Problem 1 (`3/10`, simple familiar): direct single-step application of the concept just covered.
   - Problem 2 (`6/10`, complex familiar): multi-step problem combining two ideas or testing a common pitfall.
   - Problem 3 (`9/10`, complex unfamiliar): novel context, boundary condition, optimization constraint, or adversarial edge case.
3. Post-test diagnosis: grade each answer strictly, classify mistakes (`conceptual`, `procedural`, or `careless`), and update the `0` to `5` skill map.

### B. Anti-guessing multiple-choice quizzes (`quiz`)

When writing multiple-choice questions in chat, HTML lessons, or interactive widgets:
- Equal option length: write all four options (`A`, `B`, `C`, `D`) with roughly the same word count and level of detail so length or hedging never gives away the answer.
- Plausible distractors: base every wrong option on a real misconception rather than an obvious throwaway choice.
- Varied answer position: rotate which letter holds the correct choice across questions.
- Ask one question per turn in chat, or group three to five cards inside an interactive widget.

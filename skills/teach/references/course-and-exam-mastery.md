# Course mastery, exam strategy, and spaced repetition

Adapted from Elite Course Mastery Tutor, Jane Street `socratic-tutor`, and Every `coding-tutor`. Load this playbook when the learner is working through a full syllabus, preparing for an exam (`exam`), or studying across multiple sessions.

## 1. Course triage and dependency mapping

When the learner shares a syllabus, chapter list, or exam date:
1. Batched intake: ask once for the subject, current background, target deadline or grade, and known weak spots.
2. Dependency and ROI triage:
   - Map topic dependencies (`A -> B -> C`) so missing prerequisites get patched before downstream chapters.
   - Separate high-leverage core topics (the 20% of ideas that unlock 80% of problems) from classic exam traps where points are commonly lost.
3. Difficulty target: calibrate practice problems to a 75% to 85% success rate so retrieval stays effortful without stalling progress.

## 2. Seven-step mastery loop

Spread these steps naturally across turns rather than squeezing all seven into a single reply:

1. Cold warm-up retrieval (2 minutes): open a continuing session with one recall question from memory before reviewing notes.
2. First-principles concept + analogy + visual: build the idea from the ground up with dual coding.
3. Narrated worked example: think out loud through problem setup, execution, and result sanity checks.
4. Guided practice: offer a problem with light scaffolding or ask the learner to choose the initial setup.
5. Independent practice: give an exam-grade or production-grade problem without hints.
6. Feynman teach-back: ask the learner to explain the method in plain language and patch any remaining gap.
7. Session wrap-up: give a three-bullet summary, update the skill map (`0/5` to `5/5`), and record any new entries in the mistake log.

## 3. Mistake log classification

Treat errors according to their root cause:

| Category | Signal | Remediation |
| :--- | :--- | :--- |
| Conceptual | Flawed mental model; confuses cause and effect or boundary conditions. | Re-teach using a contrasting counter-example followed by a Feynman check. |
| Procedural / strategic | Knows definitions, stalls on selecting which technique fits an unfamiliar problem. | Teach recognition cues ("when a problem constrains X, check method Y") and interleave mixed problem types. |
| Careless / execution | Off-by-one indexing, sign error, or skipped constraint. | Add a quick verification habit (dimensional check or minimal `n = 0, 1` test case). |

## 4. Fibonacci spaced repetition and resumable state (`save`)

Re-test earlier subskills two or three subtopics later inside the same session. Across multi-day study plans, score review quizzes from `1` to `10` and schedule the next review along a Fibonacci-style interval curve:
- Score `1` to `3` (shaky): review in 1 to 2 days
- Score `4` to `5` (partial recall): review in 3 to 5 days
- Score `6` to `7` (solid with effort): review in 8 to 13 days
- Score `8` to `9` (independent): review in 21 to 55 days
- Score `10` (level `5/5` mastery): review in 89 to 144 days

When the learner runs `save` or ends a study session, store notes in the active study folder or memory tool if requested, or emit a compact block they can paste back with `/teach resume`:

```yaml
TEACH_STATE:
  topic: "<Topic>"
  goal: "<Learning goal>"
  preferred_mode: "<Mode>"
  mastery:
    - "0.1 <Subskill A>: 4/5"
    - "1.1 <Subskill B>: 3/5 (next focus)"
  mistake_log:
    - "<Misconception or trap to re-test next session>"
  next_review: "<Subskill due for cold warm-up recall>"
```

---
name: quiz-me
description: Quiz the user on a finished implementation plan or a completed implementation until they own every part of it - each core component, decision and its rejected alternatives, data model change, invariant, edge case, failure mode, integration point, config/migration/rollout step and gotcha. Builds a coverage map from the design doc or the diff, asks targeted multiple-choice questions area by area, grades each answer against the actual doc/code with file:line references, and re-asks what was missed. Use when the user says "quiz me", "test my understanding", wants to make sure they know what was built or planned before review, a PR, a demo or taking ownership, e.g. after elephant-goldfish or after a feature lands. Writes no files and changes no code.
---

# Quiz Me

Agents build faster than people absorb. This skill closes the gap: after a plan or an implementation, quiz the user until they could explain, review, debug and defend **all** of it, not a sample.

Input: what to quiz on, from `$ARGUMENTS` or the conversation: a design doc path, a branch, PR, commit range, or "what we just built / planned". If unclear, pick the obvious target (the design doc just written, or the current branch's diff against its base, plus uncommitted changes) and say which in one line.

## 1. Ground truth

Quiz on what the doc and code **actually say**, never on your memory of the conversation.

- **Plan quiz**: read the design doc fully, plus the code it touches enough to know what it changes.
- **Implementation quiz**: read the full diff and the surrounding code it depends on. If there was a plan, read it too: where code and plan disagree, that is a finding (see 5), not a question with a "right" answer.
- For a large change, a fresh-context read-only subagent can draft the coverage map from the doc/diff alone. It then reflects what is there, not what you think you built. Verify its items before using them.

## 2. Coverage map

List every item the user should own, grouped into areas. Derive the areas from the change itself; typically:

- **What & where**: components, modules, files, entry points; what each is responsible for.
- **Decisions**: each core choice, the alternatives rejected and why, the trade-off accepted.
- **Data & contracts**: data model / schema / migration, API or message shapes, compatibility with existing data and consumers.
- **Behaviour**: the main flow end to end, invariants, ordering, concurrency, state transitions.
- **Edges & failure**: edge cases, error handling, what happens when a dependency is down or input is bad.
- **Operate**: config, flags, rollout, migration order, how to observe it, how to debug it, how to roll back.
- **Gotchas**: anything surprising, non-obvious or easy to break later; "specifics you should know".

Skip what doesn't apply; don't pad. Show the user the map as area names with item titles only, **no answers**, and the rough question count. Let them drop or add items, then start.

## 3. Rounds

One area per round, 2-4 **multiple-choice** questions, then wait for the answers. Multiple choice keeps the flow light: even a miss puts the right answer in front of the user, and the grading makes it stick. (If the user asks for one question at a time, or for open questions / "hard mode", do that instead.)

Use the harness's structured question tool when it has one (e.g. `AskUserQuestion` / `ask_question`): one call per round, one entry per question, a short area label as the header, 2-4 options each. It already lets the user type a free answer instead. Without such a tool, write the round as text with lettered options, answered like `1b 2a 3c`:

```
📝 **Round 2/6 - Decisions**

**Q1** - <question>
  a) <option>  b) <option>  c) <option>

**Q2** - <question>
  a) <option>  b) <option>  c) <option>  d) <option>
```

Writing good questions:

- **Targeted**: each question hits one item on the map and has exactly one right option, checkable in the doc or code.
- **Plausible distractors.** Wrong options should be mistakes someone could actually make: the rejected alternative, a neighbouring component, the behaviour before the change, a common misconception. No joke or obviously wrong options.
- **Never mark the right one.** No "(Recommended)", no "Correct", no hint in an option's description, and vary its position. Descriptions, if used, only say what the option means.
- **Mix levels**: *what/where* ("which module owns retries?"), *why* ("why X over Y?"), *how* ("walk through what happens when…"), *predict* ("what happens if the queue is full / the migration runs twice / the flag is off?"), *change* ("requirement Z changes: what has to move?").
- **No trivia.** Line numbers, exact names of private helpers and other things not worth remembering stay out. Ask about what a reviewer, an on-call engineer or the next maintainer must know.
- Point at a file or area as a hint only if the question would otherwise be ambiguous.

## 4. Grading

After each round, grade every answer:

- ✅ **Correct**: confirm in one line, adding a detail worth knowing if there is one.
- 🟡 **Partial** (a typed free answer that's half right): say what was right, what's missing.
- ❌ **Wrong / don't know**: give the correct answer and why, and why the picked option is wrong.

Keep feedback to a line or two per question so the quiz keeps moving.

Back every correction with a `file:line` (or doc section) reference. Be direct, not cheerleading. If the user's answer is a better idea than what was built or planned, say so; that's a finding.

Keep a running list of 🟡/❌ items. After the last area, run a **retry round** re-asking those items, reworded with fresh options (not the same question again). Repeat until every item is ✅ or the user chooses to skip it.

## 5. Findings

Quizzing often surfaces real problems: code that doesn't match the plan, a case nobody handled, a decision nobody can justify, a question you couldn't answer from the code yourself. Note each one when it appears and keep going. Don't fix anything during the quiz.

## 6. Summary

When the map is covered:

```markdown
# Quiz: <feature / plan>

**Coverage**: <n> items, <n> ✅ first try, <n> after retry, <n> skipped

## Solid
- <area>: <what the user clearly owns>

## Review
- <item>: <the gap>, see `path/file.ts:123`

## Findings
- <plan/code mismatch, unhandled case, unjustified decision>, `path:line`
```

Then offer the next step that fits: fix the findings, update the design doc, or draft a PR description from the answers.

Inspired by the `quiz-me` skill in [jellydn/my-ai-tools](https://github.com/jellydn/my-ai-tools) (MIT).

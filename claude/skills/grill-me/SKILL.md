---
name: grill-me
description: Grill the user relentlessly about a plan, design, decision or idea until you reach a shared understanding, working a design tree of decisions in rounds of numbered questions, each with a recommended answer. Use when the user says "grill me", asks to be grilled, wants to stress-test or sharpen their thinking, or wants to align on an idea before committing to it. Works for any subject, not only code. Writes no files.
---

# Grill Me

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Input: the plan, decision or idea in `$ARGUMENTS` or the conversation. If it is too vague to start a tree, the first round asks what it is.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Argue back when an answer has a cost the user may not see; say what it is once, then respect their call.

## Facts vs decisions

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, code, docs, tools, the web), dispatch a fresh-context subagent to find it (in Claude Code: `Agent` with a read-only type such as `Explore`, never `fork`; in Antigravity / Gemini: `invoke_subagent` with `TypeName: "research"`; in T3 Code across providers: `delegate_task`); don't ask the user for anything you could look up yourself. A quick lookup whose target you already know you can just do inline.

Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the subagent to report; ask the rest of the frontier now.

The _decisions_ are the user's: put each to them and wait.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Then give a short summary of the settled decisions, grouped by branch.

Do not act on it (no code, no files, no plan mode) until the user confirms you have reached a shared understanding. If they want it written down, offer the next step that fits, e.g. a design doc via `elephant-goldfish`.

Adapted from the `grilling` / `grill-me` skills in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).

---
name: feature-flow
description: The end-to-end flow for building a feature with subagents, in six phases. (1) Agree on the behaviour with the user. (2) Write the technical spec, splitting large work into parts. (3) Have reviewer subagents, from different providers where possible, review the spec. (4) Build, in parallel where the work splits cleanly. (5) Run review rounds on the code until the findings stop being worth another round. (6) Hand over a review brief with caveats, open todos, diagrams and screenshots. Use when the user asks for "the feature flow" or "the usual flow", wants a feature taken from idea to reviewable PR with spec and review rounds, or continues a block series that was built this way. Not for small fixes.
---

# Feature flow

Taking a feature from an idea to a change the user can review, through six phases. The main agent (you) owns every phase: it talks with the user, writes the specs, consolidates what subagents build and judges what reviewers find. Subagents add independent eyes and parallel hands; they don't replace your judgement.

This describes a flow, not a rulebook. Scale each phase to the work: a small feature may need one reviewer and no parallel build; a large one may need several parts, each going through phases 2 to 6.

Throughout, follow the project's own conventions (its agent instructions, where it keeps design docs, how it commits and opens PRs) and the user's standing preferences. Where they say something more specific than this skill, they win.

## 1. Behaviour

Settle **what** gets built before **how**. Skip this phase when a behaviour spec already exists (a section of a product spec, a design doc, a ticket the user points at) and is clear enough to build from; otherwise do it with the user.

- Read what exists first: the project's specs and docs, the code and UI the feature touches, how the old system did it if this is a rebuild.
- Decide together, interactively, the end result: what users see and can do, in which states, with what wording, and what is explicitly out of scope. Technical depth isn't off limits, but the goal is the result, not the implementation. The `grill-me` skill fits when there are many open decisions.
- Show visuals where the feature has a UI: a mockup, a sketch of the screen, or a diagram of a flow, whatever your harness can render.
- Write the outcome down where the project keeps behaviour specs, as items that can be built and checked off.

## 2. Technical spec

Turn the behaviour into a design for the implementation: where the code lives, the data model and migrations, the services and queries, authorization, the UI pieces, the messages, what gets tested, and what changes compared to the old behaviour.

- **Read the code before deciding.** Reuse and reshape what exists instead of adding a parallel version of it.
- **Split when it is too large** to review as one change. Each part should be useful on its own and reviewable in one sitting. Spec the first part now, and the later parts each when their turn comes, so they benefit from what building the earlier ones taught. Parts that depend on each other fit stacked PRs (the `gh-stack` skill).
- Keep the spec short enough that a reviewer reads it in one go. Write it where the project keeps design docs and commit it before the code, so the PR shows the design next to the change.

## 3. Spec review

Have fresh subagents review the spec: two or three, read-only, given the spec, the repo and their angle, not your reasoning. Use different providers where the harness can reach them (for example T3 Code's `delegate_task` alongside your native subagents), since a model shares its blind spots with itself; otherwise different models.

- Useful angles: does it hold together with the code as it is (correctness, races, data), and does it fit the codebase (reuse, consistency, simplicity). Also ask whether they could build it without asking anything.
- Verify each finding against the code before acting on it; reviewers can be wrong. Fold the fixes into the spec.
- **One round** is the norm. Run another only when the first found big errors that reshaped the design. If the design is hard enough that it keeps failing review, propose the `elephant-goldfish` skill to the user.

## 4. Build

Build exactly what the spec says. When the code has to differ from it, update the spec first, then the code.

- **Parallel only where it splits cleanly**, typically server and client, or two independent areas. Two or three builders at most, with you doing the shared base first (schema, migrations, shared types) and taking a slice yourself. Each builder gets the spec, its own files, the contract between the parts, and the instruction not to touch others' files or commit. Tokens add up; stay sequential when the split doesn't save real time, unless the user asks for more parallelism.
- **Consolidate yourself.** Read the combined diff as one change: merge duplicates, align shapes and names across the parts, fix what doesn't fit. Then run the project's full checks and tests.
- Commit in a way that tells the story: the spec, the base, the build, then each round of review fixes.

## 5. Code review

Run a review round on the change with fresh, read-only subagents, from different providers where possible, as in phase 3.

- Split the reviewers' focus: some on correctness (bugs, races, authorization, edge cases, tests against the spec's promises), some on fit (reuse of what exists, consistency with neighbouring code, simplicity). Both matter about equally. Reviewers may run the tests and use the app in a browser when the work has UI.
- Don't change the tree while reviewers are reading it. Collect every review before fixing anything.
- Aggregate: deduplicate, verify against the code, drop what is wrong, and decide what is worth fixing. Fix what is a real bug or leaves two ways of doing one thing; note the rest.
- **Decide when to stop.** Another round is worth it after fixes that changed a lot or touched risky code; not for nits. Questions that are the user's call (a behaviour choice, a design trade-off) go to the user, not into another round.

## 6. Review brief

End with a brief that helps the user review the change quickly. Put it where the user will read it: the PR description, a summary in the conversation, or both, plus a page your harness can publish when it is long or visual.

- **What was built**, briefly, in terms of the behaviour from phase 1, and how it is put together where that isn't obvious.
- **What to know:** caveats, deviations from the spec and why, decisions made on the user's behalf, potential issues, bugs found along the way (in this work or elsewhere), and open todos or questions for the user.
- **How it was checked:** checks and tests run, the review rounds and what came out of them, and what could not be verified (and why).
- **Visuals:** a diagram where the flow or data model is easier to see than to read. For UI work, screenshots of the states that matter (empty, normal, error, refused), taken in the running app. Leave any data you changed for them as it was.

Then hand over: link the PR, make sure CI is green, and let the user review. Merging is the user's call.

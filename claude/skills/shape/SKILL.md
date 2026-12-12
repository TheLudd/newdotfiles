---
name: shape
description: 'Second pipeline stage. Turns the idea from /ideate into an approach: decisions, flow between modules, scenarios, edge cases and test strategy. No code, no task list. Invoke with /shape [feature].'
disable-model-invocation: true
---

# Shape

Turn the idea into a technical approach the user can disagree with. Concrete enough to be wrong, not so concrete that it names files and functions. No code, no task order.

Read `../pipeline/rules.md` first. Its artifact, gate, test, focus and writing rules apply.

## Input

Read `ideate.md` of the feature. It is the only input. Its opening section may be a problem, an idea, a feature or another framing; take it as written. Do not reopen what it decides.

- Feature given as an argument: use that folder.
- Nothing given: list the features of the current project across all plans worktrees and ask which.
- No `ideate.md`: say so and stop.

The shape builds on the ideate and does not restate it: the problem, the rules and their reasons stay there, and later stages read both. The shape only gives the reader enough context to follow it. Where a design choice turns on a rule, it states the rule in a few words ("every id in a query is resolved"), never by pointing at the document ("the ideate decides").

## Conversation

The shape is built in turns, the way the ideate was. It is never written in one go.

### 1. Find where the change lands in the code

Before any design, write the first draft of `shape.md` with `## Context` and the first part of `## Approach`, and stop.

- `## Context`: two or three sentences saying what the shape solves and naming the example it carries. No rules, no reasons.
- The approach opens with that example run through the code as it is, step by step, to the step where it goes wrong or where the new behaviour has to enter. Then what has to change there, and what already works and stays.
- The reply says in two or three sentences where the change lands and names anything the ideate leaves ambiguous for the design. Nothing else.

Go on only when the user agrees that is where the change lands.

### 2. Settle the approach

- Read just enough of the codebase to fit its patterns: the types in use and the module boundaries. File-level reading belongs to `/plan` and `/build`.
- When there is a real choice of approach, put the options next to each other with their trade-offs on the problem's example, and recommend one. When one approach is clearly right, state it and why.
- Settle what the idea needs settled: often where state lives and the main types.

### 3. Then the rest, one subject at a time

Flow, edge cases, scenarios and tests follow the agreed approach, each when it is reached. A section enters the draft when its subject is discussed, not before.

- Write the flow: for each main action, the path it takes through the modules, in order, with what is passed along at each step. Modules only, no functions.
- When the feature needs acceptance tests, write the scenarios in Gherkin.
- Float edge cases the user may not have thought of. Apply the rules to each first. When a rule answers it, write the answer as a consequence with `will`; it is not an open item. Only a case the rules leave open is asked about.
- Decide the test strategy: what is unit-tested, what is acceptance-tested, where the seams are.

### In every turn

- At most three open questions. Each shows the example it is about and the options, numbered so the user can answer by number.
- An open item never weakens a decided rule. When the design seems to need that, say plainly that the idea is wrong and reopen `/ideate`. Do not patch around it.
- A subject the ideate did not touch, such as another operation or module, comes in only when the current step cannot be decided without it. The draft says which step pulled it in.
- Update `shape.md` when a decision changes it and commit a fixup. The reply says in one line what changed.
- When the user says the stage is done, name `/plan` and `/build` as the stages that can follow.

## Draft

The full draft, once every step is through. Each section opens by saying what it settles.

```markdown
# <title>

## Context
<2-3 sentences: what the shape solves, the example it carries>

## Approach
### <subject as the code has it>
<the example run through the code as it is, in the present tense, to where the change lands; what has to change and what stays>
### <subject of the change>
<what would change, on the same example, with would or will>
<options side by side with their trade-offs, the recommended one and why>

## Decisions
- [ ] <statement the user says yes or no to>

## Flow
<action>
  → <module>: <what it does, what it passes on>
  → <module>: ...

## Edge cases
<each case, the rule that answers it and the answer; open only when no rule does>

## Scenarios
<Gherkin, when the feature needs acceptance tests>

<sections the approach needs, such as tests and out of scope>
```

# Session template

Every session file in `run/` follows this structure. Claude writes it just before the session is taken (see "Running a session" in `README.md`).

## Rules for the writer

- **No solution code.** Sketches may show data shapes, function signatures and the OOP code being contrasted. They never show the body of a transform the learner is meant to write.
- **Build on what the learner decided.** Use their SPECs, earlier session notes and the code as it stands. Never assume a decision they haven't made, and never contradict one they have.
- **Fit the profile.** The dials in `run/profile.md` set the depth, the C++ support and the scaffolding. The rules don't bend: the eight design rules in `CLAUDE.md` apply to every exercise.
- **Fit the session length.** If the unit doesn't fit, split it (`SNNa`, `SNNb`) and add a row per part to `run/index.md`.
- **Use the learner's analogies,** from the profile.

## Structure

Copy the block below into `run/SNN-<slug>.md` and replace the guidance in italics.

```markdown
# SNN — <title>

**Milestone:** M<n> · **Kind:** Orientation | SPEC | Build · **Time:** <minutes, from the profile>
**Builds on:** <earlier units, and the SPEC decisions this session relies on>

## Concept

*The DOD idea, contrasted with the habit it replaces, in the learner's analogies.
Depth follows the Concept depth dial; C++ explanations follow the C++ support dial.
Small illustrative snippets only.*

## Before you code

*Two or three questions the learner answers before writing anything. For example:
"Which tables does this transform read, and which does it write?"
They are answered in the session, not in this file.*

1. ...
2. ...

## Exercise

*The goal, then the design rules it exercises, the files likely to be touched, and
the test cases that prove it. Scaffolding follows the Exercise scaffolding dial.
State who writes the tests and CMake boilerplate, from the profile's default.*

**Goal:** ...
**Rules in play:** ...
**Files:** ...
**Tests:** ...
**Tests and CMake:** yours | delegated to Claude

## Done when

*For a build unit: its tests pass, plus the build-unit checks in README.md.
For a SPEC unit: the SPEC passes the SPEC checklist and the learner approves it.*

## Stretch (optional)

*A variation that deepens the concept, for a learner with time left.*

## Debrief

*Two or three reflection questions. Then, if the Reading dial is Linked,
the unit's readings from the Reading map, as links.*

## Session notes

*Filled in at the end of the session. Claude drafts them; the learner corrects them.*

- **Decided:** ...
- **Surprising:** ...
- **Changes later sessions:** ...
```

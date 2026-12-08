# Intake

The intake opens a run, before S00. It takes about ten minutes. Its answers go to `run/profile.md`, and every session is then written to match them.

## How Claude runs it

- Ask the questions below as a conversation, one or two at a time, in order. Open questions stay open: don't offer example answers for them.
- Where a question lists options, offer them, and accept an answer that doesn't fit any of them in the learner's own words.
- When all seven are answered, write `run/profile.md` and `run/index.md` from the templates below, show the profile to the learner, and correct it until they agree.
- Then write S00 (see "Running a session" in `README.md`).

## Questions

| # | Question | Options | Moves |
|---|---|---|---|
| 1 | How familiar are you with Data-Oriented Design? | None; read about it; used an ECS (for example EnTT, flecs, Unity DOTS, Bevy); applied DOD in production | Concept depth, Orientation |
| 2 | How much C++ have you written, and how comfortable are you with C++20 features such as `std::span`, concepts and designated initialisers? | Open, then: new to C++20; used some of it; at home with it | C++ support, Exercise scaffolding |
| 3 | What kind of software do you usually build? | Open (for example games and engines, tools, web, embedded, data) | Analogies in every Concept section |
| 4 | Why are you taking this course, and what would make it a waste of your time? | Open | Notes for the session writer |
| 5 | How long do you want a session to be? | 30, 45–60 or 90 minutes | Session length and splitting |
| 6 | Do you want a suggested reading from the online edition of the book at the end of each session? | Yes; no | Reading |
| 7 | Tests and CMake boilerplate: will you write them, hand them to Claude, or decide per exercise? | Write them; delegate them; decide per exercise | Default in every Exercise section |

## Calibration

Each dial is set from the answers as below. Where two answers pull a dial different ways, take the setting that gives more support, and note it in the profile so the learner can change it.

| Dial | Setting | When |
|---|---|---|
| Concept depth | **First principles:** build each idea from the ground up, with a worked OOP-to-tables contrast | Q1 none |
| | **Standard:** a short explanation, the contrast, then the trade-offs | Q1 read about it |
| | **Trade-offs only:** a brief recap, then straight to the trade-offs and where DOD differs from what they know | Q1 ECS or production |
| C++ support | **Explain:** each C++ feature an exercise needs gets a short explanation and a link to cppreference | Q2 new to C++20 |
| | **Point out:** name the feature that fits, without explaining it | Q2 used some of it |
| | **None** | Q2 at home with it |
| Exercise scaffolding | **Step by step:** numbered steps, with signatures given | Q1 none and Q2 new to C++20 |
| | **Guided:** the goal, the constraints and the key signatures | Any other mix |
| | **Goal only:** the goal and the constraints | Q1 ECS or production and Q2 at home with it |
| Orientation | **Full:** S00 as outlined | Q1 none or read about it |
| | **Condensed:** S00 focuses on how DOD differs from an ECS. Never skipped: an ECS is a pattern, DOD is a way of reasoning about data | Q1 ECS or production |
| Reading | **Linked:** a reading per session, from the Reading map in `README.md` | Q6 yes |
| | **None:** no readings; Concept sections are fuller so they stand alone | Q6 no |

Q3 picks the analogies: class hierarchies and game objects for games and engines; database schemas and queries for web and data; fixed buffers and memory maps for embedded. Q5 sets the length every session file must fit, and units that won't fit are split. Q7 sets the default that every Exercise section states.

## `run/profile.md` template

```markdown
# Learner profile

**Started:** YYYY-MM-DD

## Answers

1. DOD familiarity: ...
2. C++ experience: ...
3. Background: ...
4. Why, and what would waste their time: ...
5. Session length: ...
6. Readings: ...
7. Tests and CMake: ...

## Calibration

| Dial | Setting | Because |
|---|---|---|
| Concept depth | ... | ... |
| C++ support | ... | ... |
| Exercise scaffolding | ... | ... |
| Orientation | ... | ... |
| Reading | ... | ... |

Analogies: ...
Session length: ...
Tests and CMake default: ...

## Revisions

| Date | What changed | Why |
|---|---|---|
```

A revision applies from the next session written. Sessions already written are not rewritten.

## `run/index.md` template

One row per unit, all `outlined` at the start. A split unit becomes one row per part (`S05a`, `S05b`).

```markdown
# Run index

| Unit | Milestone | Kind | Title | Status | File |
|---|---|---|---|---|---|
| S00 | — | Orientation | What DOD is | outlined | |
| S01 | M1 | SPEC | SPEC-001: Tables & ids | outlined | |
| S02 | M1 | Build | Ids and tables | outlined | |
| S03 | M1 | Build | Spawning the world | outlined | |
| S04 | M2 | SPEC | SPEC-002: Movement | outlined | |
| S05 | M2 | Build | Input to intent | outlined | |
| S06 | M2 | Build | Intent to motion | outlined | |
| S07 | M2 | Build | Fixed timestep | outlined | |
| S08 | M3 | SPEC | SPEC-003: Collision & events | outlined | |
| S09 | M3 | Build | Detecting collisions | outlined | |
| S10 | M3 | Build | Resolving bounces | outlined | |
| S11 | M4 | SPEC | SPEC-004: Scoring & respawn | outlined | |
| S12 | M4 | Build | Goals and score | outlined | |
| S13 | M4 | Build | Respawning as membership | outlined | |
| S14 | M5 | SPEC | SPEC-005: AI paddle | outlined | |
| S15 | M5 | Build | AI writes intent | outlined | |
| S16 | M6 | SPEC | SPEC-006: Stress experiment | outlined | |
| S17 | M6 | Build | Scaling up | outlined | |
| S18 | M6 | Build | Layouts compared | outlined | |
```

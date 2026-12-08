# The DOD Journey

A guided course in Data-Oriented Design (DOD). You learn it by building Pong in this repo, one short session at a time. Each session explores one DOD idea, then you apply it in a coding exercise that you write. When you finish the last session, you have the full game described in `docs/ddo-pong-handoff.md` (milestones M1 to M6) and a measured answer to what the data layout bought.

The goal is confidence in the discipline. The game is the vehicle.

Why the course is shaped this way: `design.md`.

## How the course works

**The course and a run.** The course is the same for everyone: this README, `intake.md` and `session-template.md`. A *run* is one learner taking it: their profile, session files and notes in `docs/journey/run/`, plus the code in `src/` and the SPECs in `docs/specs/`. A repo holds one run.

**Your profile.** A run opens with a short intake (`intake.md`) about what you already know about DOD and C++, your background, and how you like to work. Claude writes your answers to `run/profile.md`, and every session is written to match it: how deep the concepts go, how much C++ is explained, and how much each exercise is scaffolded. The profile never relaxes the rules. The eight design rules in `CLAUDE.md`, the milestones and the definition of done are the same for everyone. You can revise your profile at any time.

**Units and sessions.** The course has 19 units (below). Each milestone opens with a SPEC unit, where you write the milestone's specification as a design exercise, followed by build units, each with one concept, one exercise and one commit. A session file is written just before you take it, from the unit outline, your profile, your earlier session notes and the code as it stands. That way no exercise assumes a decision you haven't made.

**Who does what.**

- **You** write the code and the SPECs. Tests and CMake boilerplate are yours too, unless your profile or you, for a given exercise, delegate them to Claude.
- **Claude** writes the session files, acts as your tutor (explains, answers, reviews your code and SPECs against the eight rules and the SPEC checklist below), drafts the session notes for you to correct, and writes tests or CMake boilerplate only when you delegate them. It writes transform code only when you explicitly ask.

**Changing the course.** Adding, removing or merging units changes this README and is agreed with the course owner. It is never done silently inside a run. Splitting a unit for time (below) is not a change to the course.

## How to start

1. Clone the repo and start from the tag that marks the course without any run:

   ```sh
   git checkout -b <your-branch> journey-start
   ```

   If `docs/journey/run/` exists in your checkout, it is someone else's run: start from the tag instead.
2. Make sure the toolchain works: `cmake --preset debug`, `cmake --build --preset debug`, `ctest --preset debug` (see `CLAUDE.md`). The course targets Windows with clang, as set up in M0.
3. Ask Claude to **start the journey**. It runs the intake, creates `run/profile.md` and `run/index.md`, then writes S00.

## Running a session

These are instructions to Claude.

**Before.**

1. Read `run/profile.md`, `run/index.md`, the notes of every earlier session, the SPECs in `docs/specs/` and the code the unit touches.
2. Write `run/SNN-<slug>.md` from the unit outline below, following `session-template.md` and the profile's calibration.
3. If the unit won't fit the profile's session length, split it into `SNNa`, `SNNb` (and so on), each with its own file and its own row in `run/index.md`.
4. Set the unit's status in `run/index.md` to `ready` and link the file.

**During.**

1. Set the status to `in progress`.
2. Tutor: explain, answer, and review the learner's work against the eight rules in `CLAUDE.md` and, for SPEC units, the SPEC checklist. Never hand over the solution unless explicitly asked for it.
3. Write tests or CMake boilerplate only when delegated.

**After.**

1. Draft the session notes in the session file: what the learner decided, what was surprising, what changes later sessions. The learner corrects them.
2. Set the status to `done`.
3. The learner commits their code. Claude commits the run's docs (`docs/journey/run/`), with the learner's agreement on the tier.

Statuses in `run/index.md`: `outlined`, `ready`, `in progress`, `done`.

## Resuming

In a new conversation, Claude has no memory of earlier sessions. When asked to continue the journey, Claude reads `run/profile.md`, `run/index.md`, the notes of the last session and `git log`, then tells the learner where they left off before doing anything else: the last unit done, any unit in progress, and what comes next.

## Units

Every build unit's **Done when** also includes the checks below, from the handoff's definition of done:

- builds clean with warnings on in `debug` and `release`
- `ctest` green under the `debug` and `asan` presets
- `cmake --workflow --preset tidy` reports no new warnings
- clang-format applied
- committed in small commits.

The last build unit of a milestone also writes the milestone's note on what the DOD design bought or cost, in that milestone's SPEC.

Every SPEC unit is **done when** the SPEC passes the SPEC checklist and the learner approves it.

Readings are optional and come at the end of a session, to consolidate it. They are listed in the Reading map.

### S00 — What DOD is

*Orientation.*
**Concept:** the data is the problem, and code is a set of transforms over it; the eight design rules, seen in this repo as it stands.
**Exercise:** sketch Pong as OOP classes, then translate the sketch into tables and transforms, and compare the two. No game code.
**Done when:** both sketches are written down in the session file and the comparison names at least three things that change.

### S01 — SPEC-001: Tables & ids

*M1, SPEC.*
**Concept:** normalisation, keys, and struct-of-arrays against array-of-structs.
**Exercise:** write `docs/specs/SPEC-001-*.md`, deciding the id type, the table representation (a generic `Table<...>` helper or plain structs of vectors, with the reason), the test framework, and the tables M1 creates.
**Done when:** as for every SPEC unit.

### S02 — Ids and tables

*M1, build.*
**Concept:** keys, parallel columns, and a row as an id rather than an object.
**Exercise:** implement `EntityId` and the table storage as SPEC-001 decided, with tests.
**Done when:** the SPEC-001 test cases for ids and tables pass, plus the build-unit checks.

### S03 — Spawning the world

*M1, build.*
**Concept:** tag tables, existence instead of flags, and rendering as a read-only consumer of tables.
**Exercise:** spawn the paddles, ball and walls into the tables SPEC-001 defined, and have `platform_draw` draw them by reading the tables.
**Done when:** the window shows the court, the spawn tests pass, the M1 note is written, plus the build-unit checks.

### S04 — SPEC-002: Movement

*M2, SPEC.*
**Concept:** the tick as an ordered pipeline, intent as data, and the fixed timestep.
**Exercise:** write `docs/specs/SPEC-002-*.md`: the pipeline order, the input, intent and velocity tables, and how the fixed timestep works.
**Done when:** as for every SPEC unit.

### S05 — Input to intent

*M2, build.*
**Concept:** transforms with explicit inputs and outputs; the platform seam as a producer of tables.
**Exercise:** turn platform input into `PaddleIntent` rows for human-controlled paddles, as SPEC-002 decided.
**Done when:** the input-to-intent tests pass, plus the build-unit checks.

### S06 — Intent to motion

*M2, build.*
**Concept:** joining tables on id, and streaming over contiguous data.
**Exercise:** intent to velocity, then integrate position.
**Done when:** the movement tests pass, the paddles move in the window, plus the build-unit checks.

### S07 — Fixed timestep

*M2, build.*
**Concept:** separating simulation from presentation; headless determinism.
**Exercise:** the fixed-timestep accumulator in `main`, and a headless test that the same inputs over N ticks give the same tables.
**Done when:** the determinism test passes, the M2 note is written, plus the build-unit checks.

### S08 — SPEC-003: Collision & events

*M3, SPEC.*
**Concept:** events as tables, their per-tick lifetime, and the tunnelling problem.
**Exercise:** write `docs/specs/SPEC-003-*.md`, deciding the `CollisionEvent` shape, when events are cleared, and how to stop a fast ball passing through (a swept test or substeps, with the reason).
**Done when:** as for every SPEC unit.

### S09 — Detecting collisions

*M3, build.*
**Concept:** producer and consumer ordering in the pipeline.
**Exercise:** collision detection that writes `CollisionEvent` rows, as SPEC-003 decided.
**Done when:** the detection tests pass, plus the build-unit checks.

### S10 — Resolving bounces

*M3, build.*
**Concept:** consuming events, and corner cases as tests.
**Exercise:** bounce resolution from `CollisionEvent` rows, with tests for the tunnelling cases SPEC-003 named.
**Done when:** the resolution and tunnelling tests pass, the ball bounces in the window, the M3 note is written, plus the build-unit checks.

### S11 — SPEC-004: Scoring & respawn

*M4, SPEC.*
**Concept:** state as table membership, and moving rows between tables.
**Exercise:** write `docs/specs/SPEC-004-*.md`: `GoalEvent`, `Score`, `Respawning`, and how the ball leaves and rejoins play.
**Done when:** as for every SPEC unit.

### S12 — Goals and score

*M4, build.*
**Concept:** events feeding aggregate tables.
**Exercise:** goal detection writing `GoalEvent`, a system updating `Score`, and the score drawn by reading `Score`.
**Done when:** the goal and score tests pass, plus the build-unit checks.

### S13 — Respawning as membership

*M4, build.*
**Concept:** timers as data; leaving and rejoining tables instead of toggling a flag.
**Exercise:** the `Respawning` table and its timer, as SPEC-004 decided.
**Done when:** the respawn tests pass, a full rally-goal-respawn cycle plays in the window, the M4 note is written, plus the build-unit checks.

### S14 — SPEC-005: AI paddle

*M5, SPEC.*
**Concept:** polymorphism through tables instead of virtual functions.
**Exercise:** write `docs/specs/SPEC-005-*.md`: `AIControlled`, how AI produces intent, and how control switches between human and AI.
**Done when:** as for every SPEC unit.

### S15 — AI writes intent

*M5, build.*
**Concept:** adding behaviour without branching; switching control by moving rows.
**Exercise:** an AI system that writes `PaddleIntent` for `AIControlled` paddles, and a 1-player/2-player switch that moves rows between tables, with no "is AI" check anywhere else.
**Done when:** the AI tests pass, a game against the AI plays in the window, the M5 note is written, plus the build-unit checks.

### S16 — SPEC-006: Stress experiment

*M6, SPEC.*
**Concept:** designing a measurement before optimising anything.
**Exercise:** write `docs/specs/SPEC-006-*.md`: what is timed, at which ball counts (1k to 100k), in which build, how results are recorded, and which layout variants are compared.
**Done when:** as for every SPEC unit.

### S17 — Scaling up

*M6, build.*
**Concept:** cache behaviour, and timing in a release build.
**Exercise:** spawn N balls and time the pipeline at the counts SPEC-006 chose.
**Done when:** timings are recorded as SPEC-006 decided, plus the build-unit checks.

### S18 — Layouts compared

*M6, build.*
**Concept:** what the layout actually buys.
**Exercise:** compare the layout variants SPEC-006 chose and write the report in `docs/specs/`.
**Done when:** the report is written, the M6 note is written, a short retrospective of the whole journey is added to the session notes, plus the build-unit checks.

## Commit tiers

Commit messages use `[Tn] type(scope): subject`. The tier records how much of the work was AI-assisted:

| Tier | Meaning |
|---|---|
| T1 | Written independently, with no AI input |
| T2 | Written by you, with AI only answering questions or advising |
| T3 | Drafted by AI; you read every line and own it |
| T4 | Fully delegated; accepted without a line-by-line read |

## SPEC checklist

A SPEC is ready when:

- no wording is ambiguous: two readers would build the same thing
- the non-goals are stated
- every goal can be tested
- every open question is resolved or explicitly deferred to a named later milestone
- the input and output tables of every system are named, with their columns
- every system has at least one test case.

## Reading map

Readings come from the free online edition of Richard Fabian's *Data-Oriented Design*: <https://www.dataorienteddesign.com/dodbook/>. Each links the chapter page and names the sections to read.

| Unit | Chapter | Sections |
|---|---|---|
| S00 | [Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/node2.html) | It's all about the data; Data is not the problem domain |
| S00 | [What's wrong?](https://www.dataorienteddesign.com/dodbook/node12.html) | Instance oriented development |
| S01 | [Relational Databases](https://www.dataorienteddesign.com/dodbook/node3.html) | Normalising your data; Primary keys; 1st Normal Form |
| S02 | [Optimisations](https://www.dataorienteddesign.com/dodbook/node9.html) | Tables; Structs of arrays |
| S02 | [Component Based Objects](https://www.dataorienteddesign.com/dodbook/node5.html) | There is no entity |
| S03 | [Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html) | Types of processing; Don't use booleans |
| S04 | [Relational Databases](https://www.dataorienteddesign.com/dodbook/node3.html) | Stream Processing |
| S05 | [Optimisations](https://www.dataorienteddesign.com/dodbook/node9.html) | Transforms |
| S06 | [Optimisations](https://www.dataorienteddesign.com/dodbook/node9.html) | Joins as intersections |
| S06 | [Searching](https://www.dataorienteddesign.com/dodbook/node7.html) | Data-oriented Lookup |
| S07 | [Maintenance and reuse](https://www.dataorienteddesign.com/dodbook/node11.html) | Unit testing |
| S07 | [Helping the compiler](https://www.dataorienteddesign.com/dodbook/node10.html) | Reducing order dependence |
| S08 | [Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html) | Event handling |
| S09 | [Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html) | Why use an if |
| S10 | [Maintenance and reuse](https://www.dataorienteddesign.com/dodbook/node11.html) | Debugging |
| S11 | [Hierarchical Level of Detail](https://www.dataorienteddesign.com/dodbook/node6.html) | Existence |
| S12 | [Relational Databases](https://www.dataorienteddesign.com/dodbook/node3.html) | Operations |
| S13 | [Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html) | Don't use enums quite as much |
| S14 | [Existential Processing](https://www.dataorienteddesign.com/dodbook/node4.html) | Prelude to polymorphism; Dynamic runtime polymorphism |
| S15 | [Component Based Objects](https://www.dataorienteddesign.com/dodbook/node5.html) | Away from the hierarchy |
| S16 | [Optimisations](https://www.dataorienteddesign.com/dodbook/node9.html) | When should we optimise?; A strategy |
| S17 | [Helping the compiler](https://www.dataorienteddesign.com/dodbook/node10.html) | Cache line utilisation; Auto vectorisation |
| S18 | [Optimisations](https://www.dataorienteddesign.com/dodbook/node9.html) | Structs of arrays |
| S18 | [What's wrong?](https://www.dataorienteddesign.com/dodbook/node12.html) | The harm |

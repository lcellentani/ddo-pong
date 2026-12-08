# DOD Journey Course Material Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the reusable course material for the DOD journey (syllabus, intake, session template), point `CLAUDE.md` at it, and tag the start point so any learner can begin a run.

**Architecture:** Three Markdown files in `docs/journey/` make up the course; a learner's run is created later under `docs/journey/run/` and is not part of this plan. The README is written so that a Claude session with no memory of this conversation can run the course from the files alone.

**Tech Stack:** Markdown, git. No code changes.

**Spec:** `docs/journey/design.md`

## Global Constraints

- The course files name no plugins or skills (`kitbash`, `superpowers`, skill names) and depend on nothing beyond Claude Code and the repo.
- The learner is referred to as "the learner" or "you", with they/them pronouns; never he/she.
- `CLAUDE.md` and the handoff are the authority; the course restates their rules where a session needs them and never changes them.
- Session files never contain the solution to their exercise.
- Outlines never assume a decision the learner's SPEC makes (table representation, test framework, swept test against substeps, and so on); they say "as your SPEC decided".
- Readings use the free online edition only. Each links the chapter page and names sections by **title**, from the list below; chapter pages are `https://www.dataorienteddesign.com/dodbook/nodeN.html` with Data-Oriented Design = node2, Relational Databases = node3, Existential Processing = node4, Component Based Objects = node5, Hierarchical Level of Detail = node6, Searching = node7, Sorting = node8, Optimisations = node9, Helping the compiler = node10, Maintenance and reuse = node11, What's wrong? = node12.
- Commit format `[Tn] type(scope): subject`; the tier is confirmed with Ludo at each commit.

## Unit list (pinned; Ludo approves it with this plan)

| Unit | Milestone | Kind | Title | Concept | Exercise | Reading (chapter: sections) |
|---|---|---|---|---|---|---|
| S00 | — | Orientation | What DOD is | Data as the problem; transforms instead of objects; the eight rules in this repo | Sketch Pong as OOP classes, translate to tables, compare | Data-Oriented Design: It's all about the data, Data is not the problem domain; What's wrong?: Instance oriented development |
| S01 | M1 | SPEC | SPEC-001 Tables & ids | Normalisation, keys, SoA against AoS; the M1 decisions (id type, table representation, test framework) | Write SPEC-001 | Relational Databases: Normalising your data, Primary keys, 1st Normal Form |
| S02 | M1 | Build | Ids and tables | Keys, parallel columns, rows as ids | `EntityId` and table storage, with tests | Optimisations: Tables, Structs of arrays; Component Based Objects: There is no entity |
| S03 | M1 | Build | Spawning the world | Tag tables; existence instead of flags; render as a read-only consumer | Spawn paddles, ball and walls; `platform_draw` reads tables; M1 reflection note | Existential Processing: Types of processing, Don't use booleans |
| S04 | M2 | SPEC | SPEC-002 Movement | Pipeline order, intent as data, fixed timestep | Write SPEC-002 | Relational Databases: Stream Processing |
| S05 | M2 | Build | Input to intent | Transforms with explicit inputs and outputs; the platform seam as a table producer | Input → `PaddleIntent` for human-controlled paddles | Optimisations: Transforms |
| S06 | M2 | Build | Intent to motion | Joins on id; streaming contiguous data | Intent → velocity → integrate position | Optimisations: Joins as intersections; Searching: Data-oriented Lookup |
| S07 | M2 | Build | Fixed timestep | Sim/render separation; headless determinism | Accumulator in `main`; determinism test over N ticks; M2 reflection note | Maintenance and reuse: Unit testing; Helping the compiler: Reducing order dependence |
| S08 | M3 | SPEC | SPEC-003 Collision & events | Events as tables, per-tick lifetime, the tunnelling decision | Write SPEC-003 | Existential Processing: Event handling |
| S09 | M3 | Build | Detecting collisions | Producer/consumer ordering | Detection writes `CollisionEvent` rows | Existential Processing: Why use an if |
| S10 | M3 | Build | Resolving bounces | Consuming events; corner cases as tests | Bounce resolution; tunnelling tests; M3 reflection note | Maintenance and reuse: Debugging |
| S11 | M4 | SPEC | SPEC-004 Scoring & respawn | State as membership; moving rows between tables | Write SPEC-004 | Hierarchical Level of Detail: Existence |
| S12 | M4 | Build | Goals and score | Events feeding aggregate tables | `GoalEvent` → `Score`; render reads `Score` | Relational Databases: Operations |
| S13 | M4 | Build | Respawning as membership | Timers as data; leaving and rejoining tables | `Respawning` table and its timer; M4 reflection note | Existential Processing: Don't use enums quite as much |
| S14 | M5 | SPEC | SPEC-005 AI paddle | Polymorphism through tables | Write SPEC-005 | Existential Processing: Prelude to polymorphism, Dynamic runtime polymorphism |
| S15 | M5 | Build | AI writes intent | Adding behaviour without branching; swapping control by moving rows | `AIControlled` system producing `PaddleIntent`; 1P/2P switch by moving rows; M5 reflection note | Component Based Objects: Away from the hierarchy |
| S16 | M6 | SPEC | SPEC-006 Stress experiment | Designing a measurement | Write SPEC-006 | Optimisations: When should we optimise?, A strategy |
| S17 | M6 | Build | Scaling up | Cache behaviour; release-build timing | Spawn N balls (1k → 100k) and time the pipeline | Helping the compiler: Cache line utilisation, Auto vectorisation |
| S18 | M6 | Build | Layouts compared | What the layout buys | Compare layout variants; write the report in `docs/specs/`; M6 note and course retrospective | Optimisations: Structs of arrays; What's wrong?: The harm |

## Review Focus

- **A fresh Claude session resumes a run** with no memory of earlier conversations: the README's "Running a session" must work from `run/index.md`, `run/profile.md`, session notes and the code alone (Task 1, step 2).
- **A learner clones `main` instead of the tag** and finds someone else's `run/`: "How to start" tells them to check out `journey-start` (Task 1, step 2).
- **The learner's SPEC goes another way than the outline expects:** outlines phrase every M1–M6 decision as "as your SPEC decided" (Task 1, step 3 check).
- **Readings switched off:** every unit's concept stands without its reading; the intake's readings answer turns them off and makes concept text self-contained (Task 2, steps 1–2).
- **A session overruns:** the split rule (`SNNa`, `SNNb`) and how to record it in `run/index.md` are stated (Task 1, step 2; Task 3, step 1).

---

### Task 1: Course README (`docs/journey/README.md`)

**Files:**
- Create: `docs/journey/README.md`

**Interfaces:**
- Produces: the unit ids S00–S18 and titles above; the status values `outlined`, `ready`, `in progress`, `done`; the paths `docs/journey/intake.md`, `docs/journey/session-template.md`, `docs/journey/run/profile.md`, `docs/journey/run/index.md`, `docs/journey/run/SNN-<slug>.md`.

- [ ] **Step 1: Write the "About" and "How the course works" sections.** Purpose and the course/run split, from the design's Intent and "The course and a run". Who does what: the learner writes the code; Claude tutors, reviews against the eight rules, writes tests or CMake only when delegated, writes transform code only when asked. Changing the course's scope (adding, removing or merging units) is a change to this README agreed with the course owner, never made inside a run.
- [ ] **Step 2: Write "How to start", "Running a session" and "Resuming".**
  - How to start: clone, `git checkout -b <your-branch> journey-start`; if `docs/journey/run/` already exists, it is someone else's run, so start from the tag. Then ask Claude to "start the journey", which runs the intake (`intake.md`).
  - Running a session: the Before/During/After steps from the design, written as instructions to Claude. Include the split rule: a unit that won't fit the profile's session length becomes `SNNa`, `SNNb` in `run/index.md`.
  - Resuming: Claude reads `run/profile.md`, `run/index.md`, the last session file's notes and `git log`, then says where the learner left off before doing anything else.
- [ ] **Step 3: Write "Units".** One subsection per unit from the pinned table, with four lines each: Concept, Exercise, Done when, Reading. "Done when" for SPEC units: the SPEC passes the checklist and the learner approves it. For build units: tests green under `debug` and `asan`, clang-tidy clean, clang-format applied, committed; the last build unit of a milestone adds the handoff section 10 note on what DOD bought or cost.
- [ ] **Step 4: Write "Commit tiers" and "SPEC checklist".**
  - Tiers, one line each: T1 written independently; T2 written with AI answering questions only; T3 AI-drafted, author read and owns every line; T4 fully delegated, accepted without a line-by-line read.
  - SPEC checklist: no ambiguous wording; non-goals stated; every goal testable; open questions resolved or explicitly deferred; input and output tables named; every system has a test case.
- [ ] **Step 5: Write "Reading map".** A table of units against chapter and section titles, copied from the pinned table, each chapter linked to its online page (see Global Constraints), with a line at the top introducing the free online edition.
- [ ] **Step 6: Check.**
  Run: `grep -niE "kitbash|superpowers|plugin|skill" docs/journey/README.md` → Expected: no output.
  Run: `grep -nwiE "he|him|his|she|her" docs/journey/README.md` → Expected: no output.
  Run: `grep -c "^### S" docs/journey/README.md` → Expected: `19`.
  Read through: no outline names a specific table representation, test framework or collision method as given.
- [ ] **Step 7: Commit** (tier confirmed with Ludo): `docs(journey): add course syllabus and session protocol`.

### Task 2: Intake (`docs/journey/intake.md`)

**Files:**
- Create: `docs/journey/intake.md`

**Interfaces:**
- Consumes: the paths from Task 1.
- Produces: the `run/profile.md` and `run/index.md` formats; the five dial names Concept depth, C++ support, Exercise scaffolding, Orientation, Reading.

- [ ] **Step 1: Write the questions.** The seven questions from the design (DOD familiarity, C++ experience, background, why and what would waste their time, session length, readings, tests and CMake), each with its answer options and the dial(s) it moves. Instruction to Claude: ask conversationally, one or two at a time; open questions stay open.
- [ ] **Step 2: Write the calibration mapping.** A table from answers to dial settings, using the ranges in the design. Fixed rule: an ECS background condenses S00 and never skips it. Readings "no" sets Reading to none, with self-contained concept text.
- [ ] **Step 3: Write the `run/profile.md` template.** Sections: Answers, Calibration (the five dials with their settings), Revisions (date, what changed, why). And the `run/index.md` template: one row per unit S00–S18 with milestone, kind, title, status `outlined`, file link empty.
- [ ] **Step 4: Check.** The same two `grep` checks as Task 1 step 6 against `intake.md`, with no output expected. Every dial in the design's calibration table appears in the mapping.
- [ ] **Step 5: Commit** (tier confirmed with Ludo): `docs(journey): add learner intake and profile template`.

### Task 3: Session template (`docs/journey/session-template.md`)

**Files:**
- Create: `docs/journey/session-template.md`

**Interfaces:**
- Consumes: dial names from Task 2; status values from Task 1.

- [ ] **Step 1: Write the template.** The eight sections from the design (Header, Concept, Before you code, Exercise, Done when, Stretch, Debrief, Session notes), each with a line of guidance for the writer saying which dial shapes it. Header carries the unit id, including any split suffix. Exercise states whether tests and CMake are the learner's or delegated, per the profile.
- [ ] **Step 2: Write the writer's rules** at the top: no solution code; sketches show shapes, signatures and the OOP contrast only; build on the learner's SPEC decisions and session notes; keep to the profile's session length or split.
- [ ] **Step 3: Check.** The same two `grep` checks against `session-template.md`, with no output expected.
- [ ] **Step 4: Commit** (tier confirmed with Ludo): `docs(journey): add session template`.

### Task 4: Point `CLAUDE.md` at the course and tag the start

**Files:**
- Modify: `CLAUDE.md` (add a short "Learning journey" section after "Daily commands")

- [ ] **Step 1: Add the section.** Two lines: the journey lives in `docs/journey/`; when asked to start, continue or resume it, follow `docs/journey/README.md`.
- [ ] **Step 2: Commit** (tier confirmed with Ludo): `docs(claude): point agents at the learning journey`.
- [ ] **Step 3: Tag.** Run: `git tag -a journey-start -m "DOD journey: course material, no run"`. Then `git tag` → Expected: `journey-start`.
- [ ] **Step 4: Ask Ludo before pushing** the commits and the tag to `origin`; pushing publishes them.

# DOD Journey: Design

**Status:** Approved by Ludo, 2026-12-08
**Date:** 2026-12-08
**Source:** `docs/ddo-pong-handoff.md` (sections 2, 9b, 10), `CLAUDE.md`

## Intent

The journey is a way to explore and learn Data-Oriented Design by building Pong, following the plan in the handoff. It is a guided sequence of short, hands-on sessions. Each one explores a DOD concept, then applies it in a coding exercise that the learner writes. When every session is complete, the result is the full game described in handoff section 9b (M1 to M6).

The goal is to build confidence in the discipline. The game is the vehicle that gets built along the way.

Anyone can take the journey. It opens with a short intake where the learner describes what they already know about DOD and C++, and every session is then written to match that profile.

## Goals

- Teach the DOD concepts behind the eight design rules by having the learner apply them, one idea at a time, to real code in this repo.
- Fit each session to the learner's profile: how deep the concepts go, how much C++ is explained, and how much the exercises are scaffolded.
- Cover milestones M1 to M6 completely. Doing every session produces the playable game and the M6 stress report.
- Each milestone meets the definition of done in handoff section 10.
- Each session fits the session length the learner chose (default 45 to 60 minutes).
- Link each session to the relevant sections of Richard Fabian's *Data-Oriented Design*, as optional reading for consolidation. The course uses the free online edition (https://www.dataorienteddesign.com/dodbook/), so every learner can follow the readings.

## Non-goals

- A C++ course. Sessions explain the C++ an exercise needs, at the depth the profile calls for, but the subject is DOD. The entry level is working C++: classes, templates, `std::vector`, and building with CMake.
- Making the book a prerequisite. Every session stands on its own without it.
- Revisiting M0. The toolchain is set up before the journey starts; the orientation session tours it but builds nothing new.
- Other platforms. The M0 toolchain targets Windows with clang. Porting the presets to macOS or Linux is outside the journey.
- Performance results before M6. Pong is too small to show performance wins until the stress experiment.

## Anti-goals (failure even if it technically works)

- **Session files that solve the exercise.** A session may sketch shapes, signatures and contrasting OOP code, but never the transform the learner is meant to write.
- **Exercises written against decisions the learner hasn't made.** For example, an M2 exercise that assumes a `Table<...>` helper when the learner's M1 SPEC chose plain structs of vectors.
- **A profile that changes the rules.** The profile changes how things are explained and scaffolded. It never relaxes the eight design rules, the milestones or the definition of done.
- **OOP smuggled back in** to make an exercise easier. The eight rules apply to course code exactly as they apply to the game.
- **Sessions that outgrow the chosen length.** A session that does is split.
- **Drift from the handoff.** No milestone is skipped, reordered or redefined.

## Constraints

- `CLAUDE.md` and the handoff are the authority for this repo. They win over any general-purpose conventions, plugins or skills the learner's tools bring. This covers the eight design rules, SPEC-before-implementation, the toolchain, and the definition of done.
- A milestone's SPEC goes in `docs/specs/SPEC-NNN-*.md`, as SPEC-000 did.
- Commits keep the repo's `[Tn] type(scope): subject` format. The tier records how much of the work was AI-assisted, so commits of code the learner wrote get a lower tier than M0's `[T4]`. The README defines the four tiers in a line each, so the course needs no plugin to follow them.
- The course depends on no plugins beyond Claude Code itself. Anything a session needs is written in the course files.

## Approaches considered

| Approach | Trade-off | Verdict |
|---|---|---|
| A. Write every session in full now | Gives the whole course at once, but bakes in guesses about decisions the learner's SPECs will make, so later sessions would need rewriting | Rejected |
| **B. Syllabus now, each session written just before it's taken** | Keeps the overview and the scope fixed, while every exercise is built on what the learner actually decided and fitted to their profile | **Chosen** |
| C. No syllabus, plan one session at a time | Adapts best, but loses the arc and any guarantee that the sessions add up to the full game | Rejected |

## Design

### The course and a run

The journey has two parts:

- **The course** is the same for everyone: how it works, the intake, the session template, the syllabus outlines and the reading map.
- **A run** is one learner taking the course: their profile, their session index, their session files and notes, and the code and SPECs they write.

A run produces the game in `src/` and the SPECs in `docs/specs/`, so a repo holds exactly one run. A new learner starts from the git tag `journey-start`, which marks the commit with M0 and the course material but no run, and takes the course in their own clone or branch.

### Files

```
docs/journey/
├─ design.md               # this document: why the course is shaped the way it is
├─ README.md               # the course: how it works, how to start, syllabus outlines, reading map
├─ intake.md               # the intake questions and how each answer shapes the sessions
├─ session-template.md     # the section structure every session file follows
└─ run/                    # one learner's run; absent at journey-start
   ├─ profile.md           # intake answers and the calibration derived from them
   ├─ index.md             # session index with status
   ├─ S00-orientation.md   # one file per session, written just before it is taken
   └─ ...
```

Session files are named `SNN-<slug>.md`, numbered in the order they are taken. A unit split for length becomes `SNNa`, `SNNb`.

### The intake

The intake opens the run, before S00. Claude asks the questions in `intake.md` as a short conversation, then writes `run/profile.md` and shows it to the learner to correct. The questions cover:

1. **DOD familiarity:** none; read about it; used an ECS (for example EnTT, flecs, Unity DOTS, Bevy); applied it in production.
2. **C++ experience:** years, and comfort with the C++20 the code uses, such as `std::span`, concepts and designated initialisers.
3. **Background:** the kind of software they usually build (games and engines, tools, web, embedded, data). It picks the analogies: an OOP class hierarchy for an engine programmer, a database schema for a web developer.
4. **Why they're taking it,** and what would make it a waste of time for them.
5. **Session length.**
6. **Readings:** whether they want a suggested reading from the online edition at the end of each session.
7. **Tests and CMake boilerplate:** whether they write them, delegate them, or decide per exercise.

`profile.md` ends with a **calibration** section that turns the answers into instructions for writing sessions:

| Dial | Range |
|---|---|
| Concept depth | From first principles with worked contrasts, to a brief recap that goes straight to the trade-offs |
| C++ support | From explaining each feature an exercise needs, to none |
| Exercise scaffolding | From step-by-step with signatures given, to a goal plus constraints only |
| Orientation | Full S00, or condensed for learners who know an ECS. It is never skipped, because an ECS is not the same thing as DOD |
| Reading | A linked reading per session, or none, with fuller self-contained concept text |

The learner can revise the profile at any point, for example after finding M1 easier than expected. A revision applies from the next session written and is recorded in the profile with the date.

### Syllabus (`docs/journey/README.md`)

It contains:

1. **How the course works:** the session format, who does what, and how a session starts and ends (taken from this design).
2. **How to start:** check out `journey-start`, then ask Claude to begin the intake.
3. **Session outlines:** a few lines per unit covering the concept, the exercise, what "done" means, and the suggested reading. The outlines are generic and are not tied to any one learner.
4. **Reading map:** units against book chapters and sections.

The run's `index.md` lists the learner's actual sessions with status (`outlined`, `ready`, `in progress`, `done`) and links. It follows the syllabus units, plus any splits. Changing scope (adding, removing or merging units) is a change to the course, made in the README and agreed with the course owner, never made silently inside a run.

### Session kinds

- **Orientation (S00, one session):** what DOD is and why, the eight rules seen in the existing repo, and an exercise of sketching Pong as OOP classes, translating it into tables, and comparing the two. No game code.
- **SPEC sessions (one per milestone, opening it):** the concept half covers the design questions the milestone raises. In the exercise, the learner writes `docs/specs/SPEC-NNN-*.md`: input tables, output tables, invariants, test cases, and the milestone's open decisions (for example, M1's table representation and test framework, or M3's swept test against substeps). Claude reviews it against the eight rules and a SPEC checklist kept in the README: ambiguous wording, missing non-goals, goals that can't be tested, and open questions left unresolved. The SPEC is done when the learner approves it.
- **Build sessions (two to four per milestone):** one concept, one exercise, one commit. The last build session of a milestone also writes the section 10 note on what DOD bought or cost, as its reflection.

### Session file template (`docs/journey/session-template.md`)

1. **Header:** milestone, kind, prerequisites (earlier sessions), time estimate.
2. **Concept:** the DOD idea, contrasted with the habit it replaces, at the profile's depth. It uses small illustrative snippets, never the solution.
3. **Before you code:** two or three prediction questions to answer first. For example: "Which tables does this transform read, and which does it write?"
4. **Exercise:** the goal, the rules that apply, the files likely to be touched, and the test cases that prove it, scaffolded to the profile. Following the profile, the learner writes the tests and CMake boilerplate or delegates them.
5. **Done when:** tests green, plus the parts of the section 10 checks that apply to this session.
6. **Stretch (optional):** a variation that deepens the concept.
7. **Debrief:** reflection questions, and reading from the book to consolidate.
8. **Session notes:** filled in at the end with what the learner decided, what was surprising, and what changes later sessions. Claude drafts the notes from the session and the learner corrects them.

### How a session runs

1. **Before:** Claude writes the session file from its syllabus outline, the profile, earlier session notes and the current code, and marks it `ready` in the run's index.
2. **During:** the learner works through the concept and exercise. Claude acts as a tutor: it explains, answers questions and reviews the learner's code against the eight rules. It writes tests or CMake boilerplate only when the learner delegates them, and writes transform code only when explicitly asked.
3. **After:** session notes are written and the index status is set to `done`. The learner commits the code. Claude commits the run's docs.

### Arc (provisional; finalised in the syllabus)

| Milestone | Units | Concepts introduced |
|---|---|---|
| — | S00 Orientation | Data as the problem; transforms instead of objects; the eight rules |
| M1 Tables & ids | SPEC + ~2 build | Normalisation and keys, SoA against AoS, parallel columns, tag tables, existence instead of flags |
| M2 Movement | SPEC + ~3 build | Transforms with explicit inputs and outputs, joins on id, streaming contiguous data, fixed timestep and sim/render separation, headless determinism |
| M3 Collision & events | SPEC + ~2 build | Events as tables, producer/consumer ordering, per-tick lifetime, the tunnelling decision |
| M4 Scoring & respawn | SPEC + ~2 build | State as table membership, moving rows between tables, timers as data |
| M5 AI paddle | SPEC + ~1–2 build | Polymorphism through tables, adding behaviour without branching, swapping control by moving rows |
| M6 Stress | SPEC + ~2 build | Measuring, cache behaviour, layout variants compared, the report |

That totals about 18 to 21 units, before any splits for session length.

## Left to the builder

- The exact unit list, splits and titles, within the arc above, for the course owner to approve in the syllabus.
- The wording of `intake.md` and how each answer maps onto the calibration dials.
- The concept text and exercises of each session, written just before it is taken.
- The reading map. It links each unit to chapter pages of the online edition and names sections by title. The online edition omits some chapters of the print one, so readings use only what it contains.
- Calls made without the course owner, flagged for checking:
  - A repo holds one run. Other learners start from the `journey-start` tag in their own clone or branch.
  - Ludo's run, the first, continues on `main` with small commits, as in M0.
  - No separate implementation plan per milestone: for this course, the session files are the plan.
  - Session notes are drafted by Claude and corrected by the learner, rather than written from scratch.

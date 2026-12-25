# Context index

Last updated: 2026-12-26. Start here, after `AGENTS.md`.

## Purpose

A free, open-source, 48-lesson Java course (12 weeks, 240 hours) built around one
evolving Inventory and Sales Management System, aimed at beginners and TESDA trainees.

## Where to find

| Standard file | In this repository |
| --- | --- |
| Agent rules | `AGENTS.md` (`CLAUDE.md` and `.junie/guidelines.md` point to it) |
| Specification and lesson contract | `docs/SPEC.md` |
| Architecture | `docs/ARCHITECTURE.md` |
| Curriculum and outcomes | `docs/CURRICULUM.md`, `docs/TESDA-MAPPING.md` |
| Decisions and pending owner approvals | `docs/DECISIONS.md`; course history in `CHANGELOG.md` (newest first) |
| Test evidence | `docs/TEST-EVIDENCE.md` |
| Engineering status | `ROADMAP.md` (status table; course complete) |
| Handover / next steps | `ROADMAP.md`, "Housekeeping to do" and "Sensible future work" |
| Contribution rules | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` |
| Learner setup | `docs/SETUP.md` |
| Environments | None hosted. Learners run the app on their own PC at `http://localhost:8080` with an embedded H2 file database (`spring.datasource.url=jdbc:h2:file:...` in the lesson `application.properties`); no database server, identity provider or shared service is used. There is no `docs/ENVIRONMENTS.md`, and no workstation or local-stack decision applies to this repository (checked 2026-12-25). |
| Instructor runbook | `docs/INSTRUCTOR-GUIDE.md` |
| Website integration contract | `docs/WEBSITE-INTEGRATION.md`, `lessons/index.json` |
| Agent memory | Not kept in this public repository. |

## Current state (2026-12-26)

The 48-lesson course is complete (milestones M1 to M7, tag `v1.0.0` on 854fb7e). CI
(`verify`) is green on `main`. Since 2026-11-12 only docs and the `.gitleaks.toml` changed.
Last meaningful course change: 854fb7e (lessons 41-48, M7). Open: build the Docker image
(lesson 45), run the course with a real group, TESDA review (`ROADMAP.md` housekeeping 2-4).
Nothing is blocked; owner approvals are listed in `docs/DECISIONS.md`.

## Development history

- 38f6ec4: specification, curriculum, repository foundation, lessons 01-03 (`milestone-1`).
- 26670f0: lessons 04-08, M2. 0310fc7: lessons 09-16, M3. c6aca82: lessons 17-24, M4.
- 47708b3: lessons 25-32, M5. 33cec89: lessons 33-40, M6.
- 854fb7e (2026-11-12): lessons 41-48, M7, website index tooling (`milestone-7`, `v1.0.0`).
- 232bd9e, bb7593c, 8ea0294 (2026-12-25): agent rules and context docs.
- 57b1027 (2026-12-25): `.gitleaks.toml` allowlists for reviewed false positives.
- 2db6916 (2026-12-25): engineering status refresh.

## Cross-project dependencies

- None at build or run time: the course uses no shared database, identity provider or service.
- A separate website reads `lessons/index.json` and lesson READMEs (its `scripts/sync-course.mjs`)
  under the contract in `docs/WEBSITE-INTEGRATION.md`. Keep slugs and the index schema stable.
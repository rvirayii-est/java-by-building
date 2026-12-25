# Context index

Last updated: 2026-12-25. Start here, after `AGENTS.md`.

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
| Decisions and history | `CHANGELOG.md` (newest first), git history |
| Engineering status | `ROADMAP.md` (status table; course complete) |
| Handover / next steps | `ROADMAP.md`, "Housekeeping to do" and "Sensible future work" |
| Contribution rules | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` |
| Learner setup | `docs/SETUP.md` |
| Environments | None hosted. Learners run the app on their own PC at `http://localhost:8080` with an embedded H2 file database (`spring.datasource.url=jdbc:h2:file:...` in the lesson `application.properties`); no database server, identity provider or shared service is used. There is no `docs/ENVIRONMENTS.md`, and no workstation or local-stack decision applies to this repository (checked 2026-12-25). |
| Instructor runbook | `docs/INSTRUCTOR-GUIDE.md` |
| Website integration contract | `docs/WEBSITE-INTEGRATION.md`, `lessons/index.json` |
| Agent memory | Not kept in this public repository. |

## Status notes (checked against `origin/main` 854fb7e, 2026-12-25)

- Tags `milestone-1` to `milestone-7` and `v1.0.0` exist on `origin`, so ROADMAP
  housekeeping item 1 appears done; ROADMAP still lists it as to do. No GitHub release
  object was found for `v1.0.0`.
- CHANGELOG and lesson 45 state that the Docker image was never built; that remains
  open (ROADMAP housekeeping item 2).

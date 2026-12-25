# Architecture

Last updated: 2026-12-25. Verified against `pom.xml`, `.github/workflows/ci.yml` and the
repository layout at `origin/main` 854fb7e. `docs/SPEC.md` section 6 has the full layout.

## Stack

- Java 21 (`maven.compiler.release` 21), Maven via the wrapper (`mvnw`, `mvnw.cmd`).
- Root `pom.xml` is a multi-module aggregator: each lesson's `solution/` is a module; the
  `student` profile adds the `starter/` and `exercises/` modules (test-compile only in CI).
- From lesson 25: H2 database over JDBC, then migrations. From lesson 33: Spring Boot,
  Spring Data JPA, validation, MockMvc; lessons 41 to 47 add Spring Security (HTTP Basic,
  BCrypt, roles), springdoc OpenAPI, Docker files, a `prod` profile and Actuator.

## Modules

| Path | Role |
| --- | --- |
| `lessons/NN-slug/` | One lesson: `README.md`, `examples/`, `starter/`, `exercises/`, `solution/` |
| `lessons/index.json` | Generated lesson index for the website |
| `scripts/LessonTool.java` | Single-file tool: `check`, `index`, `index --check` |
| `scripts/run-examples.sh`, `.ps1` | Run every lesson's examples |
| `templates/LESSON_TEMPLATE.md` | Template for new lessons |
| `docs/` | Spec, curriculum, setup, instructor guide, TESDA mapping, website contract |

## Data flow

Learners clone the repository and work lesson by lesson; tests in `starter/` and
`exercises/` fail until the TODOs are done. A separate website (currently deV633, via its `scripts/sync-course.mjs`) consumes
`lessons/index.json` and lesson content per `docs/WEBSITE-INTEGRATION.md`.

## CI

`.github/workflows/ci.yml` runs: LessonTool `check` and `index --check`,
`./mvnw -B verify`, `./mvnw -B -Pstudent test-compile`, and `scripts/run-examples.sh`.

## Integrations

None at runtime. There is no hosted deployment; lesson 46 documents options only.

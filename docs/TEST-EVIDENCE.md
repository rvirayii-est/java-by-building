# Test evidence

Recorded evidence, **not re-run on 2026-12-26** (that day's change was docs only; no build or test was run).
The commands are the CI steps in `.github/workflows/ci.yml` (job `verify`), listed in `AGENTS.md`.

| Date | Commit | Command | Result |
|---|---|---|---|
| 2026-12-25 | 2db6916 | GitHub Actions `CI` / `verify` on push to `main` (all steps below) | success |
| 2026-12-25 | 57b1027 | same | cancelled (superseded by 2db6916 through `concurrency`) |
| 2026-12-25 | 8ea0294, bb7593c, 232bd9e | same | success |
| 2026-11-12 | 854fb7e (`milestone-7`, `v1.0.0`) | same | success |
| 2026-11-11 | 33cec89, 47708b3 | same | success |

CI steps: `java scripts/LessonTool.java check`, `java scripts/LessonTool.java index --check`,
`./mvnw -B verify`, `./mvnw -B -Pstudent test-compile`, `bash scripts/run-examples.sh`.

## Not run, and why
- **Docker image** (lesson 45 `Dockerfile`, `compose.yaml`): never built; the files are only checked as text.
  Docker was not available where the lesson was written (see `CHANGELOG.md`, `ROADMAP.md` housekeeping item 2).
- **Deployment** (lesson 46): nothing deployed to a real provider.
- **A real learner cohort**: the course has not been run with a group (ROADMAP housekeeping item 3).

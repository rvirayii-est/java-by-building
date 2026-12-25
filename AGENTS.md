# Java by Building - agent instructions

Java by Building is a free, open-source, project-based Java course: 48 lessons over 12
weeks in which learners build one Inventory and Sales Management System, from a console
program to a secured, documented, containerised Spring Boot REST API (milestone M7).
Java 21, Maven multi-module build via the wrapper. See `README.md` and `docs/CONTEXT.md`.

This repository is **public**. Commit only generic, publishable content.

## Project rules (from `CONTRIBUTING.md` and `docs/SPEC.md`)

- Spec first: a milestone change starts with `docs/SPEC.md`.
- A lesson follows `templates/LESSON_TEMPLATE.md` and the lesson contract in `docs/SPEC.md`.
- Outputs shown in a README must come from a real run (SQL blocks are checked by
  `ReadmeSqlTest`; `curl` answers and test counts come from real runs). Say plainly what
  could not be run.
- After changing lesson front matter, regenerate `lessons/index.json`
  (`java scripts/LessonTool.java index`); CI fails if it is stale.
- Before finishing, run what CI runs: `java scripts/LessonTool.java check`,
  `java scripts/LessonTool.java index --check`, `./mvnw -B verify`,
  `./mvnw -B -Pstudent test-compile`, `bash scripts/run-examples.sh`
  (`scripts/run-examples.ps1` on Windows).

**File map (this repository):** `docs/ENGINEERING-STATUS.md` and `docs/HANDOVER.md` → `ROADMAP.md` (status table, "Housekeeping to do", "Sensible future work"); `docs/DECISIONS.md` holds repository decisions and pending owner approvals (course-content history is in `CHANGELOG.md`); verification results are in `docs/TEST-EVIDENCE.md`; no `docs/BUSINESS-RULES.md` (binding rules are this file, `docs/SPEC.md` and `CONTRIBUTING.md`); `docs/agent-memory/` is not kept in this public repository. Full index: `docs/CONTEXT.md`.

<!-- agent-governance:begin v1 2026-12-25 -->
## Agent rules (every AI agent: Claude, Codex, Junie, others)

Owner-approved portfolio standard, 2026-12-25. It applies to every session. Repository documents are the source of truth; chat history and per-machine memory are not.

1. **Read first.** Read this file, then `docs/CONTEXT.md` (the index), `docs/ENGINEERING-STATUS.md` and `docs/HANDOVER.md`. After that, read only the specs the task needs.
2. **Check state.** Run `git status`, `git branch --show-current`, `git worktree list` and `git fetch` before you change anything. Uncommitted changes you did not make belong to someone else, so never stash, reset, revert or commit them.
3. **Isolate concurrent work.** If the checkout is dirty, on another task's branch, or in use by another agent, work in your own worktree: `git worktree add ../worktrees/<task> -b <branch> origin/<default>`. Use one task per branch.
4. **Respect decisions.** `docs/DECISIONS.md` and `docs/BUSINESS-RULES.md` bind you. To change one, add a new dated entry with the owner's approval. Never diverge silently.
5. **Show evidence.** Run the tests that cover your change and report the command and its result. Do not claim "done" without evidence. Say what you did not verify.
6. **Leave context behind.** Before you finish:
   - Update `docs/ENGINEERING-STATUS.md`: what changed, branch and commit, tests, next step, blockers.
   - Update `docs/HANDOVER.md`.
   - Record new decisions in `docs/DECISIONS.md`.
   - Put durable facts in `docs/agent-memory/` and list them in its `MEMORY.md`. Never put them in `~/.claude` or `~/.codex`.
7. **Never act without the owner's explicit authorization in this session:** deploy; restart services, servers or apps; change production data or configuration; rotate credentials; force-push or rewrite history; delete branches or worktrees; merge to the default branch.
8. **Confidentiality.** Never commit secrets, tokens, passwords, credentialed connection strings, customer or employee records, personal data, or transcripts. Private repositories follow the same rule. Credentials live in gitignored `.env` files or the owner's vault; documents name the variable, never the value.
<!-- agent-governance:end -->

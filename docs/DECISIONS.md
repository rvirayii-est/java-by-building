# Decisions

Course-content decisions are in `CHANGELOG.md` and `docs/SPEC.md`; this file holds the dated
repository decisions and the approvals only the owner can give.

## Decisions
- **2026-11** Course built milestone by milestone, spec first (38f6ec4 to 854fb7e); tags
  `milestone-1` to `milestone-7` and `v1.0.0` (on 854fb7e) exist on `origin`.
- **2026-12-25** Agent rules and context index added to the repository (232bd9e, bb7593c, 8ea0294).
- **2026-12-25** `.gitleaks.toml`: default rules plus narrow allowlists for reviewed false positives,
  i.e. course demo logins for the app running on the learner's own PC and test fixtures (57b1027).
  Real secrets are removed, never allowlisted. No history rewrite is needed for this repository.

## Pending owner approvals
1. **Default-branch ruleset, phase 1**: block force-push and deletion of `main`, with no review or
   check requirement, so direct fast-forward pushes keep working. [historical: E9, F5]
2. **Default-branch ruleset, phase 2**: require a pull request with one approval and the `verify`
   check (green on `main` since 2026-12-25). Needs a second reviewer identity in practice. [F5]
3. **Actions policy**: restrict allowed Actions to GitHub-owned and verified ones. `ci.yml` uses only
   `actions/checkout`, `actions/setup-java` and `actions/upload-artifact`, so it would keep running.
4. **GitHub release object** for tag `v1.0.0` (the tag exists; no release was found on 2026-12-26).

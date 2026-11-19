---
name: dunnlab-codereview
description: >
  Code review checklist and process for Dunn Lab projects. Use when
  reviewing pull requests, auditing code quality, or giving feedback
  on scripts and analyses.
---

# Dunn Lab Code Review

When reviewing code in Dunn Lab projects, follow this process and use the relevant
parts of the checklist. Scale review to the change and its consequences. Apply
`dunnlab-coding-defaults` for coding conventions, `dunnlab-workflow-design` for workflow
structure and execution evidence, and the relevant domain skill for scientific
assumptions. Those skills own the standards; this checklist prompts assessment.
Review does not itself authorize a rewrite, branch switch, or expensive analysis.
Engineering review contributes evidence; `dunnlab-research-lifecycle` assesses scientific
readiness when that assessment is requested.

## Review process

1. **Understand the goal** — Read the PR description, linked issue, or commit messages to understand what the change is trying to accomplish before reading the code.
2. **Check the big picture first** — Does the approach make sense? Is it the right place for this change? Are there simpler alternatives?
3. **Walk through the diff** — Review the code in logical order (not file order). Start with the entry point and follow the data flow.
4. **Verify behavior** — Use the available checkout and relevant tests or small examples. Reuse valid execution evidence and state unverified coverage; run expensive analyses only within the authorized scope.
5. **Leave constructive feedback** — Be specific, suggest alternatives, and distinguish between blocking issues and nits.

## Checklist

### Correctness

- [ ] Does the code do what it claims to do?
- [ ] Are edge cases handled (empty inputs, missing data, unexpected types)?
- [ ] Are numerical computations correct (off-by-one errors, floating-point issues, units)?
- [ ] For data analysis: are filtering, grouping, and aggregation steps correct?

### Error handling

- [ ] Are errors handled gracefully, not silently swallowed?
- [ ] Python: are exceptions specific (not bare `except:`)?
- [ ] Rust: are errors propagated with `?` instead of `.unwrap()`?
- [ ] Are error messages informative enough to diagnose the problem?

### Testing

- [ ] Do checks cover consequential changed behavior and relevant failure cases?
- [ ] Is testing proportionate to the retained code and scientific consequences?
- [ ] Are tests deterministic (no flaky tests depending on timing or randomness)?
- [ ] Did the relevant tests and required project checks pass? Identify checks run,
  valid evidence reused, and checks unavailable or outside the review's scope.

### Style and conventions

- [ ] Does the code follow lab conventions (see `dunnlab-coding-defaults` skill)?
- [ ] Is formatting consistent (ran through `ruff format`/`air format`/`cargo fmt`)?
- [ ] Are linters clean (`ruff check`/`lintr`/`clippy`)?
- [ ] Is Python configuration in `pyproject.toml`, and is a lockfile committed and current with the dependency specification?
- [ ] Are variable and function names descriptive and consistent with the codebase?

### Documentation

- [ ] Are new functions documented with docstrings/doc comments?
- [ ] Are the relevant user-facing guides current, focused, and understandable to biologists, with development details kept separately?
- [ ] For a manuscript companion, does the README map the paper's Results sections, in order, to the corresponding analyses and files, following workflow-design's [reader documentation guidance](../dunnlab-workflow-design/references/documentation.md)?
- [ ] For projects on a release cycle (`dunnlab-release-cycle`): does the PR target the right branch (`dev`, or `main` for a release or hotfix), cite its issue when it implements one, add its changelog entry (under `[Unreleased]`, or in the dated section for a release or hotfix), and update its step in `dev_docs/PLAN.md` when it completes one?
- [ ] Do comments explain *why*, not *what*?

### Data and reproducibility

- [ ] Is raw data left unmodified?
- [ ] Are random seeds set where reproducibility matters?
- [ ] Are dependencies and runtime requirements reconstructable through the
  project's mechanism, following `dunnlab-coding-defaults`?
- [ ] Can someone else reproduce the results from a clean environment?

### Performance and resources

- [ ] Are there unnecessary copies of large data structures?
- [ ] Will this scale to the expected data size?
- [ ] Can loops be replaced with vectorized operations (NumPy, pandas, R vectorization)?
- [ ] Are there nested loops that could be simplified or flattened?
- [ ] Are file handles and database connections properly closed?

### Security and data integrity

- [ ] Are file paths constructed safely (no injection risks)?
- [ ] Are sensitive data (keys, patient IDs) excluded from version control?
- [ ] Are outputs written to the correct locations (not overwriting raw data)?

## Giving feedback

- **Be specific**: "This filter drops rows where `gene_id` is NA — was that intentional?" is better than "Check the filtering logic."
- **Suggest, don't demand**: "Consider using `pd.merge` here for clarity" rather than "Change this to `pd.merge`."
- **Distinguish severity**: Prefix with `blocking:`, `suggestion:`, or `nit:` so the author knows what must be fixed vs. what's optional.
- **Acknowledge good work**: Call out clean abstractions, thorough tests, or clever solutions.

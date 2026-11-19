---
name: dunnlab-coding-defaults
description: >
  Dunn Lab language, coding, dependency, testing, documentation, commit, and
  agent-instruction conventions. Use when writing or reviewing code, committing,
  or writing user-facing documentation or AGENTS.md. Workflow architecture belongs to
  dunnlab-workflow-design; repository scaffolding belongs to dunnlab-new-project.
---

# Dunn Lab Defaults

Apply these coding preferences within the requested task and established project conventions. Use `dunnlab-workflow-design` for computational workflow architecture and execution, `dunnlab-new-project` for repository scaffolding, `dunnlab-research-lifecycle` for scientific analysis phases, and `dunnlab-release-cycle` for branches, plans, and releases. These skills own their respective requirements; this skill does not define a second workflow or lifecycle.

## Preferred languages and tools

Languages for data analysis and scripting:
- **Python** for data analysis and scripting. New projects require Python 3.12 or later and default to 3.13. For an existing project on an older version, propose the upgrade rather than making it as a side effect.
- Fall back to **R** when analyses require specific R libraries such as Seurat (use tidyverse conventions)
- Prefer **conda** or **mamba** when choosing Python environment management; preserve an established project mechanism.
- Use **Jupyter notebooks** for exploratory work. A retained notebook is acceptable when it runs from a clean kernel with explicit inputs and settings. Extract scripts or shared functions when reuse or execution needs warrant it; do not rewrite solely because work began in a notebook.
- Strip notebook outputs before committing with [`nbstripout`](https://github.com/kynan/nbstripout), run by the project's pre-commit configuration (see [Git hooks](#git-hooks)). Save results that need to be kept as files written by the notebook or workflow, not as notebook outputs.

Languages for performant critical code:
- Use **Rust** for performance-critical code.

### Python best practices
- Follow PEP 8 style guidelines, using [`ruff`](https://docs.astral.sh/ruff/) for both formatting (`ruff format`) and linting (`ruff check`). Ruff replaces the older `black` + `flake8` + `isort` combination.
- Keep Python configuration in one `pyproject.toml`: project metadata, ruff, pytest, and pyright settings. Do not add `setup.py`, `setup.cfg`, or tool-specific config files such as `pytest.ini`.
- Use type hints for maintained functions and interfaces; use [`pyright`](https://microsoft.github.io/pyright/) when static type checking helps protect them. Use one type checker, so the editor's language server and CI agree; do not add `mypy`. Ruff does not type check.
- Prefer `pydantic` when structured data or settings need schema validation. Do not add it or a type-checking setup solely for a small exploratory script or notebook.
- Prefer the following libraries for common tasks:
  - Data manipulation: `pandas`
  - Scientific computing: `numpy`, `scipy`
  - Machine learning: `scikit-learn`, `xgboost`
  - Deep learning: `pytorch`
  - Visualization: `matplotlib`, `seaborn`, `plotly`
- Use `dunnlab-bioinformatics` for biological tool and library preferences.

### Retired tools and practices

Do not introduce these. When touching a project that still uses them, propose the replacement rather than converting it unasked.

- `black`, `flake8`, `isort`, `pylint`: replaced by `ruff`. Remove their leftover configuration (`.flake8`, `[tool.black]`, `[tool.isort]`, `.pylintrc`, pre-commit entries) when migrating.
- `mypy`: replaced by `pyright`.
- `cython` and `numba`: write the performance-critical part in Rust, exposed to Python with PyO3/maturin when needed.
- Python older than 3.12 for new projects.
- `setup.py` and hand-maintained `requirements.txt`: use `pyproject.toml` and the environment's lockfile. A `requirements.txt` generated from a lockfile for a tool that needs one is fine.
- The Anaconda `defaults` channel and the `anaconda` metapackage: use conda-forge and bioconda only, with `channel_priority: strict`.
- `pip install --user`: user-site packages leak into every environment. Install into the project environment instead.
- Notebook outputs committed to git; `nbstripout` strips them, and kept results are saved as files.

### R best practices
- Follow tidyverse style guidelines, using [Air](https://posit-dev.github.io/air/) for formatting (`air format`) and `lintr` for linting. Air replaces `styler`.
- Use `roxygen2` for documentation
- Use `testthat` for testing and `usethis` for package development.
- Use `renv` for environment management.

### Rust best practices

- **Never use `.unwrap()` or `.expect()` in library/application code** — propagate errors with `?` and return `Result` types instead. Panicking crashes the program with no chance of recovery.
- Use `thiserror` for defining custom error types in libraries; use `anyhow` for error handling in binaries and scripts.
- Prefer `Option::unwrap_or`, `unwrap_or_default`, or `unwrap_or_else` when a sensible fallback exists.
- Use `clippy` with warnings promoted to errors in CI (`-D warnings`).
- Prefer iterators and combinators over manual loops where they improve clarity.
- Avoid `unsafe` unless absolutely necessary, and document the safety invariant with a `// SAFETY:` comment.
- Use `cargo fmt` to enforce consistent formatting.
- Write doc comments (`///`) on all public items.

## Dependencies and environment management

Keep dependencies and runtime requirements reconstructable using the project's established mechanism. When choosing one, use the language preferences below. A standard-library-only analysis can record the actual runtime version and reconstruction command without a separate environment file; follow `dunnlab-workflow-design` for execution records.

- Prefer `conda` or `mamba` with an `environment.yml` when choosing Python dependency management.
  - Use one environment per project. Add a separate environment only for tools whose dependencies cannot be resolved together with it; each environment costs tens of thousands of files against cluster quotas. Snakemake rules follow the environment convention in `dunnlab-workflow-design`.
  - Document environment setup before usage in the canonical setup guide; workflow documentation follows `dunnlab-workflow-design`.
- Use `renv` for R projects to manage package dependencies and ensure reproducibility.
- For Rust projects, manage dependencies with `Cargo.toml` and use `cargo` for building and testing.

Commit a lockfile that records the exact resolved versions, alongside the specification it was resolved from, and update it whenever the specification changes:

- conda: `environment.yml` plus an explicit lock for each platform the project runs on, such as `conda list --explicit --md5 > conda-linux-64.lock` on the cluster. Rebuild an exact copy with `conda create -n <env> --file conda-linux-64.lock`. The explicit lock does not record pip-installed packages, so list any in the `pip:` section of `environment.yml` pinned with `==`.
- pixi or uv, where a project uses them: `pixi.lock` or `uv.lock`.
- R: `renv.lock`.
- Rust: `Cargo.lock` for binaries and applications.

## File naming conventions

Always follow idiomatic conventions for the language you're using. For example:
  - Python: `snake_case.py` for scripts, `PascalCase` for classes
  - R: `snake_case.R` for scripts, `snake_case` for functions
  - Rust: `snake_case.rs` for modules, `PascalCase` for structs and enums

Otherwise:
- Use lowercase with hyphens (kebab case) for directories: `raw-data/`, `analysis-scripts/`
- Use lowercase with underscores for scripts: `clean_sequences.py`, `plot_results.R`
- Prefix data files with dates in ISO format when versioning matters: `2026-03-08_sample_metadata.csv`

## Comment and docstring style

- Python: Use Google-style docstrings
- R: Use roxygen2-style comments for functions
- Write comments that explain *why*, not *what*

## Performance considerations

Performance is a high priority. Always consider algorithmic efficiency, for example avoid nested loops over large datasets in favor of vectorized operations or parallel processing where appropriate.

Avoid needless data copying or transformations.

Parallelize where appropriate.

- For Python, use `numpy` and `pandas` vectorized operations instead of loops where possible.
- For R, use `data.table` for large data frames and vectorized operations.
- When vectorized code is still too slow, write the performance-critical part in Rust rather than `numba`, `cython`, or `Rcpp`.
- For Rust, prefer idiomatic Rust patterns and avoid unnecessary allocations.

Avoid premature optimization, but keep performance in mind as you write code. Do not write inefficient code for the sake of "getting something working" — aim for clean, efficient code from the start. Do not make big sacrifices in code quality or readability for small performance gains.

## Testing

### Standard test frameworks

Use the idiomatic test framework for each language — do not introduce third-party runners unless there is a specific need:

- **Python**: `pytest` (with `pytest-cov` for coverage)
- **R**: `testthat`
- **Rust**: built-in `#[cfg(test)]` module and `cargo test`

### Unit tests

- Test consequential behavior: branching logic, error handling, joins, and non-obvious transformations that could change a result or break an interface. Match test effort to the task and consequences; do not exhaustively harden disposable exploratory branches. Keep the scientific correctness checks required by `dunnlab-workflow-design` and `dunnlab-research-lifecycle`.
- Keep tests focused — one behavior per test, with a clear name describing what is being verified (e.g., `test_parse_fasta_handles_empty_input`).
- Use fixtures and parameterized tests to avoid duplication.

### Test fixtures and helpers

- Build reusable test fixtures for common data structures (e.g., sample DataFrames, mock FASTA records, temporary file trees).
  - **Python**: use `pytest` fixtures in `conftest.py`
  - **R**: use `testthat` helper files in `tests/testthat/helper-*.R`
  - **Rust**: use a shared `mod test_utils` or builder patterns in the test module
- Keep fixture data small and deterministic — avoid relying on external files or network access in unit tests.

### Integration tests

- Use a small integration test when an end-to-end path or component interaction needs verification (e.g., raw input → processed output).
- Place integration tests in a dedicated location:
  - **Python**: `tests/integration/`
  - **R**: `tests/testthat/test-integration-*.R`
  - **Rust**: `tests/` directory (Rust's built-in integration test location)
- Integration tests may use real data files stored in a `tests/data/` or `tests/fixtures/` directory, but keep them small.

## Code and project documentation

Prefer idiomatic source and test structures for the language, preserving established layouts. `dunnlab-new-project` creates the minimum project scaffold; `dunnlab-workflow-design` owns the organization of analyses, inputs, outputs, and execution guides. Do not create directories or documents solely to fill a template.

Write all user-facing documents for biologists: root and analysis READMEs, methods and data guides, setup and execution instructions, and help text. Explain the biological purpose, what is available, where to find it, and how to use it in plain language. Define necessary computational terms where they first appear. Keep each document focused on the reader's task, with one canonical home for detailed instructions and links from other guides.

Describe the current work and the analyses reported in the paper. Remove obsolete methods, superseded results, migration notes, and development chronology from reader-facing guides. Preserve scientific provenance and research history in their existing records or `dev_docs/`; documentation cleanup does not authorize deleting them. Keep specifications, agent instructions, engineering checks, and implementation details there too, unless a detail is needed to interpret a result or run an analysis. Retain scientific limitations, controls, and sensitivity analyses that affect the reported conclusions.

For software projects, README.md should include a project overview, setup instructions, usage examples, and a link to the development guide. For scientific analyses, follow the [reader documentation guidance](../dunnlab-workflow-design/references/documentation.md) in `dunnlab-workflow-design`. When a repository accompanies a manuscript, its README uses the paper's Results headings and order in a table linking directly to the relevant analyses and files.

Use `dev_docs/` for focused developer material such as the data model, implementation decisions, and internal verification instructions. Keep it readable by people and loadable as needed by coding agents; link to reader-facing methods and usage rather than duplicating them.

AGENTS.md holds the project instructions: how to build, test, and work on this project, the commit attribution rule below, plus any custom skills or commands. **Keep it to 100 lines or less** so standing context stays small. Include links and descriptions for the following files when present so they can be loaded as needed:
- README.md
- CONTRIBUTING.md
- Each file in `dev_docs/` (e.g., `overview.md`, `data-model.md`)

Codex reads [`AGENTS.md`](https://agents.md/) directly. Claude Code reads CLAUDE.md and not AGENTS.md, so make CLAUDE.md a one-line import rather than a second copy:

```markdown
@AGENTS.md
```

Two files maintained in parallel drift, and a reader cannot tell which is current. One file with an import gives both harnesses the same version-controlled instructions.

When project guidance outgrows that limit, move detailed instructions into linked documents. Use nested instructions or path-scoped rules only where the active harness supports them; keep shared conventions accessible from the canonical project instructions instead of duplicating them for each agent.

CONTRIBUTING.md should include all details needed for formatting, linting, testing, and any other project-specific development practices.

## Version control best practices

Simple projects commit directly to `main`. Projects with multiple contributors, users who depend on the code while it changes, distributed tools, or long unattended agent work use the release cycle in `dunnlab-release-cycle`. Follow whichever the project has adopted.

Exclude bulk data, results, and logs from version control by default. Retain small fixtures and the provenance/specification records needed to interpret results; workflow-design defines their role. Respect files the user has chosen to track. For example:

```
# Ignore data and results
data/
results/
logs/
```

Always include .DS_Store and other common OS artifacts in .gitignore.

Before staging files, inspect size and contents to avoid including large artifacts or sensitive information unintentionally. Follow the project's commit workflow and the user's requested scope; using this skill does not require a commit.

Use descriptive commit messages that explain *why* a change was made, not just *what* changed. For example:
- Good: "Refactor data cleaning to handle missing values and edge cases"
- Bad: "Update clean_data.py"

### AI attribution in commits

Every commit made with a coding agent names the model and its version in a trailer at the end of the message, so the history records which work was delegated to which model:

```text
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Co-Authored-By: GPT-5.5 <noreply@openai.com>
```

Use the exact model you are running as. If you cannot determine its version, write `<model name> (version unknown)` rather than guessing. Claude Code adds this trailer by default through its `attribution` setting; leave that on. Codex has no reliable built-in equivalent, so state the rule in `AGENTS.md`:

```markdown
- End every commit message you write with `Co-Authored-By: <model name and version> <noreply address>`, naming the exact model you are running as.
```

For enforcement, the [`commit-msg` hook](templates/commit-msg) runs through the project's pre-commit configuration (see [Git hooks](#git-hooks)). It leaves commits made by people alone. When a commit comes from inside Claude Code or Codex, detected from the environment variables they set, it rejects a message without a versioned model trailer and adds an `AI-Harness:` trailer naming the agent software and its version. The hook can confirm that a model is named, not that the name is correct.

### Git hooks

Use the [pre-commit](https://pre-commit.com/) framework as the standard way to run hooks. One `.pre-commit-config.yaml`, started from [templates/pre-commit-config.yaml](templates/pre-commit-config.yaml), runs ruff on Python, `nbstripout` on notebooks, and the AI-attribution `commit-msg` hook. Remove the entries for languages or notebooks the project does not have, and add hooks for other languages only when the project needs them. Set it up in new repositories, and in existing ones when requested:

```bash
mkdir -p .githooks && cp <skill>/templates/commit-msg .githooks/ && chmod +x .githooks/commit-msg
cp <skill>/templates/pre-commit-config.yaml .pre-commit-config.yaml
pre-commit install          # once per clone; installs the pre-commit and commit-msg hooks
```

Include `pre-commit` in the project's conda environment; for an R or Rust project without one, install it once per user with `uv tool install pre-commit`. Record `pre-commit install` in the contributor setup in `CONTRIBUTING.md` (it concerns developers, not users of the project). pre-commit refuses to install while `core.hooksPath` is set, so a repository that used the older `.githooks` setup first runs `git config --unset core.hooksPath`.

### Running formatting and linting before commits

- Run relevant formatting and lint checks for changed code before committing. Preserve unrelated changes; do not apply repository-wide formatting fixes merely to make a small edit.
- For Python, use `ruff format` and `ruff check`; for R, `air format` and `lintr`; for Rust, `cargo fmt` and `cargo clippy`.
- The pre-commit hooks run ruff and nbstripout on the files staged in each commit. When adding hooks to an existing repository, run `pre-commit run --all-files` once and commit the resulting reformatting on its own, so later diffs show only real changes. Add CI checks when requested.

### Running tests before commits

- Run tests relevant to the changed behavior and any checks required by the project. Run the full suite when the change crosses components, the suite is inexpensive, or a release or project policy requires it.
- Use `pytest`, `testthat::test_local()`, or `cargo test` as appropriate. Fix failures caused by the change and report unrelated failures or checks that could not run; do not imply unrun checks passed.

### Updating documentation before commits

- Update README.md and dev_docs/ files as needed to reflect changes in functionality, usage, or project structure.
- If the change introduces new features or modifies existing ones, update the relevant sections in README.md and any relevant dev_docs/ files to keep documentation accurate and up to date.

Work in small coherent increments with verification appropriate to each change. Preserve a concise handoff when pausing or changing sessions: current work, decisions, verification, and next action. Clear context when useful, not after every task by rule.

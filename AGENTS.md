# AGENTS.md — Python Basics Repository Guide

This repository is an interactive **Python 3 fundamentals** curriculum built exclusively with **Jupyter Notebooks** (`notebooks/`).

## Mission & Sources of Truth

- Teach Python 3 features, built-ins, data structures, OOP, and core standard-library modules one focused notebook at a time.
- Every lesson notebook must include:
  1. Clear explanation of the feature/function with links to [`https://docs.python.org/3/`](https://docs.python.org/3/).
  2. Progressive, runnable code examples.
  3. **2 to 3 practice exercises** at the end, plus clean reference solutions.
- Use [`docs/curriculum.md`](docs/curriculum.md) as the master syllabus and [`https://github.com/shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets) + `notebooks/legacy/` as reference material.

## Non-Negotiable Rules

1. **Git Workflow (see `.agent/rules/git-workflow.md` and `docs/git-workflow.md`):**
   - Permanent branches: `main` (last deployed/verified) and `develop` (active development).
   - **Never commit directly to `main` or `develop`.**
   - Always branch from `develop` (`feat/`, `fix/`, `docs/`, `chore/`).
   - Always open a **Pull Request into `develop`**.
   - Only open a Pull Request from `develop` into `main` when all notebooks and checks are verified.

2. **Notebook Standards (see `.agent/rules/notebook-standards.md` and `docs/notebook-template-guide.md`):**
   - Use zero-padded `snake_case` filenames under `notebooks/<MM>_<module>/<NN>_<topic>.ipynb`.
   - Follow PEP 8 in all code cells.
   - Never hardcode machine-specific paths; use `pathlib.Path` with `data/sample/` or `data/output/`.
   - Always verify that modified/created notebooks execute cleanly top-to-bottom before committing.
   - Keep `notebooks/legacy/` untouched unless explicitly migrating and retiring a legacy file in a dedicated PR.

## Available Project Skills (`.agent/skills/`)

- `create-lesson-notebook` (`.agent/skills/create-lesson-notebook/SKILL.md`) — Author, structure, and verify a new lesson notebook following the curriculum and template guide.
- `git-pr-workflow` (`.agent/skills/git-pr-workflow/SKILL.md`) — Branch from `develop`, validate changes, commit, push, and open a PR into `develop` (or release `develop` to `main`).

## Repository Map

- `docs/` — Curriculum syllabus (`curriculum.md`), notebook authoring guide (`notebook-template-guide.md`), Git workflow (`git-workflow.md`).
- `notebooks/` — 7 curriculum module folders (`01_fundamentals/` through `07_modules_and_stdlib/`) plus `legacy/`.
- `data/sample/` — Small tracked sample files for I/O lessons.
- `data/output/` — Git-ignored scratch directory for notebook outputs.
- `.agent/` — Workspace rules and skills for AI agents.

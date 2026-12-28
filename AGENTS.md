# AGENTS.md — Python Basics Repository Guide

This repository is an interactive **Python 3 fundamentals** curriculum built exclusively with **Jupyter Notebooks** (`notebooks/`).

## Mission & Sources of Truth

- Teach Python 3 features, built-ins, data structures, OOP, and core standard-library modules one focused notebook at a time.
- Every lesson notebook must include:
  1. Clear explanation of the feature/function with links to [`https://docs.python.org/3/`](https://docs.python.org/3/).
  2. Progressive, runnable code examples.
  3. **2 to 3 practice exercises** at the end, plus clean reference solutions.
- Use [`docs/curriculum.md`](docs/curriculum.md) and [`docs/notebook-creation-plan.md`](docs/notebook-creation-plan.md) as the master syllabus and parallel execution guide, with [`https://docs.python.org/3/`](https://docs.python.org/3/), [`https://python.land/python-tutorial`](https://python.land/python-tutorial) (excluding Data Science), [`https://github.com/shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets), and `notebooks/legacy/` as reference material.
- Notebooks must be **verbose and deeply explanatory**: always explain *what* a feature is, *why* to use it, *how* it works under the hood, and pair code cells with clear prose.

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

## Expert Agents (`.agent/agents/`)

- `coordinator` (`.agent/agents/coordinator.md`) — Orchestrates parallel notebook creation waves, assigns disjoint file scopes, coordinates QA reviews, updates indexes, and opens PRs into `develop`.
- `python-expert` (`.agent/agents/python-expert.md`) — Authors verbose, deeply explanatory lesson notebooks with progressive examples, pitfalls, and 2–3 exercises + verified solutions.
- `notebook-reviewer` (`.agent/agents/notebook-reviewer.md`) — Audits notebooks for pedagogical depth, technical accuracy, PEP 8, exercises, and clean top-to-bottom execution.

## Available Project Skills (`.agent/skills/`)

- `create-lesson-notebook` (`.agent/skills/create-lesson-notebook/SKILL.md`) — Author, structure, and verify a new lesson notebook following the curriculum and template guide.
- `git-pr-workflow` (`.agent/skills/git-pr-workflow/SKILL.md`) — Branch from `develop`, validate changes, commit, push, and open a PR into `develop` (or release `develop` to `main`).

## Repository Map

- `docs/` — Curriculum syllabus (`curriculum.md`), parallel execution plan (`notebook-creation-plan.md`), notebook authoring guide (`notebook-template-guide.md`), Git workflow (`git-workflow.md`).
- `notebooks/` — 8 curriculum module folders (`01_fundamentals/` through `08_concurrency_and_practical/`) plus `legacy/`.
- `data/sample/` — Small tracked sample files for I/O lessons.
- `data/output/` — Git-ignored scratch directory for notebook outputs.
- `.agent/` — Expert agents (`agents/`), rules (`rules/`), and skills (`skills/`) for AI agents.

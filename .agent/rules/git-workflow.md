---
description: Enforces the repository's two-branch Git workflow (main, develop, feature branches, and Pull Requests).
---

# Git Workflow Rules

1. **Two Permanent Branches:**
   - `main` — Last deployed / verified stable branch.
   - `develop` — Active development integration branch.

2. **Branching:**
   - Never commit directly to `main` or `develop`.
   - Always create working branches from an up-to-date `develop`:
     - `feat/<topic>` for new notebooks or curriculum content
     - `fix/<issue>` for notebook or documentation fixes
     - `docs/<topic>` for documentation updates
     - `chore/<topic>` for repo structure, tooling, or `.agent/` changes

3. **Pull Requests:**
   - All working branches must be merged into `develop` via a **Pull Request** (`--base develop`).
   - Never open a PR from a feature branch directly into `main`.
   - Only merge `develop` into `main` via a **Pull Request** (`--base main --head develop`) once all notebooks and checks are confirmed working.

4. **Commit Hygiene:**
   - Keep commits atomic and use concise conventional prefixes (`feat:`, `fix:`, `docs:`, `chore:`).
   - Do not commit `.ipynb_checkpoints/`, `.venv/`, `__pycache__/`, or generated scratch outputs in `data/output/`.

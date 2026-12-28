---
name: git-pr-workflow
description: >-
  Use this skill when creating a new branch, committing work, opening a Pull Request into develop,
  or preparing a release Pull Request from develop into main in this repository.
---

# Git & Pull Request Workflow Skill

Follow this procedure for every change in `python_basics`.

## Starting New Work (Feature -> `develop`)

1. Sync `develop` and branch from it:
   ```bash
   git fetch origin
   git checkout develop
   git pull origin develop
   git checkout -b <type>/<short-description>
   ```
   Allowed prefixes: `feat/`, `fix/`, `docs/`, `chore/`.

2. Make and verify your changes (execute any modified notebooks top-to-bottom).

3. Review `git status` and `git diff --stat` to ensure no unwanted files (`.ipynb_checkpoints/`, `.venv/`, scratch files) are staged.

4. Commit and push:
   ```bash
   git add <paths>
   git commit -m "<type>: <concise summary>"
   git push -u origin <branch-name>
   ```

5. Open a Pull Request targeting `develop`:
   ```bash
   gh pr create --base develop --head <branch-name> \
     --title "<type>: <concise title>" \
     --body "## Summary\n- ...\n\n## Verification\n- ..."
   ```

## Promoting `develop` to `main` (Release)

Only perform this when the user confirms everything in `develop` is tested and ready for release:

```bash
git fetch origin
gh pr create --base main --head develop \
  --title "release: <summary>" \
  --body "## Release Summary\n- ...\n\n## Verification\n- All notebooks executed cleanly."
```

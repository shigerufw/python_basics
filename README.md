# Python Basics — Interactive Notebook Curriculum

A structured, hands-on repository for learning and mastering **Python 3 fundamentals** entirely through executable **Jupyter Notebooks**.

Every notebook focuses on a specific Python concept or built-in/standard-library feature, combining clear explanations, progressive runnable examples, and **2–3 practice exercises** (with solutions) to solidify the knowledge.

- **Primary Reference:** [Official Python 3 Documentation](https://docs.python.org/3/)
- **Companion Examples:** [shigerufw/code_snippets](https://github.com/shigerufw/code_snippets)

---

## Curriculum Overview

The curriculum is organized into **7 sequential modules** under [`notebooks/`](notebooks/README.md). See [`docs/curriculum.md`](docs/curriculum.md) for the complete lesson-by-lesson syllabus and mapping to the official Python docs and `code_snippets`.

| Module | Directory | Core Topics |
|---|---|---|
| **01. Fundamentals** | `notebooks/01_fundamentals/` | Numbers & arithmetic, strings, indexing & slicing, string formatting (`f-strings`), booleans, variables & types |
| **02. Data Structures** | `notebooks/02_data_structures/` | Lists, 2D lists, tuples, `namedtuple`, sets, dictionaries, mutability & copying |
| **03. Control Flow** | `notebooks/03_control_flow/` | Conditionals (`if`/`elif`/`else`), `for` & `while` loops, `for`/`else`, list/dict/set comprehensions |
| **04. Functions & Functional** | `notebooks/04_functions_and_functional/` | Functions, `*args`/`**kwargs`, LEGB scope, `lambda`, `map`/`filter`/`reduce`, closures, decorators, generators |
| **05. Object-Oriented** | `notebooks/05_object_oriented/` | Classes & instances, class/static methods, inheritance, dunder methods (`__str__`, `__repr__`), `@property` |
| **06. Errors & Files** | `notebooks/06_errors_and_files/` | Exceptions (`try`/`except`/`else`/`finally`), EAFP vs LBYL, context managers (`with`), files, CSV, JSON |
| **07. Modules & Stdlib** | `notebooks/07_modules_and_stdlib/` | Imports & packages, `datetime`, `random`, `itertools`, `re` (regex), `logging`, `sqlite3`, `unittest`, `requests`/`bs4` |

> **Legacy Notebooks:** Earlier exploratory notebooks from the initial repository upload are preserved in `notebooks/legacy/` and are being progressively refactored into the modular curriculum above.

---

## Standard Notebook Structure

Every lesson notebook follows the guidelines in [`docs/notebook-template-guide.md`](docs/notebook-template-guide.md):

1. **Title, Learning Objectives & Official Docs Links** — What you will learn and where to read more in `docs.python.org/3/`.
2. **Concept Explanation** — Clear, concise Markdown breakdown of the feature or function.
3. **Guided Examples** — Progressive, runnable code cells from basic usage to real-world patterns.
4. **Common Pitfalls & Best Practices** — Edge cases, PEP 8 tips, and Pythonic idioms.
5. **Practice Exercises (2–3 per notebook)** — Hands-on prompts with starter cells and reference solutions at the end.

---

## Repository Folder Structure

```text
python_basics/
├── .agent/                                # Agentic layer: rules & reusable skills for AI assistants
│   ├── rules/
│   │   ├── git-workflow.md                # Branching & PR guardrails
│   │   └── notebook-standards.md          # Pedagogical & code-quality standards for notebooks
│   └── skills/
│       ├── create-lesson-notebook/        # Procedure for authoring & verifying a new lesson notebook
│       │   └── SKILL.md
│       └── git-pr-workflow/               # Procedure for branching, validating & opening PRs
│           └── SKILL.md
├── AGENTS.md                              # Root agent instructions & project map
├── data/
│   ├── sample/                            # Small tracked sample files for File I/O, CSV, JSON lessons
│   └── output/                            # Git-ignored scratch outputs generated while running notebooks
├── docs/
│   ├── curriculum.md                      # Full syllabus mapped to docs.python.org/3 & code_snippets
│   ├── notebook-template-guide.md         # Standard anatomy for every lesson notebook
│   └── git-workflow.md                    # Branching & Pull Request workflow (main / develop / feature)
├── notebooks/
│   ├── 01_fundamentals/
│   ├── 02_data_structures/
│   ├── 03_control_flow/
│   ├── 04_functions_and_functional/
│   ├── 05_object_oriented/
│   ├── 06_errors_and_files/
│   ├── 07_modules_and_stdlib/
│   ├── legacy/                            # Original notebooks kept for migration reference
│   └── README.md
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Quickstart

### 1. Create a Virtual Environment & Install Dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
*(Or with `uv`: `uv venv && source .venv/bin/activate && uv pip install -r requirements.txt`.)*

### 2. Launch JupyterLab
```bash
jupyter lab
```
Open any notebook under `notebooks/` and run cells top-to-bottom.

### 3. Verify a Notebook Executes Cleanly
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/<module>/<notebook>.ipynb
```

---

## Git Workflow

This repository follows a simple two-branch model documented in [`docs/git-workflow.md`](docs/git-workflow.md):

- **`main`** — Stable, verified branch (last deployed/released state).
- **`develop`** — Active integration branch.
- **Feature branches** — Always branched from `develop` and merged back into `develop` via Pull Request. Once everything in `develop` is verified, open a Pull Request from `develop` to `main`.

# Python Basics — Interactive Notebook Curriculum

A structured, hands-on repository for learning and mastering **Python 3 fundamentals** entirely through executable **Jupyter Notebooks**.

Every notebook focuses on a specific Python concept or built-in/standard-library feature, combining clear explanations, progressive runnable examples, and **2–3 practice exercises** (with solutions) to solidify the knowledge.

- **Primary References:** [Official Python 3 Documentation](https://docs.python.org/3/) · [Python Land Tutorial](https://python.land/python-tutorial) *(core Python tracks; Data Science is in a separate repo)*
- **Companion Examples:** [shigerufw/code_snippets](https://github.com/shigerufw/code_snippets)

---

## Curriculum Overview

The curriculum is organized into **8 sequential modules (42 notebooks)** under [`notebooks/`](notebooks/README.md). See [`docs/curriculum.md`](docs/curriculum.md) for the syllabus and [`docs/notebook-creation-plan.md`](docs/notebook-creation-plan.md) for the parallel execution plan.

| Module | Directory | Core Topics |
|---|---|---|
| **01. Fundamentals** | `notebooks/01_fundamentals/` | Intro/REPL/comments, `print()` & `input()`, variables & mutability, numbers, booleans & operators, strings & slicing, `f-strings` |
| **02. Data Structures** | `notebooks/02_data_structures/` | Lists, 2D lists, tuples & `namedtuple`, sets & `frozenset`, dictionaries |
| **03. Control Flow** | `notebooks/03_control_flow/` | Conditionals & `match`/`case`, `for` loops & `range`, `while` loops & `for`/`else`, comprehensions |
| **04. Functions & Functional** | `notebooks/04_functions_and_functional/` | Functions & docstrings, `*args`/`**kwargs`, LEGB scope, `lambda`/`map`/`filter`/`reduce`, closures & decorators, iterators & generators |
| **05. Object-Oriented** | `notebooks/05_object_oriented/` | Classes & constructors, class/static methods & `@property`, inheritance & composition, dunder methods & `@dataclass` |
| **06. Errors & Files** | `notebooks/06_errors_and_files/` | Exceptions & EAFP, files & `pathlib`, context managers (`with`), CSV & JSON |
| **07. Modules & Stdlib** | `notebooks/07_modules_and_stdlib/` | Modules/packages/imports, virtual environments & `.env` (`venv`/`pip`/`uv`), `Makefile` automation, `os` & `subprocess`, `datetime` & `random`, `collections` & `itertools`, regex (`re`), `logging` & `unittest` |
| **08. Concurrency & Practical** | `notebooks/08_concurrency_and_practical/` | GIL & `threading`, `multiprocessing` & `asyncio`, `sqlite3`, web scraping (`requests`/`BeautifulSoup`) |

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
├── .agent/                                # Agentic layer: expert agents, rules & skills
│   ├── agents/
│   │   ├── coordinator.md                 # Orchestrates parallel waves, reviews & PRs
│   │   ├── python-expert.md               # Authors verbose, deeply explanatory lesson notebooks
│   │   └── notebook-reviewer.md           # Audits pedagogy, PEP 8, exercises & execution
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
│   ├── curriculum.md                      # Full 8-module syllabus mapped to official docs & references
│   ├── notebook-creation-plan.md          # Parallel agent execution plan (8 waves, 42 notebooks)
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
│   ├── 08_concurrency_and_practical/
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

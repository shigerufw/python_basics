# Notebook Template & Authoring Guide

Every lesson notebook in `notebooks/` must follow a consistent, beginner-friendly structure so learners can move seamlessly from one topic to the next.

---

## Naming Convention

- Use zero-padded two-digit prefixes and `snake_case`:
  - `notebooks/<MM>_<module_name>/<NN>_<topic_name>.ipynb`
  - Example: `notebooks/02_data_structures/01_lists_basics_and_methods.ipynb`
- Avoid spaces, accents, or uppercase letters in filenames.

---

## Required Notebook Sections

### 1. Header & Learning Objectives (Markdown)
- `# <NN> — <Topic Title>`
- Short 2–3 sentence introduction explaining **what** the feature/function is and **why** it matters.
- **Learning Objectives** (bullet list of 3–5 concrete takeaways).
- **Official Documentation** link(s) to `https://docs.python.org/3/...`.

### 2. Concept Explanation & Core Syntax (Markdown + Code)
- Be **verbose and deeply explanatory**: explain **what** the feature is, **why** it exists and when to use it (vs. alternatives), and **how** it works under the hood (mental models, step-by-step traces).
- Show the minimal syntax or function signature first.
- Keep each code cell focused on **one idea** with short, readable output and prose explaining what happened.

### 3. Progressive Guided Examples (Markdown + Code)
- 3–5 examples increasing in realism:
  1. Basic usage
  2. Common parameters / methods / variations
  3. Practical real-world mini-example
- Include brief Markdown commentary before or after non-obvious outputs.

### 4. Common Pitfalls & Best Practices (Markdown + optional Code)
- Highlight 2–3 frequent beginner mistakes (e.g., mutating a list while iterating, mutable default arguments, `==` vs `is`).
- Show the Pythonic / PEP 8 alternative.

### 5. Practice Exercises (2–3 Exercises)
- Add a clear `## Practice Exercises` heading.
- Include **2 or 3 exercises** ordered from easy to slightly challenging:
  - **Exercise 1 (Warm-up):** Direct application of the core concept.
  - **Exercise 2 (Applied):** Combines two concepts or handles an edge case.
  - **Exercise 3 (Challenge — optional/recommended):** Small practical problem.
- Provide a starter code cell (`# Your code here`) under each exercise, optionally with simple `assert` checks so the learner can self-verify.

### 6. Solutions (at the bottom of the notebook)
- Add a `## Solutions` section separated by a horizontal rule (`---`) so learners can attempt the exercises first.
- Include clean, working, PEP 8-compliant reference solutions that execute without errors.

### 7. Summary & Next Steps (Markdown)
- 3–5 bullet-point recap of key functions/methods covered.
- Link to the next notebook in the module.

---

## Execution & Quality Checklist

Before committing any notebook:
- [ ] Runs cleanly top-to-bottom on a fresh kernel with zero errors (`Restart & Run All`).
- [ ] All code follows PEP 8 (clear variable names, standard formatting).
- [ ] No absolute machine-specific file paths (use `pathlib.Path` relative to the repo or `data/sample/` / `data/output/`).
- [ ] Contains **2–3 exercises** and working **solutions**.
- [ ] Links to the relevant `docs.python.org/3/` section(s).

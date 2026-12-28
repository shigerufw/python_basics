---
name: create-lesson-notebook
description: >-
  Use this skill when creating, migrating, or refactoring a Python lesson Jupyter Notebook
  in this repository. Ensures alignment with docs.python.org/3, code_snippets, the curriculum
  syllabus, the required 2-3 exercises with solutions, and clean top-to-bottom execution.
---

# Create Lesson Notebook Skill

Follow this workflow whenever authoring a new lesson notebook or migrating one from `notebooks/legacy/`.

## Prerequisites

1. Ensure you are on a feature branch created from `develop` (e.g., `feat/module-01-strings`). Never work directly on `main` or `develop`.
2. Check `docs/curriculum.md` to confirm:
   - Target module directory and filename (`notebooks/<MM>_<module>/<NN>_<topic>.ipynb`)
   - Relevant `https://docs.python.org/3/` documentation URLs
   - Matching `shigerufw/code_snippets` reference folder(s)
   - Any `notebooks/legacy/` notebook(s) to consolidate

## Steps

1. **Gather Reference Material:**
   - Inspect any corresponding legacy notebook in `notebooks/legacy/` to preserve useful examples.
   - Check the corresponding folder in `https://github.com/shigerufw/code_snippets` (if listed in `docs/curriculum.md`) for practical example ideas.
   - Verify exact Python 3 behavior and terminology against `https://docs.python.org/3/`.

2. **Draft the Notebook (`docs/notebook-template-guide.md`):**
   - Build valid `.ipynb` JSON (nbformat 4) with clean cell separation:
     - **Section 1:** Title, intro, Learning Objectives, Official Python 3 Docs links.
     - **Section 2:** Concept explanation & minimal syntax.
     - **Section 3:** 3–5 progressive guided examples (basic -> intermediate -> practical).
     - **Section 4:** Common pitfalls & Pythonic best practices.
     - **Section 5:** `## Practice Exercises` — **2 to 3 exercises** (warm-up, applied, challenge) with starter code cells (`# Your code here`).
     - **Section 6:** `---` separator followed by `## Solutions` with clean, executable reference solutions (and light `assert` sanity checks where helpful).
     - **Section 7:** Summary & Next Steps.

3. **Execute & Verify:**
   - Run the notebook top-to-bottom on a clean kernel:
     ```bash
     jupyter nbconvert --to notebook --execute --inplace notebooks/<MM>_<module>/<NN>_<topic>.ipynb
     ```
   - Confirm zero cell errors, clean readable outputs, and no scratch files left outside `data/output/`.
   - Confirm code cells follow PEP 8 and use relative `pathlib.Path` paths if accessing `data/`.

4. **Update Documentation Indexes:**
   - Update `notebooks/README.md` (and `docs/curriculum.md` if needed) to link the newly added notebook.

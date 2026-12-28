---
description: Standards for authoring, formatting, and verifying Python lesson Jupyter Notebooks.
---

# Notebook Authoring Standards

1. **File Naming & Location:**
   - Place lesson notebooks under `notebooks/<MM>_<module_name>/<NN>_<topic_name>.ipynb`.
   - Use lowercase `snake_case` with zero-padded two-digit prefixes.

2. **Required Pedagogical Structure (see `docs/notebook-template-guide.md`):**
   - **Header:** Title, 2–3 sentence overview, 3–5 Learning Objectives, and direct links to `https://docs.python.org/3/`.
   - **Concept Explanation:** Plain-language explanation before code.
   - **Progressive Examples:** 3–5 focused, runnable cells moving from minimal syntax to practical usage.
   - **Common Pitfalls & Best Practices:** 2–3 frequent mistakes and Pythonic alternatives.
   - **Practice Exercises:** **2 to 3 exercises** with clear prompts and starter cells (`# Your code here`).
   - **Solutions:** Separated at the bottom (`---` then `## Solutions`) with working, PEP 8-compliant reference code.
   - **Summary:** Brief recap and link to the next lesson.

3. **Code Quality & Reproducibility:**
   - Follow PEP 8 (clear names, readable formatting, no unused imports).
   - Never rely on hidden state or out-of-order cell execution.
   - Never use absolute machine-specific paths; use `pathlib.Path` pointing to `data/sample/` or `data/output/`.
   - Verify every created or edited notebook executes cleanly top-to-bottom (`jupyter nbconvert --to notebook --execute --inplace <path>` or equivalent Python execution check).

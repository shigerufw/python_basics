# Notebooks

All learning content in this repository lives here as executable Jupyter Notebooks, organized into **8 progressive modules (42 lessons)** following the [Python 3 Official Documentation](https://docs.python.org/3/), [Python Land Tutorial](https://python.land/python-tutorial) (excluding Data Science), and [`shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets).

## Modules

1. `01_fundamentals/` — **Complete (7/7):**
   - [`01_python_intro_repl_and_comments.ipynb`](01_fundamentals/01_python_intro_repl_and_comments.ipynb)
   - [`02_print_and_input.ipynb`](01_fundamentals/02_print_and_input.ipynb)
   - [`03_variables_types_and_mutability.ipynb`](01_fundamentals/03_variables_types_and_mutability.ipynb)
   - [`04_numbers_and_arithmetic.ipynb`](01_fundamentals/04_numbers_and_arithmetic.ipynb)
   - [`05_booleans_and_operators.ipynb`](01_fundamentals/05_booleans_and_operators.ipynb)
   - [`06_strings_and_slicing.ipynb`](01_fundamentals/06_strings_and_slicing.ipynb)
   - [`07_string_formatting.ipynb`](01_fundamentals/07_string_formatting.ipynb)
2. `02_data_structures/` — Lists, 2D lists, tuples & `namedtuple`, sets & `frozenset`, dictionaries
3. `03_control_flow/` — Conditionals & `match`/`case`, `for` loops & `range`, `while` loops & `for`/`else`, comprehensions
4. `04_functions_and_functional/` — Functions & docstrings, advanced arguments (`*args`/`**kwargs`), LEGB scope, `lambda`/`map`/`filter`/`reduce`, closures & decorators, iterators & generators
5. `05_object_oriented/` — Classes & constructors, class/static methods & `@property`, inheritance & composition, dunder methods & `@dataclass`
6. `06_errors_and_files/` — Exceptions & EAFP, files & `pathlib`, context managers (`with`), CSV & JSON
7. `07_modules_and_stdlib/` — Modules/packages/imports, venvs & `.env` management, `Makefile` automation, `os` & `subprocess`, `datetime` & `random`, `collections` & `itertools`, regex (`re`), `logging` & `unittest`
8. `08_concurrency_and_practical/` — GIL & `threading`, `multiprocessing` & `asyncio`, `sqlite3`, web scraping (`requests`/`BeautifulSoup`)

## Legacy Archive

- `legacy/` — Contains the original 19 study notebooks from the initial commit. They are preserved here as reference material while being progressively refactored into the standardized curriculum above.

## Authoring Standards

Before creating or editing a notebook, read [`../docs/notebook-template-guide.md`](../docs/notebook-template-guide.md) and [`../docs/curriculum.md`](../docs/curriculum.md). Every notebook must execute cleanly top-to-bottom and end with **2–3 practice exercises** plus reference solutions.

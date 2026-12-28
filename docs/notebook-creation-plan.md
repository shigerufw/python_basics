# Master Plan — Parallel Python Basics Notebook Creation

This document is the **execution guide** for building the entire `python_basics` curriculum using parallel AI agents defined in `.agent/agents/`.

## Scope & Sources of Truth

Every notebook synthesizes four references (excluding Data Science / NumPy / pandas, which live in a separate project):

1. **Official Python 3 Documentation** — [`https://docs.python.org/3/`](https://docs.python.org/3/) (authoritative syntax, semantics, and edge cases)
2. **Python Land Tutorial** — [`https://python.land/python-tutorial`](https://python.land/python-tutorial) (beginner-friendly progression: Introduction, `print()`, Data Types, Control Flow, OOP, Project Structure, Deep Dives, OS, Venvs, Concurrency, Data Processing)
3. **Companion Snippets** — [`https://github.com/shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets) (practical examples and idioms)
4. **Legacy Notebooks** — `notebooks/legacy/` (19 original notebooks to modernize, translate to clear English, expand, and retire once migrated)

---

## Pedagogical Standard: Verbose & Deeply Explainable

Every notebook must teach like a patient senior mentor—never a terse cheat-sheet:

- **Why before How:** Explain *why* a feature/function exists, what problem it solves, and when to prefer it over alternatives.
- **How It Works Under the Hood:** Give clear mental models (object references, mutability, truthiness, LEGB scope, lazy generators, MRO, the GIL, etc.) and trace non-obvious outputs step-by-step.
- **One Concept per Code Cell:** Pair each focused code cell with explanatory Markdown prose before and/or after it.
- **Real-World Context:** Move from minimal syntax → common parameters/options → realistic practical mini-examples.
- **Common Pitfalls & Best Practices:** Explicitly show 2–4 classic mistakes, explain *why* they break, and show the Pythonic PEP 8 fix.
- **2–3 Practice Exercises + Reference Solutions:** Warm-up → Applied → Challenge, each with a starter cell (`# Your code here`), followed by a `---` separator and runnable, commented `## Solutions` (with `assert` checks where helpful) at the bottom.
- **Deterministic Execution:** Every notebook must run cleanly top-to-bottom offline (`jupyter nbconvert --to notebook --execute --inplace <notebook>.ipynb`) with zero errors.

---

## Parallel Agent Execution Model

### Team Roles (`.agent/agents/`)

| Agent | Spec File | Responsibility |
|---|---|---|
| **Coordinator** | [`.agent/agents/coordinator.md`](../.agent/agents/coordinator.md) | Creates the wave branch from `develop`, splits the module into non-overlapping notebook briefs, dispatches parallel `python-expert` agents, runs `notebook-reviewer`, updates indexes (`notebooks/README.md`, this plan), and opens the PR into `develop`. |
| **Python Expert** (×3–4 in parallel) | [`.agent/agents/python-expert.md`](../.agent/agents/python-expert.md) | Authors 1–2 assigned notebooks in depth, incorporating all 4 sources, verifying top-to-bottom execution, and reporting back to the Coordinator. |
| **Notebook Reviewer** | [`.agent/agents/notebook-reviewer.md`](../.agent/agents/notebook-reviewer.md) | Audits finished notebooks for verbosity/clarity, technical accuracy, PEP 8, exercises/solutions, and clean execution before PR creation. |

### Zero-Conflict Parallelism Rules

1. **One Branch per Module Wave:** Always branch from an up-to-date `develop` (e.g., `feat/module-01-fundamentals`).
2. **Disjoint File Ownership:** Each parallel `python-expert` agent writes **only** its assigned `.ipynb` file(s).
3. **Single Index Writer:** Only the **Coordinator** updates shared files (`notebooks/README.md`, `docs/notebook-creation-plan.md`, `README.md`) after all parallel workers finish.
4. **PR per Wave:** Merge each completed, QA-verified module into `develop` via Pull Request (`--base develop`). Once all waves are verified in `develop`, open a release PR from `develop` to `main`.

---

## Module-by-Module Execution Plan (9 Waves · 46 Notebooks)

### Wave 1 — Module 01: Fundamentals (`notebooks/01_fundamentals/`)
- **Branch:** `feat/module-01-fundamentals`
- **Suggested Parallel Split:** 4 Python Experts (`01–02`, `03–04`, `05–06`, `07`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_python_intro_repl_and_comments.ipynb` | What Python is & why it's popular, interpreted execution, REPL vs scripts vs notebooks, comments (`#`), docstrings, Zen of Python (`import this`), PEP 8 intro | `docs.python.org/3/tutorial/appetite`, `python.land` (Intro, REPL, Comments, Zen) |
| [x] | `02_print_and_input.ipynb` | Deep dive into `print()` (`*objects`, `sep`, `end`, `file`, `flush`), escape characters (`\n`, `\t`), `input()` & type conversion, building interactive prompts | `docs.python.org/3/library/functions.html#print`, `python.land` (`print()`) |
| [x] | `03_variables_types_and_mutability.ipynb` | Variables as object references (names → objects), dynamic typing, `type()`, `isinstance()`, `id()`, mutable vs immutable types, aliasing & copying | `docs.python.org/3/reference/datamodel`, `python.land` (Variable), `code_snippets/Mutable` |
| [x] | `04_numbers_and_arithmetic.ipynb` | `int` (arbitrary precision, underscores `1_000_000`), `float` (IEEE-754 precision pitfalls & `math.isclose`/`decimal`), operators (`+`, `-`, `*`, `/`, `//`, `%`, `**`), precedence, `abs()`, `round()`, `divmod()`, `math` module | `docs.python.org/3/tutorial/introduction#numbers`, `python.land` (Integer, Float), `code_snippets/Python-Ints` |
| [x] | `05_booleans_and_operators.ipynb` | `bool` (`True`/`False`), truthiness & falsiness (`bool()`), comparison chaining (`0 < x < 10`), logical operators (`and`, `or`, `not`) & short-circuiting, `is` vs `==`, `in` / `not in` | `docs.python.org/3/library/stdtypes#truth`, `python.land` (Booleans & Operators) |
| [x] | `06_strings_and_slicing.ipynb` | String creation (single/double/triple/raw), immutability, indexing & negative indices, slicing `[start:stop:step]`, essential methods (`strip`, `split`, `join`, `replace`, `find`, `startswith`, `lower`/`upper`) | `docs.python.org/3/library/stdtypes#string-methods`, `python.land` (Strings), `code_snippets/Python-Strings`, `Slicing` |
| [x] | `07_string_formatting.ipynb` | Why `f-strings` are preferred, expressions inside `{}`, format specifiers (decimals, thousands separators, percentages, alignment/padding, dates), self-documenting `f"{var=}"`, `.format()` overview | `docs.python.org/3/tutorial/inputoutput#fancier-output-formatting`, `code_snippets/String-Formatting`, `String Interpolation` |

---

### Wave 2 — Module 02: Data Structures (`notebooks/02_data_structures/`)
- **Branch:** `feat/module-02-data-structures`
- **Suggested Parallel Split:** 3 Python Experts (`01–02`, `03–04`, `05`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_lists_basics_and_methods.ipynb` | Creating lists, indexing & slicing, mutating (`append`, `extend`, `insert`, `pop`, `remove`, `clear`), searching (`index`, `count`, `in`), `sort()` vs `sorted()`, shallow vs deep copy | `docs.python.org/3/tutorial/datastructures#more-on-lists`, `python.land` (List), `code_snippets/Python-Lists`, `legacy/02 - Listas - básicos.ipynb`, `legacy/02 - Listas - Review.ipynb` |
| [x] | `02_two_dimensional_lists.ipynb` | Nested lists / grids / matrices, row-column indexing, nested loops for traversal, transposing & flattening, the `[[0]*3]*3` aliasing trap | `docs.python.org/3/tutorial/datastructures#nested-list-comprehensions`, `legacy/02 - Listas - Two dimensional lists( Arrays).ipynb` |
| [x] | `03_tuples_and_namedtuples.ipynb` | Why tuples exist (immutability, hashability, heterogeneous records), single-element `(x,)` syntax, tuple unpacking & `*` starred unpacking, swapping values, `collections.namedtuple` | `docs.python.org/3/tutorial/datastructures#tuples-and-sequences`, `python.land` (Tuple), `code_snippets/NamedTuples`, `legacy/02 - Conjuntos, Tuplas e Dicionários.ipynb` |
| [x] | `04_sets_and_frozensets.ipynb` | Hash-based uniqueness & `O(1)` membership testing, creating sets (`set()` vs `{}`), `add`/`update`/`discard`/`remove`, set algebra (union `\|`, intersection `&`, difference `-`, symmetric difference `^`), `frozenset` | `docs.python.org/3/tutorial/datastructures#sets`, `python.land` (Set), `legacy/02 - Conjuntos, Tuplas e Dicionários.ipynb`, `legacy/02 - Estudo, conjunto tuplas e dicionarios.ipynb` |
| [x] | `05_dictionaries.ipynb` | Key-value mappings, hashable keys, insertion order, safe access (`.get()`, `.setdefault()`), views (`.keys()`, `.values()`, `.items()`), updating & merging (`\|`, `\|=`), nested dictionaries | `docs.python.org/3/tutorial/datastructures#dictionaries`, `python.land` (Dictionary), `code_snippets/Python-Dicts`, `legacy/02 - Conjuntos, Tuplas e Dicionários.ipynb`, `legacy/02 - Estudo, conjunto tuplas e dicionarios.ipynb` |

---

### Wave 3 — Module 03: Control Flow (`notebooks/03_control_flow/`)
- **Branch:** `feat/module-03-control-flow`
- **Suggested Parallel Split:** 4 Python Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_conditionals_and_match.ipynb` | `if` / `elif` / `else`, guard clauses & reducing nesting, conditional (ternary) expressions, `pass` placeholder, structural pattern matching (`match` / `case`) | `docs.python.org/3/tutorial/controlflow#if-statements`, `python.land` (Conditionals, `pass`), `code_snippets/Python-Conditionals` |
| [x] | `02_for_loops_and_range.ipynb` | How `for` iterates over iterables, `range(start, stop, step)`, `enumerate()` instead of manual counters, `zip()` for parallel iteration, iterating dicts safely, avoiding mutation during iteration | `docs.python.org/3/tutorial/controlflow#for-statements`, `python.land` (For-loop, Range), `code_snippets/Python-Loops` |
| [x] | `03_while_loops_and_loop_control.ipynb` | When to use `while` vs `for`, loop invariants & avoiding infinite loops, `break`, `continue`, `for`/`else` and `while`/`else` (the "no-break" clause), sentinel loops | `docs.python.org/3/tutorial/controlflow#break-and-continue-statements`, `python.land` (While-loop), `code_snippets/For_Else` |
| [x] | `04_comprehensions.ipynb` | List comprehensions (mapping + filtering), dict comprehensions, set comprehensions, nested comprehensions, readability limits (when a regular loop is cleaner) | `docs.python.org/3/tutorial/datastructures#list-comprehensions`, `python.land` (List Comprehension), `code_snippets/List_Comp`, `legacy/03 - Comprehensions.ipynb`, `legacy/03- Comprehensions.ipynb`, `legacy/03 - List Comprehension.ipynb` |

---

### Wave 4 — Module 04: Functions & Functional Programming (`notebooks/04_functions_and_functional/`)
- **Branch:** `feat/module-04-functions-and-functional`
- **Suggested Parallel Split:** 3 Python Experts (`01–02`, `03–04`, `05–06`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_functions_basics_and_docstrings.ipynb` | Why functions matter (modularity, DRY, abstraction), `def`, parameters vs arguments, `return` vs `print()` & implicit `None`, returning multiple values, docstrings (PEP 257) & basic type hints | `docs.python.org/3/tutorial/controlflow#defining-functions`, `python.land` (Functions, Docstrings), `code_snippets/Python-Functions`, `legacy/03 - Funções.ipynb` |
| [x] | `02_advanced_arguments.ipynb` | Positional vs keyword arguments, default values & the **mutable default argument trap**, `*args` & `**kwargs`, argument unpacking (`*list`, `**dict`), positional-only `/` & keyword-only `*` | `docs.python.org/3/tutorial/controlflow#more-on-defining-functions`, `python.land` (Advanced Functions) |
| [x] | `03_scope_and_namespaces.ipynb` | Namespaces, the **LEGB** lookup rule (Local, Enclosing, Global, Built-in), `global` & `nonlocal` (and why to use them sparingly), avoiding shadowing built-ins | `docs.python.org/3/tutorial/classes#python-scopes-and-namespaces`, `code_snippets/Scope` |
| [x] | `04_lambda_map_filter_reduce.ipynb` | First-class functions (passing & returning functions), `lambda` expressions, `sorted(key=...)`, `map()`, `filter()`, `functools.reduce()`, comparing functional style vs comprehensions | `docs.python.org/3/tutorial/controlflow#lambda-expressions`, `code_snippets/FC_Functions`, `legacy/03 - List Comprehension , Funções Lambda.ipynb`, `legacy/03 - Map, Filter , Reduce.ipynb` |
| [x] | `05_closures_and_decorators.ipynb` | Closures & capturing enclosing state, what decorators are & how `@decorator` desugars, preserving metadata with `@functools.wraps`, decorators with arguments, caching / memoization (`@functools.lru_cache`) | `docs.python.org/3/glossary#term-decorator`, `code_snippets/Closures`, `Decorators`, `Python-Decorator-Arguments`, `Memoization` |
| [x] | `06_iterators_and_generators.ipynb` | Iterable vs Iterator protocol (`__iter__`, `__next__`, `StopIteration`), generator functions with `yield`, `yield from`, generator expressions, memory efficiency vs lists | `docs.python.org/3/tutorial/classes#generators`, `python.land` (Iterator), `code_snippets/Generators`, `legacy/03 - Generators.ipynb` |

---

### Wave 5 — Module 05: Object-Oriented Programming (`notebooks/05_object_oriented/`)
- **Branch:** `feat/module-05-object-oriented`
- **Suggested Parallel Split:** 4 Python Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_classes_objects_and_constructors.ipynb` | Why OOP, `class` vs instance, `__init__` constructor, `self`, instance attributes vs class attributes (and mutation gotchas) | `docs.python.org/3/tutorial/classes`, `python.land` (Classes & Constructors), `code_snippets/Object-Oriented`, `legacy/03 - Orientado a objetos - Classes.ipynb`, `legacy/03 - classes.ipynb`, `legacy/03 - Classes  Test.ipynb` |
| [x] | `02_methods_and_properties.ipynb` | Instance methods, `@classmethod` (alternative constructors), `@staticmethod`, naming conventions (`_protected`, `__mangled`), `@property` getters, setters & deleters | `docs.python.org/3/library/functions#property`, `code_snippets/Object-Oriented`, `legacy/03 - classes pt 2 a vingança.ipynb` |
| [x] | `03_inheritance_and_composition.ipynb` | Single & multiple inheritance, `super()`, Method Resolution Order (MRO), overriding methods, polymorphism & duck typing, `isinstance`/`issubclass`, **composition vs inheritance** | `docs.python.org/3/tutorial/classes#inheritance`, `python.land` (Inheritance), `code_snippets/Object-Oriented` |
| [x] | `04_dunder_methods_and_dataclasses.ipynb` | Python's Data Model, `__str__` vs `__repr__`, equality & ordering (`__eq__`, `__lt__`), container & arithmetic dunders (`__len__`, `__add__`, `__getitem__`), `@dataclasses.dataclass` | `docs.python.org/3/reference/datamodel#special-method-names`, `code_snippets/Str_Repr`, `Object-Oriented` |

---

### Wave 6 — Module 06: Errors, Context Managers & File / Data Processing (`notebooks/06_errors_and_files/`)
- **Branch:** `feat/module-06-errors-and-files`
- **Suggested Parallel Split:** 4 Python Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_exceptions_and_eafp.ipynb` | Syntax errors vs runtime exceptions, exception hierarchy, `try`/`except`/`else`/`finally`, catching specific exceptions, `raise` & exception chaining (`raise ... from ...`), custom exception classes, **EAFP vs LBYL** | `docs.python.org/3/tutorial/errors`, `python.land` (Try Except), `code_snippets/Exceptions`, `EAFP` |
| [x] | `02_files_and_pathlib.ipynb` | `pathlib.Path` (modern cross-platform paths), reading/writing text & binary files, modes (`r`, `w`, `a`, `x`), UTF-8 encoding, line-by-line streaming for large files (using `data/sample/` & `data/output/`) | `docs.python.org/3/tutorial/inputoutput#reading-and-writing-files`, `python.land` (Read/Write Files), `code_snippets/Python-Files`, `legacy/04 - arquivos.ipynb` |
| [x] | `03_context_managers.ipynb` | Why `with` prevents resource leaks, context manager protocol (`__enter__`, `__exit__`), writing class-based and `@contextlib.contextmanager` managers, `ExitStack` overview | `docs.python.org/3/library/contextlib`, `code_snippets/Python-Context-Managers` |
| [x] | `04_csv_and_json.ipynb` | Reading/writing CSV with `csv.reader`, `DictReader`, `DictWriter` (`newline=""`), serializing/deserializing JSON with `json.loads`/`dumps`/`load`/`dump`, `indent`, handling non-JSON types, brief YAML comparison | `docs.python.org/3/library/csv`, `library/json`, `python.land` (CSV, JSON), `code_snippets/Python-CSV`, `Python-JSON` |

---

### Wave 7 — Module 07: Modules, Project Structure & Core Stdlib (`notebooks/07_modules_and_stdlib/`)
- **Branch:** `feat/module-07-modules-and-stdlib`
- **Suggested Parallel Split:** 4 Python Experts (`01–02`, `03–04`, `05–06`, `07–08`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_modules_packages_and_imports.ipynb` | Modules, packages, `__init__.py`, import styles, `sys.path`, `if __name__ == "__main__":`, circular imports & how to avoid them | `docs.python.org/3/tutorial/modules`, `python.land` (Modules, Packages), `code_snippets/Python-Imports`, `legacy/04 - Modulos.ipynb` |
| [x] | `02_venvs_and_package_management.ipynb` | Creating & managing isolated environments (`python -m venv`, activate/deactivate, `pip`, `requirements.txt`, `pyproject.toml`, `uv`, `pyenv`, `pipx`, `conda` overview) + `.env` files & environment variables (`os.environ`, `.env.example`, keeping secrets out of Git) | `docs.python.org/3/tutorial/venv`, `python.land` (Venvs / Package Management) |
| [x] | `03_makefiles_and_project_automation.ipynb` | Why Makefiles simplify Python workflows, syntax (targets, prerequisites, recipes, tab indentation), variables, `.PHONY` targets, automatic variables (`$@`, `$<`, `$^`), pattern rules, and real-world Python `Makefile` templates (`venv`, `install`, `lint`, `test`, `clean`) | `https://makefiletutorial.com/` |
| [x] | `04_os_and_subprocess.ipynb` | `os` & `sys` essentials, environment variables (`os.environ`), running external commands safely with `subprocess.run()` (`capture_output`, `check=True`, avoiding `shell=True`) | `docs.python.org/3/library/subprocess`, `python.land` (Operating System / Subprocess) |
| [x] | `05_datetime_and_random.ipynb` | `date`, `time`, `datetime`, `timedelta`, `strftime`/`strptime`, timezone-aware datetimes (`zoneinfo`), `random` vs `secrets` (reproducibility with `seed` vs cryptographic security) | `docs.python.org/3/library/datetime`, `library/random`, `code_snippets/Datetime`, `Python-Future-Date`, `Python-Random` |
| [x] | `06_collections_and_itertools.ipynb` | `collections` (`Counter`, `defaultdict`, `deque`, `ChainMap`) and `itertools` (`combinations`, `permutations`, `product`, `chain`, `islice`, `groupby`) | `docs.python.org/3/library/collections`, `library/itertools`, `code_snippets/Combinations-Permutations` |
| [x] | `07_regular_expressions.ipynb` | When to use regex (and when string methods suffice), raw strings `r"..."`, character classes, quantifiers, anchors, groups, `re.search`, `re.findall`, `re.sub`, `re.compile` | `docs.python.org/3/library/re`, `code_snippets/Python-Regular-Expressions`, `Regular-Expressions` |
| [x] | `08_logging_and_unittest.ipynb` | Why `logging` beats `print()` in production (levels, formatters, handlers), writing unit tests with `unittest.TestCase` (assertions, `setUp`, mocking basics) and `pytest` overview | `docs.python.org/3/library/logging`, `library/unittest`, `code_snippets/Logging-Basics`, `Logging-Advanced`, `Python-Unit-Testing` |

---

### Wave 8 — Module 08: Concurrency & Practical Python (`notebooks/08_concurrency_and_practical/`)
- **Branch:** `feat/module-08-concurrency-and-practical`
- **Suggested Parallel Split:** 4 Python Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_concurrency_gil_and_threading.ipynb` | Concurrency vs parallelism, I/O-bound vs CPU-bound workloads, what the **GIL** is, `threading.Thread`, locks & race conditions, `concurrent.futures.ThreadPoolExecutor` | `docs.python.org/3/library/threading`, `python.land` (GIL, Threading) |
| [x] | `02_multiprocessing_and_asyncio.ipynb` | Bypassing the GIL with `multiprocessing` & `ProcessPoolExecutor`, cooperative multitasking with `asyncio` (`async def`, `await`, `asyncio.gather`), choosing the right model | `docs.python.org/3/library/multiprocessing`, `library/asyncio`, `python.land` (Multiprocessing) |
| [x] | `03_sqlite_databases.ipynb` | Embedded SQL with `sqlite3`, `:memory:` & file databases, parameterized queries (preventing SQL injection), transactions with `with conn:`, CRUD operations | `docs.python.org/3/library/sqlite3`, `code_snippets/Python-SQLite` |
| [x] | `04_web_scraping_requests_bs4.ipynb` | HTTP requests with `requests` (status codes, headers, timeouts, error handling), parsing HTML with `BeautifulSoup` & `lxml` (CSS selectors, `find`/`find_all`), ethical scraping & offline HTML fixtures so execution is 100% deterministic | `code_snippets/BeautifulSoup`, `legacy/01 - Requests  - BS4 - lxml.ipynb` |

---

### Wave 9 — Module 09: Other Topics — APIs Mastery (`notebooks/09_other_topics/`)
- **Branch:** `feat/modules-02-through-08`
- **Suggested Parallel Split:** 4 Python Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered | Sources |
|---|---|---|---|
| [x] | `01_apis_http_methods_and_status_codes.ipynb` | Request–Response & URL anatomy, live local `ThreadingHTTPServer` mock REST API, CRUD (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`), Safe vs. Idempotent, HTTP status codes (`401` vs `403`, `400` vs `422`), response classifier | `docs.python.org/3/library/http.server`, `requests` |
| [x] | `02_apis_authentication_and_protocols.ipynb` | Authentication vs. Authorization, API Keys, HTTP Basic Auth (Base64), Bearer/JWT anatomy & expiry, OAuth 2.0 Client Credentials flow, HMAC-SHA256 webhook verification (`hmac.compare_digest`), REST vs. GraphQL vs. gRPC vs. WebSockets vs. Webhooks vs. Polling | `docs.python.org/3/library/hmac`, `base64`, `hashlib`, `requests` |
| [x] | `03_apis_pagination_and_incremental_sync.ipynb` | Why APIs paginate, Offset/Limit pagination & live-data drift pitfall, Cursor/Keyset pagination with lazy generators (`max_pages`/`seen_cursors`), filtering, watermark-based incremental sync (`updated_since`) & idempotent upserts | `docs.python.org/3/library/urllib.parse`, `datetime`, `requests` |
| [x] | `04_apis_resilience_rate_limits_and_serving.ipynb` | Timeouts `(connect, read)`, retryable vs. non-retryable status codes, rate limits (`429`/`Retry-After`), exponential backoff + full jitter, `Idempotency-Key` safe retries, Dead-Letter Queues (DLQ), building & serving JSON APIs (`http.server` + FastAPI conceptual blueprint), debugging checklist | `docs.python.org/3/library/http.server`, `uuid`, `random`, `requests` |

---

## How to Kick Off Wave 1 in the Next Step

Once PR #1 is merged into `develop`, ask the **Coordinator** to run Wave 1:
1. Create `feat/module-01-fundamentals` from `develop`.
2. Launch parallel `python-expert` subagents for `01–02`, `03–04`, `05–06`, and `07` using `.agent/agents/python-expert.md`.
3. Run `notebook-reviewer` on all 7 notebooks.
4. Update `notebooks/README.md` and check off Wave 1 in this plan, then open a PR into `develop`.

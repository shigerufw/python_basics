# Python Basics Curriculum Syllabus

This syllabus maps every planned lesson notebook (**9 modules, 46 notebooks**) to:
1. The [Official Python 3 Documentation](https://docs.python.org/3/)
2. [Python Land Tutorial](https://python.land/python-tutorial) *(excluding Data Science)*
3. Relevant reference folders in [`shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets)
4. Legacy notebooks in `notebooks/legacy/` to consolidate and modernize

For the full parallel execution plan, detailed subtopics, and progress tracking, see [`docs/notebook-creation-plan.md`](notebook-creation-plan.md).

Every notebook includes **verbose what/why/how explanations**, **progressive runnable examples**, **common pitfalls**, and **2–3 practice exercises with solutions**.

---

## Module 01 — Fundamentals (`notebooks/01_fundamentals/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_python_intro_repl_and_comments.ipynb` | [Whetting Your Appetite](https://docs.python.org/3/tutorial/appetite.html) | `python.land` (Intro, REPL, Comments, Zen) | — |
| 02 | `02_print_and_input.ipynb` | [`print()`](https://docs.python.org/3/library/functions.html#print), [`input()`](https://docs.python.org/3/library/functions.html#input) | `python.land` (`print()`) | — |
| 03 | `03_variables_types_and_mutability.ipynb` | [Data Model](https://docs.python.org/3/reference/datamodel.html) | `python.land` (Variable), `Mutable`, `Idempotence` | — |
| 04 | `04_numbers_and_arithmetic.ipynb` | [Numbers](https://docs.python.org/3/tutorial/introduction.html#numbers), [`math`](https://docs.python.org/3/library/math.html) | `python.land` (Integer, Float), `Python-Ints` | — |
| 05 | `05_booleans_and_operators.ipynb` | [Truth Value Testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing) | `python.land` (Booleans & Operators) | — |
| 06 | `06_strings_and_slicing.ipynb` | [Text](https://docs.python.org/3/tutorial/introduction.html#text), [String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods) | `python.land` (Strings), `Python-Strings`, `Slicing` | — |
| 07 | `07_string_formatting.ipynb` | [Fancier Output Formatting](https://docs.python.org/3/tutorial/inputoutput.html#fancier-output-formatting) | `String-Formatting`, `String Interpolation` | — |

---

## Module 02 — Data Structures (`notebooks/02_data_structures/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_lists_basics_and_methods.ipynb` | [More on Lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) | `python.land` (List), `Python-Lists` | `02 - Listas - básicos.ipynb`, `02 - Listas - Review.ipynb` |
| 02 | `02_two_dimensional_lists.ipynb` | [Nested List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#nested-list-comprehensions) | `Python-Lists` | `02 - Listas - Two dimensional lists( Arrays).ipynb` |
| 03 | `03_tuples_and_namedtuples.ipynb` | [Tuples](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences), [`namedtuple`](https://docs.python.org/3/library/collections.html#collections.namedtuple) | `python.land` (Tuple), `NamedTuples` | `02 - Conjuntos, Tuplas e Dicionários.ipynb` |
| 04 | `04_sets_and_frozensets.ipynb` | [Sets](https://docs.python.org/3/tutorial/datastructures.html#sets) | `python.land` (Set) | `02 - Conjuntos, Tuplas e Dicionários.ipynb`, `02 - Estudo, conjunto tuplas e dicionarios.ipynb` |
| 05 | `05_dictionaries.ipynb` | [Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) | `python.land` (Dictionary), `Python-Dicts` | `02 - Conjuntos, Tuplas e Dicionários.ipynb`, `02 - Estudo, conjunto tuplas e dicionarios.ipynb` |

---

## Module 03 — Control Flow (`notebooks/03_control_flow/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_conditionals_and_match.ipynb` | [`if`](https://docs.python.org/3/tutorial/controlflow.html#if-statements), [`match`](https://docs.python.org/3/tutorial/controlflow.html#match-statements) | `python.land` (Conditionals, `pass`), `Python-Conditionals` | — |
| 02 | `02_for_loops_and_range.ipynb` | [`for`](https://docs.python.org/3/tutorial/controlflow.html#for-statements), [`range`](https://docs.python.org/3/tutorial/controlflow.html#the-range-function) | `python.land` (For-loop, Range), `Python-Loops` | — |
| 03 | `03_while_loops_and_loop_control.ipynb` | [`break`/`continue`/`else`](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements) | `python.land` (While-loop), `For_Else` | — |
| 04 | `04_comprehensions.ipynb` | [List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions) | `python.land` (List Comprehension), `List_Comp` | `03 - Comprehensions.ipynb`, `03- Comprehensions.ipynb`, `03 - List Comprehension.ipynb` |

---

## Module 04 — Functions & Functional Programming (`notebooks/04_functions_and_functional/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_functions_basics_and_docstrings.ipynb` | [Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions) | `python.land` (Functions, Docstrings), `Python-Functions` | `03 - Funções.ipynb` |
| 02 | `02_advanced_arguments.ipynb` | [More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions) | `python.land` (Advanced Functions) | — |
| 03 | `03_scope_and_namespaces.ipynb` | [Scopes and Namespaces](https://docs.python.org/3/tutorial/classes.html#python-scopes-and-namespaces) | `Scope` | — |
| 04 | `04_lambda_map_filter_reduce.ipynb` | [Lambda](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions), [`functools.reduce`](https://docs.python.org/3/library/functools.html#functools.reduce) | `FC_Functions` | `03 - List Comprehension , Funções Lambda.ipynb`, `03 - Map, Filter , Reduce.ipynb` |
| 05 | `05_closures_and_decorators.ipynb` | [Decorator](https://docs.python.org/3/glossary.html#term-decorator), [`functools.wraps`](https://docs.python.org/3/library/functools.html#functools.wraps) | `Closures`, `Decorators`, `Python-Decorator-Arguments`, `Memoization` | — |
| 06 | `06_iterators_and_generators.ipynb` | [Iterators](https://docs.python.org/3/tutorial/classes.html#iterators), [Generators](https://docs.python.org/3/tutorial/classes.html#generators) | `python.land` (Iterator), `Generators` | `03 - Generators.ipynb` |

---

## Module 05 — Object-Oriented Programming (`notebooks/05_object_oriented/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_classes_objects_and_constructors.ipynb` | [Classes](https://docs.python.org/3/tutorial/classes.html) | `python.land` (Classes, Constructors), `Object-Oriented` | `03 - Orientado a objetos - Classes.ipynb`, `03 - classes.ipynb`, `03 - Classes  Test.ipynb` |
| 02 | `02_methods_and_properties.ipynb` | [`classmethod`](https://docs.python.org/3/library/functions.html#classmethod), [`staticmethod`](https://docs.python.org/3/library/functions.html#staticmethod), [`property`](https://docs.python.org/3/library/functions.html#property) | `Object-Oriented` | `03 - classes pt 2 a vingança.ipynb` |
| 03 | `03_inheritance_and_composition.ipynb` | [Inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance) | `python.land` (Inheritance), `Object-Oriented` | — |
| 04 | `04_dunder_methods_and_dataclasses.ipynb` | [Special Method Names](https://docs.python.org/3/reference/datamodel.html#special-method-names), [`dataclasses`](https://docs.python.org/3/library/dataclasses.html) | `Str_Repr`, `Object-Oriented` | — |

---

## Module 06 — Errors, Context Managers & File / Data Processing (`notebooks/06_errors_and_files/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_exceptions_and_eafp.ipynb` | [Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) | `python.land` (Try Except), `Exceptions`, `EAFP` | — |
| 02 | `02_files_and_pathlib.ipynb` | [Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files), [`pathlib`](https://docs.python.org/3/library/pathlib.html) | `python.land` (Files), `Python-Files` | `04 - arquivos.ipynb` |
| 03 | `03_context_managers.ipynb` | [`contextlib`](https://docs.python.org/3/library/contextlib.html) | `Python-Context-Managers` | — |
| 04 | `04_csv_and_json.ipynb` | [`csv`](https://docs.python.org/3/library/csv.html), [`json`](https://docs.python.org/3/library/json.html) | `python.land` (CSV, JSON), `Python-CSV`, `Python-JSON` | — |

---

## Module 07 — Modules, Project Structure & Core Stdlib (`notebooks/07_modules_and_stdlib/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_modules_packages_and_imports.ipynb` | [Modules](https://docs.python.org/3/tutorial/modules.html) | `python.land` (Modules, Packages), `Python-Imports` | `04 - Modulos.ipynb` |
| 02 | `02_venvs_and_package_management.ipynb` | [Virtual Environments](https://docs.python.org/3/tutorial/venv.html) | `python.land` (Venvs / pip / uv / pyenv), `.env` management | — |
| 03 | `03_makefiles_and_project_automation.ipynb` | — | [Makefile Tutorial](https://makefiletutorial.com/) | — |
| 04 | `04_os_and_subprocess.ipynb` | [`os`](https://docs.python.org/3/library/os.html), [`subprocess`](https://docs.python.org/3/library/subprocess.html) | `python.land` (Operating System, Subprocess) | — |
| 05 | `05_datetime_and_random.ipynb` | [`datetime`](https://docs.python.org/3/library/datetime.html), [`random`](https://docs.python.org/3/library/random.html) | `Datetime`, `Python-Future-Date`, `Python-Random` | — |
| 06 | `06_collections_and_itertools.ipynb` | [`collections`](https://docs.python.org/3/library/collections.html), [`itertools`](https://docs.python.org/3/library/itertools.html) | `Combinations-Permutations` | — |
| 07 | `07_regular_expressions.ipynb` | [`re`](https://docs.python.org/3/library/re.html) | `Python-Regular-Expressions`, `Regular-Expressions` | — |
| 08 | `08_logging_and_unittest.ipynb` | [`logging`](https://docs.python.org/3/library/logging.html), [`unittest`](https://docs.python.org/3/library/unittest.html) | `Logging-Basics`, `Logging-Advanced`, `Python-Unit-Testing` | — |

---

## Module 08 — Concurrency & Practical Python (`notebooks/08_concurrency_and_practical/`)

| # | Planned Notebook | Official Python 3 Docs | `python.land` & `code_snippets` | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_concurrency_gil_and_threading.ipynb` | [`threading`](https://docs.python.org/3/library/threading.html), [`concurrent.futures`](https://docs.python.org/3/library/concurrent.futures.html) | `python.land` (GIL, Threading) | — |
| 02 | `02_multiprocessing_and_asyncio.ipynb` | [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html), [`asyncio`](https://docs.python.org/3/library/asyncio.html) | `python.land` (Multiprocessing) | — |
| 03 | `03_sqlite_databases.ipynb` | [`sqlite3`](https://docs.python.org/3/library/sqlite3.html) | `Python-SQLite` | — |
| 04 | `04_web_scraping_requests_bs4.ipynb` | — | `BeautifulSoup` | `01 - Requests  - BS4 - lxml.ipynb` |

---

## Module 09 — Other Topics: APIs Mastery (`notebooks/09_other_topics/`)

| # | Planned Notebook | Official Python 3 Docs | Additional References | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_apis_http_methods_and_status_codes.ipynb` | [`http.server`](https://docs.python.org/3/library/http.server.html), [`http.HTTPStatus`](https://docs.python.org/3/library/http.html#http.HTTPStatus) | `requests`, REST & HTTP design | — |
| 02 | `02_apis_authentication_and_protocols.ipynb` | [`hmac`](https://docs.python.org/3/library/hmac.html), [`base64`](https://docs.python.org/3/library/base64.html), [`hashlib`](https://docs.python.org/3/library/hashlib.html) | OAuth 2.0, JWT, HMAC webhooks, REST/GraphQL/gRPC/WebSockets | — |
| 03 | `03_apis_pagination_and_incremental_sync.ipynb` | [`urllib.parse`](https://docs.python.org/3/library/urllib.parse.html), [`datetime`](https://docs.python.org/3/library/datetime.html) | Offset vs. Cursor pagination, Watermark incremental sync | — |
| 04 | `04_apis_resilience_rate_limits_and_serving.ipynb` | [`http.server`](https://docs.python.org/3/library/http.server.html), [`uuid`](https://docs.python.org/3/library/uuid.html), [`random`](https://docs.python.org/3/library/random.html) | Timeouts, `429` backoff + jitter, Idempotency keys, DLQ, API serving | — |

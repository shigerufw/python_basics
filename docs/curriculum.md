# Python Basics Curriculum Syllabus

This syllabus maps every planned lesson notebook to:
1. The [Official Python 3 Documentation](https://docs.python.org/3/)
2. Relevant reference folders in [`shigerufw/code_snippets`](https://github.com/shigerufw/code_snippets)
3. Legacy notebooks in `notebooks/legacy/` to consolidate and modernize

Every notebook includes **concept explanations**, **runnable examples**, and **2–3 practice exercises with solutions**.

---

## Module 01 — Fundamentals (`notebooks/01_fundamentals/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_numbers_and_booleans.ipynb` | [An Informal Introduction — Numbers](https://docs.python.org/3/tutorial/introduction.html#numbers), [Numeric Types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex) | `Python-Ints` | — |
| 02 | `02_strings_and_slicing.ipynb` | [Text](https://docs.python.org/3/tutorial/introduction.html#text), [String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods) | `Python-Strings`, `Slicing` | — |
| 03 | `03_string_formatting.ipynb` | [Fancier Output Formatting](https://docs.python.org/3/tutorial/inputoutput.html#fancier-output-formatting) | `String-Formatting`, `String Interpolation` | — |
| 04 | `04_variables_types_and_mutability.ipynb` | [Data Model](https://docs.python.org/3/reference/datamodel.html), [Built-in Functions](https://docs.python.org/3/library/functions.html) | `Mutable`, `Idempotence` | — |

---

## Module 02 — Data Structures (`notebooks/02_data_structures/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_lists_basics_and_methods.ipynb` | [More on Lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) | `Python-Lists`, `Slicing` | `02 - Listas - básicos.ipynb`, `02 - Listas - Review.ipynb` |
| 02 | `02_two_dimensional_lists.ipynb` | [Nested List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#nested-list-comprehensions) | `Python-Lists` | `02 - Listas - Two dimensional lists( Arrays).ipynb` |
| 03 | `03_tuples_and_namedtuples.ipynb` | [Tuples and Sequences](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences), [`collections.namedtuple`](https://docs.python.org/3/library/collections.html#collections.namedtuple) | `NamedTuples`, `Python-Lists` | `02 - Conjuntos, Tuplas e Dicionários.ipynb` |
| 04 | `04_sets.ipynb` | [Sets](https://docs.python.org/3/tutorial/datastructures.html#sets) | `Python-Lists` | `02 - Conjuntos, Tuplas e Dicionários.ipynb`, `02 - Estudo, conjunto tuplas e dicionarios.ipynb` |
| 05 | `05_dictionaries.ipynb` | [Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) | `Python-Dicts` | `02 - Conjuntos, Tuplas e Dicionários.ipynb`, `02 - Estudo, conjunto tuplas e dicionarios.ipynb` |

---

## Module 03 — Control Flow (`notebooks/03_control_flow/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_conditionals.ipynb` | [`if` Statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements), [`match` Statements](https://docs.python.org/3/tutorial/controlflow.html#match-statements) | `Python-Conditionals` | — |
| 02 | `02_loops_and_for_else.ipynb` | [`for` Statements](https://docs.python.org/3/tutorial/controlflow.html#for-statements), [`break`/`continue`/`else`](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements) | `Python-Loops`, `For_Else` | — |
| 03 | `03_comprehensions.ipynb` | [List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions) | `List_Comp` | `03 - Comprehensions.ipynb`, `03- Comprehensions.ipynb`, `03 - List Comprehension.ipynb` |

---

## Module 04 — Functions & Functional Programming (`notebooks/04_functions_and_functional/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_functions_and_arguments.ipynb` | [Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions) | `Python-Functions` | `03 - Funções.ipynb` |
| 02 | `02_scope_legb.ipynb` | [Python Scopes and Namespaces](https://docs.python.org/3/tutorial/classes.html#python-scopes-and-namespaces) | `Scope` | — |
| 03 | `03_lambda_map_filter_reduce.ipynb` | [Lambda Expressions](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions), [`functools.reduce`](https://docs.python.org/3/library/functools.html#functools.reduce) | `FC_Functions` | `03 - List Comprehension , Funções Lambda.ipynb`, `03 - Map, Filter , Reduce.ipynb` |
| 04 | `04_closures_and_decorators.ipynb` | [Glossary — Decorator](https://docs.python.org/3/glossary.html#term-decorator), [`functools.wraps`](https://docs.python.org/3/library/functools.html#functools.wraps) | `Closures`, `Decorators`, `Python-Decorator-Arguments`, `Memoization` | — |
| 05 | `05_iterators_and_generators.ipynb` | [Iterators](https://docs.python.org/3/tutorial/classes.html#iterators), [Generators](https://docs.python.org/3/tutorial/classes.html#generators) | `Generators` | `03 - Generators.ipynb` |

---

## Module 05 — Object-Oriented Programming (`notebooks/05_object_oriented/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_classes_and_instances.ipynb` | [Classes](https://docs.python.org/3/tutorial/classes.html) | `Object-Oriented` | `03 - Orientado a objetos - Classes.ipynb`, `03 - classes.ipynb`, `03 - Classes  Test.ipynb` |
| 02 | `02_methods_and_inheritance.ipynb` | [Inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance), [`classmethod`](https://docs.python.org/3/library/functions.html#classmethod), [`staticmethod`](https://docs.python.org/3/library/functions.html#staticmethod) | `Object-Oriented` | `03 - classes pt 2 a vingança.ipynb` |
| 03 | `03_dunder_methods_and_properties.ipynb` | [Special Method Names](https://docs.python.org/3/reference/datamodel.html#special-method-names), [`property`](https://docs.python.org/3/library/functions.html#property) | `Object-Oriented`, `Str_Repr` | — |

---

## Module 06 — Errors, Context Managers & File I/O (`notebooks/06_errors_and_files/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_exceptions_and_eafp.ipynb` | [Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) | `Exceptions`, `EAFP` | — |
| 02 | `02_files_and_context_managers.ipynb` | [Reading and Writing Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files), [`contextlib`](https://docs.python.org/3/library/contextlib.html) | `Python-Files`, `Python-Context-Managers` | `04 - arquivos.ipynb` |
| 03 | `03_csv_and_json.ipynb` | [`csv`](https://docs.python.org/3/library/csv.html), [`json`](https://docs.python.org/3/library/json.html) | `Python-CSV`, `Python-JSON` | — |

---

## Module 07 — Modules & Standard Library (`notebooks/07_modules_and_stdlib/`)

| # | Planned Notebook | Official Python 3 Docs | `code_snippets` Reference | Legacy Reference |
|---|---|---|---|---|
| 01 | `01_modules_and_imports.ipynb` | [Modules](https://docs.python.org/3/tutorial/modules.html) | `Python-Imports` | `04 - Modulos.ipynb` |
| 02 | `02_datetime_and_random.ipynb` | [`datetime`](https://docs.python.org/3/library/datetime.html), [`random`](https://docs.python.org/3/library/random.html) | `Datetime`, `Python-Future-Date`, `Python-Random` | — |
| 03 | `03_itertools_and_collections.ipynb` | [`itertools`](https://docs.python.org/3/library/itertools.html), [`collections`](https://docs.python.org/3/library/collections.html) | `Combinations-Permutations` | — |
| 04 | `04_regular_expressions.ipynb` | [`re`](https://docs.python.org/3/library/re.html) | `Python-Regular-Expressions`, `Regular-Expressions` | — |
| 05 | `05_logging_and_unittest.ipynb` | [`logging`](https://docs.python.org/3/library/logging.html), [`unittest`](https://docs.python.org/3/library/unittest.html) | `Logging-Basics`, `Logging-Advanced`, `Python-Unit-Testing` | — |
| 06 | `06_sqlite_and_web_scraping.ipynb` | [`sqlite3`](https://docs.python.org/3/library/sqlite3.html) | `Python-SQLite`, `BeautifulSoup` | `01 - Requests  - BS4 - lxml.ipynb` |

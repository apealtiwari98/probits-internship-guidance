# Week 1: Essentials

## Goal

Get comfortable with the everyday tools of a Python backend developer. By Friday
you should be able to write a small Python program, add type hints that pass a
type checker, manage its dependencies, keep it clean with a linter and
formatter, and ship it through git on your own.

## Outcomes

By the end of the week you can:

- Set up a Python environment and run code from the terminal and your editor.
- Write programs using Python's core building blocks: variables, control flow,
  functions, collections, files, exceptions, modules and simple classes.
- Add type hints to your code and fix what `mypy` reports.
- Create a project with `pyproject.toml`, add third-party packages, and explain
  what a virtual environment and a lock file are for.
- Use git daily: commit, push, branch, open a pull request, resolve a conflict.
- Lint and format code with `ruff`.

## Schedule at a glance

| Day | Topic | Hands-on |
|-----|-------|----------|
| Monday | Setup, git basics, language basics (part 1) | Create your internship repo, commit each exercise |
| Tuesday | Language basics (part 2) | Exercises, committed and pushed |
| Wednesday | Language basics continued: types | Type-hint Monday's and Tuesday's exercises |
| Thursday | Packages and package management, git workflow | Start the mini-project on a branch |
| Friday | Linting and code formatters, mini-project, video, MCQ | Open a pull request for the mini-project |

Every day: push your work and post your Slack update, as described in the
[intern daily workflow](../../../intern_daily_workflow.md).

## Day by day

### Monday: setup, git basics, language basics (part 1)

Topics:

- Environment setup: install Python and `uv`, install VS Code with the Python
  extension, get repo access.
- Git basics: `clone`, `status`, `add`, `commit`, `push`, reading `git log`.
- Variables and built-in types (`int`, `float`, `str`, `bool`, `None`).
- Control flow: `if`, `for`, `while`.
- Functions: arguments, return values, default arguments.

Practice:

- Create your internship repository following the
  [intern daily workflow](../../../intern_daily_workflow.md).
- Solve a handful of small exercises (for example: FizzBuzz, temperature
  converter, counting vowels in a string) and commit each one separately.

### Tuesday: language basics (part 2)

Topics:

- Collections: lists, tuples, dictionaries, sets.
- Comprehensions and common string methods.
- Reading and writing files.
- Exceptions: `try`, `except`, raising your own.
- Modules and imports: splitting code across files.
- Basic classes: attributes, methods, `__init__`.

Practice:

- Read a text file and report the ten most common words.
- Model something simple as a class (for example a to-do item or a bank
  account) and handle bad input with exceptions.

### Wednesday: language basics continued, types

Topics:

- Why type hints: catching mistakes early, readable function signatures.
- Annotating variables, function arguments and return values.
- `Optional` and unions (`str | None`), `list[str]`, `dict[str, int]`.
- Generics at a basic level.
- Structured data with `dataclass` and `TypedDict`.
- Running `mypy` and reading its errors.

Practice:

- Go back to Monday's and Tuesday's exercises and add type hints until `mypy`
  passes with no errors.
- Write down in your README two bugs or surprises that type checking revealed.

### Thursday: packages, package management, git workflow

Topics:

- What a package is; the standard library versus third-party packages.
- `pip` and `venv`: what they do and why isolation matters.
- `uv` as the day-to-day tool: `uv init`, `uv add`, `uv run`.
- `pyproject.toml`, version pinning and lock files.
- Project layout and how imports resolve.
- Git continued: branches, pull requests, merge conflicts, `.gitignore`.

Practice:

- Create a project with `uv`, add one third-party package and use it.
- Create a branch, make a deliberate conflict with `main`, and resolve it.
- Start the mini-project (below) on its own branch.

### Friday: linting, code formatters, wrap-up

Topics:

- What linters and formatters are, and why teams use them.
- `ruff check` and `ruff format`; configuring them in `pyproject.toml`.
- Running them automatically in VS Code every time a file is saved (see
  [VS Code setup](#vs-code-setup-run-checks-on-save) below).

Practice:

- Set up VS Code as described below and confirm a badly formatted file fixes
  itself when you save it.
- Run `ruff` across everything you wrote this week and fix what it reports.
- Finish the mini-project and open a pull request.
- Record your video and take the MCQ.

## VS Code setup: run checks on save

Once you understand what `ruff` and `mypy` do from the terminal, let the editor
run them for you so problems show up as you type and formatting is never a
manual step.

Install these extensions:

- **Python** (`ms-python.python`)
- **Ruff** (`charliermarsh.ruff`): linting and formatting
- **Mypy Type Checker** (`ms-python.mypy-type-checker`): type errors shown
  inline

Add `.vscode/settings.json` to your internship repository and commit it, so the
setup travels with the repo:

```json
{
  "files.autoSave": "onFocusChange",
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "always",
      "source.organizeImports.ruff": "always"
    }
  }
}
```

What each setting does:

- `files.autoSave: "onFocusChange"` saves a file whenever you click away from
  it. Use this mode and not `afterDelay`: VS Code skips format-on-save for
  files saved after a delay.
- `editor.formatOnSave` runs `ruff format` on every save.
- `source.fixAll.ruff` applies the lint fixes `ruff` considers safe, and
  `source.organizeImports.ruff` sorts imports. `"always"` makes them run on
  auto-saves as well as when you press save yourself.
- The Mypy extension needs no settings; it re-checks a file each time it is
  saved and underlines type errors.

Optionally add `.vscode/extensions.json` so VS Code offers to install the same
extensions for anyone who opens the repo:

```json
{
  "recommendations": [
    "ms-python.python",
    "charliermarsh.ruff",
    "ms-python.mypy-type-checker"
  ]
}
```

The editor is a convenience, not the check itself: still run `ruff check`,
`ruff format --check` and `mypy` from the terminal before you open a pull
request.

## Mini-project

Build a small command-line tool. A good default: fetch data from a public API
and print a short summary of it. You may propose a different idea to your
mentor.

It is finished when:

- It uses at least one third-party package, declared in `pyproject.toml`.
- Every function has type hints and `mypy` passes.
- `ruff check` and `ruff format --check` report nothing.
- It has a README explaining what it does and how to run it.
- It is delivered as a pull request in your internship repository.

## Deliverables

Due Friday:

1. **Mini-project pull request** in your internship repository.
2. **Video** of the things you learned this week: explain them in your own words
   and demo the mini-project. Send it to your mentor.
3. **MCQ** covering the week's topics.

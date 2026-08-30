# CI/CD Simple

A simple Python project for learning the basic concepts of **Continuous Integration (CI)** with GitHub Actions.

## Contents

This project covers:

* Linting
* Testing
* Test Coverage
* Matrix Strategy
* CI Quality Gates

---

## Commands

### 1. Lint

Linting performs **static code analysis** to detect code-quality issues, formatting problems, unused imports, and other suspicious code.

Common Python linting tools:

```bash
ruff check .
```

```bash
flake8 .
```

In this project:

```bash
ruff check .
```

### 2. Test

Run tests with `pytest`:

```bash
pytest
```

### 3. Test Coverage

Coverage measures **how much of the source code is executed by the tests**.

Check test coverage for the `calculator` module:

```bash
pytest --cov=calculator
```

Example:

```text
Name                Stmts   Miss   Cover
-----------------------------------------
calculator.py          20      4      80%
-----------------------------------------
TOTAL                  20      4      80%
```

Require test coverage to be at least **80%**:

```bash
pytest --cov=calculator --cov-fail-under=80
```

If coverage is below 80%, the CI job fails.

---

## Lint vs. Test vs. Coverage

| Tool         | Question                                       |
| ------------ | ---------------------------------------------- |
| **Lint**     | Is the code statically clean and well-written? |
| **Test**     | Does the code behave correctly?                |
| **Coverage** | How much of the code is exercised by tests?    |

Typical commands:

```bash
# Static code quality
ruff check .

# Run tests
pytest

# Run tests and measure coverage
pytest --cov=calculator

# Require at least 80% coverage
pytest --cov=calculator --cov-fail-under=80
```

---

## Where Does the Name "Lint" Come From?

The term comes from the Unix program **lint**, developed at Bell Labs in the 1970s to analyze C source code and find suspicious constructs and programming errors.

The name is metaphorical:

```text
lint       = small bits of fluff or dust on clothing
code lint  = small problems or "dirt" in your code
```

From this came:

* **lint** — check code for problems
* **linter** — a tool that performs linting
* **linting** — the process of checking code

---

## Idea of CI

CI acts as an automated **quality gate** for code changes.

```text
                    Code
                      │
                      ▼
            ┌──── Quality Gate ────┐
            │                      │
            │  Lint                │
            │  Tests               │
            │  Coverage            │
            │  Type Check          │
            │  Security Check      │
            │  Build               │
            │                      │
            └──────────┬───────────┘
                       │
                  All checks pass?
                     /     \
                   YES      NO
                    │        │
                    ▼        ▼
                    ✅       ❌
```

The basic idea is:

```text
Code Change
    ↓
Automated Checks
    ↓
Everything Passes?
    ↓
Safe to Merge
```

---

## Current CI Structure

This project uses a **Python version matrix** to test the code against multiple Python versions.

```text
                      git push
                          │
                          ▼
                    GitHub Actions
                          │
            ┌─────────────┼─────────────┐
            │             │             │
            ▼             ▼             ▼
       Python 3.11   Python 3.12   Python 3.13
            │             │             │
            ▼             ▼             ▼
           Ruff          Ruff          Ruff
            │             │             │
            ▼             ▼             ▼
          pytest        pytest        pytest
            │             │             │
            ▼             ▼             ▼
         coverage      coverage      coverage
            │             │             │
            └─────────────┼─────────────┘
                          │
                          ▼
                      ALL PASS
                          │
                          ▼
                          ✅
```

The matrix strategy ensures that the project works correctly across multiple supported Python versions.

---

## CI Pipeline Summary

```text
git push / pull request
          │
          ▼
    GitHub Actions
          │
          ▼
   Python Matrix
   3.11 / 3.12 / 3.13
          │
          ▼
      Ruff Check
          │
          ▼
        pytest
          │
          ▼
      Coverage ≥ 80%
          │
          ▼
       PASS / FAIL
```

The goal is simple:

> **Every code change must pass automated quality checks before it is considered safe to merge.**

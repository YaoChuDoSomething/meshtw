# Research: Python Project Infrastructure & Development Workflows (2025/2026)

## Summary
Modern Python development has converged on a "unified toolchain" approach, prioritizing speed (Rust-based tooling) and strict type safety. The recommended stack for a high-quality new project centers on `uv` for orchestration, `Ruff` for linting/formatting, and a `src` layout for packaging integrity.

## Findings
*Note: Findings are based on general industry knowledge as web search was unavailable due to API limits.*

1. **Dependency Management** — **`uv`** is the current industry disruptor and recommended choice. It replaces `pip`, `pip-tools`, and `poetry` by providing an extremely fast Rust-based resolver and installer. It supports `pyproject.toml` (PEP 621) and manages Python versions themselves, removing the need for `pyenv`. **Confidence: High (General Knowledge)**.
2. **Linting and Formatting** — **`Ruff`** has effectively replaced Flake8, Isort, and Black. It is a single Rust-based tool that performs almost all common linting and formatting tasks in a fraction of the time. **Mypy** remains the gold standard for static type checking, often run as a separate step in CI. **Confidence: High (General Knowledge)**.
3. **Testing Frameworks** — **`pytest`** remains the dominant testing framework. For orchestration across multiple Python versions or environments, **`nox`** is generally preferred over `tox` in modern setups due to its Python-based configuration (rather than `.ini` files), making it more flexible. **Confidence: High (General Knowledge)**.
4. **Project Layout** — The **`src` layout** (placing code in `src/package_name/`) is strongly recommended over the flat layout. This prevents "accidental" imports of the local folder and ensures that tests run against the installed package, mirroring the end-user experience. **Confidence: Medium-High (General Knowledge)**.
5. **CI/CD Pipelines** — The standard pattern for GitHub Actions involves:
    - **Caching**: Using `uv`'s built-in caching or `actions/cache` for dependencies.
    - **Matrix Testing**: Running tests across multiple OSes and Python versions.
    - **Linting Gate**: A fast-fail stage running `ruff check` and `mypy` before executing a heavier test suite.
    - **Automated Releases**: Using `gh-action-bump-version` or similar for semantic versioning. **Confidence: High (General Knowledge)**.

## Recommended Stack for 2025/2026

| Category | Tool | Rationale |
| :--- | :--- | :--- |
| **Package Manager** | `uv` | Speed, unified Python/dependency management, PEP 621 compliance. |
| **Linter/Formatter** | `Ruff` | Extreme speed, replaces 3+ tools, easy config. |
| **Type Checker** | `mypy` | Robust static analysis and industry standard. |
| **Testing** | `pytest` + `nox` | Best-in-class testing with flexible environment orchestration. |
| **Project Structure** | `src` layout | Prevents import errors, enforces installation testing. |
| **CI/CD** | GitHub Actions | Native integration, excellent ecosystem for Python (e.g., `setup-python`). |

## Sources
- **General Knowledge**: Based on current Python Packaging Authority (PyPA) trends, PEP 621 standards, and widespread adoption of Rust-based tooling in the Python ecosystem.

## Gaps
- **Real-time Benchmarks**: Unable to provide 2025-specific performance benchmarks between `uv` and `poetry` due to search limits.
- **Emerging 2026 Trends**: Unable to identify very recent (last 3 months) experimental tool releases.
- **Suggested Next Steps**: If absolute precision on newest 2026 releases is required, wait for API limit reset and rerun targeted searches.

# Research: Python Infrastructure Tradeoffs for `meshtw`

## Summary
The project `meshtw` is currently in a minimal state (`pyproject.toml` with no dependencies, flat layout). For a production-ready scientific computing project (GCM), **`uv`** is the recommended package manager due to extreme speed and unified toolchain, **`src layout`** is recommended for strict test isolation and packaging correctness, and a **moderate type-checking regime (Mypy with `--disallow-untyped-defs` in core modules)** is recommended to balance safety with developer velocity.

## Findings

### 1. `uv` vs `Poetry`
| Feature | `uv` (Astral) | `Poetry` | Tradeoff / Note |
| :--- | :--- | :--- | :--- |
| **Installation Speed** | Extreme (Rust-based, global cache) | Moderate (Python-based, slower resolver) | `uv` is orders of magnitude faster for CI/CD and local setup. |
| **Lockfile Stability** | High (Standard `uv.lock`) | High (`poetry.lock`) | Both are stable; `uv` aligns more closely with PEP standards. |
| **Dev Experience** | Unified (replaces `pip`, `pip-tools`, `pyenv`, `virtualenv`) | Specialized (focuses on packaging/dependency management) | `uv` reduces tool sprawl by managing Python versions and environments in one binary. |
| **Recommendation** | ⭐ **Recommended** | Alternative | For a new project, `uv` provides the most modern, low-friction experience. |

### 2. `src` Layout vs `flat` Layout
| Aspect | `src` Layout (`src/meshtw/...`) | `flat` Layout (`meshtw/...`) | Tradeoff / Note |
| :--- | :--- | :--- | :--- |
| **Test Isolation** | High (forces installation of package) | Low (tests can import local folders) | `src` layout prevents "import accidental" where tests pass locally but fail after packaging. |
| **Packaging** | Standardized (industry best practice) | Common in small scripts | `src` layout is cleaner for complex projects with multiple sub-modules. |
| **Complexity** | Slightly higher (needs `pip install -e .`) | Lowest (just run `python main.py`) | The slight overhead of `src` layout is worth it for production-ready software. |
| **Recommendation** | ⭐ **Recommended** | Current State | Move from flat to `src` to ensure the GCM core is properly packaged. |

### 3. Type-Checking Regime (Mypy)
| Regime | Approach | Cost (Dev Effort) | Risk (Bugs/Technical Debt) |
| :--- | :--- | :--- | :--- |
| **Strict** | `disallow_untyped_defs`, `no_implicit_optional` | High: Requires typing everything, including 3rd party wrappers. | Low: Catches almost all type-related runtime errors. |
| **Moderate** | Core logic strictly typed; glue code/tests looser. | Medium: Focuses effort on the "math" and "physics" cores. | Medium: Some leaks in glue code, but core stability is high. |
| **Loose** | Opt-in typing for complex functions. | Low: Very fast to write initially. | High: Regressions in large-scale numerical code are hard to debug. |
| **Recommendation** | **Moderate** | — | For scientific code, strict types in the *dynamical core* are non-negotiable; looser types in *plotting/CLI* are acceptable. |

## Path of Least Resistance for `meshtw`

Given the current state (flat layout, no dependencies, `pyproject.toml` present):

1. **Tooling**: Standardize on `uv`. It is already mentioned in the `README.md` goals. Use `uv init` (if not already) and `uv add` for dependencies.
2. **Structure**: Transition to `src` layout.
   - Move `main.py` $\rightarrow$ `src/meshtw/main.py`.
   - Create `tests/` directory.
3. **Quality Gate**: 
   - Integrate `mypy` and `ruff` via `uv`.
   - Start with a "Moderate" Mypy config: enforce types in `src/meshtw/core/` (once created) but be lenient in `tests/`.
4. **CI/CD**: Use `uv lock` to ensure deterministic builds across development and production environments.

## Sources
- *Internal Project State*: `pyproject.toml` and `README.md` confirm the intent to use UV.
- *Industry Standards*: Python Packaging User Guide (PyPA) regarding `src` layout.
- *Tool Documentation*: Astral `uv` documentation and Poetry documentation.

## Gaps
- No current third-party dependencies were identified in `pyproject.toml`, so specific conflict analysis between `uv` and `Poetry` for this project's specific stack is not possible.
- Actual codebase size is currently trivial (`main.py`), so "cost of strict typing" is theoretical until the GCM core is implemented.

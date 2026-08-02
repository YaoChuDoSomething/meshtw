# Code Context

## Files Retrieved
1. `pyproject.toml` (lines 1-8) - Project metadata and dependencies.
2. `main.py` (lines 1-6) - Entry point.
3. `README.md` (lines 1-120) - Project goals and a detailed development roadmap.

## Key Code
### `pyproject.toml`
```toml
[project]
name = "meshtw"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.12"
dependencies = []
```

### `main.py`
```python
def main():
    print("Hello from meshtw!")

if __name__ == "__main__":
    main()
```

## Architecture
The project is currently a **skeleton**. It is initialized as a Python project using `uv` (implied by README and `.python-version`).

**Core Purpose:**
As per `README.md`, the project aims to build a **Global Atmospheric Circulation Model (GCM)** capable of switching between different numerical methods (Finite Difference, Spectral, Finite Volume).

**Planned Architecture (from Roadmap):**
- **P1: Infrastructure & Grid Design** (Coordinate systems, grid generation).
- **P2: Dynamical Core** (Leapfrog, RK3, Spectral methods, Finite Volume).
- **P3: Physics Parameterization** (Radiation, PBL, Coupling).
- **P4: Mesoscale Expansion** (Non-hydrostatic core).

## Start Here
The project is in the earliest stage of initiation. The first step for any implementation agent should be to start with **Phase P1 (基礎架構與全球網格設計)**, specifically focusing on the deliverables mentioned in milestone M1.1: `grid_generator.py` and `coordinate_transform_module`.

## Technical Baseline & Debt
- **Current State**: Boilerplate only.
- **Dependencies**: None currently defined in `pyproject.toml`.
- **Testing**: No tests implemented.
- **CI/CD**: No GitHub Actions or CI configs found.
- **Infrastructure Debt**: 
    - Lacks a project structure for modules (everything is currently at root).
    - No testing framework (pytest/unittest).
    - No linting/formatting config (ruff/black).
    - No continuous integration pipeline.

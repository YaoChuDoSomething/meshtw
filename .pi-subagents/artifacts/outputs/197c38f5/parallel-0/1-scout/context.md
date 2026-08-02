# Code Context: meshtw

## Files Retrieved
1. `pyproject.toml` (1-9) - Basic project metadata; no dependencies listed.
2. `main.py` (1-6) - Boilerplate "Hello" function.
3. `README.md` (1-100+) - High-level goals: Building a Global Circulation Model (GCM) with switchable numerical methods using UV-based Python. Includes a detailed roadmap for development (Phases P1-P4).
4. `GRIDS_C60.md` (1-30) - Conceptual requirements: Triangle meshes on a sphere (C-60 structure), focus on Taiwan's geography, restriction against using ML for GCM/NWP calculations.

## Key Code
The repository currently contains no functional implementation code.
- `main.py`:
  ```python
  def main():
      print("Hello from meshtw!")
  ```
- `pyproject.toml`:
  ```toml
  [project]
  name = "meshtw"
  version = "0.1.0"
  requires-python = ">=3.12"
  dependencies = []
  ```

## Architecture
The project is currently in a **bootstrap/conceptual stage**. 
- **Goal**: A Global Circulation Model (GCM) capable of switching between different numerical methods (Leapfrog, RK3, Spectral, Finite Volume, etc.).
- **Planned Structure**: 
    - P1: Grid design (Lat-Lon, Icosahedral) and primitive equations.
    - P2: Dynamical core implementation (Time integration, solvers).
    - P3: Physical parameterization (Radiation, PBL, etc.).
    - P4: Mesoscale extension (Non-hydrostatic).
- **Tech Stack**: Python 3.12+, UV, Ruff.

## Start Here
`README.md` and `GRIDS_C60.md` are the primary sources of truth for the project's intent. The first coding task should be implementing the grid generator defined in Milestone M1.1.

## Technical Baseline & Debt
- **Current State**: Empty shell.
- **Infrastructure Gaps**: 
    - No tests (`tests/` directory is missing).
    - No CI/CD pipelines (`.github/workflows/` is missing).
    - No linting/formatting configuration (Ruff is mentioned in `GRIDS_C60.md` but not configured).
    - No actual dependencies installed (dependencies list is empty).
- **Risks**: The project has extremely ambitious goals (GCM development) starting from a blank slate.

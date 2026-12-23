<div align="center">

# Project_Hub (SelfLearningML + Website)

**Genetic-algorithm neural car simulation in Python/Pygame alongside a static Next.js 16 project hub site.**

[![CI](https://github.com/ashishsinghbora/Project_Hub/actions/workflows/ci.yml/badge.svg)](https://github.com/ashishsinghbora/Project_Hub/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![Next.js](https://img.shields.io/badge/Next.js-16.5-000000?style=flat-square&logo=next.js&logoColor=white)](website/package.json)

[Overview](#overview) • [Architecture](#architecture) • [Simulation Quick Start](#running-the-simulation) • [Website Quick Start](#running-the-website) • [Structure](#project-structure)

</div>

---

## Overview

`Project_Hub` houses two components in one repository:
1. **SelfLearningML (`src/`):** A genetic algorithm + neural network (7→8→2) 2D car navigation simulation built with NumPy and Pygame. Cars observe 5 wall-proximity raycasts, velocity, and angle, evolving across generations with tournament selection and adaptive mutation.
2. **Project Hub Website (`website/`):** A Next.js `16.5.3` + React `19.2.4` + Tailwind CSS v4 static Markdown-backed site (`gray-matter`, `remark`, `sanitize-html`).

> **Repository hygiene note:** Checkpoints `best_gen_1.npz`–`best_gen_94.npz` and `training.db` are currently committed in the repository root, alongside a `SelfLearningML/` subdirectory and `website/`. Verify whether root-level checkpoints should move to releases or `.gitignore`.

---

## Architecture

```mermaid
flowchart LR
    subgraph Sim["SelfLearningML Simulation (src/)"]
        Env["environment.py\n(Bounded Arena)"] --> Car["car.py\n(Physics & 5 Raycast Sensors)"]
        Car --> Brain["brain.py\n(7 -> 8 -> 2 tanh NN)"]
        Brain --> Pop["population.py\n(Selection, Crossover, Adaptive Mutation)"]
        Pop --> Train["train.py / demo_train.py"]
        Train --> Store["storage.py\n(SQLite + .npz Checkpoints)"]
        Car --> GUI["main.py (Pygame GUI)"]
    end

    subgraph Web["Project Hub Website (website/)"]
        MD["Markdown Content"] --> Parser["gray-matter + remark\n+ sanitize-html"]
        Parser --> Next["Next.js 16.5.3\n(Static Build)"]
    end
```

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Simulation | Python `3.12`, NumPy `>=2.4.2`, Pygame `>=2.6.1` | `src/`, `pyproject.toml`, `uv.lock` |
| Persistence | SQLite, NumPy `.npz` | `src/storage.py`, `training.db`, `best_gen_*.npz` |
| Website | Next.js `16.5.3`, React `19.2.4`, Tailwind CSS v4, TypeScript 5 | `website/` |
| Content Pipeline | `gray-matter`, `remark`, `remark-gfm`, `remark-html`, `sanitize-html` | `website/package.json` |
| Testing / CI | pytest (`tests/`), GitHub Actions (`ci.yml`) | Python 3.12 test job |

---

## Project Structure

```text
Project_Hub/
├── .github/workflows/          # ci.yml, jekyll-gh-pages.yml, static.yml
├── src/                        # SelfLearningML package
│   ├── brain.py                # 7 -> 8 -> 2 neural network
│   ├── car.py                  # Car physics & 5 raycast sensors
│   ├── environment.py          # Arena bounds & collisions
│   ├── population.py           # Tournament selection, crossover, adaptive mutation
│   ├── storage.py              # Database & weight persistence
│   ├── demo_train.py           # Headless training demo
│   ├── train.py                # Full training loop
│   └── main.py                 # Pygame GUI simulator
├── tests/                      # Unit tests (pytest)
├── website/                    # Next.js 16.5.3 static site
├── SelfLearningML/             # Additional subdirectory
├── best_gen_1.npz .. 94.npz    # Saved generation checkpoints
├── training.db                 # SQLite training history
├── pyproject.toml              # Python project metadata (3.12)
└── requirements.txt
```

---

## Running the Simulation

### Prerequisites
- Python `3.12`

```bash
git clone https://github.com/ashishsinghbora/Project_Hub.git
cd Project_Hub

python3 -m venv .venv
source .venv/bin/activate       # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Commands

```bash
# Headless evolutionary training demo (no display required)
python -m src.demo_train

# Full training loop with database logging
python -m src.train

# Interactive Pygame GUI simulator (Arrow keys to drive manually)
python -m src.main

# Run unit tests
python -m pytest -q
```

---

## Running the Website

```bash
cd website
npm ci
npm run dev      # Local dev server
npm run build    # Production build (Next.js 16.5.3)
npm run lint     # ESLint
```

---

## Security & Maintenance

- `website/` is updated to `next@16.5.3`, `eslint-config-next@16.5.3`, and patched `cross-spawn` (**0 critical** Dependabot alerts).
- HTML generated from Markdown is filtered through `sanitize-html`.

---

## License

**License note:** No `LICENSE` file is currently committed at the repository root (previous README stated MIT); please add a `LICENSE` file to formalize licensing.

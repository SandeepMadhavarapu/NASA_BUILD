# HELIOS · Lunar energy screening study

<!-- atlas:overview -->
[![HELIOS illustrated overview](https://raw.githubusercontent.com/SandeepMadhavarapu/SandeepMadhavarapu/main/reel/helios.webp)](https://sandeepmadhavarapu.github.io/SandeepMadhavarapu/atlas/#0/7)

![Candidate / thermal screen / requirements](docs/overview-flow.svg)

[**Watch chapter ↗**](https://sandeepmadhavarapu.github.io/SandeepMadhavarapu/atlas/#0/7) · [Evidence](r5_requirements.json) · [Other projects](https://sandeepmadhavarapu.github.io/SandeepMadhavarapu/atlas/)

<details>
<summary>Screen candidate designs for energy through the lunar night.</summary>

The experimental worker compares candidate configurations. The supervisor records requirements and constraints.

**Evidence** — The worker test specifies 48 distinct candidates.

**Limits** — Independent software study. Open requirements remain unverified. No NASA affiliation or flight qualification.

**Try it** — Inspect r5_requirements.json and run python -m unittest test_r5_worker test_r5_supervisor with project dependencies.

</details>
<!-- /atlas:overview -->

The experimental worker compares candidate configurations. The supervisor records requirements and constraints. Independent software study. Open requirements remain unverified. No NASA affiliation or flight qualification.

## What runs

- [Screening models](r5_engineering.py) estimate geometry and thermal behavior from exploratory inputs.
- [Worker](r5_worker.py) enumerates candidates and supports convergence comparisons.
- [Supervisor](r5_supervisor.py) checks scenarios and selects candidates.
- [Requirements](r5_requirements.json) tracks acceptance conditions and unresolved evidence.

## Reproduce the software checks

From a Python environment with the repository dependencies installed, run from the repository root.

```bash
python -m unittest test_r5_worker test_r5_supervisor
```

The [queue test](test_r5_worker.py) expects 48 unique configurations. The supervisor fixtures use simulated values. A passing software check cannot establish material properties, nighttime delivery or flight readiness.

# ENOLOGY - Task 1 (PMS vs. Nogales-Bueno 2014)

Project applying *Prescriptive Modality Selection* (Carrizosa, Castro & Guerrero, 2026) to the grape maturity dataset and comparing results against the MPLS/PLS benchmark from Nogales-Bueno et al. (2014).

## PMS Reference
- Repository: https://github.com/joscasgom1/PMS.git
- Commit: `18b362b4ce3072cf5e87d79d109defa8eea644b0`
- Environment: Python 3.12.3 + Gurobi 11.0.3 (`external/PMS/requirements.txt`)

## Repository Layout
- `data/`: raw and processed datasets
- `docs/`: reference papers and project notes
- `external/PMS/`: clean clone of the original PMS repository (gitignored)
- `src/`: reusable source code and any editable PMS modules under `src/pms/`
- `notebooks/`: exploratory analysis and result inspection notebooks
- `scripts/`: reproducible experiment runners for Task 1
- `results/`: smoke test outputs, PMS runs, MPLS benchmark, and comparisons

## Note on Local Files
By default, `data/raw/`, `docs/papers/`, `Material-Alejandra/`, and `external/PMS/` are excluded from Git via `.gitignore`.
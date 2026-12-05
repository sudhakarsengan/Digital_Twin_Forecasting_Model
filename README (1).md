# UCLI-DT: Urban Carbon Lock-In Digital Twin
Research companion for manuscript CF-2026-196. All data are synthetic; no real city or empirical validation is represented.

## Run locally
Python 3.11 recommended. From the repository root:
```bash
python -m venv .venv
# Activate .venv using your operating system's instructions
pip install -r requirements.txt
python reproduce_revised.py
python run_ucli_dt.py --out results/original_notebook
```
The first script recalculates revised scenario results directly from the supplied panel, using trapezoidal integration. The second runs the original notebook model with the supplied original inputs. Both were executed successfully during packaging. To regenerate original synthetic inputs, use `python run_ucli_dt.py --regenerate --data regenerated_data --out results/regenerated` (do not overwrite supplied inputs).

## Contents
- `data/`: original zone, asset and history CSVs, original dictionary and workbook; revised complete panel; illustrative spatial geometry.
- `ucli_dt/`, `run_ucli_dt.py`: original notebook source, extracted without methodological changes.
- `notebooks/`: original Colab notebook (Run all regenerates original data).
- `reproduce_revised.py`: new scenario-summary reproduction script.
- `results/`: executed original model outputs and revised panel summaries/trajectories.
- `figures/`: supplied illustrative zoning map and conditional co-benefit charts.
- `docs/`: provenance and limitations.

## Important version distinction
The original notebook uses seed 2024, additive-capped mitigation and different CLII and co-benefit methods. Its results do not reproduce the revised manuscript. The revised panel reproduces the revised scenario totals, but its generator and revised Monte Carlo implementation were not supplied. Do not claim complete reproduction of the revised study. See `docs/REPRODUCIBILITY.md`.

## Citation and rights
Cite the associated manuscript using its final publication details when available. No license has been assigned; authors must confirm ownership and select a license before public release.

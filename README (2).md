# UCLI-DT: Urban Carbon Lock-In Digital-Twin Forecasting Framework

**Urban Carbon Lock-In Driven by Built-Environment Development and Infrastructure Inertia Using a Digital-Twin Forecasting Model to Evaluate Low-Carbon Retrofit Pathways and Co-Benefits**

Research companion to manuscript **CF-2026-196**, submitted to *Carbon Footprints*.

## 1. Overview

UCLI-DT integrates urban development, infrastructure persistence, carbon lock-in diagnosis, retrofit scenario forecasting and co-benefit assessment. The research investigates how long-lived infrastructure and replacement costs constrain decarbonization and how alternative interventions affect operational emissions, air quality, health, energy expenditure and distributional equity.

The study uses a hypothetical 320 km² urban area comprising 24 synthetic zones. It is an offline digital-twin-oriented research prototype, not a live, synchronized representation of a real city. All inputs and outcomes are synthetic or conditional on modelling assumptions.

**Reproducibility scope:** this repository contains two distinct versions: the original executable notebook model and a revised synthetic panel with a script reproducing its operational emission summaries. It does not contain the complete revised model generator, revised validation implementation or revised Monte Carlo implementation. Reported revised results beyond the scenario summaries are not independently reproduced by the supplied code.

## 2. Research objectives

- Represent built-environment growth and infrastructure inertia at zonal resolution.
- Diagnose carbon lock-in using emission intensity, asset lifetime and replacement costs.
- Compare independent and integrated low-carbon retrofit pathways.
- Distinguish annual emission reduction from cumulative emission abatement.
- Explore conditional environmental, health, economic and equity co-benefits.
- Document temporal validation, assumptions and uncertainty for transparent research.

## 3. Study area and datasets

The four urban typologies are high-density residential, mixed-use commercial, industrial and peri-urban transitional. No actual geographical location is represented. The baseline operational emissions anchor is 4.82 MtCO₂e/year in 2024. The supplied schematic geometry uses local Cartesian kilometres, not a geographical coordinate reference system; its zone areas and typology assignments must be reconciled with the simulation inputs before spatial integration is claimed.

| Dataset | Coverage | Description |
|---|---|---|
| `zones.csv` | 24 zones | Original zonal characteristics |
| `assets.csv` | 96 assets | Original infrastructure inventory |
| `zone_history.csv` | 2008–2023; 384 rows | Original historical synthetic records |
| `data_dictionary.csv` | 33 entries | Original variable definitions; not a complete revised dictionary |
| `UCLI_DT_synthetic_dataset.xlsx` | Original inputs | Workbook representation |
| `UCLI_DT_complete_synthetic.csv` | 4,104 rows, 41 columns | Revised synthetic panel |
| `synthetic_zone_geometry.json` | 24 polygons | Illustrative geometry |

### Revised panel partition

| Partition | Years | Rows |
|---|---|---:|
| Calibration | 2008–2017 | 240 |
| Temporal holdout | 2018–2023 | 144 |
| Projection | 2024–2054 | 3,720 |
| Total | | 4,104 |

Projection rows represent 24 zones × 31 annual points × 5 scenarios. The revised manuscript describes seed 42, annual emission growth of 1.2–3.1%, lognormal noise with log-scale standard deviation 0.025 and min–max normalization. The original generator instead uses seed 2024 and its own typology-specific assumptions. The revised generator is not supplied.

### Revised panel variables

The following column names are taken directly from the supplied CSV. They are grouped here for navigation, not presented as a verified replacement for the full data dictionary.

- `data_status`
- `zone_id`
- `typology`
- `year`
- `split`
- `scenario`
- `area_km2`
- `population_2024`
- `annual_income_usd_2024`
- `floor_area_m2`
- `built_volume_m3`
- `new_floor_area_m2`
- `embodied_carbon_factor_kg_m2`
- `new_construction_embodied_co2e_kg`
- `asset_construction_year`
- `design_life_years`
- `asset_age_years`
- `remaining_life_years`
- `replacement_cost_usd_m2`
- `replacement_cost_2024_usd`
- `clii_2024`
- `clii_class_2024`
- `emission_growth_rate`
- `development_rate`
- `carrying_capacity_ratio`
- `adoption_midpoint_year`
- `adoption_fraction`
- `fabric_reduction`
- `system_reduction`
- `renewable_reduction`
- `demand_reduction`
- `energy_emission_factor_kg_kwh`
- `bau_energy_kwh`
- `purchased_energy_kwh`
- `electricity_kwh`
- `thermal_energy_kwh`
- `operational_emissions_kgco2e`
- `operational_emissions_mtco2e`
- `abatement_kgco2e`
- `energy_tariff_usd_kwh`
- `gross_energy_savings_usd`

## 4. Repository organization

```text
UCLI-DT/
├── README.md
├── requirements.txt
├── .gitignore
├── run_ucli_dt.py
├── reproduce_revised.py
├── data/
├── notebooks/UCLI_DT_Colab.ipynb
├── ucli_dt/
│   ├── __init__.py
│   ├── config.py
│   ├── generate_dataset.py
│   ├── data_layer.py
│   ├── development.py
│   ├── inertia.py
│   ├── clii.py
│   ├── scenarios.py
│   ├── cobenefits.py
│   ├── sensitivity.py
│   ├── validation.py
│   └── reporting.py
├── figures/
├── results/
│   ├── original_notebook/
│   │   ├── tables/
│   │   ├── figures/
│   │   ├── UCLI_DT_results.xlsx
│   │   └── summary.json
│   └── revised_panel/
│       ├── annual_trajectories.csv
│       ├── annual_trajectories.png
│       └── scenario_summary.csv
└── docs/REPRODUCIBILITY.md
```

## 5. Computational architecture

The revised conceptual architecture comprises five layers:

1. Data integration: zonal inventories, historical emissions and asset attributes.
2. Urban state simulation: development and infrastructure inertia operating in parallel.
3. Carbon lock-in diagnosis: normalized CLII and zone classification.
4. Retrofit forecasting: scenario-specific intervention adoption and operational emissions.
5. Co-benefit assessment: pollutant reductions, health, energy savings, equity and uncertainty.

The proposed annual state transition is `X(z,t+1) = f(X(z,t), u(z,t), θ, d(z,t))`, where X represents urban state, u interventions, θ parameters and d external drivers. Live sensor assimilation, physical–digital synchronization, bidirectional control and CLII-driven intervention allocation are proposed extensions, not demonstrated capabilities. The original modules implement a historical version of the framework and do not establish that the complete revised architecture is coupled or validated.

## 6. Revised mathematical formulation

The following equations describe the revised manuscript, not necessarily the original executable modules.

### Carbon Lock-In Index

```math
CLII_z=\sum_i w_i P_i,\qquad P_i=0.40E_i^*+0.35L_i^*+0.25R_i^*
```

```math
w_i=\frac{Q_i}{\sum_j Q_j},\qquad L_i=\max(T_i-A_i,0),\qquad SAR_i=\frac{L_i}{T_i}
```

E*, L* and R* are normalized emission intensity, remaining lifetime and replacement cost intensity. Q is energy demand, T design service life and A elapsed asset age. The weights are assumed, not empirically estimated. With normalized inputs in [0,1] and nonnegative energy weights summing to one, CLII is bounded in [0,1]. The positive replacement-cost coefficient addresses the theoretical inconsistency in the earlier formulation. The reported revised mean CLII is 0.4643; 2 zones are high (>0.75), 12 moderate (0.40–0.75) and 10 low (<0.40). These are reported results, not a rerun of the revised CLII algorithm.

### Scenario definitions

| Intervention | S0 | S1 | S2 | S3 | S4 |
|---|---|---|---|---|---|
| Fabric retrofit | No | Yes | No | No | Yes |
| Energy system | No | No | Yes | No | Yes |
| Renewables | No | No | No | Yes | Yes |
| Demand management | No | No | No | No | Yes |

S0 is business-as-usual; S1–S3 are independent interventions, not successive extensions. S4 combines all four measures. The assumed mitigation fractions are 0.18, 0.27, 0.22 and 0.14 respectively.

```math
E_s(t)=E_0(t)\prod_j[1-\beta_j a_j(t)]
```

At full adoption the combined theoretical reduction is `1 − (0.82 × 0.73 × 0.78 × 0.86) = 59.845912%` (approximately 59.85%). Annual abatement is `AA_s(t) = E_0(t) − E_s(t)`. Cumulative abatement is its trapezoidal integral across 31 annual points spanning 30 elapsed years. Operational and embodied emissions are distinct accounting quantities.

## 7. Installation and execution

Python 3.11 is recommended by the original repository documentation. The pinned dependencies are NumPy, pandas, SciPy, Matplotlib, scikit-learn and openpyxl. From the repository root:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

### Reproduce revised scenario summaries

```bash
python reproduce_revised.py
```

The script reads the supplied revised panel, checks its dimensions and duplicate keys, aggregates operational emissions by scenario and year, integrates cumulative emissions, computes reductions relative to S0 and writes CSV summaries and a 300-DPI chart to `results/revised_panel/`.

### Execute the original model

```bash
python run_ucli_dt.py --out results/original_notebook
```

The original model loads the original zonal, asset and historical CSV files and executes its development, inertia, CLII, scenario, co-benefit, sensitivity and validation routines. It writes an Excel workbook, CSV tables, figures and JSON summary. To regenerate original inputs without overwriting supplied files:

```bash
python run_ucli_dt.py --regenerate --data regenerated_data --out results/regenerated
```

### Google Colab

Open `notebooks/UCLI_DT_Colab.ipynb` in Google Colab or Jupyter. Inspect paths and configuration before running all cells. The notebook regenerates original inputs and is not the revised manuscript generator. Keep its outputs separate from the revised panel outputs.

## 8. Revised operational emission results

| Scenario | 2054 (MtCO₂e/year) | Cumulative (MtCO₂e) | Abatement (MtCO₂e) | Cumulative reduction (%) |
|---|---:|---:|---:|---:|
| S0 | 8.955 | 199.876 | 0.000 | 0.00 |
| S1 | 7.344 | 172.018 | 27.857 | 13.94 |
| S2 | 6.539 | 158.090 | 41.786 | 20.91 |
| S3 | 6.986 | 165.828 | 34.048 | 17.03 |
| S4 | 3.598 | 104.504 | 95.371 | 47.72 |

S4 achieves 59.82% annual reduction in 2054 and 47.72% cumulative reduction over 2024–2054. These are distinct metrics. Calculations use unrounded values, so differences between displayed rounded totals may vary by 0.001 MtCO₂e. These values replace the earlier 68% and 132.6 MtCO₂e claims in the revised manuscript.

![Revised annual emission trajectories](results/revised_panel/annual_trajectories.png)

## 9. Temporal validation

The revised protocol uses 2008–2017 for calibration and 2018–2023 for holdout testing. All fitted preprocessing and model selection must be restricted to calibration data. The revised document reports the following synthetic proxy results:

| Model | MAPE (%) | RMSE (MtCO₂e/year per zone) | R² |
|---|---:|---:|---:|
| Zone log-trend | 2.681 | 0.00746 | 0.9947 |
| Static zonal mean | 14.374 | 0.0333 | 0.8943 |
| Linear regression | 19.395 | 0.01836 | 0.9679 |

These are reported proxy results, not independent validation of the full UCLI-DT framework. The revised proxy evaluation code is absent. Original validation outputs in `results/original_notebook/` must not be substituted for these values. Real-world validation and coupled-model benchmarking remain outstanding.

## 10. Co-benefit assessment

The revised approach relates energy changes to pollutant-specific emission factors, then uses atmospheric transfer coefficients to estimate concentration changes. Local and upstream emissions should be distinguished.

```math
\Delta M_p=\sum_k\Delta Q_k EF_{p,k},\qquad \Delta C_{p,z}=\sum_j H_{p,zj}\Delta M_{p,j}
```

```math
AM=Pop\,y_0[1-\exp(-\theta\Delta C)],\qquad CS=\sum_k(Q_{0,k}-Q_{s,k})\tau_k
```

The assumed PM₂.₅ relative risk of 1.08 per 10 µg/m³ implies θ ≈ 0.007696 per µg/m³. Gross energy savings exclude retrofit and maintenance costs. Equity is the ratio of per-capita gross savings in the five lowest-income zones to those in the five highest-income zones. A ratio below one indicates lower per-capita savings in the lower-income group.

| Assumed parameter | Value |
|---|---|
| Exposed population | 1,048,680 |
| Baseline mortality | 0.007/person/year |
| PM₂.₅ emission factor | 0.0001 kg/kWh |
| NOₓ proxy factor | 0.0002 kg/kWh |
| Transfer coefficient | 0.0001 (µg/m³)/(kg/year) |
| Energy tariff | 0.12 USD/kWh |
| Discount rate | 4% |

These coefficients are unverified assumptions, not empirically established local values. The NO₂ result is a proxy, not an atmospheric chemistry prediction.

## 11. Conditional uncertainty analysis

The revised manuscript reports 10,000 Monte Carlo realizations using seed 42. Baseline demand, mitigation fractions, adoption timing, tariffs and transfer coefficients are varied. Mitigation and tariffs vary by ±15%, transfer by ±20% and adoption midpoints by ±2 years. The complete distributions, dependence structure and revised sampling implementation are not supplied.

| Indicator | Median | 95% sensitivity interval |
|---|---:|---:|
| PM₂.₅ reduction (µg/m³) | 3.755 | 3.013–4.614 |
| NO₂ proxy (µg/m³) | 7.510 | 6.026–9.228 |
| Avoided mortality (cases/year) | 208.576 | 167.913–255.292 |
| Gross savings (million USD/year) | 1,003.827 | 834.041–1,201.497 |
| Equity index | 0.276 | 0.273–0.277 |
| 2054 emissions (MtCO₂e/year) | 3.595 | 3.129–4.079 |

Co-benefits refer to 2040 unless specified. Intervals are conditional sensitivity ranges, not empirical confidence intervals. These values are transcribed from the revised document; the figure is not evidence of independent Monte Carlo execution.

![Reported conditional uncertainty results](figures/S4_charts_only_300dpi.png)

## 12. Original versus revised implementation

| Feature | Original notebook | Revised manuscript/panel |
|---|---|---|
| Seed | 2024 | 42 (reported) |
| Mitigation combination | Additive capped | Multiplicative |
| Mean CLII | 0.56335 | 0.4643 (reported) |
| S0 2054 emissions | 8.093 | 8.955 |
| S4 2054 emissions | 2.590 | 3.598 |
| Reproducibility | Original executable model | Scenario summaries from supplied panel |

Original output tables include CLII, emission trajectories, cumulative abatement, co-benefits, discounted savings, sensitivity, validation, calibration parameters, holdout forecasts, asset scores, development and zonal projections. Their values must not be presented as revised manuscript results.

## 13. Reproducibility and limitations

- All data are synthetic; no real-city inference or empirical validation is supported.
- Revised operational scenario summaries are reproducible from the supplied panel, not from a supplied revised generator.
- The complete revised CLII, proxy evaluation and Monte Carlo implementations remain unavailable.
- The original dictionary does not document every revised variable.
- Illustrative geometry must be reconciled with model zone areas and typologies.
- Co-benefit coefficients require empirical justification; atmospheric chemistry, parameter interactions and structural uncertainty remain unresolved.
- Live synchronization and bidirectional control are not implemented.
- Before publication, verify final manuscript numbering, assumptions, equations, data/code availability and author approval.

See [reproducibility documentation](docs/REPRODUCIBILITY.md) for provenance and outstanding checks.

## 14. Data and code availability

The repository is intended to provide the supplied synthetic datasets, original computational implementation, revised scenario reproduction script, outputs, illustrative geometry and supporting figures. Once the repository is uploaded and its access confirmed, cite its actual URL in the manuscript. Do not claim full reproduction of the revised model until the missing implementations are released and verified.

## 15. Citation

Almngoshi, H. Z.; Sengan, S.; Jumaev, N.; Mamadiyarov, Z.; Zunnunova, K.; Gulomov, D.; Alsarhan, Y. *Urban Carbon Lock-In Driven by Built-Environment Development and Infrastructure Inertia Using a Digital-Twin Forecasting Model to Evaluate Low-Carbon Retrofit Pathways and Co-Benefits*. Manuscript CF-2026-196, Carbon Footprints (submitted). Replace with final bibliographic details and DOI when available.

## 16. License and contact

No software or data license has been assigned in the supplied repository. Authors must confirm ownership and select appropriate licenses before public release. Public visibility alone does not grant permission to reuse the code or data. For research questions, contact the corresponding author through the manuscript's confirmed contact details; no unverified email address is provided.

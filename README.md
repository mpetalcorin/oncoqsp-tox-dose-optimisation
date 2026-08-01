# OncoQSP-Tox: Mechanistic Dose and Schedule Optimisation

A reproducible quantitative systems pharmacology and toxicology modelling project for exploring dose and schedule strategies in DNA-repair-deficient cancer.

![OncoQSP-Tox framework](figures/OncoQSP_Tox_Framework.png)

## Scientific scope

The model integrates:

- two-compartment oral olaparib pharmacokinetics;
- tumour and bone-marrow effect compartments;
- PARP target occupancy;
- replication stress, DNA-damage accumulation, homologous-recombination repair, cell-cycle arrest, and apoptosis;
- sensitive and resistant tumour populations;
- Friberg-type neutrophil maturation and haematological toxicity;
- BRCA/HRD-dependent treatment sensitivity;
- intermittent ATR-inhibitor combination schedules;
- virtual-patient generation and population selection;
- calibration, uncertainty, sensitivity, practical-identifiability, and validation analyses;
- efficacy-toxicity optimisation and model-informed regimen comparison.

## Repository structure

```text
.
├── notebooks/
│   └── OncoQSP_Tox_Dose_Schedule_Optimisation.ipynb
├── manuscript/
│   ├── OncoQSP_Tox_Manuscript.docx
│   └── OncoQSP_Tox_Manuscript.pdf
├── figures/
│   ├── OncoQSP_Tox_Framework.png
│   └── OncoQSP_Tox_Validation.png
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab notebooks/OncoQSP_Tox_Dose_Schedule_Optimisation.ipynb
```

Run all notebook cells from top to bottom. Generated tables and configuration files are written to `oncoqsp_tox_outputs/`.

## Reproducibility

The notebook uses fixed random seeds where stochastic simulation is performed. Published values provide pharmacokinetic, clinical-response, and toxicity scale benchmarks. Intracellular rate constants that are not directly measured clinically are identified as calibrated assumptions.

## Interpretation

This project is an educational and portfolio demonstration of a model-informed drug-development workflow. It is not clinically validated and must not be used to select treatment, dose, or schedule for patients.

## Citation

Petalcorin, M. I. R. (2026). *OncoQSP-Tox: Mechanistic dose and schedule optimisation in DNA-repair-deficient cancer*. https://github.com/mpetalcorin/oncoqsp-tox-dose-optimisation.

## Author

**Mark Ihrwell R. Petalcorin, PhD**  
Molecular biology, biochemistry, oncology, quantitative pharmacology, and machine learning.

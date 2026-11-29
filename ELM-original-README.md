# ELM Score: Pan-Elastography Machine Learning Model for CSPH Prediction

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

**Official research testing of the ELM Score for non-invasive prediction of Clinically Significant Portal Hypertension (CSPH)**

> **Paper**: "Validation of a pan-ELastography Machine-learning (ELM) score to predict clinically significant portal hypertension in compensated advanced chronic liver disease"

> **RESEARCH USE ONLY — NOT FOR CLINICAL DECISION-MAKING**
>
> This repository is provided for scientific research, study replication, independent model validation and education. It is not intended for diagnosis, screening, prognosis, treatment selection, patient monitoring or other decisions concerning an individual patient's care.
>
> Do not use outputs to establish or exclude CSPH, start or change non-selective beta-blocker therapy, or decide whether to perform or omit HVPG measurement, endoscopy or other investigations.
>
> This research implementation is not CE-marked as a medical device and is not presented as FDA-cleared or FDA-approved for clinical use. Publication and validation in research cohorts do not establish authorization or suitability for routine clinical use.

**Paper:** “Validation of a pan-ELastography Machine-learning (ELM) score to predict clinically significant portal hypertension in compensated advanced chronic liver disease.”  
*Journal of Hepatology*, 2026. [https://doi.org/10.1016/j.jhep.2026.06.032](https://doi.org/10.1016/j.jhep.2026.06.032)

## Overview and intended research use

ELM Score is a random forest model studied for estimation of clinically significant portal hypertension (CSPH; study reference definition: HVPG ≥10 mmHg) in compensated advanced chronic liver disease. It combines clinical variables with harmonized liver and spleen stiffness measurements from the elastography modalities represented in the study.

This release supports reproduction of model outputs, evaluation on appropriately governed research datasets, methodological comparisons and teaching with simulated examples. Research outputs must remain separate from patient-care decisions.

The study evaluated VCTE (50 Hz and 100 Hz spleen measurements), 2D-SWE and pSWE. This does not establish equivalent performance for every device, manufacturer, software version, acquisition protocol or population.

## Quick start

Use a Python environment compatible with the versions pinned in `requirements.txt`. The current dependency file specifies scikit-learn 1.5.1; model serialization compatibility should be checked when reproducing results.

```bash
git clone https://github.com/liver-mainds/ELM-SCORE.git
cd ELM-SCORE
pip install -r requirements.txt

python elm_score_inference.py \
    --input research_data.csv \
    --model rf_model.joblib \
    --params z_score_params.json \
    --output predictions.csv
```

Use simulated or appropriately governed research data. Do not include patient identifiers in shared example files, issues or pull requests.

Only load trusted model artifacts. Record the repository commit, model artifact, normalization parameters and dependency versions used in each analysis.

## Input data format

The current inference script requires the following exact, case-sensitive column names:

| Column | Description | Format |
|---|---|---|
| `Age` | Age in years | Numeric |
| `Sex` | Sex encoded as in the study | 0 = Female; 1 = Male |
| `PLT` | Platelet count | ×10⁹/L |
| `CPT_Score` | Child-Pugh-Turcotte score | 5, 6 or 7 within the studied population |
| `Viral Etiology` | Viral hepatitis etiology | 0 = No; 1 = Yes (HBV/HCV) |
| `Alcohol Etiology` | Alcohol-associated etiology | 0 = No; 1 = Yes |
| `Metabolic Etiology` | Metabolic etiology | 0 = No; 1 = Yes |
| `Autoimmune Etiology` | Autoimmune etiology | 0 = No; 1 = Yes |
| `Other/mixed Etiology` | Other or mixed etiology | 0 = No; 1 = Yes |
| `LS` | Liver stiffness | kPa |
| `SS` | Spleen stiffness | kPa |
| `Elastography Modality` | Modality identifier | `VCTE-50Hz`, `VCTE-100Hz`, `P-SWE`, `2D-SWE` |

The current script requires all listed columns, but passes seven features to the model, in this order: `Age`, `PLT`, `CPT_Score`, `Viral Etiology`, `Sex`, `LS_zscore`, `SS_zscore`. The other etiology columns are retained in the input/output schema.

### Illustrative input

The following rows are simulated format examples, not patient records or reference predictions.

```csv
Age,Sex,PLT,CPT_Score,Viral Etiology,Alcohol Etiology,Metabolic Etiology,Autoimmune Etiology,Other/mixed Etiology,LS,SS,Elastography Modality
62,1,95,6,1,0,0,0,0,28.5,55.2,VCTE-50Hz
55,0,145,5,0,0,1,0,0,18.3,35.7,2D-SWE
58,1,112,5,0,0,0,1,0,22.1,48.9,P-SWE
```

### Preprocessing and limitations

- Supply LS and SS in kPa. The script does not convert measurements supplied in m/s. Any conversion must be justified and documented for the measurement system and research protocol; a generic conversion does not establish cross-device equivalence.
- VCTE-50Hz and VCTE-100Hz map to the same `VCTE` normalization group in the current script. Other normalization groups are `P-SWE` and `2D-SWE`.
- Rows with unrecognized modality strings are filtered out. Check the number and identity of retained research records before analysis.
- A CPT score of 5–7 alone does not establish compensated disease or fulfil all study eligibility criteria. Consult the publication for the population definition and exclusions.
- The script checks required column presence and modality labels; it does not comprehensively validate clinical eligibility, numeric ranges or all data-quality conditions.
- **Missing data:** the script warns about missing feature values but does not implement imputation. Do not assume that inference succeeds for every missingness pattern or that complete-data performance applies when SSM or another variable is missing. Verify the exact artifact and software environment and prespecify any missing-data analysis. A warning mentioning “surrogate splits” in the current script is not evidence of a validated missing-data workflow.

## Outputs and study thresholds

The local script exports the retained original input columns alongside derived fields. It does not produce a prediction-only file.

| Field | Research interpretation |
|---|---|
| `Manufacturer_normalized` | Normalization group used by the script |
| `LS_zscore`, `SS_zscore` | Normalized stiffness measurements |
| `ELM_Score` | Model-estimated probability for the CSPH study outcome, between 0 and 1 |
| `CSPH_Predicted` | Binary class returned by the classifier; not an established diagnosis |
| `Risk_Category` | Research grouping using the published thresholds |

Existing output names and category strings are retained for compatibility with the script:

| Score | Current output string | Meaning for research |
|---|---|---|
| ≤0.45 | `Rule-Out (Low Risk)` | Lower-score group defined by the study threshold |
| >0.45 and <0.60 | `Gray Zone` | Intermediate-score group between the two thresholds |
| ≥0.60 | `Rule-In (High Risk)` | Higher-score group defined by the study threshold |

“Rule-out”, “rule-in” and “risk” describe the study analysis and existing software labels. They are not instructions to exclude or diagnose CSPH in an individual, and they do not prescribe treatment or additional testing. The binary classifier output is separate from this two-threshold grouping.

The score concerns the CSPH outcome studied in the publication; it is not a validated forecast of future decompensation, bleeding, mortality or treatment benefit.

## Python usage

```python
from elm_score_inference import ELMScoreInference

engine = ELMScoreInference(
    z_score_params_path="z_score_params.json",
    model_path="rf_model.joblib",
)

results = engine.run_inference(
    input_file="research_data.csv",
    output_file="predictions.csv",
)

print(f"Mean model score: {results['ELM_Score'].mean():.3f}")
print(f"Research records at or above 0.60: {(results['ELM_Score'] >= 0.60).sum()}")
```

For command-line options:

```bash
python elm_score_inference.py --help
```

| Option | Meaning |
|---|---|
| `-i`, `--input` | Required CSV or Excel input path |
| `-m`, `--model` | Model path; default `rf_model.joblib` |
| `-p`, `--params` | Normalization parameters; default `z_score_params.json` |
| `-o`, `--output` | Output CSV; defaults to `<input_stem>_predictions.csv` beside the input |

The script accepts CSV and Excel extensions. Reading legacy `.xls` files may require an additional pandas-compatible Excel reader not included in the pinned requirements; CSV or `.xlsx` is preferable for the documented setup.

## Repository contents

- `elm_score_inference.py`: local research inference script.
- `rf_model.joblib`: serialized random forest model.
- `z_score_params.json`: normalization parameters.
- `requirements.txt`: pinned Python dependencies.
- `examples/`: example input/output files.
- `README.md`: documentation.

A successful example run is a functional check, not clinical validation. The repository version reviewed for this README does not include the previously documented `tests/` directory.

## Published study evidence

The study included 1,435 participants with compensated advanced chronic liver disease:

| Cohort | Participants |
|---|---:|
| Training | 943 |
| Internal validation | 150 |
| External validation | 342 |

The following values are reported for the external validation cohort in the accompanying publication:

| Metric | Estimate | 95% CI |
|---|---:|---|
| AUC | 0.91 | — |
| Brier score | 0.13 | — |
| Sensitivity at the lower threshold (≤0.45) | 0.94 | 0.91–0.97 |
| NPV at the lower threshold (≤0.45) | 0.91 | 0.84–0.95 |
| Specificity at the upper threshold (≥0.60) | 0.94 | 0.89–0.98 |
| PPV at the upper threshold (≥0.60) | 0.96 | 0.92–0.98 |
| Intermediate-score proportion | 12.3% (42/342) | — |

### Comparison within the same external validation cohort

| Published criterion | Gray zone | NPV | PPV |
|---|---:|---:|---:|
| ELM Score | 12.3% | 0.91 | 0.96 |
| Baveno VII | 47.9% | 0.96 | 0.90 |
| Baveno-SSM dual cut-off model | 38.6% | 0.97 | 0.92 |
| Baveno-SSM single cut-off model | 19.6% | 0.88 | 0.88 |

These are cohort-level study findings, not performance guarantees for a new dataset or an individual. Predictive values depend on outcome prevalence and case mix. A smaller gray zone does not by itself demonstrate improved patient outcomes or justify avoiding an investigation.

Consult the paper and supplementary material for inclusion criteria, reference-standard assessment, threshold selection, uncertainty and subgroup analyses. The publication describes research validation; it does not establish the effectiveness or safety of ELM-guided patient management.

## Research limitations

- Generalizability outside the studied population, acquisition settings and modality implementations must be evaluated independently.
- Do not extrapolate the reported performance to decompensated cirrhosis, missing-data settings or unstudied subgroups.
- Harmonization does not eliminate measurement error, device differences or dataset shift.
- Feature importance and model explanations describe model behaviour; they do not establish causality or treatment effects.
- Prospective evaluation and the applicable regulatory pathway would be necessary before any proposed clinical deployment.

## Regulatory status and governance

This release has an exclusively research and educational intended purpose. It is not supplied as a clinical decision-support product.

A “research use only” statement does not, by itself, determine exemption from medical-device rules. Qualification depends on the intended purpose, functionality, claims and deployment context. Any proposed medical use or clinical integration requires a separate regulatory assessment and fulfilment of applicable requirements before deployment. This README does not establish a compliant in-house exemption or authorize a clinical investigation.

For EU software qualification principles, see [MDCG 2019-11 rev.1, June 2025](https://health.ec.europa.eu/system/files/2025-06/mdcg_2019_11_en.pdf). This guidance is not legally binding.

Research involving real-world data must meet applicable ethical, institutional and data-protection requirements. This repository does not provide ethics approval, a legal basis for processing personal data or a substitute for the relevant information notices.

### Local files and hosted calculator

The local script reads input files and writes a CSV containing retained input data and predictions. Researchers are responsible for access controls, permitted use, retention and secure handling of their local files. Removing direct identifiers does not automatically establish anonymity.

The [hosted research calculator](https://elmscore.com) is a separate deployment. This README does not certify its server-side storage, logging or retention configuration, and local-script behaviour should not be assumed to describe the hosted service.

Do not post identifiable patient information in GitHub issues, pull requests or public example datasets.

## Contributing

Contributions supporting reproducibility and independent research evaluation are welcome:

- Additional appropriately governed validation studies.
- Reproducibility checks and software tests.
- Data-quality and missing-data evaluation.
- Documentation, accessibility and usability improvements for research.
- Bug reports using simulated examples.

Fork the repository, create a feature branch and open a pull request describing the change and how it was checked. Do not include patient-level identifiable data.

## License

The original project documentation identifies the software license as [MIT](https://opensource.org/licenses/MIT). The repository version reviewed for this README does not contain a standalone `LICENSE` file; obtain the applicable license text and copyright notice from the maintainers before redistribution.

Software licensing does not constitute medical-device authorization or permission to process personal data.



## Citation

If you use the ELM Score in your research, please cite:

Giuffrè M, Kresevic S, Ravaioli F, et al. Validation of a pan-ELastography Machine-learning (ELM) score to predict clinically significant portal hypertension in compensated advanced chronic liver disease. *Journal of Hepatology*. 2026. https://doi.org/10.1016/j.jhep.2026.06.032

```bibtex
@article{giuffre2026elm,
  title = {Validation of a {pan-ELastography Machine-learning (ELM)} score to predict clinically significant portal hypertension in compensated advanced chronic liver disease},
  author = {Giuffr{\`e}, Mauro and
            Kresevic, Simone and
            Ravaioli, Federico and
            Zykus, Romanas and
            Rautou, Pierre-Emmanuel and
            Elkrief, Laure and
            Colecchia, Luigi and
            Kukic, Sandro and
            Barisic-Jaman, Mislav and
            Grgurevic, Ivica and
            Stefanescu, Horia and
            Hirooka, Masashi and
            Fraquelli, Mirella and
            Rosselli, Matteo and
            Chang, Pik Eu Jason and
            Croc{\`e}, Lory and
            Ajcevic, Milos and
            Piscaglia, Fabio and
            Reiberger, Thomas and
            Llop, Elba and
            Mueller, Sebastian and
            Mendoza, Yuly and
            Puente, {\'A}ngela and
            Fortea, Jos{\'e} Ignacio and
            Kim, Sang Gyun and
            You, Kisung and
            Marasco, Giovanni and
            Azzaroli, Francesco and
            Berzigotti, Annalisa and
            Shung, Dennis L. and
            Colecchia, Antonio and
            Dajti, Elton},
  journal = {Journal of Hepatology},
  year = {2026},
  doi = {10.1016/j.jhep.2026.06.032},
  url = {https://doi.org/10.1016/j.jhep.2026.06.032},
  note = {A study by the Baveno Cooperation: an EASL Consortium}
}
```

**Web-based calculator**: https://elmscore.com  
**Code repository**: https://github.com/liver-mainds/ELM-SCORE

## Acknowledgments

This work is part of the **Baveno Cooperation**, an EASL Consortium initiative. We thank the participating centers and investigators, the study participants, the Baveno Cooperation steering committee and EASL.

For research questions, issues or collaborations, please contact the authors.

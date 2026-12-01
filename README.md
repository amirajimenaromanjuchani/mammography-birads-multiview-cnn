# Multi-view mammography classification with CNNs (BI-RADS 2 vs 4-5)

Patient-level classification of **benign findings (BI-RADS 2)** versus **suspicious findings (BI-RADS 4-5)** from the four standard mammographic views (L-CC, L-MLO, R-CC, R-MLO), comparing three CNN architectures under one fixed protocol, with an **external test on VinDr-Mammo**.

> **Research code only. Not a medical device and not for clinical use.** Labels are radiological BI-RADS categories from the report, not histopathology-confirmed cancer. Spanish version: [README_es.md](README_es.md).

## Summary

- **Task:** BI-RADS 2 (label 0) vs BI-RADS 4-5 (label 1), one prediction per patient from 4 views.
- **Data:** local cohort of 359 patients (293 BI-RADS 2, 66 suspicious of which 21 BI-RADS 5; 1,436 images, single institution, GE equipment). External cohort: VinDr-Mammo test split, 415 patients (319 low suspicion, 96 high suspicion).
- **Models:** EfficientNet-B3, ResNet-50, DenseNet-121 (ImageNet weights from torchvision), shared body across the 4 views, 3-phase progressive fine-tuning.
- **Design:** 5-fold patient-level cross-validation with out-of-fold (OOF) predictions; the validation fold (k+1) is used for early stopping, epoch selection and the Youden threshold; the test fold (k) is never used for any choice. All three architectures use **the same hyperparameters** (lr 7e-5, dropout 0.3), with no hyperparameter search.
- **Statistics:** bootstrap 95 % CIs resampling patients (2,000 draws); paired DeLong test between architectures with Bonferroni correction (m = 3).

## Results (internal, out-of-fold, n = 359)

| Architecture | AUC (95 % CI) | PR-AUC (95 % CI) | Sensitivity | Specificity |
|---|---|---|---|---|
| EfficientNet-B3 | 0.819 (0.760-0.874) | 0.532 (0.414-0.664) | 0.545 | 0.860 |
| ResNet-50 | 0.772 (0.693-0.844) | 0.545 (0.415-0.682) | 0.682 | 0.778 |
| DenseNet-121 | 0.792 (0.724-0.856) | 0.515 (0.395-0.656) | 0.515 | 0.863 |

Sensitivity and specificity use the Youden threshold fixed on each round's validation fold. Prevalence of the positive class is 0.184.

**Architecture comparison (DeLong, Bonferroni, m = 3):** no significant difference between any pair (adjusted p = 0.268, 1.000, 1.000). The study did not have the power to detect differences of the observed size (0.02-0.05 AUC) with 66 positive cases; this does not mean the architectures are equivalent.

**BI-RADS subgroups (ResNet-50, post-hoc, exploratory):** BI-RADS 2 vs 4: AUC 0.698 (0.602-0.785), sensitivity 0.578; BI-RADS 2 vs 5: AUC 0.932 (0.878-0.973), sensitivity 0.905. ResNet-50 was chosen by highest mean *validation* AUC, not by OOF AUC; because one round's validation fold is another round's test fold, these subgroup figures may be slightly optimistic.

## Results (external, VinDr-Mammo test, n = 415)

| Architecture | AUC (95 % CI) | PR-AUC (95 % CI) | Sensitivity | Specificity |
|---|---|---|---|---|
| EfficientNet-B3 | 0.609 (0.541-0.674) | 0.392 (0.307-0.488) | 0.177 (0.104-0.259) | 0.950 (0.924-0.972) |
| ResNet-50 | 0.694 (0.633-0.755) | 0.441 (0.353-0.553) | 0.260 (0.179-0.352) | 0.940 (0.912-0.965) |
| DenseNet-121 | 0.672 (0.609-0.736) | 0.436 (0.343-0.541) | 0.208 (0.131-0.297) | 0.959 (0.936-0.981) |

Prevalence of high suspicion in the external cohort is 0.231. AUC dropped from 0.819 to 0.609 (EfficientNet-B3), from 0.772 to 0.694 (ResNet-50) and from 0.792 to 0.672 (DenseNet-121). With the fixed threshold, sensitivity fell to 0.18-0.26, i.e. 71-79 of the 96 high-suspicion patients were missed (74-82 %). The ranking of architectures observed internally did not hold externally, and no architecture can be called superior. Discrimination remains modest, so these models are not validated for use in other centers without local recalibration.

External protocol: models are **not retrained or recalibrated**. The decision threshold is the mean of the five Youden thresholds from the local cohort. Probabilities are the average of 4 views x 5 fold-models. Right-breast views are flipped horizontally so the chest wall is on the left in all four views, matching the local cohort. An anti-leakage check confirms that no external patient ID appears in the local split file.

## Repository structure

```
notebooks/
  01_training_oof_evaluation.ipynb     training (15 runs), OOF evaluation, tables and figures
  02_external_validation_vindr.ipynb   external test on VinDr-Mammo (no training)
results/
  tables/    aggregated tables only (no patient-level files)
  figures/   ROC, confusion matrices, score distribution, external ROC/PR
docs/
  protocol.md      frozen protocol and SHA-256
  data_access.md   how to obtain the data (not included)
data/              empty; see data/README.md for the expected format
```

## How to reproduce (Kaggle, GPU T4)

1. Obtain the data (see [docs/data_access.md](docs/data_access.md)). The local cohort is **not** distributed here.
2. Run `01_training_oof_evaluation.ipynb` completely (~15 trainings). It writes the `resultados/` folder, including `protocolo.json` with the SHA-256 of the frozen protocol.
3. Add the `resultados/` output of step 2, `splits_seed88.csv` and the VinDr-Mammo PNGs with `etiquetas_vindr_pacientes.csv` as inputs, then run `02_external_validation_vindr.ipynb`. Retraining in step 2 requires rerunning step 3.

Environment used: Python 3.13, torch 2.11.0 (CUDA 13), Tesla T4. Seeds: 88 (split), 123 (training), 42 (bootstrap). Deterministic algorithms are enabled in warn-only mode, so reproducibility is partial and small numerical differences between runs can occur.

## Limitations

- Small single-institution cohort (359 patients, 66 suspicious); no a priori sample-size calculation.
- Labels are BI-RADS categories from reports, not histopathology; BI-RADS 4 is not split into 4A/4B/4C.
- One training seed; no hyperparameter search; the phase-2 unfreezing rule does not equalize trainable parameters across architectures, and pretrained weights differ (ResNet-50 uses IMAGENET1K_V2; the others V1).
- Possible domain shortcuts (resolution, site, year) that could not be fully quantified.
- External images are 8-bit PNGs prepared by Mammo-CLIP and did not go through the same DICOM conversion as the local cohort.
- No independent ethics committee review of the protocol.

## Data and ethics

No patient data, images, patient-level predictions or trained weights are included. Local data were pseudonymized, which is not irreversible anonymization. VinDr-Mammo is distributed by PhysioNet under its own credentialed-access license and cannot be redistributed here.

## Citation and contact

Author: Amira Jimena Roman Juchani - amirajimenaromanj@gmail.com - Universidad del Valle, Data Science and Business Intelligence Engineering, 2026

Thesis (Spanish): *Análisis comparativo de tres arquitecturas de redes neuronales convolucionales para clasificar mamografías benignas y de alta sospecha en el Hospital Univalle Norte y Sur, Cochabamba*. Universidad del Valle, 2026.
English title: *Comparative analysis of three convolutional neural network architectures for classifying benign and high-suspicion mammograms at Hospital Univalle North and South, Cochabamba*.

If you use this code, please cite the thesis, VinDr-Mammo (Nguyen et al., 2023) and Mammo-CLIP (Ghosh et al., 2024).

License: see [LICENSE](LICENSE).

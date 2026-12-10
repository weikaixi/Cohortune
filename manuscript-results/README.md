# Manuscript results and numerical source tables

This directory contains the numerical results and source tables for
**Cohortune: An R package for feature encoding and partial adjustment in cross-cohort prediction**.

## Contents

| File or directory | Contents |
| --- | --- |
| [Figure1_130_point_estimates.csv](Figure1_130_point_estimates.csv) | Complete point estimates for 13 external cohorts and 10 workflows (130 rows). C-indices are pooled within each cohort. |
| [feature_panels.csv](feature_panels.csv) | The final 60-gene panel for each application, in its original feature order. Also distributed with the package under `inst/extdata`. |
| [Development_selected_external_results.csv](Development_selected_external_results.csv) | The 13 results for the development-selected workflows. |
| [FigureS2_source_data.csv](FigureS2_source_data.csv) | Development-set comparison of 32, 64, 128 and 256 gene-pair features. |
| [FigureS3_development_scores.csv](FigureS3_development_scores.csv) | Development-set summaries for the four package workflows in each application. |
| [FigureS4_lambda_scores.csv](FigureS4_lambda_scores.csv) | Cross-validation profiles across adjustment strengths. |
| [FigureS9_source_data.csv](FigureS9_source_data.csv) and [FigureS9_histology_specific_results.csv](FigureS9_histology_specific_results.csv) | Pooled and within-histology results in mixed-histology cohorts. |
| [FigureS11_source_data.csv](FigureS11_source_data.csv) | Feature-standardization sensitivity analysis. |
| [ROC](ROC) | Time-dependent ROC coordinates and horizon-specific AUC summaries. |
| [SHA256SUMS.csv](SHA256SUMS.csv) | SHA-256 checksums for the files in this directory. |

## Interpretation and scope

The external comparison includes 13 cohorts, evaluated separately. It does not
pool patients across the 13 cohorts. The 130 model-specific estimates differ
from the 117 reference–comparator contrasts reported in manuscript Table S5.
Figure 1 shows model-specific intervals; Table S5 provides paired-difference
intervals. Bootstrap replicates are not included here.

The source tables preserve the available numerical precision. Figure S2 uses
the confirmed lung 256-pair score of 0.5501. Figure S4 uses the confirmed glioma
center-translation profile, whose maximum is 0.684633 at lambda = 0.2.
Both glioma correction profiles have an unadjusted score of 0.684132 at
lambda = 0, using the confirmed study summary for that point.
These are supplied study summaries; no models were rerun when assembling this
directory. The original study used the 2.0.1 transformation core. The public
package and its examples are version 2.1.0; the examples do not reproduce every
frozen manuscript model.

This directory contains results and numerical source tables. It is not a complete
raw-data, model-object or analysis-code archive. Public-source worked examples
and their data provenance are documented in
[inst/extdata/README.md](../inst/extdata/README.md).

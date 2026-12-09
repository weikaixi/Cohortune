# Cohortune 2.1.0 validation

Package-name validation, 2026-12-09:

- Built and installed under the name `Cohortune` on Windows with R 4.6.1.
- `R CMD check --no-manual --no-build-vignettes`: **Status: OK**.
- All five test scripts and all 15 numbered examples passed.
- Exported functions and fitted object classes are unchanged. The only change
  within `R/` is the package name printed by the fitted-object print method.
- This check validates the renamed package; it does not rerun the manuscript models.

Local release validation, 2026-09-24:

- Built and installed from source on Windows 11, R 4.6.1 (x86_64, UCRT).
- `R CMD check --no-manual --no-build-vignettes`: **Status: OK**, no errors, warnings or notes.
- All five test scripts passed: domain adjustment, feature encoding, scaling,
  fold-local pipelines, and the new preset/diagnostic/structured-outcome workflows.
- All 15 numbered worked examples completed, including the two public-source survival examples.
- Ten frozen preprocessing objects from the earlier 2.0.1 lung/glioma analyses
  (raw, rank, pair, center, projection in each) produced exactly identical matrices
  under 2.1.0 on the checked external samples: maximum absolute difference **0**.
- Rank/pair behavior, training-only scaling, pair screening within folds,
  fixed-axis lambda diagnostics, structured outcome alignment, single-sample
  behavior and caller RNG preservation were included in verification.

Full English and Chinese Markdown guides and the R help pages are included with the
package alongside the check result.

The GitHub workflow independently builds/checks the package and runs all 15 examples
on Ubuntu; its status is shown under the repository's Actions tab.

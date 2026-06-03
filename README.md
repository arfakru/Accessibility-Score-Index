# Accessibility Index (AIx) Dataset and Analysis Repository

## Project Description

This repository contains the dataset, Python implementation, generated outputs, and supporting materials for the study:

**“A Robust Accessibility Index for University Websites in the Gulf Region: Weight Optimisation, Sensitivity Analysis, and Practical Implications.”**

The project introduces the **Accessibility Index (AIx)**, a composite accessibility score designed to evaluate and benchmark university website accessibility performance using automated accessibility metrics derived from the **WAVE accessibility evaluation tool**. The AIx integrates multiple categories of accessibility issues into a single interpretable score while accounting for the relative importance of different issue types.

Rather than relying on raw counts of accessibility problems, the AIx applies **weight optimisation, sensitivity analysis, and robustness testing** to provide a transparent and reproducible framework for accessibility benchmarking and prioritisation.

## Repository Contents

This repository includes:

### Dataset

* **WAVE accessibility dataset (`WAVE.xlsx`)** containing accessibility metrics extracted from university websites.
* Processed accessibility indicators used to construct the Accessibility Index (AIx).

### Python Program

* **AccessibilityScoreIndex.py** — Python implementation of the AIx framework, including:

  * metric normalisation,
  * weighting scenarios,
  * FOX-inspired weight optimisation,
  * Monte Carlo rank stability analysis,
  * global sensitivity analysis (β² proxy),
  * one-at-a-time (OAT) sensitivity analysis,
  * accessibility ranking and benchmarking.

### Generated Outputs

The repository contains generated figures and outputs used in the study, including:

* `fig_weights_final` — final optimised accessibility weights
* `fig_rank_stability_mc` — Monte Carlo rank stability distribution
* `fig_sensitivity_beta2` — global sensitivity analysis results
* `fig_sensitivity_oat` — one-at-a-time (OAT) sensitivity results
* `fig_aix_vs_ranking` — relationship between AIx and institutional ranking
* generated ranking outputs and processed results

### Supporting Materials

* methodological summary/reference material used to support reproducibility of the AIx framework.

## Purpose of the Repository

The repository is intended to support:

* **Reproducibility** of the Accessibility Index (AIx) analysis;
* **Transparency** in accessibility weighting and benchmarking;
* **Reuse by researchers and accessibility specialists** for evaluating new datasets;
* **Practical accessibility prioritisation**, helping institutions identify high-impact accessibility barriers.

Researchers and practitioners can apply the AIx framework to new website accessibility datasets by **replacing the input file with their own WAVE-derived dataset** and running the same Python program. The workflow automatically computes the AIx score, determines optimised weights, evaluates ranking robustness, and generates sensitivity analysis outputs.

## Reusing the Framework

To reuse the framework:

1. Replace the input dataset with your own WAVE accessibility output file.
2. Update the input filename in the Python script.
3. Run the Python program.
4. Review generated outputs, rankings, sensitivity analyses, and visualisations.

The framework is designed to be transferable and may be adapted for accessibility assessment in higher education institutions, public-sector websites, or other web environments.

## Citation

If you use this repository, please cite:

**Fakrudeen, M.** *A Robust Accessibility Index for University Websites in the Gulf Region: Weight Optimisation, Sensitivity Analysis, and Practical Implications.*


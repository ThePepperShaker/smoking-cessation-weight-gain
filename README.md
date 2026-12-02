# Smoking cessation and weight gain: a causal analysis of NHEFS

Oliver Tausendschön, Timothy Cassel, Marvin Ernst

Course project for Machine Learning and Causal Inference, MSc in Data Science Methodology, Barcelona School of Economics. Supervised by Prof. Robert Castelo.

## Abstract

Concern about weight gain is a commonly reported barrier to quitting smoking. We estimate the average causal effect of smoking cessation on weight change using data from the NHANES I Epidemiologic Follow-up Study (NHEFS), in which 1,566 adult smokers were weighed in 1971 and again in 1982. Of these, 403 had quit smoking by the second visit. Because quitters differed from continuing smokers at baseline, most notably in age and smoking history, we adjust for confounding using outcome regression, propensity score matching, inverse probability weighting of a marginal structural model, and standardization. The unadjusted difference in weight change between the two groups is 2.5 kg. After adjustment, the estimated effect of quitting is between 3.2 and 3.5 kg over the eleven-year period, with standardization giving 3.5 kg (95% bootstrap CI 2.6 to 4.4). These estimates rely on the assumption of no unmeasured confounding, which is questionable given that the data contain no information on diet or psychological factors.

The full analysis is in `Project.Rmd`, and the rendered report is `Project.html` ([view online](https://htmlpreview.github.io/?https://github.com/ThePepperShaker/smoking-cessation-weight-gain/blob/main/Project.html)).

## Data

The NHEFS data used here are the complete-case version distributed with Hernán and Robins (2020). The treatment is `qsmk`, an indicator for having quit smoking between 1971 and 1982, and the outcome is `wt82_71`, the change in body weight in kilograms over the same period. Variable definitions are given in `nhefs_codebook.csv`. A description of the original study is available from the [National Center for Health Statistics](https://wwwn.cdc.gov/nchs/nhanes/nhefs).

## Methods and results

We assume that the following baseline covariates are sufficient to control for confounding: sex, age, race, education, cigarettes per day, years of smoking, physical activity, exercise, and baseline weight. This adjustment set follows Chapter 12 of Hernán and Robins. As an exploratory check, we also applied the PC algorithm and IDA to a subset of these variables. The resulting bounds on the effect included zero, which illustrates the limits of learning the causal structure from observational data alone; we therefore use the assumed adjustment set for all subsequent estimates.

| Method | Estimate (kg) | 95% CI |
|---|---:|:---:|
| Unadjusted difference in means | 2.54 | 1.66 to 3.43 |
| Linear regression, adjusted for activity | 2.60 | 1.71 to 3.48 |
| Linear regression, adjusted for activity and exercise | 2.61 | 1.73 to 3.50 |
| Linear regression, fully adjusted | 3.24 | 2.36 to 4.12 |
| Propensity score matching (1:1 nearest neighbour) | 3.28 | 2.08 to 4.48 |
| IP weighting, stabilized weights (MSM) | 3.38 | 2.35 to 4.42 |
| Standardization (bootstrap, 1,000 replicates) | 3.49 | 2.56 to 4.44 |

The adjusted estimates are close to one another even though they rest on different modelling assumptions: regression and standardization model the outcome, whereas matching and IP weighting model the probability of quitting. For IP weighting and standardization, the models also include quadratic terms for age, baseline weight, smoking intensity and smoking duration. Standardization implies a mean weight gain of 5.3 kg had everyone quit, compared with 1.8 kg had no one quit.

The main limitation is the possibility of unmeasured confounding. In addition, all covariates are measured at baseline, so changes in activity or health status during follow-up are not accounted for. The cohort was recruited in the United States in the early 1970s, and the effect may differ in present-day populations.

## Reproducing the analysis

The report was built with R 4.4.2. The required packages can be installed as follows; `pcalg` depends on two packages from Bioconductor.

```r
install.packages(c("rmarkdown", "knitr", "kableExtra", "ggplot2", "dplyr", "tidyr",
                   "Hmisc", "sandwich", "lmtest", "BiocManager"))
BiocManager::install(c("graph", "RBGL"))
install.packages("pcalg")
```

To regenerate the report, run `rmarkdown::render("Project.Rmd")` from the repository root.

## Files

- `Project.Rmd`: analysis source
- `Project.html`: rendered report
- `nhefs_complete.csv`: data (1,566 observations, 67 variables)
- `nhefs_codebook.csv`: variable descriptions
- `bibliography.bib`: references

## References

Hernán, M. A., and Robins, J. M. (2020). *Causal Inference: What If*. Boca Raton: Chapman & Hall/CRC. Available at https://miguelhernan.org/whatifbook.

Robins, J. M., Hernán, M. A., and Brumback, B. (2000). Marginal structural models and causal inference in epidemiology. *Epidemiology*, 11(5), 550–560.

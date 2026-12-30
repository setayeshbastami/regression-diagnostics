# Multiple Linear Regression Diagnostics

A regression model can look fine in its summary table and still break its own assumptions.
This project fits a multiple linear regression model in Python, tests its assumptions, uses the results to build a better model, and selects the final model with forward, backward and stepwise selection.

It was the second project of the **Regression** course at Amirkabir University of Technology (Fall 2025).

## Final model

```
y = 2.962 + 1.574·x1 − 0.966·x2 + 0.688·x3 + 0.922·x5 + 0.830·(x3·x5)
```

R² = 0.632, adjusted R² = 0.625, fitted to 250 observations. All terms are significant (p < 0.001).

## Key results

| | Baseline model | Improved model |
|---|---|---|
| Formula | `y ~ x1 + x2 + x3 + x4 + x5` | baseline + `x3:x5` |
| Observations | 260 | 250 (10 influential points removed) |
| R² / adjusted R² | 0.348 / 0.335 | 0.633 / 0.624 |
| RMSE (in-sample) | 2.17 | 1.34 |
| Normal residuals? (Anderson-Darling) | No, p < 0.001 | Not rejected, p = 0.104 |
| Constant variance? (Breusch-Pagan) | Not rejected, p = 0.637 | Not rejected, p = 0.245 |
| Independent residuals? (Durbin-Watson) | No, 1.68 | No, 1.35 |

- `x1`, `x2`, `x3` and `x5` are significant in both models; `x4` is not.
- `x1` and `x2` are strongly correlated (r = 0.93), with moderate multicollinearity (VIF ≈ 7.3).
- The effect of `x3` depends on `x5`. The interaction is highly significant with or without the influential points.

### How much does each fix contribute?

The two models above use different samples, so their AIC and BIC values are not comparable. Fitting both formulas to both samples separates the two fixes:

| Sample | R² without `x3:x5` | R² with `x3:x5` | AIC without | AIC with |
|---|---|---|---|---|
| All 260 observations | 0.348 | 0.478 | 1151.8 | 1096.2 |
| 250 observations | 0.485 | 0.633 | 953.2 | 870.7 |

### Model selection

Forward selection, backward elimination and stepwise selection (based on p-values) all lead to the same model, with or without the influential points: `x4` is dropped and every other term stays.

| 250 observations | R² | Adjusted R² | AIC | BIC |
|---|---|---|---|---|
| Improved model (with `x4`) | 0.633 | 0.624 | 870.7 | 895.4 |
| **Final model (without `x4`)** | 0.632 | 0.625 | 868.9 | 890.0 |

### Limitations

- Positive autocorrelation remains in the residuals of the improved and final models. In the improved model, the same predictors stay significant with autocorrelation-robust (HAC) standard errors, but a model with a time structure would be a natural next step.
- The terms were selected and tested on the same data, so the final p-values are somewhat optimistic.
- All measures are in-sample, and part of the improvement comes from removing the points with the largest errors.

## Diagnostic plots of the baseline model

The residuals have heavy tails, and a few observations have a large influence on the fit:

![Q-Q plot of the standardized residuals](images/qq_plot.png)

![Cook's distance for each observation](images/cooks_distance.png)

<details>
<summary>More plots</summary>

![Correlation heatmap](images/correlation_heatmap.png)

![Residuals against fitted values](images/residuals_vs_fitted.png)

![Residuals over time](images/residuals_over_time.png)

</details>

## What the notebook covers

1. **Exploratory analysis:** summary statistics, correlations and `y` over time
2. **Baseline model:** OLS fit and coefficient tests
3. **ANOVA:** Type II table
4. **Linear contrasts:** three tests on combinations of coefficients
5. **Diagnostics:** independence, normality, multicollinearity, influential points and constant variance
6. **Improved model:** interaction term, removal of influential points, and a before/after comparison
7. **Model selection:** forward, backward and stepwise selection, and the final model

## Report

The written report is in [`report/report.pdf`](report/report.pdf).

## Repository structure

```
├── regression_diagnostics.ipynb                  # full analysis with saved outputs
├── data/
│   └── project_regression_diagnostics_data.csv   # dataset
├── outputs/                                      # tables written by the notebook
├── report/
│   └── report.pdf                                # written report
├── images/                                       # figures used in this README
└── requirements.txt
```

## Dataset

`data/project_regression_diagnostics_data.csv` is a generated dataset with 260 rows and no missing values.

| Column | Description |
|---|---|
| `time` | Observation index (0–259) |
| `y` | Response variable |
| `x1` to `x5` | Predictors |

## Output files

| File in `outputs/` | Content |
|---|---|
| `anova_baseline.csv`, `anova_improved.csv` | Type II ANOVA tables |
| `vif_baseline.csv`, `vif_improved.csv` | Variance inflation factors |
| `flagged_points.csv`, `flagged_points_improved.csv` | Outliers and influential points |
| `linear_contrasts_results.csv` | Contrast tests |
| `summary_comparison.csv` | Fit measures before and after |
| `same_sample_comparison.csv` | Effect of each fix on its own |
| `assumption_tests.csv` | Assumption tests before and after |
| `model_selection_steps.csv` | Every step of the three selection methods |
| `final_model_comparison.csv` | Improved model against final model |
| `improved_model_summary.txt`, `final_model_summary.txt` | Full model summaries |

## How to run

**Google Colab:** [open the notebook in Colab](https://colab.research.google.com/github/setayeshbastami/regression-diagnostics/blob/main/regression_diagnostics.ipynb) and run all cells. The data is read from this repository.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook regression_diagnostics.ipynb
```

Run all cells from the top. The notebook rewrites the files in `outputs/`.

## Tools

Python, pandas, NumPy, Matplotlib, statsmodels, Jupyter

## Author

Setayesh Bastami ([@setayeshbastami](https://github.com/setayeshbastami))

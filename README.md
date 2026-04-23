# E-commerce Scarcity A/B Test

A randomized survey experiment testing whether a "Only 1 left in stock" 
scarcity tag changes purchase likelihood across three product categories 
(wireless earbuds, running shoes, water bottle). Course project for BU 
BA830 *Business Experimentation and Causal Methods*, Spring 2026.

## Methods
- Randomized treatment/control assignment via separate survey links
- Outcome: 7-point purchase likelihood Likert scale
- Covariate-adjusted OLS via `pyfixest` with heteroskedasticity-robust SEs
- Pre-treatment covariates: age group, gender
- Chi-square balance check on randomization

## Findings
Treatment coefficients were not statistically distinguishable from zero 
(p > 0.05) for all three products at n=74. Age group emerged as the 
more actionable segmentation variable. Full discussion of limitations 
(sample power, link-level randomization, self-reported intent) in the 
[Project Report](Project_Report.pdf).

## Team
Anton Folk · Chamnan Suon · Parthvi Joshi · Xincheng Ding · Xinying Wang

## Files
- `Project_Report.pdf` — final 13-page report
- `online_shopping_experiment.ipynb` — analysis notebook
- `data/` — control + treatment Google Form exports

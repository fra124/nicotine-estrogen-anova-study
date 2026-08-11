# Nicotine and Estrogen — Mixed-Factorial ANOVA Study

> Statistical Analysis Project | UCLA Stats 101B | Spring 2026

An experimental study investigating whether acute nicotine exposure 
from a single cigarette produces a significant change in peripheral 
blood estrogen levels in women, and whether this effect is moderated 
by age group or abdominal adiposity.

## Study design
- **Design:** 3×2 Mixed-Factorial Repeated-Measures ANOVA
- **Sample:** 60 women across 3 age groups and 2 waist 
  circumference groups
- **Data source:** The Islands virtual population simulator
- **Sampling method:** Stratified quota sampling via SRS in R

## Key findings
- A single cigarette did not produce a statistically significant 
  drop in peripheral blood estrogen across the full sample 
  (F = 3.306, p = 0.0746)
- Age had a significant main effect on baseline estrogen levels 
  (F = 4.787, p = 0.0122), consistent with existing literature
- Post-hoc analysis revealed a localized significant reduction 
  in young women with low waist circumference (p = 0.0175), 
  suggesting the effect may be moderated by biological profile

## Methods demonstrated
- Experimental design and power analysis (G*Power)
- Stratified random sampling in R
- Mixed-factorial repeated-measures ANOVA
- Residual diagnostics (Q-Q plot, homoscedasticity checks)
- Post-hoc analysis and visualization

## Built with
- **Language:** R
- **Libraries:** ggplot2, dplyr, emmeans

## Contributors
Collaborative project by Mariana Castellanos, Simon Sales, 
and Francesca Rubeo for Stats 101B, UCLA.

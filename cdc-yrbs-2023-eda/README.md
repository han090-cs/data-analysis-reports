# Adolescent Social Media, Sleep & Mental Health — CDC YRBS 2023 EDA

**Dataset:** CDC National Youth Risk Behavior Survey (YRBS) 2023
**Sample:** N = **20,103** U.S. high school students (Grades 9–12), complex survey design (`survey_weight`, `stratum`, `psu`)

Full analysis notebook: [`yrbs2023_complete_eda.ipynb`](yrbs2023_complete_eda.ipynb) — note: the notebook reads a local `student_health_yrbs2023-selected-columns.csv` extract, which is not included in this repository, and is committed without cell outputs; the findings below are the recorded results.

## Roadmap

1. **Pre-EDA diagnostics:** data integrity, structural missingness across 16 sampling strata, survey-weight outlier sensitivity.
2. **National baselines (Q1–Q3):** weighted prevalence for social media frequency (q80), school-night sleep (q85), poor mental health (q84).
3. **Bivariate relationships (Q4–Q10):** dose-response trend, harm threshold, sleep displacement, U-shaped sleep–mental-health curve.
4. **Multivariate insights (Q11–Q15):** 2D risk matrix, the sleep protective buffer, Triple-Risk Group concentration, social-media non-users deep-dive, intervention priority.

## National weighted baselines

- **Social media:** 77.0% of students use social media several times a day or more; the largest group is *several times a day* (40.1%), then *more than once an hour* (29.5%).
- **Sleep:** 76.8% sleep ≤7 hours on school nights (below the AASM ≥8-hour guideline); 23.2% experience severe sleep deprivation (≤5 hours).
- **Mental health:** 28.5% (~3 in 10) report poor mental health *most of the time* (20.3%) or *always* (8.2%).

## Bivariate findings

- **Social media → poor mental health:** rises from **15.5%** among non-users to **33.1%** among more-than-once-an-hour users (**2.1× higher**), escalating across tiers (less than daily 19.1% → daily 27.8% → hourly+ 32.7%).
- **Social media → sleep:** frequent users have a higher rate of ≤7h sleep (78.3% vs 73.1%), but severe deprivation (≤5h) is non-monotonic (ρ = −0.07), pointing to structural drivers such as early school start times.
- **Sleep → poor mental health is U-shaped:** highest at ≤4 hours (**49.6%**), lowest in the optimal 8–9 hour zone (**16.2%–17.8%**), rebounding to **29.7%** at ≥10 hours (+12.2 pp hypersomnia rebound).

## Multivariate insights

- **The sleep protective buffer:** among well-rested teens (≥8h), frequent social media adds only **+1.4 pp** to poor mental health (16.9% → 18.2%). Among sleep-deprived teens (≤7h), it jumps **+13.1 pp** (21.3% → 34.4%).
- **Triple-Risk Group:** **20.9%** of complete-case students simultaneously have frequent social media use, insufficient sleep, and poor mental health — varying nearly 3× across strata (9.8% to 29.6%).
- **Non-users are not risk-free:** 15.5% of social-media non-users still report poor mental health, and 73.5% of distressed non-users sleep ≤7 hours.
- **Actionable priority:** sleep deprivation is more strongly associated with poor mental health (**OR = 2.11**, ρ = −0.24) than frequent social media (**OR = 1.77**, ρ = +0.14); severe deprivation (≤5h vs 8–9h) reaches **OR = 3.65**.

## Tools

Python — pandas, numpy, scipy, matplotlib, seaborn. Survey-weighted prevalence estimates throughout.

![Poor mental health by social media frequency, from 15.5% for non-users to 33.1% for more-than-once-an-hour users](yrbs.png)


## My opinion

In my opinion — I started this expecting social media to be the main villain. The data said otherwise. Sleep mattered more: OR 2.11 against 1.77, and well-rested students barely showed the social media effect at all (+1.4 points vs +13.1 for the sleep-deprived). That changed how I think about my own phone use at night, honestly. The limit I keep in mind: this is survey data, one snapshot, and "poor mental health" is self-reported. Still, if I had to give one piece of advice from 20,103 students, it would be boring and true — sleep first.

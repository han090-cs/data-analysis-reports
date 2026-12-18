# Students' AI Usage and Academic Performance

**Ace of Data — Data Analysis and Machine Learning, Batch 1 (group project)**

Authors: Han Sis, Hanni Zaw, Htoo Htoo Myint Aung, Khin Thanda Aye, Lai Ye Phoo Thin Thin Oo, Theint Shwe Shin Myo

## Question

Does using AI tools actually improve a student's grades — and which students benefit most? This project separates the effect of AI use from plain study hours ("hard work" vs "smart study") using statistical evidence.

## Data

- Source: Kaggle dataset *"Students' AI Usage and Academic Performance"*
- Sample: **100 students** (high school and college)
- Variables: age, education level, study hours per day, AI use (yes/no), AI tools used (ChatGPT, Gemini, Copilot), purpose of AI use (homework, coding, research), scores before AI, scores after AI, daily screen time

## Hypotheses

1. Do high school and college students get different results from AI tools, and who uses them more effectively?
2. How much can a student's score improve after using AI, given their starting grade?
3. How are study time and score improvement related — can AI reduce study time while keeping results?
4. Does higher screen time hurt results, for AI users and non-users?

## Key findings

- **AI users improved; non-users did not.** Of the 100 students, the 40 who used AI saw their scores rise, while the 60 non-users showed no improvement.
- **Average improvement: +9.85 points.** Regression analysis estimates an AI impact coefficient of **9.85 points** (p < 0.05, statistically significant), with a 95% confidence interval of **8.7 to 11.0 points** — a narrow interval, indicating a stable effect.
- **Top scores rose from 75 to 89.** Before AI use the highest scores topped out around 75 (grades B/C); after AI use, scores reached 89 and a new grade-A group appeared.
- **College students gained more** than high school students on average; Copilot and Gemini users showed larger gains among the tools compared.
- **Lower-performing students gained the most.** Improvement was largest in the low initial-performance group, suggesting AI helps struggling students catch up.
- **Screen time alone is not the enemy.** Both groups averaged 4+ hours of daily screen time. Students with high screen time *and* high study time had a ~90% probability of a score gain above 10 points; high screen time with low study time did not.

## Caveat

The results show association, not proof of causation — whether the gain is real knowledge growth or AI dependency needs further study. The sample is also small (n = 100), so effect sizes should be read as indicative.

## Methods

Descriptive statistics, boxplots/histograms, group comparisons by education level, tool and purpose, and regression analysis with confidence intervals.

![AI users vs non-users: +9.85 points score improvement, 95% CI 8.7 to 11.0](students.png)


## My opinion

In my opinion — the +9.85 points looks big, but I would not trust it too much yet. Only 100 students, and the ones who use AI might already be the more motivated ones. That part we cannot separate with this data. What I do believe is the pattern at the bottom: students who started below 60 gained the most. That matches what I see around me — AI helps most when you are stuck and have nobody to ask. Next time I want a bigger sample and, if possible, the same students tracked over a full term, not just before/after scores.

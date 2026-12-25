# Visitors to Japan — dashboard

Interactive dashboard: https://han090-cs.github.io/data-analysis-reports/japan-visitors/dashboard.html

I am learning Japanese and hoping to study in Japan, so I looked at who actually visits Japan and how that changed around COVID.

## Data

- Source: [Number of visitors to Japan](https://www.kaggle.com/datasets/risakashiwabara/japannumber-of-visitors-to-japan) on Kaggle, uploaded by riicon (82 votes, 2,504 downloads when I checked on 26 Dec 2026).
- The dataset page says the numbers come from government statistics. Its licence is listed as "Other (specified in description)", so I credit the source and do not re-publish the raw CSV files here.
- Monthly file: 17,052 rows, 203 countries/areas, Jan 2017 – Dec 2023 in the file, but Jul–Dec 2023 are all zero. That means the data stops at June 2023, not that nobody visited. The dashboard treats 2023 as Jan–Jun.
- Yearly file: 60 rows, 1964–2023. The 2023 yearly total (10,712,396) matches the Jan–Jun monthly sum, confirming it is a half year.

## What I found

- 2019 was the peak in this data: 31,882,049 visitors. China was the largest source (9,594,394), then South Korea (5,584,597) and Taiwan (4,890,602).
- 2021 fell to 245,862 — less than 1% of 2019.
- In Jan–Jun 2023 there were already 10,712,396 visitors, and the order had changed: South Korea first (3,128,476), Taiwan second (1,770,618), China fifth (594,768).
- Myanmar: 22,915 (2017) → 30,977 (2019) → 1,531 (2021) → 20,798 in just Jan–Jun 2023, close to the whole of 2022 (22,763).
- Long view: 352,832 visitors in 1964 to 31.9 million in 2019, then the COVID drop.

In my opinion — the interesting part is not the peak, it is how fast the mix changed. China did not just shrink, it dropped from first to fifth in this half-year snapshot, while South Korea and Taiwan came back first. I would not call that permanent from six months of data; I would want the full 2023 and 2024 numbers before saying more.

# Myanmar Facebook Comment Emotion Dataset

A purpose-built dataset of Myanmar-language Facebook comments for emotion analysis, collected and curated by Han Sis.

> **Privacy note:** the raw comments are **not published** in this repository. This page documents the methodology and scale only.

## Scale

- **54,857 comments** in the master dataset (row count verified from the master file; collection paused, dataset frozen)

## Why build it

Public emotion-analysis datasets barely cover Burmese. Myanmar-language social media text has its own spelling variation, mixed Myanmar/English usage, and topic-specific vocabulary, so a locally collected, consistently labeled dataset is needed before any classifier can be trusted.

## Methodology

- **Collection:** comments gathered from public Myanmar Facebook pages/posts around major discussion topics, read-only.
- **Cleaning:** text only — emoji stripped; each row keeps its own comment date; no age or demographic inference of any kind.
- **Labeling:** emotion labels applied for analysis; motivation-related comments were found to be concentrated in a small number of authors, so topic-level conclusions are drawn with that concentration in mind rather than treating the sample as representative.
- **Ethics:** no following/joining to gain access; collection stopped and reported whenever platform throttling appeared; raw text stays private.

## Use

The dataset supports Burmese emotion classification experiments and descriptive analysis of how Myanmar users express emotion online. A first analysis notebook exists locally; findings will be published here as summary reports (aggregates only, no raw comments).

![Myanmar comment emotion dataset size: 54,857 comments, collection paused](emotion.png)


## My opinion

In my opinion — collecting this dataset taught me more than analysing it. Burmese comments are messy: mixed English, creative spelling, sarcasm everywhere. Any emotion classifier trained on clean translated data will fail on this, and that is exactly why I wanted local data first. The weak point is clear to me too — a few very active authors dominate some topics, so I cannot claim this represents "Myanmar Facebook" as a whole. Collection is paused for now. When I restart, I want more pages and more balance before I train anything serious on it.

# Chocolate Sales — EDA Practice Report

**Important: this is not real sales data.** The dataset is a practice / synthetic-style file, so the numbers below describe the file only. They should not be used as evidence about any real chocolate company or market. The point of this project was to practise cleaning, grouping, and checking whether data makes sense.

## Data

- File: `Chocolate Sales.csv` (analysed in `chocolate_eda_simple.ipynb`)
- Shape: **1,094 rows × 6 columns** — Sales Person, Country, Product, Date, Amount, Boxes Shipped
- No missing values and no duplicate rows
- Date range in the file: **3 January 2022 to 31 August 2022**
- Cleaning: removed `$`, commas, and spaces from Amount, converted it to a number, and converted Date text to real dates

## Headline numbers in the file

- Total Amount: **$6,183,625**
- Total Boxes Shipped: **177,007**
- Mean order Amount: **$5,652.31**; median: **$4,868.50**
- Amount range: **$7 to $22,050**
- IQR outlier check: 16 orders above the Amount upper limit of $16,482.38, and 26 orders above the Boxes Shipped upper limit of 466.88

## What the groupings show

Australia has the highest total in the file at **$1,137,367** from 205 orders, followed by the UK ($1,051,792), India ($1,045,800), the USA ($1,035,349), Canada ($962,899), and New Zealand ($950,418). The UK has the highest average order value at **$5,908.94**, even though it is second in total.

![Total revenue by country](revenue-by-country.png)

The top product is Smooth Sliky Salty at **$349,692**, then 50% Dark Bites ($341,712) and White Choc ($329,147). I grouped the 22 products into five simple categories. Nuts & Caramel is the largest category at **$1,684,291**, followed by Flavored ($1,373,848), Classic ($1,172,171), Dark Chocolate ($1,152,347), and Drink & Baking ($800,968).

![Revenue by product category](revenue-by-category.png)

Monthly totals move up and down without a clear trend: January is highest at **$896,105**, April is lowest at **$674,051**, and June rises again to $865,144. Monday is the highest weekday in the file ($1,385,783) and Friday the lowest ($1,061,774). With only eight months and synthetic-style data, I would not call this seasonality.

![Monthly revenue, January to August 2022](monthly-revenue.png)

The top sales person in the file is Ches Bonnell at **$320,901**, against a team average of $247,345. The lowest is Wilone O'Kielt at $138,523. Because the data is not real, this is only a grouping exercise, not a judgement of any person.

## The reality check — why I do not trust this data

This is the most useful part of the notebook. In real sales data, shipping more boxes should usually mean a larger amount. Here the correlation between Boxes Shipped and Amount is **-0.0188**, basically zero.

![Boxes shipped vs sales amount](boxes-vs-amount.png)

Price per box also makes no sense. One row has $4,291 for 1 box, while another has $7 for 518 boxes. On top of that, **every Amount value is divisible by 7**, which real prices almost never do. Together, these checks say the file was generated for practice, not collected from real orders.

## Methods

pandas for cleaning and groupby summaries, matplotlib and seaborn for charts, IQR for outlier checks, and Pearson correlation for the Boxes vs Amount check. Full steps are in `chocolate_eda_simple.ipynb`.

## My opinion

In my opinion — the country and product charts are fine for practising EDA, but the reality check is the real lesson here. A clean file with no missing values can still be fake. Checking correlation, price per box, and simple patterns like "divisible by 7" took only a few lines, and it changed how the whole report should be read. Next time I get a sales dataset, I will run those checks before I believe any ranking in it.

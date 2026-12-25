# Earthquakes in Japan — EDA and dashboard

**Dashboard:** https://han090-cs.github.io/data-analysis-reports/earthquake-japan/dashboard.html

I started from the Kaggle dataset [Earthquake in Japan](https://www.kaggle.com/datasets/stpeteishii/earthquake-in-japan), then found that file stops in March 2023. So I downloaded the same Japan bounding box from the public [USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/) through 26 December 2026.

## Data

- 15,895 earthquakes, 2000-01-03 to 2026-12-24
- Magnitude 4.5 and above only
- Latitude 25.513–46.702, longitude 127.441–150.293
- Median magnitude 4.7; median depth 34 km
- Strongest: magnitude 9.1 on 2011-03-11, 2011 Great Tohoku Earthquake, Japan
- Busiest year in this file: 2011 with 3,717 events

Smaller earthquakes below magnitude 4.5 are not included. That matters: the counts are useful for comparing stronger events, not for saying how often Japan shakes in total.

## Charts

![Earthquakes per year](chart_year_counts.png)

2011 stands out because of the Tohoku earthquake and its aftershocks. I would not read the later years as a simple “increasing trend” without checking catalog completeness first.

![Magnitude distribution](chart_magnitude.png)

Most events sit just above the 4.5 cut-off. Strong events are rare, which is exactly why the 2011 spike changes the whole picture.

![Map scatter](chart_map_scatter.png)

The points follow Japan's island arc and the offshore subduction zones. This is a scatter of longitude and latitude, not a coastline map.

![Depth distribution](chart_depth.png)

Most events are shallow to intermediate depth. A small number are very deep, up to 683 km.

## Files

- `dashboard.html` — year and magnitude filters, map scatter, charts, strongest-events table
- `earthquake_japan_eda.ipynb` — notebook; downloads from USGS in Google Colab, no CSV upload needed
- Chart PNGs used above

## Source and licence

Source data: USGS Earthquake Catalog. Original Kaggle dataset: “Earthquake in Japan” by stpeteishii, CC0. Query downloaded 26 December 2026: `starttime=2000-01-01`, `endtime=2026-12-27` (exclusive), bounding box above, `minmagnitude=4.5`.

## In my opinion —

The honest limit is the 4.5 cut-off. Inside that limit, the story is clear: Japan has hundreds of magnitude 4.5+ events in a normal year, and one great earthquake can dominate a whole decade of counts. For a dashboard, the map and the 2011 spike are the two things worth showing first.

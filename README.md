# Video game sales: what makes a game sell

An analysis of video game sales for Ice, an online game store, to find which platforms, genres and regions to focus on in the 2017 advertising campaign.

## The question

Which patterns decide whether a game succeeds, so the store can pick potential best sellers and plan its campaigns? The project looks at platforms, genres, review scores, regional markets and ESRB ratings, and tests two hypotheses about user ratings.

## Data

The data comes from the TripleTen Data Scientist course and isn't included in this repository. The notebook reads it from `/datasets/games.csv`, the path used on the course platform: one row per game and platform, with release year, genre, sales in North America, Europe, Japan and other regions, critic and user scores, and ESRB rating.

## Approach

- Cleaned the data: lowercase column names, `tbd` user scores treated as missing, missing years, scores and ratings left missing (filling them would be guesswork), two nameless rows and one duplicate dropped, and a total sales column added.
- Looked at releases per year and platform lifecycles to pick the period for a 2017 forecast: 2014 to 2016.
- Compared platforms, genres and regions on totals and on sales per game, with the PS4 and Xbox One versions of the same titles compared head to head.
- Measured how critic and user scores relate to sales.
- Tested two hypotheses with the t-test for two independent samples, using Levene's test to decide whether the variances can be treated as equal (alpha 0.05), and checked how the results change with the period.

## Key results

- **Platforms:** PS4 (40% of 2014 to 2016 sales) and Xbox One (19%) lead. On the same titles, the PS4 version sold more than the Xbox One version 93.2% of the time. 3DS is third (12%) and leads in Japan.
- **Reviews:** on PS4, critic scores are moderately linked to sales (correlation 0.40), while user scores show no link (-0.04).
- **Genres:** Action sells the most in total, but shooters sell the most per game (median `$0.52M`), followed by sports games.
- **Regions:** North America and Europe look alike (PS4 and Xbox One; shooters, action and sports). Japan differs: 3DS leads, role-playing and action games make up two thirds of sales, and most sales come from games without an ESRB rating.
- **Hypotheses (2014 to 2016):** no evidence that Xbox One and PC user ratings differ (p = 0.116); Action and Sports user ratings do differ (p = 1.18e-14), with Sports about 1.5 points lower. Both results reverse when all years are used, because the older data describes a different market.
- The notebook ends with recommendations for the 2017 campaign and the limits of the data.

## Charts

The `charts/` folder holds the notebook's sixteen charts, including games released per year, sales by platform and release year, sales per game, critic and user scores against sales, sales by genre, regional shares, and the user score distributions used in the hypothesis tests.

## Tools

Python, pandas, NumPy, Matplotlib, SciPy, Jupyter Notebook

## Files

```
README.md
video-game-sales-analysis.ipynb   the analysis notebook, with its outputs
charts/                           the charts from the notebook as PNG files
```

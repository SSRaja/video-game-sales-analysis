# Video game sales: where to aim a 2017 campaign

An analysis of video game sales up to 2016 for an online game store planning its 2017 advertising: which platforms, genres and regions sold, and how review scores relate to sales.

It is the Sprint 5 project (Integrated Project 1) of TripleTen's Data Scientist program. The brief and the data come from the course, and the store, Ice, is the course's scenario.

**Notebook:** [video-game-sales-analysis.ipynb](video-game-sales-analysis.ipynb)

## Results

- **Platforms:** PS4 (40% of the sales of games released in 2014 to 2016) and Xbox One (19%) lead. On titles released on both, the PS4 version outsold the Xbox One version 93.2% of the time. 3DS is third (12%) and leads in Japan.
- **Genres:** Action sells the most in total, but shooters sell the most per game (median `$0.52M`), followed by sports games. Totals and medians give different rankings because a few hits carry the totals.
- **Reviews:** on PS4, critic scores have a moderate link with sales (correlation 0.40) and user scores none (-0.04). This is an association: big-budget games tend to get both better reviews and more marketing.
- **Regions:** North America and Europe look alike. Japan differs: 3DS leads, role-playing and action games make up two thirds of sales, and most sales come from games without an ESRB rating.

![Sales by release year for the six biggest platforms, showing each platform rising and fading over about ten years](charts/02-sales-by-release-year-six-biggest-platforms.png)

Platforms last about ten years and a new generation arrives every five to seven, which is why the analysis uses 2014 to 2016 for a 2017 forecast.

![Median sales of the same titles on PS4 and on each other platform](charts/09-median-sales-of-the-same-titles-ps4-vs-other-platforms.png)

Comparing the same titles on two platforms removes the effect of each platform having a different catalog.

**Two hypothesis tests on user ratings (2014 to 2016, alpha 0.05)**

- Xbox One vs PC: no evidence of a difference across all games (6.59 against 6.30, p = 0.116). But on the 73 titles rated on both platforms, the Xbox One version scores 0.57 points higher (paired test, p = 9.85e-06). The answer depends on whether all games or the same games are compared.
- Action vs Sports: different (6.76 against 5.23, p = 1.18e-14).
- Both decisions change when all years are used instead of 2014 to 2016, because the older data describes a different market. Action still scores higher than Sports over all years, but the gap almost disappears.

## Approach

- Cleaned the data: lowercase column names, `tbd` user scores treated as missing, missing years, scores and ratings left missing because filling them would be guesswork.
- Chose the period from platform lifecycles before running any test.
- Compared platforms, genres and regions on totals and on sales per game.
- Tested the two hypotheses with a t-test for independent samples (Levene's test first), then checked how the results change with the period.

## What was added after the course project

The paired comparison of Xbox One and PC ratings on shared titles. Everything else is the project as submitted, with the leftover template comments removed. The charts use one common style, set in a cell after the imports. The numbers they show are unchanged.

## Limits

- **Release year, not sales year.** Sales are each game's total up to the end of the data, grouped by the year the game came out. They are not sales during that calendar year, and older releases have had longer to sell.
- 2016 is incomplete, so it is used for shares and not for judging growth.
- Repeated titles: the same game appears on several platforms, so observations within a genre or platform aren't fully independent.
- Only 237 of the 376 PS4 games have a critic score, and games without an ESRB rating make up 61.1% of Japanese sales.
- Sales are in USD million, as the course's description of the data gives them.

## Data

`games.csv`, one row per game and platform: `Name`, `Platform`, `Year_of_Release`, `Genre`, `NA_sales`, `EU_sales`, `JP_sales`, `Other_sales`, `Critic_Score`, `User_Score`, `Rating`. The file comes from the TripleTen course and isn't included in this repository.

## Run it

The notebook looks for the data in `/datasets` (the course platform), then in a `data/` folder next to the notebook. Setting the `DATA_DIR` environment variable overrides both.

```
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook video-game-sales-analysis.ipynb
```

`requirements.txt` pins the versions the notebook was last run with, on Python 3.9.

## Tools

Python, pandas, NumPy, Matplotlib, SciPy, Jupyter

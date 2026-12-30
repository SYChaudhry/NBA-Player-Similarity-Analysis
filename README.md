# NBA Player Similarity Analysis

**Who had the closest statistical profile to LeBron James, Stephen Curry and Nikola Jokić in 2024–25?** I compared 374 players across ten box score statistics using cosine similarity. The closest matches were Cade Cunningham for James, Donovan Mitchell for Curry and Giannis Antetokounmpo for Jokić.

[Explore the notebook](nba_player_similarity_analysis.ipynb) · [View all 30 rankings](results/top_10.csv) · [Read the original article](https://medium.com/@SYChaudhry/which-nba-players-are-most-similar-a-data-science-similarity-analysis-9b6f34453c79)

![Five nearest matches per player. Cunningham leads for James at 0.99847, Mitchell for Curry at 0.99957 and Antetokounmpo for Jokić at 0.99630.](results/closest_matches.png)

The chart zooms in on the range from 0.993 to 1. A score close to 1 means two players have similar proportions across the selected statistics. They can still differ in scoring volume, defensive role or shot selection.

## How much does scaling matter?

Minutes and points often reach the tens, while shooting percentages range from 0 to 1. Normalizing each player's row preserves those differences in scale. As a follow-up to the article, I standardized each statistic across the 374 players and reran the rankings.

| Reference player | Original closest match | After standardizing each statistic | Top 10 overlap |
| --- | --- | --- | ---: |
| LeBron James | Cade Cunningham | Cade Cunningham | 5 of 10 |
| Stephen Curry | Donovan Mitchell | Damian Lillard | 4 of 10 |
| Nikola Jokić | Giannis Antetokounmpo | Luka Dončić | 3 of 10 |

**Cunningham stayed first for James.** Lillard moved from fourth to first for Curry, and Dončić moved from second to first for Jokić. The second comparison asks which players stand out in similar ways relative to the sample average. Neither ranking establishes that two players are interchangeable on the court.

## Data and method

1. **Select one row per player.** The included [Basketball Reference export](2024_25_NBA_Player%20Stats_Per_Game.csv) contains 500 rows from the [2024–25 regular season](https://www.basketball-reference.com/leagues/NBA_2025_per_game.html). Keeping combined season totals for players who changed teams removes 112 team splits, leaving 388 players.
2. **Check missing percentages.** Fourteen players lack a shooting percentage because they recorded no attempts in that category. Eleven of them are centers, so excluding incomplete records leaves fewer centers available for comparison. The final sample includes 13 players who appeared in fewer than ten games.
3. **Compare profiles.** For each player, use minutes, rebounds, assists, steals, blocks, turnovers and points per game, plus field goal, three-point and free throw percentages. L2-normalize each row and compute cosine similarity across 69,751 unique player pairs with scikit-learn.
4. **Rank the matches.** Remove each reference player by name, rank the remaining players at full precision and keep the first ten. The notebook checks that the matrix is symmetric and that no list includes its own reference player.

## Run locally

Tested with Python 3.13.9. From the repository root on macOS or Linux, run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab nba_player_similarity_analysis.ipynb
```

On Windows PowerShell, create the environment with `py -3.13 -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Then run the last two commands above.

In JupyterLab, restart the kernel and run all cells. The notebook reads the included CSV and regenerates `results/top_10.csv` and `results/closest_matches.png`. No API key or additional download is needed for the data.

Shazab Chaudhry · University of Maryland · INST414

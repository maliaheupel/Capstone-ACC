# ACC Reality Check
**Project Overview**

This project analyzes ACC men's basketball teams to determine which teams are performing as well as their records suggest and which teams may have benefited from easier early-season schedules.

We combine Bart Torvik team ratings with ESPN game results and box scores, store the processed data in a SQLite database, answer six analytical questions using SQL, and publish results through a FastAPI application.

**Team Members**

Jennifer Lutchen

Malia Heupel

Claire Zhang

**Data Sources**

Bart Torvik Team Ratings

Source: https://barttorvik.com/2027_team_results.csv

**Saved Torvik snapshots:**

November 23, 2026
November 24, 2026
November 25, 2026
November 27, 2026
November 29, 2026
November 30, 2026
December 1, 2026

The Torvik ratings file contains team records, Barthag ratings, adjusted offensive efficiency, adjusted defensive efficiency, and other team-level statistics. Multiple dated snapshots are saved so that ratings from before a game can be used when evaluating prediction accuracy.

**ESPN Public JSON API**

Scoreboard endpoint:

https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/scoreboard

Game summary endpoint:

https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/summary

Latest pull: December 1, 2026

Current game-date coverage: November 1 through December 1, 2026.

The ESPN scoreboard data provides game IDs, dates, teams, scores, and game status. The game summary endpoint provides team and player box-score statistics.

**Running the Notebook**

Open the final capstone .ipynb notebook in Google Colab or another Jupyter environment.

Make sure the saved Torvik snapshot CSV files are available to the notebook.

Run the notebook from the beginning using Runtime → Run all.

The pipeline downloads or reads cached ESPN scoreboard and game-summary data.

The pipeline cleans and combines the ESPN and Torvik data and loads it into acc.db.

The notebook then runs the SQL queries for Questions 1–6 and creates the required charts.

The database load uses primary keys and INSERT OR REPLACE so the pipeline can be rerun without creating duplicate rows.

**SQLite Database**

The project database is:

acc.db

It contains the following six main tables:

teams: Contains team-level information used throughout the project.

team_crosswalk: Matches ESPN team names and IDs with the corresponding Bart Torvik team names.

ratings: Contains Bart Torvik ratings for each team on each saved snapshot date. Multiple snapshot dates are retained so historical ratings can be used.

games: Contains one row per finished game, including the game date, home and away teams, and scores.

team_games: Contains one row per team per game. Each finished game therefore has two rows. Statistics include points scored, points allowed, margin, box-score totals, and estimated possessions.

player_games: Contains one row per player per game with statistics including minutes, points, rebounds, assists, steals, blocks, and turnovers.

**Live API**

The FastAPI application is deployed at:

https://jlutch.pythonanywhere.com

Interactive FastAPI documentation:

https://jlutch.pythonanywhere.com/docs

**Available Routes**

**GET /teams**

Returns all 18 ACC teams with their record, efficiency margin, average opponent Barthag, and a short descriptive label.

**GET /teams/{team}**

Returns a summary for one team along with its five most recent games.

**GET /games?date=YYYY-MM-DD**

Returns games in the database played on the specified Eastern date.

**GET /matchup?a=TEAM_A&b=TEAM_B**

Compares the current ratings of two ACC teams, identifies the favorite by Barthag, and reports the difference in efficiency margin.

**GET /leaders?stat=STAT**

Ranks ACC players by the requested statistic. Supported statistics include points, rebounds, assists, steals, and blocks.

**Analysis**

The final notebook answers all six required questions using SQL queries against acc.db:

Record versus rating

Strength of opponents

Close games and recent form

Pace and points per possession

Who carries each team

Whether Barthag predicts the winner

The notebook also contains the four required visualizations.

**Reflection**

*The Crosswalk*:

Many of the ESPN team names and Torvik team names did not match as each used different team names for the same team. We used the crosswalk to standardize all of the team names. For example, ESPN had NC State whereas Torvik had N.C. State, so the crosswalk normalized all of those names to N.C. State. After the crosswalk all 18 ACC teams were matched correctly. This is very important because an unmatched ACC team would not be able to connect its ESPN games to its Torvik ratings which could mess up several analyses performed throughout the code. This could result in missing ratings, incorrect opponent-strength calculations, missing or incomplete rows, and potentially wrong rankings/conclusions during the analysis, so matching each team was integral to the functioning of the project. 

*A Pipeline Decision*:

One decision we made was to standardize all the game times from UTC to EST before extracting the calendar date. Converting the timezones first prevented late-night games, especially on the West Coast, from rolling past midnight and being recorded on the following day. Alternatively, we could have left the game times in UTC without adjusting for the 5 hour difference. Since UTC is 5 hours ahead of EST, late night games would have been recorded on the following calendar date. This could have caused duplicate entries or misaligned joins when matching games against weekly rating snapshots.

*Trust*:
Since part of the code relies on the snapshots, those parts of the code would break first.  This is because the snapshots are manually taken by us; if the code ran every morning automatically, this doesn't mean that the snapshots and snapshot dates would continue to be updated as well.  Thus, the quality of our analysis that is based on looking at old ratings, like in questions 1, 6, etc., would degrade rapidly and break first.

*Your numbers and Torvik's*:

One place where our calculations and Torvik's told different stories was comparing team winning percentages from our games table against Torvik's adjusted efficiency margin (adjoe - adjde) in Question 1. Teams like Pittsburgh (1.000 win percentage, 15.86 efficiency margin), Boston College (0.875, 8.78), and Georgia Tech (0.750, 0.49) looked much stronger by raw winning percentage than by Torvik's efficiency margin, whereas Duke posted one of the top efficiency margins (27.50) despite two losses. We believed Torvik's efficiency ratings over raw winning percentage as a measure of true team strength because efficiency accounts for opponent quality and margin of victory rather than treating every win or loss equally.

*Teamwork*:

We divided up the work by divvying up the required questions and pipeline setup amongst ourselves.  Once the pipeline was set up, the tasks of answering the questions could be done mostly asynchronously and in parallel, so it made sense to divide up the work like this.  Of course, we would still check in intermittently with one another to see that everything was still on track.  Given extra time, we would continue to update the snapshots to increase the data we have regarding old ratings, new games, etc.  Additionally, we could do deeper analysis with other statistics that we didn't cover, like comparing close game records over windows of varying lengths for question three, to see how they compare.

**Presentation**

Presentation video: https://drive.google.com/file/d/1ZOaZdKuO54bjrPeQkYU91EoH_9lGtcTL/view?usp=sharing

Presentation slides: https://docs.google.com/presentation/d/1y75WzWKweel3zPHCpug7hlQekfue5pDCbjBWT_iqoPw/edit?usp=sharing

# sportsleader-data

Parquet files of game, player, team, and roster data for MLB, NBA, NFL, NHL, college football, and men's college basketball. One file per league, data set, and season. Current seasons are rebuilt every night. Older seasons are added by a backfill that is started by hand.

`sportsleader-data` (formerly `WalrusQuant/bayesratings-data`; that old name still redirects here) replaced the old `bayesRatings` nightly cron export. The nightly publish, the freshness check, and the one-season backfill are GitHub Actions workflows in [`.github/workflows/`](.github/workflows). The Python package in this repository is still named `bayesratings` (the `bayesratings/` directory). There is no `pyproject.toml` or `setup.py`. From the repository root, after `pip install -r requirements.txt`, the workflows run `python -m bayesratings.nightly` and `python -m bayesratings.season_backfill` on Python 3.12. Dependencies are pandas and pyarrow.

Downloads are GitHub Release assets. A file keeps the same URL when a new copy is published.

## URLs

```
https://github.com/WalrusQuant/sportsleader-data/releases/download/<tag>/<file>.parquet
```

- Tag: `<league>_<dataset>` (for example `nba_games`, `mlb_batting_game_logs`)
- File: `<season>.parquet` (for example `2027.parquet`)

Sample:

https://github.com/WalrusQuant/sportsleader-data/releases/download/nba_games/2027.parquet

The file list is `manifest.json` on the `manifest` release. Each entry has `url`, `rows`, `columns`, `bytes`, `sha256`, `league`, `dataset`, and `season`.

https://github.com/WalrusQuant/sportsleader-data/releases/download/manifest/manifest.json

A client can read the manifest and download a file only when its `sha256` has changed.

## Coverage

Pro seasons go back to the first year ESPN's player box is reliable. College seasons start later. The nightly job refreshes only the current season. Older seasons are added by the backfill below.

- NFL from 1999. The season number is the year the season starts. 1998 has no games.
- NBA from the 1993-94 season. The season number is the year the season ends, so 1993-94 is `1994`. The 1992-93 season has no player box.
- NHL from the 1993-94 season (`1994`). The 1992-93 season has no games. There is no 2004-05 season (`2005`); it was not played.
- MLB from 2003. The season number is the calendar year. 2002 has games and team lines and no player box.
- College football (`cfb`) from 2021. The season number is the year the season starts.
- Men's college basketball (`cbb`) from the 2020-21 season (`2021`). The season number is the year the season ends.

On a pro season older than the original files (MLB and NFL before 2021, NBA and NHL before 2022), a final that ESPN reports as 0-0 with no team or player box is published with empty scores and status `final_no_data`. The game stays in the schedule. It is left out of the team box and team counting files. The coverage report counts these as `games_missing_score`. A current season is not changed. A stat that is missing or zero on every row is stored as null. That is how ESPN filled stats it did not track yet: NHL skater ice time in the 1990s, NBA plus/minus before 2008-09, NFL receiving targets before 2009, and MLB batter pitch counts through at least 2008. A zero next to any other value in that season stays zero. Current-season files are not rewritten by this rule.

Each backfilled season also publishes a coverage report at `https://github.com/WalrusQuant/sportsleader-data/releases/download/coverage/<league>_<season>.json`. The manifest's `coverage` object points at it (`nba:1994` and the rest). The report has the game count, how many of those games had a player box, whether that share is under 95 percent, the stats that were stored as null, and the team abbreviation and name ESPN used that season. Relocated clubs keep that season's name (Seattle SuperSonics, Montreal Expos, Atlanta Thrashers, Hartford Whalers, Quebec Nordiques, Vancouver Grizzlies, Houston Oilers). A team on the current ESPN directory is not dropped for appearing a handful of times, and a team that played at least five games in the season is kept even if the franchise is gone.

College football is FBS only (ESPN group 80), including games against FCS teams and bowls. Men's college basketball is Division I (ESPN group 50), including games against non-Division I teams and the postseason. A college season file is created by the backfill workflow below. The nightly update then refreshes that current season.

Ids in the files are ESPN ids.

- `game_id` is the ESPN event id.
- `team_id`, `opponent_id`, `home_team_id`, and `away_team_id` are ESPN team ids.
- `player_id` is the ESPN athlete id.

Team abbreviations and names, and player names, are on the rows, so a file can be used on its own. `season_type` is `regular`, `postseason`, `preseason`, or `nba_cup_final`. Files are Parquet with zstd compression. Timestamps are UTC.

Column names and types for each file are in the manifest. This page does not repeat them.

## Data sets

| Data set | Leagues | What it holds |
|---|---|---|
| `games` | mlb, nba, nfl, nhl, cfb, cbb | Schedule and results, one row per game (upcoming games have no score). |
| `team_box_scores` | mlb, nba, nfl, nhl, cfb, cbb | ESPN team box line, one row per team per game. College rows use the pro columns and leave a stat blank when ESPN does not send it. |
| `team_game_stats` | mlb, nba, nfl, nhl, cfb, cbb | Full team counting stats for and against, one row per team per game. College football follows the NFL columns. College basketball follows the NBA columns. |
| `player_game_logs` | nba, cbb | NBA and men's college basketball box line, one row per player per game. College rows leave plus/minus blank. |
| `skater_game_logs` | nhl | NHL skater box line, one row per player per game. |
| `goalie_game_logs` | nhl | NHL goalie box line, one row per goalie per game. |
| `batting_game_logs` | mlb | MLB batting line, one row per batter per game. |
| `pitching_game_logs` | mlb | MLB pitching line, one row per pitcher per game. |
| `passing_game_logs` | nfl, cfb | NFL and college football passing line, one row per passer per game. College rows have QBR. Sacks, sack yards, and passer rating are blank when ESPN does not send them. |
| `rushing_game_logs` | nfl, cfb | NFL and college football rushing line, one row per rusher per game. |
| `receiving_game_logs` | nfl, cfb | NFL and college football receiving line, one row per receiver per game. College rows leave targets blank. |
| `rosters` | mlb, nba, nfl, nhl | ESPN roster entries with the time span each was current (valid_to empty = still current). |
| `injuries` | mlb, nba, nfl, nhl | Injury entries: ESPN (all leagues), NBA official report, NFL practice report. |
| `transactions` | mlb, nba, nfl, nhl | Transactions: ESPN (all leagues) and MLB official. |
| `depth_charts` | nfl | NFL depth chart slots with the time span each was current. |
| `probables` | mlb, nhl | Probable starting pitchers and goalies. ESPN lists the pre-game goalie (`source` `espn`, status Expected or Confirmed). After an NHL game, the official starter is added (`source` `nhl_api`, status Confirmed). |
| `lineups` | mlb, nba, nhl | Announced lineups: MLB batting orders, NBA starting fives, NHL even-strength lines and defense pairs, ESPN pre-game. NHL rows with `source` `nhl_api` are post-game: `role` is `line_ev`, `slot` is `f1`…`f4` for a forward line and `d1`…`d3` for a defense pair, and `game_id` / `game_date` are filled. A unit is a forward trio or defense pair that shared at least two minutes at 5-on-5, in any period including overtime. Each team keeps the four longest forward lines and three longest defense pairs that do not share a player. Older rows may still have `source` `daily_faceoff` and an empty `game_id`. No columns were added. |
| `weather` | mlb, nfl | Game weather: ESPN conditions and National Weather Service hourly outlook for the venue. |

## Update schedule

Nightly publishing is [`.github/workflows/nightly.yml`](.github/workflows/nightly.yml) (`Nightly data update`).

GitHub schedules are UTC. The file sets two cron lines, `15 9 * * *` and `15 10 * * *` (09:15 and 10:15 UTC). 09:15 UTC is 4:15 AM America/Chicago in daylight time and 3:15 AM in standard time. 10:15 UTC is 5:15 AM in daylight time and 4:15 AM in standard time. In daylight time the 09:15 UTC run is the scheduled publish, and the 10:15 UTC run skips once today's manifest exists. In standard time the 09:15 UTC run is before 04:00 and leaves the files unchanged, and the 10:15 UTC run is the scheduled publish. A schedule that GitHub starts late still updates once, unless this Chicago date is already published.

- A scheduled run before 04:00 America/Chicago succeeds and leaves the files unchanged. That run skips the manifest fetch.
- A scheduled run at or after 04:00 reads `generated_at` on the published manifest. It updates when that timestamp is on a Chicago date other than today. If the manifest cannot be read, or `generated_at` is missing, the job fails.
- `workflow_dispatch` updates on every manual run, including when today's manifest is already published.
- The concurrency group is `nightly-data` with `cancel-in-progress: false`. A second run waits for the first. After the first publishes today's manifest, the waiting scheduled run skips.
- Permissions are `contents: write`. The job checks out the repo, sets up Python 3.12, and, when the decide step chooses to update, installs `requirements.txt` and runs `python -m bayesratings.nightly`.

That command loads the current-season Parquet files and refreshes today and the two days before it: games, team box scores, team game stats, and player game logs. Summary requests run 4 at a time, and only for games that are new or whose score changed. College football and men's college basketball join that run after their current-season files have been published. A backfill of an older college season does not by itself start the nightly college update. It also refreshes current ESPN rosters, new ESPN injury details, ESPN transactions, NFL depth charts, and ESPN probables and weather. NBA.com starting lineups are refreshed for the last eight days through the next day. NHL starters, forward lines, and defense pairs are read from the official NHL API for completed games in that same window that do not already have both the official starters and the lines. A game whose shift chart is empty is read again on a later night until 48 hours after the opening faceoff. A changed file is published again at the same URL. Older seasons are left in place.

NBA official injury reports, NFL practice reports, MLB Stats API transactions, and National Weather Service forecasts stay as already published. If a lineup page is missing or the source blocks the fetch, that page is logged and skipped. The rest of the nightly publish still runs.

## Freshness watchdog

[`.github/workflows/freshness-watchdog.yml`](.github/workflows/freshness-watchdog.yml) (`Freshness watchdog`) runs only on `workflow_dispatch`. An external scheduler starts it around 5:30 AM America/Chicago, after the nightly update. The `check-freshness` job fetches the published manifest with the runner's Python. It exits 0 when `generated_at` is today's America/Chicago date. It exits non-zero when that timestamp is another Chicago date, when `generated_at` cannot be parsed, or when the manifest cannot be read. Permissions are `contents: read`.

## Backfill one season

[`.github/workflows/backfill.yml`](.github/workflows/backfill.yml) (`Backfill one season`) builds one league and one season, then uploads that season's files and its coverage report. The only trigger is `workflow_dispatch`.

- `league` (required): `cfb`, `cbb`, `mlb`, `nba`, `nfl`, or `nhl`.
- `season` (required): season year. College football, NFL, and MLB use the year the season starts. Men's college basketball, NBA, and NHL use the year the season ends.
- `force` (default false): rebuild and upload even when this season is already in the manifest. A forced run deletes `backfill-cache` and skips the cache restore and save steps.
- `max_dates` (default empty): stop after this many scoreboard dates. Empty means the whole season window, still subject to the time limit below. A value that is not a number fails the step.

The concurrency group is `season-backfill-<league>-<season>` with `cancel-in-progress: false`. That group is separate from `nightly-data`, so a pending nightly run stays queued. Permissions are `contents: write`. The job timeout is 180 minutes. It uses Python 3.12. When `force` is false, the job restores a previous `backfill-cache` for that league and season (cache keys prefixed `season-backfill-<league>-<season>-`) and saves the cache at the end, including after a failure. The save step is `continue-on-error`.

The run command is `python -m bayesratings.season_backfill` with `--cache backfill-cache`, `--summary-workers 4`, and `--max-minutes 150`, plus `--force` when `force` is true and `--max-dates` when `max_dates` is set. Summary requests run 4 at a time. A request that returns 429 or a server error is retried with exponential backoff. The script stops after 150 minutes, before the next date, and prints `RESULT incomplete=1`. A stop with no request errors still exits 0, so a green run can be unfinished. Finished dates stay in the cached database. The upload waits until every date in the season window is done. Run the same inputs again to continue. Set `force` to true only when that season should be rebuilt and uploaded again. When the season is already in the manifest and `force` is false, the script skips the fetch and the upload.

The workflow accepts a dispatch at any hour. `python -m bayesratings.queue_seasons --run` dispatches only from 9:00 AM until 1:00 AM America/Chicago, so a 150-minute run finishes before the 4:15 AM CT nightly cron. From 1:00 AM until 9:00 AM it exits without dispatching. `--anytime` overrides that window.

One season:

```
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=cfb -f season=2024
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=cbb -f season=2025
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=nfl -f season=1999
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=nba -f season=1994
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=nhl -f season=1994
gh workflow run backfill.yml --repo WalrusQuant/sportsleader-data -f league=mlb -f season=2003
```

Watch that run, then repeat the next season only after it finishes. `gh run watch --exit-status` can exit 0 while the log still says `RESULT incomplete=1`. Read that line before starting the next season:

```
gh run list --repo WalrusQuant/sportsleader-data --workflow backfill.yml --limit 1 --json databaseId,status,url,createdAt
gh run watch <run-id> --repo WalrusQuant/sportsleader-data --exit-status
```

A range for one league, newest missing season first and one run at a time. The commands below print the `gh` lines. Add `--run` to dispatch them and wait, inside the 9:00 AM to 1:00 AM window above. NHL 2005 is skipped. `--run` checks the log for `RESULT incomplete=1` and dispatches that season again, up to 6 attempts.

```
python -m bayesratings.queue_seasons --league nfl --from-season 2020 --to-season 1999 --print
python -m bayesratings.queue_seasons --league nba --from-season 2021 --to-season 1994 --print
python -m bayesratings.queue_seasons --league nhl --from-season 2021 --to-season 1994 --print
python -m bayesratings.queue_seasons --league mlb --from-season 2020 --to-season 2003 --print
```

College football seasons are 2021 through the current season. Men's college basketball seasons are 2021 (2020-21) through the current season. The current season has to be backfilled once before the nightly job will refresh it. A backfill of an older season does not change the nightly league list.

## License and attribution

Game, box score, roster, injury, transaction, lineup, depth-chart, and weather rows are collected from public sources, chiefly ESPN. Some data sets also include rows from the MLB Stats API, the NBA official injury report, nflverse, the official NHL API, or the National Weather Service, as named in the data set above. Older lineup and probable files may still contain Daily Faceoff rows from before that switch.

sportsleader-data is not affiliated with ESPN, those sources, or the leagues. These files are a convenience copy of that data. No other license is granted here; the underlying data remains under the terms of its source. Attribute game data to ESPN (and to the other source named on the data set) and these files to sportsleader-data: https://github.com/WalrusQuant/sportsleader-data

These files do not include ratings, forecasts or betting lines.

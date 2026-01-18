# Football Database

SQLite database with football/soccer match data from [OpenFootball](https://github.com/openfootball).

## Download

Download the latest `football.db` from the [Releases](https://github.com/ewibrahim/football.db/releases) page.

## Contents

**Leagues (2022-2025):**
- England: Premier League, Championship, League 1, League 2, FA Cup, EFL Cup
- Germany: Bundesliga
- Spain: La Liga
- Italy: Serie A
- France: Ligue 1

**European Competitions:**
- UEFA Champions League (2022-2025)
- UEFA Europa League (2022-2023)

**International:**
- FIFA World Cup 2022
- UEFA Euro 2024

## Stats

- ~21,800 matches
- ~870 teams
- 31 leagues
- 3 seasons

## Schema

Main tables:
- `games` - Match records with scores
- `teams` - Team information
- `leagues` - League information
- `seasons` - Season records
- `rounds` - Matchday/round information
- `events` - League+season combinations

## Usage

```sql
-- Get recent matches
SELECT 
  t1.title as home_team,
  t2.title as away_team,
  g.score1 as home_score,
  g.score2 as away_score,
  g.play_at as date
FROM games g
JOIN teams t1 ON g.team1_id = t1.id
JOIN teams t2 ON g.team2_id = t2.id
WHERE g.score1 IS NOT NULL
ORDER BY g.play_at DESC
LIMIT 20;
```

## Source

Built using [sportdb/football-to-sqlite](https://github.com/sportdb/football.db) from OpenFootball data.

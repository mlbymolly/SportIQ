# SportIQ

American football analysis from player tracking data, with no cameras needed.

SportIQ reads player positions from RFID, UWB or GPS tags, or from LiDAR scans, and reports what happened on each play:

- **Offense:** formation, quarterback alignment, personnel and receiver split
- **Defense:** front, players in the box and high safeties
- **After the snap:** pass, sack or run, rushers, blitz, time to pressure and receiver separation
- **Players:** role, top speed and distance covered

Example, from a real NFL game:

```
Play 2017090700/938: away on offense, snap at 1.4s
  Offense: Shotgun, One back, 12 personnel, receivers 2x2 (balanced)
  Defense: 5-1-5, 6 in the box, 0 high safeties
  Play: pass, thrown at 2.7s, 3 rushers, pressure at 2.6s
  Separation at 2.7s: Travis Kelce 1.2yd, Demetrius Harris 1.2yd, ...
```

## Quick start

You need Python 3.8 or newer (tested on 3.12) and [uv](https://docs.astral.sh/uv/).

```
git clone https://github.com/mlbymolly/SportIQ.git
cd SportIQ
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements-tracking.txt
.venv/bin/python main.py --mode football
```

With no file given, it analyzes five simulated plays.

## Use your own data

```
# Tag data, with an optional player list
.venv/bin/python main.py --mode football --tracking plays.csv --players players.csv --output results/plays.json

# LiDAR
.venv/bin/python main.py --mode football --lidar scan.npz
```

| Option | Use |
|---|---|
| `--hz` | Samples per second in the tag data (default 10) |
| `--units` | `yards` (default) or `metres` |
| `--offense` | Name of the team on offense, if it can't be worked out |
| `--output` | Save full results as JSON |

### Tag CSV

| Column | Meaning |
|---|---|
| `play_id` | Which play the row belongs to |
| `frame` | Sample number within the play (or use `time_s`) |
| `player_id` | Player, or `ball` |
| `team` | Team name, or `football` for the ball |
| `x` | 0-120 along the field, including both end zones |
| `y` | 0-53.3 across the field |
| `event` | Optional: `ball_snap`, `pass_forward`, `pass_shovel`, `qb_sack` |

- All 22 players must be present at the snap.
- Include the ball if you can. Without it, the offensive line can be ambiguous, and the report warns you when it is.
- Raw GPS latitude and longitude must be converted to field positions first.
- NFL column names such as `nflId`, `frameId` and `club` also work.

### Player list

A CSV with `player_id, position, name`, or the NFL's `players.csv`. It adds names to reports. It also makes personnel groupings reliable, because without it they're judged from where players line up.

### LiDAR

An NPZ file with `points` (rows of frame, x, y, z in yards) and `hz`. Points must be merged from all sensors and aligned to the field. Use one play per file, starting with both teams set and with officials removed. Players are anonymous, because LiDAR can't read jerseys.

### Sample data

The NFL publishes one full game of tag data in [nfl-football-ops/Big-Data-Bowl](https://github.com/nfl-football-ops/Big-Data-Bowl). Check its terms before using it commercially or sharing it.

## API

```
.venv/bin/python run_api.py
curl -F "tracking=@plays.csv" -F "players=@players.csv" http://localhost:8000/analyze/football
```

The `players` file is optional, as are the `hz`, `units` and `offense` form fields.

> **Warning:** the server starts in debug mode and accepts connections from other machines. Only run it on a network you trust.

## Accuracy

Compared with the NFL's own labels for one game (Chiefs at Patriots, 2017). Fixes were developed mainly on the first half of the plays, and these figures are from the second half (67 plays).

| | Match |
|---|---|
| Team on offense, quarterback alignment | 100% |
| Personnel, with a player list | 100% |
| Throws recognized, with tagged data | 100% |
| Pass rushers | 76% exact, 93% within one |
| Players in the box | 48% exact, 96% within one |

This is one game between two teams, so expect results to vary. LiDAR has only been tested on simulated scans. The thresholds are at the top of `tracking/football.py`.

## Limits

- Recorded plays only, with no live feed.
- Kicks and punts aren't supported.
- Slow quarterback runs can be reported as `sack or scramble`.
- No joint or injury analysis, which positions alone can't show.

## Video analysis (experimental)

The original camera-based code is still here: `--mode analyze`, `realtime` and `train`, plus the API's other endpoints. It needs the larger `requirements.txt`. It isn't ready for real use:

- No trained models are included, so its pose results are meaningless.
- The training code uses random targets, so it can't produce a useful model yet.
- `/analyze/tactical` uses soccer formations, not American football.

## Tests

```
.venv/bin/python -m pytest
```

## Project layout

| Path | Contents |
|---|---|
| `tracking/play.py` | Reads tag data and player lists |
| `tracking/football.py` | Play analysis |
| `tracking/lidar.py` | Turns LiDAR scans into player tracks |
| `tracking/simulate.py` | Simulated plays and scans |
| `tests/` | Tests for the tracking code |
| `api/`, `main.py`, `run_api.py` | API and command line |
| `core/`, `models/`, `training/`, `data/`, `utils/` | Original video analysis code |

## Credits

Built on [SportIQ](https://github.com/mwasifanwar/SportIQ) by Muhammad Wasif Anwar, who wrote the original video analysis platform. The football tracking analysis was added by Molly Depew.

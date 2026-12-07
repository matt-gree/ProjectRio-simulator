# ProjectRio-simulator

Generates the HUD files a [Project Rio](https://github.com/ProjectRio/ProjectRio) client writes during a game, for testing **Fast Reset from HUD**, the 2.3.0 feature that resumes a crashed game from its last saved state. You don't have to crash a real game to get a HUD to test with.

It doesn't fill in random numbers. It simulates a game one plate appearance at a time and stops at a crash point. The score, the line score, every batting and pitching line, the runners on base and the batting order therefore all agree with each other, and the game is always one that could still be going.

## Install

Needs Python 3.11 or later.

```bash
git clone https://github.com/matt-gree/ProjectRio-simulator.git
cd ProjectRio-simulator
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

The only dependency is [pyrio](https://github.com/ProjectRio/pyrio), published on PyPI as `projectrio`.

## Generate a HUD

```bash
.venv/bin/python hud_randomizer.py --away-player <your Rio username> --home-player <opponent's Rio username>
```

Each HUD is a folder with two files, laid out the way the client keeps them:

- `hud.json`: the file the client loads.
- `decoded.hud.json`: the same state with names in place of ids, for reading.

The folder goes under `output/<timestamp>/` by default. Pass `--out-dir` to choose another, such as your Rio user folder's `HudFiles` directory.

Anything you don't set is random. To set up a particular moment:

```bash
# Bottom of the 9th, bases loaded, two outs, full count
.venv/bin/python hud_randomizer.py --inning 9 --half-inning bottom --runners loaded --outs 2 --balls 3 --strikes 2

# Extra innings in a 7-inning game, at Bowser Castle
.venv/bin/python hud_randomizer.py --innings-selected 7 --inning 9 --extra-innings --stadium "Bowser Castle"

# Against a CPU, with chosen captains
.venv/bin/python hud_randomizer.py --home-player CPU --captain-away Mario --captain-home Bowser
```

Run `.venv/bin/python hud_randomizer.py --help` for every option. The groups are:
- **Situation:** inning, half inning, outs, runners, count, the game's first pitch.
- **Teams:** captains, full rosters, no duplicate characters across teams.
- **Rules:** innings, star skills, superstars, mercy rule, stadium, game mode.
- **Players:** usernames and controller ports.
- **Output:** folder, number of files, random seed.

### A test set

`--suite` writes one HUD for each situation the resume has to restore. There are 16 in all, including:
- the first pitch of the game;
- runners on the corners, and bases loaded on a full count;
- the last inning and extra innings;
- a 3-inning game;
- star skills off, superstars on and mercy off;
- a CPU opponent, home and away.

```bash
.venv/bin/python hud_randomizer.py --suite --away-player <you> --home-player <opponent> --seed 1
```

The same `--seed` always gives the same files, so testers can share a seed and resume identical games.

## Load it in the 2.3.0 client

1. Copy `hud.json` (and `decoded.hud.json`, if you want it) into the `HudFiles` folder in your Rio user directory, replacing what's there. You can also generate straight into that folder with `--out-dir`.
2. Turn on Fast Reset:
   - **Local play:** tick **Enable Fast Reset from HUD** in the local players settings.
   - **Netplay:** tick **Fast Reset** in the lobby.
3. Start the game. It should begin at the state the HUD describes.

The client refuses a HUD in these cases:

| Message | Cause | Fix |
|---|---|---|
| Players don't match HUD | Your Rio username isn't the HUD's away or home player, or the opponent is different | Generate with `--away-player` and `--home-player` set to the usernames actually playing. Use `CPU` for a CPU opponent |
| Game mode mismatch | The HUD's game mode differs from the lobby's | Generate with `--tag-set-id <game mode id>`, or leave it at `-1` and play with no game mode selected |
| HUD file not found or couldn't be parsed | The file is missing or malformed | Check that `hud.json` is in `HudFiles` |

## Checks

The script checks every HUD before saving it, and exits with a non-zero code if any check fails:

1. **Consistency:** hits add up, pitching lines match the other team's batting, the score matches the line score, the runners are on the batting team, and the game isn't already over.
2. **Client loader:** the same checks the 2.3.0 client makes before loading (field types and ranges, character ids, players), reporting the result code the client would give.
3. **pyrio:** both files read with `pyrio.read_hud` as 2.3.0 HUDs and describe the same game.

These checks are written in Python to match the client's code. The generated files haven't yet been run through the client's own C++ loader, so please report a HUD that the script passes but the client refuses.

## Limits

- The files are the HUDs written just before a pitch. The ones written after a play aren't generated yet.
- These aren't simulated yet: steals, bunts, errors, double plays, pitching changes, fielders switching positions, star pitches and swings, and chemistry.
- Pitcher stamina is simplified to `10 - runs allowed`.

## Using real stats

`generate_hud()` takes a `profiles` argument. It gives each character their own chances of each outcome (strikeout, walk, single, home run and so on) in place of the shared defaults. Weights derived from real Rio stats make the simulated games play like real ones.

```python
from hud_randomizer import generate_hud, write_hud
from pathlib import Path

hud = generate_hud(seed=1, profiles={"Bowser": {"homerun": 9, "strikeout": 26}})
write_hud(hud, Path("output/bowser"))
```

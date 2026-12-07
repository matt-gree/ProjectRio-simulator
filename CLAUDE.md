# MSB Simulator

Simulates the HUD files a Project Rio client writes mid-game, so the **2.3.0 crash-resume (Fast Reset from HUD)** path can be tested without crashing real games. One module: `hud_randomizer.py`.

## Setup and running

```bash
python3.12 -m venv .venv
.venv/bin/pip install -r requirements.txt     # projectrio (pyrio 1.x) from PyPI
.venv/bin/python hud_randomizer.py --seed 42
.venv/bin/python hud_randomizer.py --suite --away-player <rio user> --home-player <rio user>
```

Use the `.venv`. The machine's global Python 3.12.12 has an old **pyrio 0.1.0** install (editable, from `../pyrio` at an old commit) that other Rio tools may still use, so don't upgrade it in place. To work against unreleased pyrio, `.venv/bin/pip install -e ../pyrio`.

Each HUD is written as a folder holding `hud.json` and `decoded.hud.json`, the same layout as the client's `User/HudFiles/`. The default location is `output/<timestamp>/`, which git ignores. `--out-dir <Rio user dir>/HudFiles` writes straight into a client. The exit code is 0 when every check passed, 1 when any HUD failed one, and 2 for bad arguments.

## What the 2.3.0 client needs

The client loads the **encoded** `hud.json` (`MSB_HUDStateLoader.cpp`, `allowLoadFromHUDJson` → `LoadStateFromHudJson`). `decoded.hud.json` is only there for people to read. The writer is `StatTracker::getHUDJSON` in `MSB_StatTracker.cpp`. Read both on the ProjectRio repo's `origin/2.3.0_release` branch (`../ProjectRio`) with `git show`: that checkout usually has another branch checked out.

The loader refuses a HUD in these cases:
- **2**: it isn't valid JSON, a field has the wrong type or range, or a roster `CharID` is above `0x35`. Coded values must be numbers.
- **3**: `TagSetID` doesn't match the lobby's game mode. `-1` means no game mode. Pass `--tag-set-id` to match.
- **4**: player 1's Rio username is neither `Away Player` nor `Home Player`, or the opponent doesn't match. A CPU opponent is the literal `"CPU"` (port 4).

So when testers resume a generated HUD, `--away-player` / `--home-player` (and `--tag-set-id` in a game-mode lobby) must match their own setup.

Format points from 2.3.0 that are easy to get wrong:
- `GameID` is lowercase hex with no padding (`fmt::format("{:x}")`).
- `Event Num` is a decimal event index plus `a` (written before the pitch) or `b` (after the play).
- The header carries `Loaded from HUD`, `Away/Home Logo`, `Away/Home Port` and `Away/Home Hits`. The old `Team 0/1 Name` keys are gone.
- `Previous Event` has `Dead Ball Reason`, and it's left out entirely on the game's first pitch.
- The position-count arrays are `[]` when the count is zero, and `[{"<pos label>": n}]` otherwise. The keys are labels in both files.

## How the simulation works

`generate_hud()` → `select_rosters()` / `build_team()` → `simulate_game()` → `tally()` → `assemble_hud()` → `render_hud()` (encoded and decoded) → three checks.

- The game is played **plate appearance by plate appearance** (`simulate_half_inning`), so every stat comes from the same events. Pitcher lines match the opposing offense, scores match the inning arrays, RBI add up to runs, team hits are the sum of roster hits, and runners are the batters who actually reached base.
- **Rejection sampling** picks the situation. Each half before the current one is played to three outs. If the game would have ended there (`game_over_after_half`, which uses pyrio's `is_game_over` rule), the attempt starts over. The current half is also played out, then cut just before a plate appearance that fits the requested `outs`/`runners` and isn't past a walk-off. The budget is `MAX_ATTEMPTS`, and `SimulationError` means nothing fit.
- Files are always the `a` HUD: the count is random or set with `--balls`/`--strikes`, and the previous event is either a pitch earlier in this at-bat or the pitch that ended the previous plate appearance.
- Coded values stay pyrio enums until `render()` turns them into ids or labels. Use pyrio's enums, never hand-written id tables.

## Checks (run on every HUD)

1. `validate_hud`: internal consistency, plus whether the game should already be over.
2. `check_client_load`: a Python port of the 2.3.0 loader's checks, giving the code the client would return. It doesn't make the TagSetID check, which depends on the lobby. **Keep it in step with `MSB_HUDStateLoader.cpp`** when the loader changes.
3. `check_with_pyrio`: both files must read with `pyrio.read_hud(..., version="2.3.0")` and decode to the same snapshot.

The client's own C++ loader has not been run on these files. Its unit tests are `Source/UnitTests/Core/MSB_HUDStateLoaderTest.cpp` in ProjectRio.

## Game rules modelled

- 54 characters, 12 captains (`Character.is_captain`), and colour variants grouped by `CharacterFamily`.
- No family appears twice on a team. `--no-duplicates` also stops a family from appearing on both teams.
- Each team has 9 roster slots in batting order. The 9 fielding positions are shuffled, and nobody swaps positions mid-game. Hands come from each character's `fielding_arm` / `batting_stance`.
- The batting cursor carries across half innings. `Away/Home Batter Roster Loc` is each team's next batter, which the loader uses to rotate the batting order.
- Pitcher stamina is `max(0, 10 - runs_allowed)`. This is a simplification: the real game also drains it per pitch.
- A sac fly counts as an at-bat here, so batters faced = AB + BB + HBP.
- The mercy rule is a lead of 10 or more after a half. The away side's mercy win waits for the home half.
- Extra innings run up to `innings_selected + 3`, capped at 18. A bottom half in the last or an extra inning never has the home side ahead.

## Extending

- **Per-character stats:** `generate_hud(profiles={...})` maps a `Character` (or its label) to `{outcome: weight}` over the keys of `DEFAULT_OUTCOME_WEIGHTS`. Derive these from real stats (pyrio's `run_expectancy` / `linear_weights` over `read_game` files) for true player simulation.
- **New scenarios for testers:** add entries to `SUITE`.
- **Not simulated yet:** steals, bunts, errors, double plays, pitcher changes, defensive swaps, star pitches and swings, chemistry links, and `b` (post-play) HUDs. Several of these are code paths the loader handles specially, such as the pre-play stamina for a `b` HUD.

## pyrio

[pyrio](https://github.com/ProjectRio/pyrio) is published on PyPI as `projectrio` and imported as `pyrio`. This project uses 1.x and imports only from the top-level `pyrio` namespace: `Character`, `CharacterFamily`, `Stadium`, `Position`, `Hand`, the event enums, `TeamName`, `team_name`, `read_hud` and `to_jsonable`. The 0.1.0 names (`pyrio.lookup`, `team_name_algo`, `HudObj`) no longer exist; pyrio's `CHANGELOG.md` maps the old names to the new ones. Real HUD samples are in `../pyrio/tests/fixtures/` (`hud.json`, `decoded.hud.json`).

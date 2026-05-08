# Coin Collector

A 2D platformer learning project, built in Godot 4.6.

This is a fork of the official **[Godot Engine `2d/platformer` demo](https://github.com/godotengine/godot-demo-projects/tree/master/2d/platformer)** (MIT-licensed), used as a starting point for learning the Godot engine, the scene/node mental model, and GDScript.

## Run it

1. Install Godot 4.6 (`brew install --cask godot` on macOS, or download from [godotengine.org](https://godotengine.org/download)).
2. Open the Godot editor, click **Import**, and pick this project's `project.godot` file.
3. Press **F5** (or the Play button) to run. The main scene is `game_singleplayer.tscn`.

Controls (singleplayer):

| Key | Action |
|-----|--------|
| Arrow keys / WASD | Move |
| Space / Up / W | Jump (jump again mid-air for a double jump) |
| Z / Ctrl / Mouse | Shoot |
| Esc | Pause |

## What's in here

The project demonstrates a relatively complete platformer:

- `player/` — `CharacterBody2D` with run, jump, double-jump, shoot, and animations
- `enemy/` — patrolling enemies that take damage from bullets
- `level/` — one tile-based level with platforms, coins, props, and a parallax background
- `gui/` — coin counter HUD and pause menu
- `game.gd`, `game_singleplayer.tscn` — top-level scene that wires everything together
- `music.tscn` — autoloaded background music singleton

## My customizations on top of the upstream demo

Small tweaks made while reading through the project to make it mine:

- Renamed the project to **Coin Collector** in `project.godot`
- Updated the project description and tags
- Bumped `WALK_SPEED` (300 → 340) and `JUMP_VELOCITY` (-725 → -750) in `player/player.gd` for a slightly snappier feel

The upstream license (`LICENSE.md`) is preserved and credits the Godot Engine contributors.

## Notes to self / things to try next

- Read `player/player.gd` end-to-end — single best file to understand the engine's pattern of `_physics_process` + `velocity` + `move_and_slide()`
- Trace how a coin pickup propagates: `level/coin.gd` emits → `gui/coins_counter.gd` listens. This is the **signal pattern** you'll use everywhere.
- Try adding a third enemy type, or a key-and-door mechanic, by duplicating an existing scene and modifying it.

## License

MIT — see [LICENSE.md](LICENSE.md). Original copyright belongs to Godot Engine contributors.

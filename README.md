# Robo Trials: 8-Bit Chambers

A five-level 2D platformer written in Python and Pygame. I drew the sprites; the music is by Masasuke M and Timmy Ong.

**[Portfolio write-up](https://dashdamirovmurad.com/projects.html#robo_trials)** on my website.

| Main menu | Level 3 |
|---|---|
| ![Main menu](docs/robo-menu.png) | ![Level 3](docs/robo-level3.png) |

## Play

On Windows, run `platformer.exe`.

From source:

```bash
pip install pygame
python platformer.pyw
```

Run it from the repository folder, since the assets are loaded by relative path.

## Controls

| Key | In a level | In menus |
|---|---|---|
| `W` | Jump | Move up |
| `A` / `D` | Move left / right | |
| `S` | Climb down a ladder | Move down |
| `Enter` | | Select |
| `Backspace` | Back to the main menu | Back |

## Features

- Five levels, with level select, volume controls and a credits screen
- Trampolines, mid-air jump orbs, ladders, chains, floating platforms and spikes in four orientations
- Acceleration, friction, gravity and terminal velocity, scaled by delta time
- Collisions resolved one axis at a time, with smaller custom hitboxes for spikes
- Levels loaded from CSV tile maps, so they can be edited without touching code

## Layout

| Path | Contents |
|---|---|
| `platformer.pyw` | Entry point |
| `Classes/game.py` | Game loop, input, audio |
| `Classes/menu.py` | Menus |
| `Classes/player.py` | Movement and collisions |
| `Classes/tiles.py` | Tile maps and spikes |
| `Classes/spritesheet.py` | Sprite sheet loading, described by `sprite_sheet.json` |
| `Maps/` | One CSV per level |

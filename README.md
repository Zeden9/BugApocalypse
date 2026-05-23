# Bug Apocalypse

**Bug Apocalypse** is a local Python arcade-style game built with `pygame`. The player controls teams of worms fighting inside a destructible map using grenades and missiles, with wind, turn-based shooting, and timed rounds.

## Features

- Two-player turn-based gameplay
- Four worms total: two worms per team
- Destructible terrain using map masks
- Missile and grenade weapons with physics and explosion damage
- Wind effect affects projectile trajectories
- Name input screen for custom worm names
- Simple menu system: Start, Options, Credits, Exit
- Health system and game-over handling
- Sound effects and background music

## Controls

- `LEFT` / `RIGHT` - Move active worm
- `UP` / `DOWN` - Adjust aim angle
- `SPACE` - Charge and fire weapon
- `TAB` - Switch weapon
- `LEFT SHIFT` - Jump while on ground
- `ESCAPE` - Return to menu / reset game
- `ENTER` - Confirm menu selection / submit worm name

## Installation

1. Install Python 3.9+.
2. Install `pygame`:

```bash
python -m pip install pygame
```

3. Make sure the `assets/` folder is present and contains the sprites, sounds, and map images.

## Run the Game

From the project root directory:

```bash
python main.py
```

## Project Structure

- `main.py` - Game entry point
- `game.py` - Main game loop and state management
- `menu.py` - Menu and input screens
- `worm.py` - Worm player behavior, movement, and drawing
- `projectile.py` - Projectile and explosion behavior
- `Map.py` - Map rendering and destructible terrain logic
- `assets/` - Images, sounds, sprites, and map data

## Notes

- The game uses `assets/Maps/Map1/Map1Mask.png` to determine solid terrain.
- Grenades explode after a fuse and bounce off terrain.
- Missiles explode on impact.
- The game is only made to run on windows machines.

## Author

Created by Mateusz Znaleźniak

# Dot Maze

A 2D maze game in a single HTML file — no build step, no dependencies. Open `index.html` in a browser to play.

## How to play

- You are the cyan dot. Collect every **yellow coin** to unlock the **green exit**, then reach it.
- **Red dots** wander the maze. Touch one and the level restarts. If a red dot can see you down a straight corridor it speeds up and charges — break line of sight by turning a corner.
- **Ringed red dots** (hunters, from level 10) track you through the maze when you're close.
- **Spiky lime-green dots** (from level 5) are slower but armored: the laser can't freeze them.
- Every maze has alternate routes, so there is always a way around an enemy.

## 20 levels

Mazes grow from 15×9 to 35×27, with more coins and more, faster enemies as you go. Clearing a level unlocks the next.

## Shop

Coins are banked when you clear a level (+2 bonus for a deathless clear). Spend them on upgrades, each unlocking after the one before:

| Upgrade | Cost | Effect |
|---|---|---|
| Laser blaster | 6 | Shoot to freeze a red dot for 3 s; 1 laser crystal per level |
| Extra crystal | 8 | 2 crystals per level |
| Crystal pack | 12 | 3 crystals per level |
| Cracked walls | 15 | Shortcut walls appear; blast them open with the laser |
| Teleporter | 20 | Once per level, warp to a random spot away from enemies |

Owned upgrades can be toggled on/off in the shop. The **Reset** button clears all progress.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys / WASD (tap = one step) | Swipe or on-screen arrows |
| Fire laser | Space / F | Fire button or tap the maze |
| Teleport | T / E | Warp button |
| Pause | P / Esc | Pause button |
| Restart level | R | — |

Progress is saved in your browser's localStorage.

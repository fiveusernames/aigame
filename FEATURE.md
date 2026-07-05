# Feature Definition: Space Invaders Survival

## Overview
A top-down 2D survival shooter where the player controls a spaceship facing upward, defending against endless waves of falling enemies. The goal is to survive as long as possible.

## Phase 1: Core Setup & UI
- **Start Screen:** JavaFX Scene with Title "Space Invaders" and a "Start Game" button.
- **End Screen:** Shows "Game Over", the total survived time, and a "Retry" button.
- **HUD:** Display Player Health (starts at 5) and Elapsed Game Time during gameplay.

## Phase 2: Player & Controls
- **Player Entity:** A small spaceship at the bottom of the screen.
- **Movement:** Can move strictly horizontally (Left/Right) up to the screen edges using A/D or Arrow Keys.
- **Shooting:** Pressing Spacebar fires a projectile straight up. Limit the fire rate (cooldown).

## Phase 3: FSM Enemies (State Machine Requirement)
- Enemies spawn at the top edge of the screen and move downwards.
- As game time increases, the spawn rate and enemy speed increase.
- **Enemy FSM:**
  - `SPAWN`: Enemy appears and is invulnerable for 1 second.
  - `ADVANCE`: Normal state, moves straight down.
  - `EVADE`: Occasional random horizontal shift to make them harder to hit.
  - `DESTROYED`: Plays a small particle/color effect, then is removed from the game.
- **Collision:** If an enemy reaches the bottom of the screen OR hits the player, Player Health -1. Enemy is removed.

## Phase 4: DAO & Database (Persistence Requirement)
- Integrate an embedded SQLite database using Maven.
- Create a `ScoreDAO` that saves the player's survived time upon Game Over.
- Display the Top 5 longest survival times on the Start Screen.

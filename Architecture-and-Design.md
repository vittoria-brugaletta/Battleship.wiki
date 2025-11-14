# Architecture & Design

Battleship is built with object-oriented Python for clarity and maintainability.

## Overview

- `main.py` - It starts the game.
- `game.py` - Handles game loops and turns.  
- `board.py` - Board class: stores ships, tracks hits/misses.  
- `ship.py` - Ship class: length, orientation, positions, health.  
- `player.py` - Player class (human or computer): handles guesses and ship placement.  


## Computer Player strategy

- It chooses a cell to be hit in a random way.
- Once it has found a ship, it will try to understand its orientation, and will target all the adiacent cells in that direction, until it is sunk.
- After sinking the targeted ship, it will switch back to random search.

## Data Structures

- **Board:** Stores the ships objects, their coordinates, and the hit/misses. We do not allocate 2D grids.  
- **Ship:** Stores positions as coordinates, and where it has been hit.  
- **Player:** Maintains board state and shot history.

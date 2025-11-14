# Code Walkthrough

## main.py

It starts the game by calling `game.py`

## game.py
- Initializes players and boards
- Handles the main game loop:
  1. Display boards
  2. Get player input
  3. Check hits/misses
  4. Update boards
  5. Check for victory

## board.py

- `Board` class:
  - Places the entire fleet randomly on the board, where ships have at least one cell distance from each other in the orthogonal direction.
  - It fires at a given coordinate, and register the result
  - Checks if the entire fleet has been sunk.

## ship.py

- `Ship` class:
  - Defines ship attributes
  - Registers hits
  - Checks whether a ship has been sunk


## player.py

- `Player` class:
  - Each Player has its own Board, and an idea of how the opponent's Board looks like
  - Each Player chooses the coordinates to shoot at.
     1. **Human Player**: The coordinate to be fired at are asked as input.
     2. **Computer Player**: It chooses the cell to be shot at randomly. If ships bigger than 1 cell are present, it checks every second cell in the board to optimize the random search by 50%. Once only the ships with length 1 are left, it searches randomly in every available empty cell. Once a ship has been hit, it switches to "targeting" mode, trying to understand the orientation (horizontal, vertical) of the ship and targeting all the possible cells in that direction. Once the ship has been sunk, it switches back to randomly choosing the next target.
  - Once fired at the opponent board, it registers the result of the shot.


# Testing

Battleship uses the Python module **pytest** to ensure reliability and correctness.

## Tests
- Conversion of coordinates from the `(i, j)` notation to the `A1, A2, ...` etc. notation.
- Fire at water, at a ship which has never been hit before, and at a ship that has already been hit, sinking it.
- Mimics the game turns
- Registration of results after player shoots at a target
- Random placement of the fleet allocates all ships
- Ship placement happens within the Board


## Running Tests
To run the tests:

```bash
python3 -m pytest -v

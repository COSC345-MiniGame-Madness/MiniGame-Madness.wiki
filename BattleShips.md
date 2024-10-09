# Battleship

Battleship is a classic strategy game where two players (or a player vs AI) try to sink each other's fleet of ships by guessing the location of the ships on a grid.

## Game Setup
- **Grid Layout**: The game is played on a 10x10 grid.
- **Player's Fleet**:
  - `Carrier` (5 spaces)
  - `Battleship` (4 spaces)
  - `Cruiser` (3 spaces)
  - `Submarine` (3 spaces)
  - `Destroyer` (2 spaces)

## Gameplay
- **Placing Ships**:
  - Players can manually place their ships on the grid, or they can choose to auto-place them.
  - Ships can be placed horizontally or vertically but cannot overlap.

- **Making a Move**:
  - On your turn, enter the coordinates (row and column) where you want to fire, such as "27" for row 2, column 7, or "2 7" with a space.
  - The game will tell you whether your shot is a hit or a miss.

  Example grid:

  |   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
  -----------------------------------------
  | 0 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 1 | . | . | . | . | . | . | . | . | . | 
  -----------------------------------------
  | 2 | . | . | S | S | S | . | . | . | . |
  -----------------------------------------
  | 3 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 4 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 5 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 6 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 7 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 8 | . | . | . | . | . | . | . | . | . |
  -----------------------------------------
  | 9 | . | . | . | . | . | . | . | . | . |

- **AI Moves**:
  - The AI will automatically select a target on its turn.

- **Tips**:
  - To stop the game at any time, type `"stop"`.

## Winning the Game
- You win by sinking all of your opponent's ships. The game will announce:
- `"You won!"` if you sink all of the AI's ships.
- `"You lost!"` if the AI sinks all of your ships.

## Post-Game Options
- After the game ends, you will be prompted:
- `"Press Enter to exit..."` to return to the main menu or end the game.

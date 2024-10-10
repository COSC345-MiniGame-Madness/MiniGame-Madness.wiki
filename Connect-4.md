# Connect 4

The classic vertical four-in-a-row game. Attempt to get 4-in-a-row by carefully deciding where to drop a token and keeping an advantage over your opponent.

## Setup
+ A grid of size [6][7] is made and cleared.
+ Player 1 or player 2 is randomly chosen to start.

Win by occupying 4 consecutive squares whether it is diagonally, horizontally or vertically. Type in the column to drop the token and try to outsmart your opponent.

## Gameplay
+ Dropping tokens
  + Type in the column where you want to drop a token.
  + Attempt to win by lining up 4-in-a-row by outsmarting your opponent or making them surrender.
  + Deny your opponent a win by reaching a draw by filling up the grid with no 4-in-a-rows

- **Example grid:**

  |   | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
  |---|---|---|---|---|---|---|---|
  | 1 |   |   |   |   |   |   |   |
  | 2 |   |   |   |   |   |   |   |
  | 3 | 1 |   |   |   |   |   |   |
  | 4 | 2 | 1 | 2 | 1 |   |   |   |
  | 5 | 1 | 2 | 1 | 2 | 1 | 1 |   |
  | 6 | 2 | 2 | 2 | 1 | 1 | 2 | 1 |

## Winning

+ Win by occupying 4 consecutive squares (diagonally, horizontally or vertically).
  + Where the game will announce the winner in green.

- **Example grid:**

  |   | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
  |---|---|---|---|---|---|---|---|
  | 1 |   |   |   |   |   |   |   |
  | 2 |   |   |   |   |   |   |   |
  | 3 | 1 |   |   |   |   |   |   |
  | 4 | 2 | 1 |   |   |   |   |   |
  | 5 | 1 | 2 | 1 |   | 1 |   |   |
  | 6 | 2 | 2 | 2 | 1 | 1 | 2 |   |
  + In this case, player 1 wins through a diagonal 4-in-a-row.

+ Or have your opponent surrender by typing 99.
  + Where the game will announce the surrenderer in red.

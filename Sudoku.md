# Sudoku

Every line horizontally and vertically and sub-squares of 3x3 has one instance of a number. Try to correctly input numbers into the correct square.

## Setup

+ **Grid**: The game is played on a 9x9 grid

+ **Randomise numbers**: Every Sudoku layout is randomised every time it is loaded then random numbers are removed.

+ **Example**:

  |   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
  |---|---|---|---|---|---|---|---|---|---|
  | 1 | 1 | 2 | 3 | 4 | 5 |   |   |   |   |
  | 2 |   |   |   | 1 |   |   | 6 |   |   |
  | 3 |   | 5 |   |   | 9 |   |   |   |   |
  | 4 |   |   |   |   |   |   |   | 7 |   |
  | 5 | 4 |   |   | 2 |   |   |   |   |   |
  | 6 |   |   |   |   |   |   | 7 |   |   |
  | 7 |   | 6 |   |   |   |   |   |   |   |
  | 8 |   |   | 9 |   | 6 | 3 |   |   |   |
  | 9 |   |   |   |   |   |   |   | 9 | 8 |

## Gameplay

+ **Inputting numbers**: 
  + Players can input numbers by typing in '-number- -x value-*-y value-'
  + Based on the rules that every line horizontally and vertically and sub-squares of 3x3 has one instance of a number allowed.
  + The game only ends when all the numbers are in the correct place
  + or when the player surrenders by inputting '9999'

## Winning

+ Players can win when all the inputted numbers are in the correct place.
  + The game will congratulate you upon this.
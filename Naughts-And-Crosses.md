# Noughts and Crosses

Noughts and Crosses is a classic two-player game where one player is `O` and the other is `X`. The objective is to get three of your symbols in a row (horizontally, vertically, or diagonally) while preventing your opponent from doing the same.

## Game Setup
- **Board Layout**: The game is played on a 3x3 grid.
- **Player `O`**: Plays first and places `O` on the board.
- **Player `X`**: Plays second and places `X` on the board.
  
## Gameplay
- **Choosing a Mode**:
  - Select a difficulty or mode:  
    - `1` for Easy AI  
    - `2` for Medium AI  
    - `3` for Hard AI  
    - `4` for Player vs Player
  - To stop the game at any time, type `"stop"`.

- **Making a Move**:
  - When prompted, enter a number (1-9) corresponding to the cell where you want to place your symbol.  
  - The board is numbered as follows:
  - You cannot place your symbol in a cell that is already occupied.

  | 7 | 8 | 9 |
  |---|---|---|
  | 4 | 5 | 6 |
  | 1 | 2 | 3 |

- **AI Moves**:
  - The AI will automatically make its move after yours, based on the selected difficulty.

- **Tips**
  - At any point where the game asks for input you can type stop to end the game

## Winning the Game
- You win by placing three of your symbols in a row, column, or diagonal. The game will announce:
- `"Player O wins!"` if you win as `O`.
- `"AI wins!"` or `"Player X wins!"` for AI or Player X victory.

## Draw
- If all cells are filled and no player has achieved a winning row, the game ends in a draw. You will see the message:
- `"It's a draw!"`

## Post-Game Options
- After the game ends, you will be prompted:
- `"Do you want to play again? (y/n):"`  
- Enter `"y"` to play again or `"n"` to return to the main menu.

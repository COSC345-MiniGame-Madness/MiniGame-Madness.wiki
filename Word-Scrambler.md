# Word Scrambler

Word Scrambler is a word-guessing game where the player must unscramble a randomly selected word. The game ends when the player correctly guesses the word or runs out of attempts.

## Game Setup
- **Word Source**: The game selects a random word from a predefined word list based on the difficulty level.
- **Difficulty Levels**:
  - `1` for Easy (words with less than 4 letters)
  - `2` for Medium (words between 5-8 letters)
  - `3` for Hard (words with more than 9 letters)

## Gameplay
- **Making a Guess**:
  - The game will display a scrambled word (e.g., `pscraembl` for "scramble").
  - You must type a word that you believe is the correct unscrambled version.
  - You have up to 10 attempts to guess the correct word.
  
- **Hints**:
  - If you are stuck, you can type `"hint"`, which will reveal a hint (first, middle, and last letter) but will cost 2 attempts.
  - Example hint: `"Hint: The first letter is 's', the middle letter is 'r', and the last letter is 'e'."`

- **Guessed Words**:
  - The game will display all previously guessed words to help you keep track.

- **Tips**:
  - To stop the game at any time, type `"stop"`.

## Winning the Game
- You win by unscrambling the word within 10 attempts. The game will announce:
  - `"Congratulations! You guessed the word: [word]"`

- If you fail to guess the word in 10 attempts, the game will announce:
  - `"Sorry, you've run out of attempts. The word was: [word]"`

## Post-Game Options
- After the game ends, you will be prompted:
  - `"Do you want to play again? (y/n):"`  
  - Enter `"y"` to play again or `"n"` to return to the main menu.

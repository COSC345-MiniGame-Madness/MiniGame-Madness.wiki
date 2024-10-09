# Hangman

Hangman is a classic word-guessing game where one player tries to guess a hidden word by suggesting letters. Each incorrect guess results in a part of a hangman being drawn. The game ends when the player either guesses the word correctly or the entire hangman is drawn.

## Game Setup
- **Word Source**: The game selects a random word from a predefined word list based on the difficulty level(which is based on size of the word).
- **Difficulty Levels**:
  - `1` for Easy (words from an easy list are <4)
  - `2` for Medium (words from a medium list are between 5-8)
  - `3` for Hard (words from a hard list are >9)

## Gameplay
- **Making a Guess**:
  - You will be presented with a series of underscores (`_`), representing the hidden word.
  - Guess a letter by typing it. If the letter is in the word, it will be revealed in the correct positions.
  - If the guessed letter is incorrect, part of the hangman will be drawn.
  - After any guess the letter will be placed in the guessed letter section.
  - The hangman drawing evolves with each incorrect guess:

```

  +---+
      |
      |
      |
     ===

  +---+
  O   |
      |
      |
     ===

  +---+
  O   |
  |   |
      |
     ===

  +---+
  O   |
 /|\  |
      |
     ===

  +---+
  O   |
 /|\  |
 /    |
     ===

  +---+
  O   |
 /|\  |
 / \  |
     ===

```

- **Tips**:
  - To stop the game at any time, type `"stop"`.

## Winning the Game
- You win by guessing the word before the hangman is fully drawn. The game will announce:
- `"Congratulations! You guessed the word: [word]"`
- If you fail to guess the word in time, the game will announce:
- `"Sorry, you lost. The word was: [word]"`

## Post-Game Options
- After the game ends, you will be prompted:
- `"Do you want to play again? (y/n):"`  
- Enter `"y"` to play again or `"n"` to return to the main menu.


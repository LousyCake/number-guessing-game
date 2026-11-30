# Number Guessing Game

A desktop number-guessing game built with Python and Tkinter. The application selects a random integer from 1 to 10 and guides the player through a limited number of attempts.

## Features

- Player name input with alphabetic-character validation.
- Random target number between 1 and 10.
- Input validation for guesses.
- Higher-or-lower feedback after each valid attempt.
- Five-attempt limit.
- Win and game-over states.
- Play Again option to start a new round.

## Technology

- **Language:** Python 3
- **GUI:** Tkinter
- **Standard library modules:** `random`, `time`, `re`

## Screenshots

![Game interface](img/1.png)

![Gameplay](img/2.png)

![Feedback state](img/3.png)

![Game result](img/4.png)

## Prerequisites

- Python 3 installed.
- Tkinter available in the Python installation.

Tkinter is included with many standard Python distributions. On some Linux systems, it may need to be installed separately.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/number-guessing-game.git
   cd number-guessing-game
   ```

2. Launch the application:

   ```bash
   python number_guessing_game_gui.py
   ```

   On systems where Python 3 is invoked as `python3`:

   ```bash
   python3 number_guessing_game_gui.py
   ```

## How it works

1. The application generates a random integer between 1 and 10.
2. The player enters a name and submits a guess.
3. The application validates the input and rejects values outside the allowed range.
4. For a valid guess, the game reports whether the value is too high, too low, or correct.
5. The round ends when the player guesses correctly or uses all five attempts.
6. The player can select **Play Again** to reset the game.

## Implementation notes

The application logic is implemented in `number_guessing_game_gui.py` using a `NumberGuessingGame` Tkinter class. Game state is maintained in memory and is reset when a new round begins.

## License

See [LICENSE](./LICENSE) for details.

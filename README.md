# Tic-Tac-Toe

Tic-Tac-Toe is a small GUI-based desktop game built with Python and Tkinter. It opens with a simple main menu where you can choose a two-player match, play against the computer, or exit the application. Each game is displayed in a resizable 3x3 button grid, with turn information shown above the board and a result dialog appearing when somebody wins or the board fills up.

The project keeps the two game modes separate so that their rules remain easy to follow. In Player vs Player mode, two people take turns on the same computer. In Player vs Computer mode, the computer responds after the player moves; both modes randomly assign X and O at the start of a round, so neither player always has the same advantage. Winning squares are highlighted, and the Back button returns to the main menu without closing the application.

## Project Files

- **`main.py`** is the application entry point. It creates the main menu window, sets its size and position, loads the application icon, and connects the menu buttons to the two game modes. The game windows are opened as child windows while the menu is temporarily hidden, which keeps one main application flow instead of launching separate processes.
- **`game_pvp.py`** contains the Player vs Player interface and round logic. It creates the board, tracks whose turn it is, updates the labels and button colors, checks for wins and draws, highlights the winning line, and manages the result popup and return-to-menu behavior.
- **`game_pvc.py`** contains the Player vs Computer interface and round logic. It handles the player’s move, temporarily disables the board while the computer chooses a square, applies the computer’s move, and then checks the updated board for a win or draw.
- **`ai.py`** contains the shared game rules and computer decision-making. `check_for_win` evaluates the eight possible winning combinations, while `computer_next_turn` chooses a move using a practical priority order: take an immediate win, sometimes take the center, block an imminent player win, extend an existing computer line, or choose from the remaining squares at random.

## Design Choices

The game uses a flat list of nine numbers for the AI board because it maps cleanly to the eight winning combinations and makes move simulation straightforward. The Tkinter screens, however, use nested 3x3 lists so each logical board position can be addressed as a row and column when updating buttons. The values `1`, `-1`, and `0` represent the player, the computer or second player, and an empty square respectively; this keeps win checks independent from the visible X/O symbols.

The computer opponent is intentionally heuristic rather than a full minimax implementation. That makes the code compact and gives the game some variation through randomized center and fallback choices, while still allowing the computer to win and block obvious threats. A short delay before the computer moves is also used to make the response feel like a turn instead of an instantaneous UI change. Keeping the interface code in the mode-specific files and the board rules in `ai.py` was chosen as a simple separation of concerns for a small project, without introducing a larger class hierarchy that would add ceremony to the current scope.

## Running the Game

Run the entry point from the project directory:

```bash
python main.py
```

The project uses only Python’s standard library, so no package installation is required. Tkinter must be available in the Python installation, and the `icon.png` file referenced by `main.py` should remain in the same directory as the source files when the application is launched.

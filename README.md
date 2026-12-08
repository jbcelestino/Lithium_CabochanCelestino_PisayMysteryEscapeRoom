# Pisay Mystery Escape Room

## Activity Description
**Pisay Mystery Escape Room** is a text-based Python escape room game developed for Computer Science 3 (Summative Assessment 2.3). Set during a sudden laboratory lockdown at Philippine Science High School – Cordillera Administrative Region Campus, players must solve three sequential challenges to unlock the laboratory exit:
1. **Cipher Terminal** – Decode an encrypted cipher message.
2. **Logic Console** – Solve a mathematical equation to find the original security code.
3. **Final Security Lock** – Combine clues from the previous puzzles to enter a four-digit vault code.

Each puzzle allows up to **three incorrect attempts** before triggering a permanent **Security Lockout**. The project demonstrates five core Object-Oriented Programming (OOP) concepts (**Encapsulation, Inheritance, Method Overriding, Polymorphism, and Abstraction**) alongside collaborative Git and GitHub workflows.

---

## Project Structure
* `escape_puzzle.py` – Abstract base class (`EscapePuzzle`) defining encapsulated attributes (`__answer`, `__solved`, `__attempts`), helper methods, and abstract methods.
* `cipher_puzzle.py` – `CipherPuzzle` subclass implementing string normalization and Caesar cipher validation.
* `logic_puzzle.py` – `LogicPuzzle` subclass implementing numeric input validation with exception handling.
* `code_vault.py` – `CodeVault` subclass implementing four-digit code validation.
* `game_system.py` – Polymorphic `run_puzzle(puzzle)` function, puzzle progression tracking, attempt counters, and lockout enforcement.
* `main.py` – Interactive `while`-loop main menu driving the game.

---

## How to Run the Program
1. Ensure **Python 3** is installed on your computer.
2. Clone or download this repository to your local machine:
   ```bash
   git clone <your-repository-url>
   cd Section_FamilyNames_PisayMysteryEscapeRoom
   ```
3. Run `main.py` from your terminal or Visual Studio Code:
   ```bash
   python main.py
   ```
   *(Use `python3 main.py` or `py main.py` depending on your operating system).*
4. Follow the on-screen menu prompts (`1`–`4`) to check progress, solve puzzles in order, view incorrect attempts, or exit the game.

---

## Individual Contributions
**Section:** Lithium

* **Developer A (Jassie Shekinah B. Celestino):**
  * Created and configured the shared GitHub repository.
  * Implemented the `EscapePuzzle` abstract parent class (`escape_puzzle.py`).
  * Developed the `CipherPuzzle` (`cipher_puzzle.py`) and `LogicPuzzle` (`logic_puzzle.py`) subclasses on the `feature-puzzle-classes` branch.
  * Conducted peer code review, file recovery/rollback demonstrations, and program testing.

* **Developer B (Vincent Miguel V. Cabochan):**
  * Developed the `CodeVault` (`code_vault.py`) subclass on the `feature-escape-system` branch.
  * Implemented the polymorphic `run_puzzle(puzzle)` function, progress/attempt tracking, and sequential unlocking logic (`game_system.py`).
  * Built the interactive main menu loop (`main.py`).
  * Conducted peer code review, merge conflict resolution, and program testing.

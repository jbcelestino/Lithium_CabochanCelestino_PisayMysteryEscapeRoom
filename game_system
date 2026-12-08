from cipher_puzzle import CipherPuzzle
from logic_puzzle import LogicPuzzle
from code_vault import CodeVault

cipher = CipherPuzzle()
logic = LogicPuzzle()
vault = CodeVault()

escape_puzzles = [cipher, logic, vault]

def run_puzzle(puzzle):
    print()
    puzzle.display_puzzle()
    user_answer = input("\nEnter your answer: ")
    result = puzzle.check_answer(user_answer)

    if result:
        print(f"\nCorrect! {puzzle.puzzle_name} has been solved.")
    else:
        attempts = puzzle.get_attempts()
        remaining = 3 - attempts
        print(f"\nIncorrect answer for {puzzle.puzzle_name}.")
        print(f"Incorrect attempts: {attempts} | Remaining attempts: {remaining}")
        if puzzle.is_locked_out():
            print(f"SECURITY WARNING: {puzzle.puzzle_name} is now permanently SECURITY LOCKED!")
    return result

def get_current_puzzle():
    for puzzle in escape_puzzles:
        if not puzzle.get_status():
            return puzzle
    return None

def view_progress():
    print("\n===== PUZZLE PROGRESS =====")
    found_unsolved = False

    for index, puzzle in enumerate(escape_puzzles, start=1):
        if puzzle.get_status():
            status = "SOLVED"
        elif not found_unsolved:
            found_unsolved = True
            if puzzle.is_locked_out():
                status = "SECURITY LOCKED"
            else:
                status = "AVAILABLE"
        else:
            status = "LOCKED"

        print(f"{index}. {puzzle.puzzle_name} - {status}")

def view_attempts():
    print("\n===== INCORRECT ATTEMPTS =====")
    total_attempts = 0

    for puzzle in escape_puzzles:
        attempts = puzzle.get_attempts()
        total_attempts += attempts
        print(f"{puzzle.puzzle_name}: {attempts}")

    print("----------------------------")
    print(f"Total Incorrect Attempts: {total_attempts}")

def display_escape_success():
    print("\n====================================")
    print("        ESCAPE SUCCESSFUL!")
    print("You have unlocked the laboratory!")
    print("====================================")

def solve_current_puzzle():
    current_puzzle = get_current_puzzle()

    if current_puzzle is None:
        display_escape_success()
        return

    if current_puzzle.is_locked_out():
        print(f"\nSECURITY WARNING: {current_puzzle.puzzle_name} is permanently locked due to 3 incorrect attempts. You cannot proceed.")
        return

    solved = run_puzzle(current_puzzle)

    if solved:
        next_puzzle = get_current_puzzle()
        if next_puzzle is not None:
            print(f"{next_puzzle.puzzle_name} is now AVAILABLE!")
        else:
            display_escape_success()
    else:
        print("Returning to the main menu...")

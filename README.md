# CodeAlpha_Python_Programming
import random

# ─────────────────────────────────────────
#  Word list
# ─────────────────────────────────────────
WORDS = ["python", "rocket", "jungle", "castle", "bridge"]

# ─────────────────────────────────────────
#  Hangman stages (0 = safe … 6 = dead)
# ─────────────────────────────────────────
HANGMAN_STAGES = [
    # 0 wrong guesses
    """
  +---+
  |   |
      |
      |
      |
      |
=========
    """,
    # 1
    """
  +---+
  |   |
  O   |
      |
      |
      |
=========
    """,
    # 2
    """
  +---+
  |   |
  O   |
  |   |
      |
      |
=========
    """,
    # 3
    """
  +---+
  |   |
  O   |
 /|   |
      |
      |
=========
    """,
    # 4
    """
  +---+
  |   |
  O   |
 /|\\  |
      |
      |
=========
    """,
    # 5
    """
  +---+
  |   |
  O   |
 /|\\  |
 /    |
      |
=========
    """,
    # 6 — game over
    """
  +---+
  |   |
  O   |
 /|\\  |
 / \\  |
      |
=========
    """,
]

MAX_WRONG = 6


# ─────────────────────────────────────────
#  Helper: display current word state
# ─────────────────────────────────────────
def display_word(word, guessed_letters):
    """Return the word with unguessed letters shown as underscores."""
    return "  ".join(letter if letter in guessed_letters else "_" for letter in word)


# ─────────────────────────────────────────
#  Helper: check win condition
# ─────────────────────────────────────────
def is_word_guessed(word, guessed_letters):
    """Return True when every letter in the word has been guessed."""
    return all(letter in guessed_letters for letter in word)


# ─────────────────────────────────────────
#  Main game logic
# ─────────────────────────────────────────
def play_hangman():
    # Pick a random word
    word = random.choice(WORDS)

    guessed_letters = set()   # all letters the player has tried
    wrong_letters   = []      # only the incorrect ones
    wrong_count     = 0

    print("\n" + "=" * 40)
    print("       Welcome to Hangman!")
    print("=" * 40)
    print(f"The word has {len(word)} letters. Good luck!\n")

    # ── Main game loop ──────────────────────
    while wrong_count < MAX_WRONG:

        # Show gallows
        print(HANGMAN_STAGES[wrong_count])

        # Show word progress
        print("Word:  ", display_word(word, guessed_letters))

        # Show wrong letters so far
        if wrong_letters:
            print("Wrong guesses:", ", ".join(wrong_letters))

        print(f"Remaining attempts: {MAX_WRONG - wrong_count}\n")

        # ── Get player input ─────────────────
        guess = input("Guess a letter: ").strip().lower()

        # Validate input
        if len(guess) != 1 or not guess.isalpha():
            print("⚠  Please enter a single letter.\n")
            continue

        if guess in guessed_letters:
            print(f"⚠  You already tried '{guess}'. Pick a different letter.\n")
            continue

        # Record the guess
        guessed_letters.add(guess)

        # ── Evaluate guess ───────────────────
        if guess a word:
            print(f"✔  Good guess! '{guess}' is in the word.\n")

            # Check win condition
            if is_word_guessed(word, guessed_letters):
                print(HANGMAN_STAGES[wrong_count])
                print("Word:  ", display_word(word, guessed_letters))
                print("\n🎉  Congratulations! You guessed the word:", word.upper())
                break
        else:
            wrong_count += 1
            wrong_letters.append(guess)
            print(f"✘  '{guess}' is not in the word.\n")

    # ── Game over (too many wrong guesses) ──
    else:
        print(HANGMAN_STAGES[MAX_WRONG])
        print(f"\n💀  Game over! The word was: {word.upper()}")

    print("\n" + "=" * 40)


# ─────────────────────────────────────────
#  Play loop again
# ─────────────────────────────────────────
def main():
    while True:
        play_hangman()
        again = input("\nPlay again? (yes / no): ").strip().lower()
        if again not in ("yes", "y"):
            print("\nThanks for playing! Goodbye 👋\n")
            break


if __name__ == "__main__":
    main()

# CodeAlpha_Python_Programming
import random

def play_hangman():
    # 1. Predefined word list
    words = ["python", "keyboard", "mountain", "science", "guitar"]
    secret_word = random.choice(words)
    
    # 2. Game state variables
    guessed_letters = []
    incorrect_guesses = 0
    max_lives = 6
    
    print("--- Welcome to Hangman! ---")

    # 3. Main game loop
    while incorrect_guesses < max_lives:
        # Display the current progress (e.g., "p _ t h _ n")
        display_word = ""
        for letter in secret_word:
            if letter in guessed_letters:
                display_word += letter + " "
            else:
                display_word += "_ "
        
        print(f"\nWord: {display_word}")
        print(f"Incorrect guesses left: {max_lives - incorrect_guesses}")
        print(f"Guessed so far: {', '.join(guessed_letters)}")

        # Check if the player has won
        if "_" not in display_word:
            print(f"Congratulations! You guessed the word: {secret_word}")
            break

        # 4. Input and Validation
        guess = input("Guess a letter: ").lower()

        if len(guess) != 1 or not guess.isalpha():
            print("Invalid input. Please enter a single letter.")
            continue
        
        if guess in guessed_letters:
            print(f"You already guessed '{guess}'. Try again.")
            continue

        guessed_letters.append(guess)

        # 5. Check guess logic
        if guess in secret_word:
            print(f"Good job! '{guess}' is in the word.")
        else:
            incorrect_guesses += 1
            print(f"Sorry, '{guess}' is not there.")

    # 6. End of game
    if incorrect_guesses == max_lives:
        print("\nGAME OVER!")
        print(f"The word was: {secret_word}")

if __name__ == "__main__":
    play_hangman() 

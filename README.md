# Number-Guessing-Game

import random

def number_guessing_game():
    print("=" * 50)
    print("        NUMBER GUESSING GAME")
    print("=" * 50)

    secret_number = random.randint(1, 100)
    attempts = 0

    while True:
        guess = int(input("Guess a number between 1 and 100: "))
        attempts += 1

        if guess < secret_number:
            print("Too Low! Try Again.\n")
        elif guess > secret_number:
            print("Too High! Try Again.\n")
        else:
            print(f"🎉 Congratulations! You guessed it in {attempts} attempts.")
            break

number_guessing_game()

import random

secret_number = random.randint(1, 100)

attempts = 0

print("Welcome to the Number Guessing Game!")

while True:
    guess = int(input("Guess a number from 1 to 100: "))
    attempts += 1

    if guess < secret_number:
        print("Too low!")

    elif guess > secret_number:
        print("Too high!")

    else:
        print("You got it!")
        print("Number of guesses:", attempts)
        break

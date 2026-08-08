# guess-the-number
this is my second git repos!
import random
number_to_guess= random.randint(1, 100)
while True:
    try:
        guess = int(input("guess the number between 1 and 100: "))
        if guess < number_to_guess:
            print("too low!")
        elif guess > number_to_guess:
            print("too high!")
        else:
            print("congratulations! guessed the number.")
    except ValueError:
        print("invalid input!")

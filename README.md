# NumberGuessingGamee
This is my first Phantom project: a number guessing game where the player tries to guess a randomly chosen number. 
import random 
number = random.randint(1, 100)
guess = int(input("Guess the number between 1 and 100: "))
phyton 
if guess == number:
     print("Congratulations! You guessed it!")
elif guess < number:
     print("Your guess is too low.")
else guess > number:
     print("Your guess is too high.")
     

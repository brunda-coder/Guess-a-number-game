# Guess-a-number-game
A simple, interactive number guessing game built in Python. The program generates a random number, and the player tries to guess it. After each guess, the program gives feedback whether the guess is too high, too low, or correct. Perfect for beginners learning Python fundamentals like loops, conditionals, and input handling.
impoort random
rng = random.Random() 
number = rng.randrange(1,1000)
guesses = 0
message = " "

while True:
        guess = int( input( nessage + "\n Guess my number between 1 and 1000:")
        guess += 1
        if guess > number:
                 message += str(guess) + " is too high.\n"
        elif guess < number:
                  message += str(guess) + " is too low.\n"
        else:
                break
input ("\n\nGreat, you got it in " + str(guesses) + " guesses!\n\n")
        


# Gambling-Game
This uses python to generate a random number to a players guess, that helps them gamble
import random

print("WELCOME Mahit")

balance = 100

while balance > 0:

    print("Your balance:", balance)

    bet = int(input("Enter your bet: "))

    if bet <= 0 or bet > balance:
        print("Invalid bet!")
        continue

    guess = int(input("Guess a number between 1 and 5: "))

    if guess < 1 or guess > 5:
        print("Choose a number between 1 and 5!")
        continue

    computer = random.randint(1, 5)

    print("Computer selected:", computer)

    if guess == computer:
        winnings = bet * 4
        balance += winnings - bet
        print("YOU WON!")
        print("Your winnings:", winnings)

    else:
        balance -= bet
        print("YOU LOST!")
        print("Better luck next time!")

    print("Current balance:", balance)

    if balance <= 0:
        print("You have run out of credits!")

    play = input("Play again? (yes/no): ").lower()

    if play != "yes":
        break

print("Thanks for playing!")
print("Final balance:", balance)

#Player gets more bet
balance+=50
print("you have received 50 more credits, your new balance is: ", balance)

# Number-Guesser
import random
no=-1
r = random.randint(1,100)
guess = 0
while(r != no):
    no = int(input("Guess a number :"))
    guess +=1
    if(r>no):
        print("Higher number please")

    elif(r<no):
        print("Lower number please")

    else:
        print(f"You guessed the number {r} in {guess} attempts")

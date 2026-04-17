import random
print("welcome to rock paper scissors game")
choices=["rock","paper","scissor"]
user = input("Enter rock,paper or scissor:").lower()
computer = random.choice(choices)
print("computer:"computer)

if user==computer:
    print("it's a Tie")
    
elif user=="rock" and computer=="scissor":
    print("you win")

elif user=="paper" and computer=="rock":
    print("you win")

elif user=="scissor" and computer=="paper":
    print("you win")

elif computer=="rock" and user=="scissors":
    print("computer win")

elif computer=="paper" and user=="rock":
    print("computer win")

elif computer=="scissor" and user=="paper":
    print("computer win")

else:
    print("invalid Input")

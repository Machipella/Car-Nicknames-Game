# Car-Nicknames-Game
Simple limited car nicknames game
#Here is the code:
print("Car Nicknames Game")
Ferrari = "La Ferrari"
Bugatti = "La Voiture Noire"
Toyota = "The Reliable One"
Pagani = "The Huayra"
RollsRoyce = "The Phantom"
Lamborghini = "The Aventador"
AstonMartin = "The DB11"
Exit = ""
while Exit != "Yes":
    Exit = input("Do you want to exit the game: ")
    if Exit == "Yes":
        print("Thank you for playing the game")
        break
    else:
        Car = input("Enter the name of the car: ")
        if Car == "Ferrari":
          print("The nickname of the car is: ", Ferrari)
        elif Car == "Bugatti":
          print("The nickname of the car is: ", Bugatti)
        elif Car == "Toyota":
          print("The nickname of the car is: ", Toyota)
        elif Car == "Pagani":
          print("The nickname of the car is: ", Pagani)
        elif Car == "RollsRoyce":
          print("The nickname of the car is: ", RollsRoyce)
        elif Car == "Lamborghini":
          print("The nickname of the car is: ", Lamborghini)
        elif Car == "AstonMartin":
          print("The nickname of the car is: ", AstonMartin)
        else:
          print("The car is not in the list, what car is that?")
          print("Please enter the nickname of the car: ")
          Nickname = input()
          print("The nickname of the car is: ", Nickname)

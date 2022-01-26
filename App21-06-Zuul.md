# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)

The game is a adventured based text game. The player will be able to travel to 8 different locations. The player will be able to attack monsters and pick up health and weapons in the different locations. In order to win the game all the monsters must be destroyed and in order to lose all the players health bar must drop from 100 to 0. The game is set in a school that is overrun with monsters.

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
*The student should replace this simple diagram to show how all the locations in the new game connect*
![Zuul Starting Locations](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game.  
This can be reversed engineered or created from scratch before coding is completed.* 

![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App21-06%20Classes.jpg)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | West from Entrance  | "go west" from Entrance | Enter Library |  | |
| 02 | Take Sword | "y" | Damage increase |  | |     
| 03 | Take Sword | "n" | Damage stays same |  | |       
| 04 | East from Library  | "go east" from Library | Enter Entrance |  | | 
| 05 | South from Entrance | "go south" from Entrance | Enter Reception |  | | 
| 06 | Fight Zombie | "y" | Damage is done to Zombie and Zombie attacks Player |  | | 
| 07 | Fight Zombie | "n" | Damage is done to Player and the fight is exited, Player is still in Reception |  | | 
| 08 | East from Reception | "go east" from Reception | Enter Admin  |  | | 
| 09 | West from Admin | "go west" from Admin| Enter Reception |  | |   
| 10 | South from Reception | "go south" from Reception| Enter Hallway |  | |  
| 11 | North from Reception | "go north" from Reception| Enter Entrance |  | | 
| 12 | Take Candy | "y" | Health increase |  | | 
| 13 | Take Candy | "n" | Health stays same |  | | 
| 14 | Enemy Health = 0  | "y" from attack | Message prompt and player score increases |  | | 
| 15 | Player Health = 0  | "y" from attack | Message prompt and game quits |  | | 
| 16 | Help command | "help"| list of commands |  | | 
| 17 | Map command | "map"| display a map of the game |  | | 
| 18 | Player stats command | "stats"| display player information |  | | 
| 19 | Player score = 15 | "y" from attack| Message prompt and game quits  |  | | 
  
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)

## Programming Issues (20 marks for 10 issues)

1. Item won’t pick up
2. Player keeps dying before health reaches zero
3. Player keeps going wrong room when moving locations
4. Health decreases more than it should
5. Villains won’t take damage

6. Having trouble linking the rooms
7. Having trouble coding take command
8. Having problems with local statements in GoCommand
.9 Having problems making variables not equal to null
.10 Having trouble with design attack command



## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
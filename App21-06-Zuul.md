# App21-06: Zuul Game - Console Application

## Description 

The game is a adventured based text game. The player will be able to travel to 8 different locations. The player will be able to attack monsters and pick up health and weapons in the different locations. In order to win the game all the monsters must be destroyed and in order to lose all the players health bar must drop from 100 to 0. The game is set in a school that is overrun with monsters.

## User Requirements 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

## Map Locations 

![Zuul Starting Locations](https://github.com/BNU-CO452/bluej-apps21-kwhynn1/blob/master/app216-zuul/Diagrams/2.png)

## Software Design 

### UML Use Case Diagram 

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-kwhynn1/blob/master/app216-zuul/Diagrams/ucd.jpg)  

### UML Class Diagram 

![Class Diagram](https://github.com/BNU-CO452/bluej-apps21-kwhynn1/blob/master/app216-zuul/Diagrams/diagram.PNG)

![Basic Design](https://github.com/BNU-CO452/bluej-apps21-kwhynn1/blob/master/app216-zuul/Diagrams/bj.PNG)

## Black Box Testing (20 marks for 20 Black Box Tests)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | West from Entrance  | "go west" from Entrance | Enter Library | Enters Library | |
| 02 | Take Sword | "y" | Damage increase |  Damage was increased by 15 using Sword | |     
| 03 | Take Sword | "n" | Damage stays same | Damage stayed the same | |       
| 04 | East from Library  | "go east" from Library | Enter Entrance | Enters Entrance | | 
| 05 | South from Entrance | "go south" from Entrance | Enter Reception | Enters Reception  | | 
| 06 | Fight Zombie | "y" | Damage is done to Zombie and Zombie attacks Player | Damage is done to Zombie and Zombie attacked Player | | 
| 07 | Fight Zombie | "n" | Damage is done to Player and the fight is exited, Player is still in Reception |  Damage is done to Player and the fight is stopped, Player is still in Reception  | | 
| 08 | East from Reception | "go east" from Reception | Enter Admin  | Enters Admin | | 
| 09 | West from Admin | "go west" from Admin| Enter Reception |  Enters Reception | |   
| 10 | South from Reception | "go south" from Reception| Enter Hallway | Enters Hallway | |  
| 11 | North from Reception | "go north" from Reception| Enter Entrance |  Enters Entrance | | 
| 12 | Take Candy | "y" | Health increase | Health increased | | 
| 13 | Take Candy | "n" | Health stays same | Health stayed same | | 
| 14 | Enemy Health = 0  | "y" from attack | Message prompt and player score increases |  Message prompt and player score increased | | 
| 15 | Player Health = 0  | "y" from attack | Message prompt and game quits | Message prompt and game stopped | | 
| 16 | Help command | "help"| list of commands |  list of commands| | 
| 17 | Map command | "map"| display a map of the game | displayed a map of the game | | 
| 18 | Player stats command | "stats"| display player information | displayed player information | | 
| 19 | Player score = 15 | "y" from attack| Message prompt and game quits  | Message prompt and game close| | 
| 20 | Enter wrong command | "run" | Message prompt saying invalid command   |  Message prompt saying invalid command | | 
  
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
   
![Example Game](https://github.com/BNU-CO452/bluej-apps21-kwhynn1/blob/master/app216-zuul/Diagrams/bj1.PNG)

## Programming Issues 

1. Item won’t pick up
2. Player keeps dying before health reaches zero
3. Player keeps going wrong room when moving locations
4. Health decreases more than it should
5. Villains won’t take damage

6. Having trouble linking the rooms
7. Having trouble coding take command
8. Having problems with local statements in GoCommand
9. Having problems making variables not equal to null
10. Having trouble with design attack command


## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

1. Separate the Take and Attack commands from the Go Class in the future.
2. Have a set amount of time the enemies can spawn
3. Have a set amount of time the item will spawn
4. Expand the map to include more locations
5. Include more commands
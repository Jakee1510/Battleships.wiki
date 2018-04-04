# Welcome to the Battleships wiki!

## Contents:

> Game Design Document

###  Team and Title details:
####  Title of game: Battleships.
####  Team members:
*  Faris C - 101033133
*  Jake L - 2103435
*  Ali D - 101697115
*  Jackson O   - 101615324
*  Alexander T - 101065767


**Overview of the Gameplay:**

Battleships is a game where two players are pit against one another in a battle to destroy each other’s ships.

* **Characters:** In battleships there are two players whom assume the role of General of 5 warships.

* **Ship Types:** Carrier, Battleship, Cruiser, Submarine and Destroyer.

* **Target Platform:** Ages 8+

* **Visual Style:** The visual style for this game is a very basic monochrome grid layout.

![alt text](https://upload.wikimedia.org/wikipedia/commons/thumb/6/65/Battleship_game_board.svg/500px-Battleship_game_board.svg.png)


* **Audio Style:** The audio style of this game is a very simple and basic beeping and buzzing to give some audio feedback about what is happening in the battle. Sounds will be played game start, on  hit, on miss, on ship destruction and on game over.

## Game Screens and Flow
Diagram of Game Flow
![Game Flow Diagram](https://github.com/Jakee1510/Battleships/blob/master/Images/Game%20Flow%20Diagram.png)

![Main Menu Screen](https://github.com/Jakee1510/Battleships/blob/master/Images/1%20Main%20Menu%20Screen%20.png)


![Select Difficulty Screen](https://github.com/Jakee1510/Battleships/blob/master/Images/2%20Select%20Difficulty%20Screen%20.png)


![Place Ships Screen](https://github.com/Jakee1510/Battleships/blob/master/Images/3%20Place%20Ships%20Screen.png)


![Gameplay](https://github.com/Jakee1510/Battleships/blob/master/Images/4%20Gameplay.png)



![Game Over Screen](https://github.com/Jakee1510/Battleships/blob/master/Images/5%20Game%20Over%20Screen.png)

![High Score Screen](https://github.com/Jakee1510/Battleships/blob/master/Images/6%20High%20Score%20Screen.png)


## User Interface 
- **Main Menu**
  - This is the Main Screen of the game. Here will be the hub for most of the following screens.
- **About**
  - This screen shows the player the details of the game, the developer names, and other information (such as story).
- **Help Rules**
  - This screen allows the player to read the rules of the game.
- **Settings**
  - Settings such as a potential different colour display, potential different controls will be able to be altered here.
- **Select Difficulty**
  - This screen is where player decides the difficulty of the AI
- **Place Ships**
  - Before Gameplay state begins, the player will place their ships.
- **Gameplay**
  - The player will now be playing the game in this screen state.
- **View High Score**
  - The player will enter their initials, and will also see a displayed Hi-Score. 

## Gameplay
Each player has fleet of ships randomly generated on the grid squares. Ships can be vertical or horizontal. Players take turns by selecting a coordinate on the grid squares. If the player hits the opponents ship the square gets marked with an X, they are then given one more chance to attack. If they miss, the square will then be highlighted, and the next turn will be given to the opponent. If you are the first player to sink all the opponents fleet of ships you win the game.
## Assets
The battleships should have images, in this case we should have five, one each. logos is needed for the start button and exit button etc. We also need to put an audio files for example, adding an explosion sound when 2 ships hit each other and a click sound when pressing the buttons on the home screen.
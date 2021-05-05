# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
or    
[ App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Requirements (16 Marks) 
The 2D MonoGame modified by Jose Gomes. The player will move his character around the map trying to pick up coins so he can try a new high score. Meanwhile he has to dodge dangerous asteroids that will kill him on touch and some angry dogs that will hurt the character taking 20% of its life per touch. The main goal is to achieve the highest score possible without dying.   

The game (v0.1) must contain the following general features:

1. Spawn asteroids in random horizontal coordinates.
2. The player must dodge all asteroids otherwise dies instantly.   
3. Spawn random enemies and coins around the map.
4. The player loses 20 health points by touching the enemies.
5. The character will get 50 points per kill and 100 points per coin.
6. The player will have 3 lives to try his best and make new high scores.
7. The character can defeat the dogs by shooting at them. 
8. Store high scores.

#  Extra Features
By far the simplest game to go for is one where each sprite is simply a single image, and the player controlling the player sprite can only move in 2 or 4 directions.  The following extra features are ranked in order of difficulty.
1. Player or other Sprite moves in all directions.
2. Sprites with a single animation
3. Sprites with one animation for each of 4 directions.
4. Sprites with unlimited animations.
5. Firing projectiles or spawning enemies.
6. Spawning animated enemies.     

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (20 Marks)
![UseCaseDiagram](https://github.com/BNU-Comp-Mario/App05-2DMonoGame/blob/master/imgwiki/monogame/usecasediagram.PNG)
# Use Case Descriptions (20 Marks)

1: Move Character (Player can move the character in 4 directions, North, South, West and East)
2: Collide With Map Boundaries (The character will not get off the screen)
3: Pickup Coins (The character is able to collect coins from the map)
4: Defeat Dogs (The player has to defeat the angry dogs throwing something at them)
5: Lose Health Points (The character will lose HP per hit)
6: Die To Asteroids (The player will instantly lose 1 life if he touches one asteroid)
7: Increase Scores (Score increases by collecting coins and defeating dogs)
8: Store Scores (Scores will be stored in one XML document)
9: Quit (Allows the user to quit the game)

# Game Class Diagram (20 marks)
*This must be reverse engineered after coding is completed*
# Game Testing
## Example Finished Game
![Andrei's 3rd Game](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05Template.JPG)
## Screen Shots (16 Marks)
*At least 4 screen shots Game start, middle and ending (win and lose)*
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
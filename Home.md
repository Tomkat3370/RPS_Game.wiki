# App06: Rock-Paper-Scissors Game
## Description
If you are unable for any reason to be able to compile and run MonoGame projects, this is an alternative application.    
This application can be:-
1. Console Application (C#/Java)
2. Windows Forms Desktop Application.
3. ASP.NET Web Forms Applications.
4. ASP.NET Web Application (MVC, Razor or Blazor)
5. Xamarin Forms Application.     
6. Java Desktop Application     
 
Rock paper scissors is a hand game usually played between two people, in which each player simultaneously forms one of three shapes with an outstretched hand. These shapes are "rock", "paper", and "scissors".

![RSP Image](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/App06/RPS_GUI.jpg)
[C# Graphical User Interface Tutorial](http://csharp.net-informations.com/gui/gui_tutorial.htm)
## Features
The application should:
1. Display a suitable application heading
2. Allow the player to enter their name and how many rounds make up one game
3. Let the player select between Rock, Paper and Scissors
4. Randomly selects between Rock, Paper and Scissors
5. Update the game score at the end of each round.
6. Display who the winner is at the end of a game.
7. Ask the player at the end of a game if they want to play again.
8. Restart the game if required.
## Advanced Features
1. High Score Table
2. 2 Human Player Version       
As this is a simpler game than App05, students can get 80% by implementing the main features, and a further 20% for adding one advanced feature.
## Game Use Case Diagram (20 Marks)
*This must include all the proposed features, your tutor must mark it in week 11 before coding starts*
## Use Case Descriptions (20 Marks)
*This must be created before coding starts and you tutor should mark it before you start coding in week 11*
## Game Class Diagram (20 marks)
*This must be reverse engineered after coding is completed*
## Game Testing
### Screen Shots (20 Marks)
*At least 4 screen shots Game start, middle and ending (win and lose)*
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must produce at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Initial Run Test | Run | Game opens and runs | Game opens and runs |  |    
| 02a | Initial Exits Test | "go forward" | move into frontal lobe | move into frontal lobe | description needs adjusting to be more user friendly|
| 02b | Initial Exits Test | "go left" | move into writing centre | move into writing centre | description needs adjusting to be more user friendly|
| 02c | Initial Exits Test | "go forward" | "There is no door!" message | "There is no door!" message  | | 
| 02d | Initial Exits Test | enter nothing | "I don't know what you mean..." UNKNOWN command print | "I don't know what you mean..." UNKNOWN command print  | | 
| 02e | Initial Exits Test | "go backwards" | move back into frontal lobe | "There is no door!" message  | initialise exits from rooms backwards | 
| 03a | Test entry to Parietal Lobe | "go left" | Parietal lobe description | Parietal lobe description  | description needs to be more user friendly|
| 03b | Test entry to Taste Centre | "go left" | Parietal lobe description | Parietal lobe description |  |
| 03c | Test entry to Touch Centre | "go forward" | Touch Centre description | Touch Centre description |  |
| 03d | Test entry to Puzzle Centre | "go right" | Puzzle Centre description | Puzzle Centre description |  |
| 03e | Test exit to Intracranial Space | "go back" | Intracranial Space description | Intracranial Space description |  |
| 03f | Test entry to Concentration Centre | "go forward" | Concentration Centre description | Concentration Centre description |  |
| 03g | Test entry to Olfactory Centre | "go right" | Olfactory Centre description | Olfactory Centre description |  |
| 03h | Test entry to Temporal Lobe | "go right" | Temporal Lobe description | Temporal Lobe description |  |
| 03i | Test entry to Memory Centre | "go left" | Memory Centre description | Memory Centre description |  |
| 03j | Test entry to Music Centre | "go right" | Music Centre description | Music Centre description |  |
| 03k | Test entry to Hearing Centre | "go forward" | Hearing Centre description | Hearing Centre description |  |
| 03l | Test entry to Occipital Lobe | "go up" | Occipital Lobe description | Occipital Lobe description |  |
| 03m | Test entry to Reading Centre | "go right" | Reading Centre description | Reading Centre description |  |
| 03n | Test entry to Vision Centre | "go left" | Vision Centre description | Vision Centre description |  |
| 03o | Test entry to Cerebellum | "go down" | Cerebellum description | Cerebellum description | message needed to tell user won game |
| 04 | Items set in rooms | enter any room and "look" | Item is found | Item is found | multiple items cannot be found in one room |
| 04a | Items set in rooms | enter any room and "look" | Item is found | Item is found | collect method not working |
| 05a | Collect command | "collect" | message confirming collection of 'item' | message confirming collect command executed missing item | fix collect method |
| 05b | Exchange command | "exchange" | remove tokens from inventory and replace with key | game does not recognise command | simplify game, not enough time |
| 06 | Item removed from room after collected | "collect" | add item to inventory and remove from room | StackOverflowError | fix remove item coding |
| 07 | StackOverflowError fixed | "collect" | 'item' added to inventory and removed from room | item collected all messages none existent | solve missing messages and add player statistics |
| 08 | Collect command issues | "collect" | 'item' added to inventory and removed from room | "no Item available to collect" message regardless of item availability | fix collect method!!!! |
| 09a | Collect command adjusted | "collect" | 'item' added to inventory and removed from room | "There is nothing here!" message | moving on, or laptop goes out the window |
|09b | Quit command | "quit" | finish the game | game finished | faaabulous darling!!!!! something works!!! |
| 10 | Collect command Testing | "collect 'item'"| Item added to inventory, message to confirm | Exception in thread...| fix rucksack|
| 11 | Remove Item method and Collect Command work together | "collect 'item'" / "look" | nothing found on second look after item collected | nothing found on second look after item collected | |
| 12a | Test Inventory command | "inventory" | message "Your rucksack contains: 'items'" | "Your rucksack contains[] "| fix coding issues |
| 12b | Test Player Statistics updating | any command | players energy to decrease and score to increase | players energy to decrease and score to increase |  |
| 13 | Test drop item and inventory | | evidence of drop item and inventory functioning | testing failed to print | will double-check files are valid in the future |
| 14a | Player statistics appear upon Run | Run | Player Statistics appear after welcome message | Player Statistics appear after welcome message | |
| 14b | Inventory prints | "inventory" | message "You are carrying: 'item'" | message "You are carrying: 'item'" | coding moved from rucksack to player, rucksack class deleted |
| 15a | Items affect players statistics | "collect 'item'" | player statics change dependent on the item | player statics change dependent on the item | need a separate method to make this clear to users |
| 15b | Game Over due to lack of energy |  | game ends when player runs out of energy | "Game Over!!" message appears, can continue playing despite negative energy | need to alter game, play method |
| 16 | evidence of inventory printing | "inventory" | You are carrying: 'items' |  You are carrying: 'items' | doesn't remove item after "use" command |
| 17 | Use command | "use" | player statistics change accordingly and item removed from inventory | player statistics change accordingly and item removed from inventory | |
| 18a | can lose game | play the game | game ends when player runs out of energy | game ends when player runs out of energy | final score also printed |
| 18b | Help command | "help" | print current position, goal, exits and player statistics | print current position, goal, exits and player statistics  | errors and repetition in print need to be altered/fixed |
| 19 | help print errors | "help" | print current position, goal, exits and player statistics | jargon printed alongside exits | remove second print of available exits |
| 20 | Help problems resolved | "help" | print current position, goal, exits and player statistics |print current position, goal, exits and player statistics |  |

![Test Evidence]
[Test 1.]()
[Test 2.]()
[Test 3.]()
[Test 4.]()
[Test 4a.]()
[Test 5.]()
[Test 6.]()
[Test 7.]()
[Test 8.]()
[Test 9.]()
[Test 10.]()
[Test 11.]()
[Test 12.]()
[Test 13.]()
[Test 14.]()
[Test 15.]()
[Test 16.]()
[Test 17.]()
[Test 18.]()
[Test 19.]()
[Test 20.]()
### Game Walkthrough (20 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Added images to match players choice.
2. Add a class to contain all choices.
3. When two people playing, the player's choices are visible to one another.
4. Extend the game to include "lizard" and "Spock" options
5. Added option to play either 2 humans or 1 human and 1 computer.
6. Added a gameplay guide.

**Hello user,**

At first, you need to know that our game is based on our previous project- Graphs.

here's a link to Graphs project-

https://github.com/OrianHindi/Graphs

you can to read in short in "First, you need to know", about the base project.

to play our game, you have to run it via JAVA workspace, or via .jar file.

The game is include GUI and algorithms, that you can control Auto or Manual mode.


in short,  **how to play ?**


Our project represents a game, like Pac-man, that your characters, the robots ( aliens ) need to "eat"

as much as possible fruits (stars).

the game is connect to Server and Data Base, that you can to save your scores and position accout.

you need to success all the scenarios, level-by-level. 

you cant to get a level above yours, without success the previous one.

* please dont try to get into a level above yours, otherwise the game will shut-down ! 

first, you have to choose if you want to Login to the DataBase.

after that, insert your ID (valid ID only), choose scenario (between 0-23) of the game.

after the scenario you will choose the type of the game, Auto / Manual game.

* the first option, is the Manual, that you choose the scenario, place the aliens, choose which alien to control and where 
he will move.

and that all only by Mouse- click.

* the second option, is the Auto, that you choose only the scenario. 
after the choose- everything goes automatically, and get the best Score (grade) by the algorithms that we make at the class MyGameAlgo.

and after the game type, you need to choose a locations to place your robots.

now..  **let's play !**

at the end of the game, you have a choise to Save a KML file, or not.

with the KML file you can to see your game on Google Earth map.

## Menu Bar:

Game > New Game: start a new game with the same accout.

Game > Finish Game: finish the game now.

Game > Change Accout: change an ID account. (until the change- it's the same accout).

DB > Info: insert your ID and get the info about your account:
Your current stage, how many games you have been played, and whats your best scores.

DB > Rank: see your position relative to the rest account ID's.


here we will explain about the functions:


# GameClient:

## SimpleGameClient:

The Class SimpleGameClient represents a simple exmaple for using the GameServer API.

## MyGameGUI:

The Class MyGameGUI, containing the main using of the GameServer API, that including the Manual gaming option,

and a link to the Auto gaming option (that inside the class MyGameAlgo).

the class using Thread, and including a constructors, and functions as:

**startGame:** the "main" function to start the game

**run (Thread Override):** run function for Thread

**updateRobots:** update the robots on the screen (like fps)

**updateFruits:** update the fruits on the screen (like fps)

**placeRobots:** place the robots on the graph

**findRange:** that function set the xScale and yScale of the graph. 

* we split that function to RangeX RangeY and return them together here.

**openWindow:** this function open new GUI window on the screen.

**moveRobots:** function to move the robots on the graph.

**findNode:** function to find a node (root on the graph) to move to.

**printGraph:** function that print the graph GUI to the screen

**printFruit:** function that print the fruit GUI to the screen

**printRobots:** function that print the robots GUI to the screen

**numOfRobs:** a function to know the number of the robots (dependent on the scenario)

**Getters & Setters:** Getters and Setters to make the link to auto option better.

**finishGame:** finish the game, close the window.


## MyGameAlgo:

The class MyGameAlgo is the Auto option class of the game.

the class including functions as:

**startGame:** the "main" function to start the game

**run (Thread Override):** run funciton for Thread 

**placeRobots:** place the robots on the graph

**moveRobots:** function to move the robots on the graph.

**setMyGG:** Setter for GameGUI

**getNextNode:** this function return the answer- where the robot have to move to? 

* auto- by algorithms

(based on algorithms to get the shortest path, inc..)

* manually- by clients desire

this class uses MyGameGUI class as basis.


## KML_Logger:

KML is a file format used to display geographic data in an Earth browser such as Google Earth.

You can create KML files to pinpoint locations and add image overlays.

we make an option to make that file from the game, and locate the game in Google Earth.

KML is an international standard maintained by the Open Geospatial Consortium, Inc.

# Elements:

## RobotInterface:

The interface RobotInterface, represent a character that init from Json file, in a String format.

the interface support at Robot list with ArrayList.

## Robot:

The class Robot represent a character in a alien visible, call robot.

The class implements the Interface, and realize all the functions.

in addition, Robot class have a constructor, update function, getters and setters.

## FruitInterface:

The interface FruitInterface, represent an object that init from Json file, in a String format.

the interface support at Fruit list with ArrayList, and Getter for the Edge that the fruit on it.

## Fruit:

The class Fruit represent an object in a star visible, call fruit.

The class implements the Interface, and realize all the functions.

in addition, Fruit class have a constructors, update function, isOnEdge function, getters and setters.

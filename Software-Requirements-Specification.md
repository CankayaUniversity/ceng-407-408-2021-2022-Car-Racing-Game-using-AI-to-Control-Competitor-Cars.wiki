# Software Requirements Specification(SRS)


# Introduction

* A racing game is a video game genre in which the player engages in a battle in which land, air, or watercraft compete in a first-person or third-person perspective. Competitions may be based on real-world racing leagues, or they may have a completely fictitious setup. Such games can have high (Simulation) or low (Arcade) realism. Racing games can also be classified as sports games [1]. The subject we work on in our project is the car racing game. Car racing games are developed day by day nowadays. The main reasons for its development are the use of artificial intelligence and the graphics getting closer to reality day by day. The main purpose of our project is to use artificial intelligence effectively in a car racing game and to increase the enjoyment of the people who play the game.

## Purpose of This Document

* In this project, our purpose is to develop a car racing game with artificial intelligence using Unity, a game development platform. In this game, you will encounter strong opponents controlled by artificial intelligence and your purpose is to complete the runway before them. While doing the project, we will use the assets and external models provided by Unity. We will create scripts using object-oriented programming and with these scripts we will direct the models we have received from outside. This SRS document contains the project requirements and software requirements specification for car racing game using AI to control competitor cars. 


## Scope of This Project

* The people we want this project to reach are people who like car racing games and want to compete against artificial intelligence. The game will be designed to appeal to all age ranges. Thanks to its user-friendly interface, people will enjoy playing the game without any difficulty from the moment they enter the game.

## Definitions, Acronyms, and Abbreviations

| TERM | DEFINATION |
| --- | --- |
| Artificial Intelligence | Artificial intelligence (AI) is intelligence demonstrated by machines, as opposed to natural intelligence displayed by animals including humans.[2] |
| C# | C# is a general-purpose, multi-paradigm programming language. C# encompasses static typing, strong typing, lexically scoped, imperative, declarative, functional, generic, object-oriented (class-based), and component-oriented programming disciplines.[3]|
|Unity |Unity is a cross-platform game engine with a built-in IDE developed by Unity Technologies.|
|Asset |A Unity asset is an item that you can use in your game or Project.|
|Canvas|The Canvas is a Game Object with a Canvas component on it, and all UI(User Interface) elements must be children of such a Canvas.| 
|Rigidbody|Rigidbodies are components that allow a GameObject to react to real-time physics.|
|Collider|Collider components define the shape of a GameObject.|
|Texture|Textures are image or movie files that lay over or wrap around your GameObjects to give them a visual effect.|
|Raycast |Raycast in Unity is a Physics function that projects a Ray into the scene, returning a boolean value if a target was successfully hit.|
|Scene|Scenes are where you work with content in Unity. They are assets that contain all or part of a game or application.|


## Overview

This document includes:
* General information about the document.
* The goal of the project.
* General information about the project.
* Detailed explanation of the requirements.

# Overall Description

In this section we will go through the main features and requirements of the car racing game.

## Product Perspective

* Our system includes only the software part. In our project, we will use artificial intelligence, which is a branch of computer science. We will use the C# programming language while using it. We will use Unity and Visual Studio throughout the development process. Where the models in Unity are insufficient, we will benefit from other sites. A computer is required for this project to run. We use UnityEngine and UnityEngine.UI libraries to include Unity in our project while working through Visual Studio. After downloading the game to your computer, there is no need for an internet connection.

## Product Functions

* **Open Game:** To open the game, you need to click on its icon on the desktop 2 times.
* **Play Game:** When you click on the play the game button, it directs you to make a map selection.
* **Select Map:** The scene where you will choose one of the 2 different maps you want to play.
* **Select Car:** The scene where you can choose your car to play.
* **Play Again:** It allows you to replay the map.
* **Main Menu:** The button on the canvas that comes after the race is over. Allows you to return to the main menu.

## User Characteristics

In this section actors of our project are listed.

**User**

The user is responsible for starting the game. 

* Starts the game by clicking the icon.
* Clicks the "Play Game" button.
* Selects map.
* Selects car.
* Directs the car by pressing inputs.

**WASD Car Game**

The objectives of the game are as follows.

* Offers different map options after pressing play button.
* Offers car options.
* Starts the game according to the selected map and car.
* Directs AI cars.

# Assumptions and Dependencies 

In this section, we have specified the system requirements.

**Environment Conditions:**

* After downloading the program, there is no need for an internet connection. The existing operating system is assumed to be windows.

**Operating System:**

* The system must be supported by windows. The program must be installed on the computer.

**Hardware:**

Estimated minimum system requirements:

* CPU: Pentium III or Athlon XP
* CPU SPEED: 933 mhz
* RAM: 256 MB
* OS: Windows 98/98SE/ME/2000/XP
* VIDEO CARD: AGP Video Card with 32 MB and a DirectX 8.1 compatible driver (GeForce2+ /Radeon 7500+)
* TOTAL VIDEO RAM: 32 MB
* 3D: Yes
* DIRECTX VERSION: 8.1
* FREE DISK SPACE: 2 GB

**Software:**

* No extra software is needed for the program to run.

# Requirement Specification

## Interface Requirements

**User Interfaces**

* The user interface will be in a style that people are used to and comfortable with. While doing this, we will develop our design by considering human computer interaction theories. The language of the application will be English. After entering the application, there will be sections where various choices are made. There is a pause button so that the user can stop the game at any time.


**Software Interfaces**

* We will use Unity 2019.4.1 while preparing the software of the game. While developing the software, we develop it through Visual Studio and Unity. We will create the interface design manually with the canvases that Unity offers us.


## Functional Requirements

### Use Case Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/UseCase.png)

### Use Cases

All cases for the user are given below.


| Use Case  | Description |
| :---: | :---: |
| Play Game  | The button to allow user to play the game. |
| Select Map  | The scene that user should select his/her own map to want to play on.  |
|Select Car| The scene that user should select the car to play with.|
|Play Again| The canvas element/button that shows up when the game is over and ask user to if he/she wants to play again or not.|
|Main Menu|The canvas element/button that shows up when the game is over and ask user to if he/she wants to leave the game and return to the main menu or not.|


**Scenario 1: Play Game**

| User Case Number| 1 |
| :------: | :----- |
| **Use Case Name**  | Play Game  |
| **Summary**| The game is started by the user.  |
|**Actor**| User |
|**Precondition**|<li>The game must be downloaded to the computer.</li> <li>The game must have been opened before. </li>|
|**Scenario**|<li> The user clicks to icon to open the program. </li> <li> Then clicks to the button "Play Game"</li>  |
|**Postcondition**| The button directs you to the map selection.|


**Scenario 2: Select Map**

| User Case Number| 2 |
| :---: | :--- |
| **Use Case Name**  | Select Map  |
| **Summary**| The map must be selected to play by the user. |
|**Actor**|User|
|**Precondition**| The game must be opened and the button "Play Game" must be clicked.|
|**Scenario**|The user selects a map out of 2 maps, then clicks the button "Next".|
|**Postcondition**| The scene of car selection comes.|



**Scenario 3: Select Car**

| User Case Number| 3 |
| :---: | :--- |
| **Use Case Name**  | Select Car  |
| **Summary**| The car must be selected to play by the user.  |
|**Actor**|User|
|**Precondition**|The map must be selected before.|
|**Scenario**|The user selects a car to play with.|
|**Postcondition**|The scene of runway comes.|



**Scenario 4: Play Again**

| User Case Number| 4 |
| :---: | :--- |
| **Use Case Name**  | Play Again |
| **Summary**| When the race is over, a canvas pops-up and offers to user to play the game again if he/she wants.   |
|**Actor**|User|
|**Precondition**|The race must be over.|
|**Scenario**|The user decides whether he/she wants to play or not.|
|**Postcondition**|A scene comes according to user's decision(Main Menu or Play Again).|



**Scenario 5: Main Menu**

| User Case Number| 5 |
| :---: | :--- |
| **Use Case Name**  | Main Menu |
| **Summary**|When the race is over, a canvas pops-up and offers to user to leave the race scene and go to the main menu if he/she wants.|
|**Actor**|User|
|**Precondition**|The race must be over.|
|**Scenario**|The user decides whether he/she wants to leave the scene or not.|
|**Postcondition**|A scene comes according to user's decision(Main Menu or Play Again).|

## Non-Functional Requirements

The non-functional parts of the project are listed below.


### Software Quality Attributes

| Software Quality Attributes |Defination |
| ------------- | ------------- |
| Learnability | The system is in a way that users can easily understand. |
| Extensibility | New features and functions can be added to the system. |
|Efficiency |Performance may increase depending on the qualities of the parts of the computer's hardware.|
|Usability| The game can be played easily by users.|

# References

[1] Racing game: https://tr.wikipedia.org/wiki/Yar%C4%B1%C5%9F_oyunu

[2] Artificial Intelligence: https://en.wikipedia.org/wiki/Artificial_intelligence

[3] C#: https://en.wikipedia.org/wiki/Artificial_intelligence



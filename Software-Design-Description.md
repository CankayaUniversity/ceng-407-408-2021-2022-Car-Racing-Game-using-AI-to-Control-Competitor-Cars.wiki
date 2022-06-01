# Introduction

## Purpose

This document (SDD) covers the design details of a car racing  game project against artificial intelligence. The purpose of this document is to help people who will implement the project.

## Scope

This game project is a software that aims to compete against artificial intelligence by choosing different cars and different maps. This system will be designed for people who love to play games and more specifically car racing games. The game will be designed to appeal to all age groups. The main purpose is to give people a realistic gaming experience. For this purpose, strengthened artificial intelligence tools are used. The game consists of a main menu at the first entry. Then you will see the map and car selection screens. After the selections are made, the game will start the race by bringing random opponents from a group of cars according to your choices.

## Glossary

| TERM | DEFINATION |
| --- | --- |
|SDD|Software Design Description|
| Artificial Intelligence | Artificial intelligence (AI) is intelligence demonstrated by machines, as opposed to natural intelligence displayed by animals including humans.[1] |
| C# | C# is a general-purpose, multi-paradigm programming language. C# encompasses static typing, strong typing, lexically scoped, imperative, declarative, functional, generic, object-oriented (class-based), and component-oriented programming disciplines.[2]|
|Unity |Unity is a cross-platform game engine with a built-in IDE developed by Unity Technologies.|
|Asset |A Unity asset is an item that you can use in your game or Project.|
|Canvas|The Canvas is a Game Object with a Canvas component on it, and all UI(User Interface) elements must be children of such a Canvas.| 
|Rigidbody|Rigidbodies are components that allow a GameObject to react to real-time physics.|
|Collider|Collider components define the shape of a GameObject.|
|Texture|Textures are image or movie files that lay over or wrap around your GameObjects to give them a visual effect.|
|Raycast |Raycast in Unity is a Physics function that projects a Ray into the scene, returning a boolean value if a target was successfully hit.|
|Scene|Scenes are where you work with content in Unity. They are assets that contain all or part of a game or application.|

## Overview

This Software Design Description document includes:
* General information about the document.
* The goal of the project.
* General information about the project.
* Detailed explanation of the design approach.
* Diagrams and the interfaces in the game.


# Architecture Design

## Class Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/diagram.jpg)

## Use Case Diagram

The main form of the use-case diagram is as follows. The detailed version is explained in the SRS document.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/UseCase.png)

First, the user starts the game by clicking on the game icon. After the user starts the game, the main menu appears. If the user wants to play the game, s/he clicks the play button and the map selection scene appears. After selecting the desired map, the game directs the user to the car selection scene. After the desired car is selected, the race begins.

# User Interfaces

## Main Menu

Below, the image shows the main menu of the game.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/mainmenu.png)

The user encounters this menu after starting the game. The menu allows the player to start or exit the game.

## Car Selection

Below, the image shows the car selection scene of the game.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/carselect.png)

The user encounters this scene after clicking the "Play" button from the main menu. Here s/he can pass the map selection scene after choosing the car s/he wants.

## Map Selection Scene

Below, the image shows the scene of map selection of the game.

![map_select](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/chooseMap.png)

The user encounters this scene after selecting the car. Here s/he can start the game by choosing the map s/he wants.


## Race Start Scene

Below, the image shows the scene at the beginning of the race scene of the game.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/countdown.png)

After the user selects the desired car and map, he/she encounters this screen. After the countdown, the race begins.

## Wrong Way Warning

Below, the image shows "the user's car going wrong way" of the race scene of the game.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/wrongway.png)

If the user goes against the given route, he will encounter this error scene.

## Camera Switch Example

Below, the image shows the camera look 3 of the game.

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/blob/main/inside.png)

Users have different camera look options to choose from. This is one of them.

# References

[1] Artificial Intelligence: https://en.wikipedia.org/wiki/Artificial_intelligence

[2] C#: https://en.wikipedia.org/wiki/Artificial_intelligence

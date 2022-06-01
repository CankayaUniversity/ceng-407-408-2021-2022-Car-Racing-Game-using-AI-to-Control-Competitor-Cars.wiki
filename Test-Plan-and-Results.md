# 1. Introduction

## 1.1 Version Control


| Version No | Description of Changes | Date |
| ------------- | ------------- | -------------|
| 1.0  | First Version  | 13 May, 2022 |



## 1.2 Overview

In this test plan, the car racing game WASD will be tested.

## 1.3 Scope

This document contains the test plan of the use cases. In this document, we have provided information on how our test criteria will be and how we will apply them.

## 1.4 Terminology


| Term | Definition |
| ------------- | -------------|
| TP  |Test Plan |
| SRS  |Software Requirements Specification |
| SDD  |Software Design Document |


# 2. The features to be tested

In this section, we will provide general information about the features to be tested.

## 2.1 Play Button (PL)

It allows users to start the game.

## 2.2 Settings Button (ST)

It switches to the screen that allows users to change some features according to themselves.

## 2.3 Quit Button (QT)

It allows to close the game.

## 2.4 Right-Left Switch Buttons (RLS)

It allows the user to change the car.

## 2.5 Continue Button (CNT)

It allows the user to switch to the map selection screen.

## 2.6 Map Selection Button (MPS)

It allows the user to choose the map they want to play.

## 2.7 Start Button (STA)

It allows the user to switch to the racing screen.

## 2.8 Move Buttons (MV)

It allows the user to move the car.

## 2.9 Pause Button (PS)

It allows the user to pause the game or return to the main menu screen.


# 3. Item Pass / Fail Criteria

## 3.1 Exit Criteria 

● 100% of the test cases are executed

● 90% of the test cases passed

● All High and Medium Priority test cases passed


# 4. References

[1] CENG408_GROUP20_SRS, MAY 12, 2022. Available: https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/wiki/Software-Requirements-Specification

[2] CENG408_GROUP20_SDD, MAY 15, 2022. Available: https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Car-Racing-Game-using-AI-to-Control-Competitor-Cars/wiki/Software-Design-Description

# 5. Test Design Specifications

## Play Button (PL.BTN)

It allows users to start the game.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| PL.BTN.01  | 2.1 | H | Click the button to play.|

## Settings Button (ST.BTN)

It switches to the screen that allows users to change some features according to themselves.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| ST.BTN.01  | 2.2 | L | Click the button to set the options.|


## Quit Button (QT.BTN)

It allows to close the game.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| QT.BTN.01  | 2.3 | L | Click the button to close the game.|


## Right-Left Switch Buttons (RLS.BTN)

It allows the user to change the car.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| RLS.BTN.01  | 2.4 | M | Click the button to switch cars.|


## Continue Button (CNT.BTN)

It allows the user to switch to the map selection screen.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| CNT.BTN.01  | 2.5 | H | Click the button to pass the scene of map selection.|


## Map Selection Button (MPS.BTN)

It allows the user to choose the map they want to play.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| MPS.BTN.01  | 2.6 | H | Click the button to select the map.|


## Start Button (STA.BTN)

It allows the user to switch to the racing screen.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| STA.BTN.01  | 2.7 | H | Click the button to start the game.|


## Move Buttons (MV.BTN)

It allows the user to move the car.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| MV.BTN.01  | 2.8 | H | Click the button(s) to manage the direction of the car.|


## Pause Button (PS.BTN)

It allows the user to pause the game or return to the main menu screen.

## Test Cases

| TC ID | Requirements | Priority | Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| PS.BTN  | 2.9 | L | Click the button to pause the game.|


## Detailed Test Cases

| Cases | All |
| ------------- | ------------- |
| Purpose | Start to play the game |
| Requirements | 2.1 - 2.9 |
| Priority | H |
| Estimated Time Needed | 1 Minute |
| Dependency | Open the game |
| Procedure | <li> Click the play button. </li> <li> Select a car. </li> <li> Select a map. </li> <li> Click the start button. </li> <li> Wait for the countdown. </li>|
| Cleanup | Quit the game |







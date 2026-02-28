# Minesweeper.py

## Description

I wrote this version of Minesweeper during my Intro to Programming course at UCF (March 2025).
The goal of this project was to get additional practice with the Python language and CS topics 
such as 2D arrays, loops, functions, and conditional logic. Although this code was written early 
in my programming journey, I see it as an indication both of my enthusiasm to learn beyond the content 
provided by the school and highlights my continued growth as a programmer.

## Features
- **Randomized bomb generation**
- **Reveals adjacent zero-valued tiles**
- **Win/loss condition validation**
- **Ability to start new game once win or lose condition is met**

## Areas of Improvement

**1) Inefficient O(n^3) Zero-Valued Tile Reveal**
The revealing of adjacent zero-valued tiles is done iteratively by checking the value at each row and each 
column (n * n checks) and repeats 10 times (n times) to ensure that all adjacent zeros are revealed. The runtime 
of this operation is always O(n^3). This approach is highly inefficient. To improve this, a recursive flood-fill 
method could cleanly reduce the runtime of this function to a worst-case runtime of O(n^2), but likely much less.

**2) Persistent O(n^2) Win/Loss Validation**
To check for win/loss conditions, this code checks all tiles in the board, an O(n^2) operation, to check if:

 - a tile value represents a revealed bomb
 - all tile values indicate either a revealed tile or a hidden bomb.
   
This n^2 operation is performed twice every iteration of the game loop. This could easily be implemented as a constant runtime operation by simply having a running counter for revealed tiles and checking if the number of revealed tiles matches the number of tiles minus the number of hidden bombs, and by having a flag that is enabled once a bomb is revealed.

**3) Lack of Object-Oriented Encapsulation**
A more object-oriented encapsulation of the board state objects would also make this code slightly easier to manage - especially if I ever intended on extending the capabilities of this project.

## Improved C-Based Minesweeper Implementation
[Minesweeper.c](https://github.com/JamesMcAdamsDevHub/Minesweeper)

## Take-Away

This code was written in March of 2025.
As I am writing this, it is February 2026. In less than a year's time, I have grown significantly as a programmer
and a developer. My hope is that as I continue to write code and identify areas of improvement in all of my works, I can continue with this trajectory in my professional growth. 


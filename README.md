# Tic Tac Toe (Raylib)

## Description

This is a simple Tic Tac Toe game made in **C** using the **raylib** library. The game is played by two players on the same computer. One player uses **X** and the other uses **O**. Players take turns clicking on the board until one player wins or the game ends in a tie.

The project was created for learning purposes, focusing on:

* 2D graphics with raylib
* Mouse input handling
* Arrays and game logic
* Win and tie detection

---

## Features

* 3x3 Tic Tac Toe board
* Mouse-based input
* Player turn system (X and O)
* Win detection (rows, columns, diagonals)
* Tie detection when the board is full
* Game over state that blocks further moves

---

## Controls

* **Left Mouse Button**: Place X or O on the board

---

## How to Play

1. Run the game.
2. Player X starts first.
3. Click on an empty cell to place your symbol.
4. Players alternate turns.
5. The game ends when a player wins or when the board is full (tie).

---

## Requirements

* C compiler (GCC / Clang)
* raylib installed

---

## Build & Run (Example)

```bash
gcc main.c -o tictactoe -lraylib -lopengl32 -lgdi32 -lwinmm
./tictactoe
```

*(Command may vary depending on your OS)*

---

## Future Improvements

* Score counter
* Sound effects
* Single-player mode (AI)

## License

This project is free to use for learning and personal projects.

# Raylib Snake Game C++ Demo

A small C++ demo project built with [raylib](https://www.raylib.com/).

This project opens a window, draws a moving circle, and handles simple wall collision by reversing the circle's direction when it reaches the edge of the screen.

## Purpose

I made this project to practice the basics of C++ game programming and working with an external graphics library.

It demonstrates:

- Setting up a C++ project with raylib
- Creating a game window
- Running a basic update/draw loop
- Drawing simple shapes
- Handling simple movement and collision logic
- Building a native Windows executable with a Makefile

## Requirements

- Windows
- raylib installed at `C:/raylib/raylib`
- w64devkit / MinGW tools included with the raylib Windows setup

## Build

From the project folder, run:

```powershell
C:/raylib/w64devkit/bin/mingw32-make.exe RAYLIB_PATH=C:/raylib/raylib PROJECT_NAME=main OBJS=*.cpp BUILD_MODE=DEBUG
```

Or use the included VS Code build task.

## Run

After building, run:

```powershell
./main.exe
```

## Project Files

- `main.cpp` - main source file for the demo
- `Makefile` - build configuration
- `.vscode/` - VS Code build and IntelliSense settings
- `.clangd` and `compile_commands.json` - clangd configuration for editor diagnostics

## Notes

This is an early showcase project focused on clean basics rather than a finished game. Future improvements could include keyboard input, scoring, game states, and a full snake-style gameplay loop.

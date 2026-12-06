# ECE Badland

A team of four built this Badland-inspired C game for a computer science course at ECE.

You guide a small dragon through side-scrolling levels. Dodge obstacles, collect power-ups, and reach the end of each course.

## Preview

![Level 1](docs/screenshots/level-1.png)

![Level 2](docs/screenshots/level-2.png)

![Level 3](docs/screenshots/level-3.png)

## Features

- 2D gameplay in C using Allegro 4
- Three side-scrolling levels, each with a different environment
- Pixel-based collision detection against the scenery
- Power-ups, penalties, and dynamic obstacles that affect cloning, speed, size, and immunity
- Checkpoints for resuming play
- Menus, player name entry, and victory and defeat screens

## Technologies

- Language: C
- Graphics library: Allegro 4.4
- Build tools: CMake and MinGW

## Project structure

```text
.
|-- main.c
|-- menu.c / menu.h
|-- scroll.c / scroll.h
|-- personnage.c / personnage.h
|-- bonus.c / bonus.h
|-- checkpoint.c / chekpoint .h
|-- jeuniv1.c / jeuniv1.h
|-- jeuniv2.c / jeuniv2.h
|-- jeuniv3.c / jeuniv3.h
|-- pic.c / pic.h
|-- CMakeLists.txt
|-- cmake-build-debug/
|   |-- BMP assets
|   |-- projetbadland.exe
|-- docs/screenshots/
```

## Run the game

We developed the game on Windows using MinGW and Allegro 4.4.

To run the bundled version, open `projetbadland.exe` from the `cmake-build-debug` directory so the game can find its `.bmp` files.

To rebuild the game, run:

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

The game loads images using relative paths. If you build it in another directory, copy the `.bmp` assets next to the executable or start the game from a directory containing those assets.

## Controls

- **Space** makes the dragon fly or starts an action, depending on the screen.
- **B** returns to the menu from certain screens.
- **Esc** quits the game.
- **Enter** confirms the player’s name.

## Course context

Four ECE students developed this game together as part of their computer science coursework.

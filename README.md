# Introduction to Computer Architecture: Meteor Shower

Project for the **Introduction to Computer Architecture (IAC)** course at Instituto Superior Técnico, 2021/2022.

*Chuva de Meteoros* ("Meteor Shower") is an arcade game written entirely in **PEPE-16 assembly** and run on a simulated computer built in the course's circuit simulator, with a pixel screen, a keypad, hex displays and a media center for sounds and videos.

![Gameplay](docs/gameplay.gif)

*Reconstruction of a game frame sequence, drawn from the sprite tables, colours and screen layout in `grupo02.asm` over the game's own starfield background. Energy is shown on the hex displays.*

## Course Objectives

- Understand the basic concepts and overall workings of a computer, the hardware that runs programs
- Describe the basic building blocks (processor, memory system and input/output system) and how they interact
- Understand the internal structure of a processor and how instructions are executed

## The Game

You pilot a ship at the bottom of the screen while meteors and enemy ships fall towards you. They start small in the distance and grow as they get closer.

- **Collect good meteors** to recharge energy (+10%)
- **Shoot enemy ships** with your missile (+5%)
- **Avoid enemy ships**: a collision ends the game
- **Watch your energy**: it drains over time, each shot costs 5%, and the game ends at 0%

Energy is shown on the hex displays, and sound effects play for shots, explosions, energy pickups and game over.

## Controls

| Key | Action |
|---|---|
| `0` | Move left |
| `2` | Move right |
| `1` | Fire missile |
| `C` | Start / restart |
| `D` | Pause / resume |
| `F` | End the game |

## How It Works

The game runs as **six cooperative processes**, each with its own stack, that hand control to each other with `YIELD`:

| Process | Role |
|---|---|
| Keypad | Scans the keypad and publishes the pressed key |
| Meteors | Spawns, grows and moves meteors and enemy ships, and checks collisions |
| Ship | Moves the player's ship |
| Missile | Moves the missile and limits its range |
| Displays | Drains energy over time and updates the hex displays |
| Finish | Handles restarting (`C`) and ending (`F`) the game |

**Hardware interrupts** set the pace: three timer interrupts drive the meteors, the missile and the energy drain. Each interrupt routine only writes to a `LOCK` variable that wakes the matching process, which keeps the routines short and the game logic inside the processes.

Meteor and ship sprites are stored as **tables in memory**, one for each size, so a falling object can be redrawn at its next size as it approaches.

**What it practises:** memory-mapped I/O (screen, keypad, displays, media), interrupts and their service routines, concurrent processes with locks, stack management, and drawing pixel by pixel.

## Running

1. Open `projeto02.cir` in the course's circuit simulator.
2. Load `grupo02.asm` into the PEPE processor and assemble it.
3. Keep the `MediaCenter_files/` folder next to the circuit so the sounds and videos load.
4. Start the simulation and press `C`.

## Repository Structure

```
grupo02.asm          # The game, in PEPE-16 assembly
projeto02.cir        # Simulator circuit: processor, memory, screen, keypad, displays
MediaCenter_files/   # Background videos, music and sound effects
grupo02.pdf          # User manual and design notes (Portuguese)
docs/gameplay.gif    # Gameplay animation for this README
```

## Authors

Group 02
- João Fidalgo
- José Lopes
- Rodrigo Friães

# File Structure
## Repository
The repository follows this folder structure:

* `client`: Contains the game client codebase.
* `backend`: Contains the server-side codebase for multiplayer functionality.
* `types`: Contains shared game data and types that are used by both the client and backend.

## Client
 The client is represented by the game itself, developed using the Godot game engine. It adheres to the following file structure:

* `addons`: This directory contains any additional plugins or modules for Godot, such as the Nakama plugin.
* `assets`: This folder houses all raw image files and other resources required by the game.
* `levels`: The main levels of the game are stored in this directory, including (but not limited to) the Menu, Game, and Map Editor levels.
* `logic`: This is where the core logic of the game resides, with most of the game components and their respective scripts being located within this folder.

# Code Structure

# Map Structure
The game provides its own human-readable map file, which aims to contain all the necessary information for saving the map on disk or synchronizing the full state of a game over multiplayer. The map file plays a crucial role in the game system, and the following image presents an overview of all its connections within the system.

![Untitled-2024-03-09-1551](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/121c2738-a8a0-45bd-b298-645a13973e1a)


The structure of the map is laid out with the following TypeScript types representing its components. The actual map file is saved in JSON format
``` typescript
interface ITerrain {
  id: string;  // tile id e.g. RIVER
  id_tile: string;  // exact tile id e.g. SWRIVER
  health: number;
  capture_value: number;
  owner: number;  // Player.ID
  ammo: number;
}

interface IUnit {
  id: string;
  health: number;
  fuel: number;
  ammo: number;
  carrying: IUnit[];
  owner: number;  // Player.ID
  is_hidden: bool  // e.g. submerged submarines
}

interface MapFile {
  name: string;
  author: string;
  playerNum: number;
  shape: [number, number];
  terrain: ITerrain[][];
  units: IUnit[][];
  players: IPlayer[];
}

interface IPlayer {
  ID: number;
  CO: ECO;
  country: ECountry;
  power: number;
  money: number;
}
```

# Game Finite State Machine
![image](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/d6ea85ef-6440-4fcd-b32d-38e8bbd14456)

# Animation
![Animations](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/b3c2f9ef-0994-4ab1-a5d7-17e8893a9872)

# Multiplayer
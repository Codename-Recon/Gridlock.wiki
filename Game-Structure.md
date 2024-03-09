# File Structure
## Repository
The repository follows this folder structure:

* `client`: Contains the game client codebase.
* `backend`: Contains the server-side codebase for multiplayer functionality.
* `types`: Contains shared game data and types that are used by both the client and backend.

## Client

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

# Multiplayer
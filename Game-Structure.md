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
  tile_id: string;  // exact tile id e.g. SWRIVER
  unit: IUnit;
  health: number;
  capture_health: number;
  ammo: number;
  owner: number;  // Player.ID
  ground_tile_id: string; // e.g. PLAIN
  reverse_animation: bool; // for rivers flow direction
}

interface IUnit {
  id: string;
  health: number;
  fuel: number;
  ammo: number;
  cargo: IUnit[];
  owner: number;  // Player.ID
  capturing: bool;
  hidden: bool;  // e.g. submerged submarines
}

interface MapFile {
  version: string;  // Map file version number
  name: string;
  last_edited: number; // Unix timestamp
  author: string;
  source: string;
  terrain: ITerrain[][];
  players: IPlayer[];
  round: number;
}

interface IPlayer {
  id: number;
  money: number;
  team: number;
}
```

Godot also implements for every class a `@path` and `@subpath` string. These values are optional.

The map file is stored as a `*.crm` file and is located in the user folder:
* *Windows*: `%APPDATA%\Codename Recon`
* *macOS*: `~/Library/Application Support/Codename Recon`
* *Linux*: `~/.local/share/Codename Recon`

The *.crm file is a ZIP-compressed file that contains the map.json file, which holds the map JSON information formatted as shown above.
  
![image](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/b13cc4b4-49e5-4f6e-96df-7b1dc88a86f8)
  
  
The following image illustrates the relationship between file, map, and tile map. When creating or editing a map, the tile map is used for auto tiling, with its graphics hidden from the user. By placing a tile in the tile map, the correct tile is automatically set using auto tiling, and the corresponding terrain is created in the map node. The map node is presented to the user and is also used to set properties, such as whether the terrain is player-owned. The file structure is then used to store the map on the file system or for network communication.

![map_handling](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/1be156b3-4e61-4201-a7e8-d2ab3baa96d5)

## Values
 * The players' `id` determine their associated color. An ID of **0** designates a neutral player, whose unit remains immobile and unaffected by others.
* Players possess a `team` attribute, where an ID value of **0** signifies no team affiliation (neutrality), whereas any non-zero values correspond to specific teams that the players belong to.

# Game Finite State Machine
## States
The game uses a finite state machine (FSM) to manage its core game logic. It utilizes the following states:

* `EARNING`: When a round begins, the game evaluates and distributes the money earned by the current player.
* `REPAIRING`: All repairable units (e.g., units on owned buildings) are repaired, and the corresponding funds are used.
* `SELECTING`: This is a primary state for the game, where the player can select units or buildings (e.g., purchasing new units). Most other states lead back to this state to return control to the player.
* `COMMANDING`: When a unit is selected, the game switches to the commanding state. Here, the player can choose the tile where the unit should perform an action. It is also possible to launch a direct attack from the commanding state when clicking directly on an enemy unit.
* `ACTION`: By selecting a reachable tile from commanding, the game switches to the action state. In this state, the game presents the player with all possible actions to be selected (e.g., attacking nearby units, refilling units, joining units, capturing). Some actions are more complex, so the game provides their own states.
* `ATTACKING`: If the player selects the attacking action, the game switches to the attacking state, where the player can further select which unit needs to be attacked (in the action state, the player sets from where the unit should attack).
* `REFILLING`: This state allows the player to select which unit should be refilled with ammo and fuel. This state may be changed in the future since it currently follows incorrect game logic (all neighboring units should be refilled).
* `DEPLOYING`: In this state, the player can select where the unit should be deployed. The action state determines where the carrying unit should go to deploy, while the deploying state determines which possible neighbor tile the carried unit should be deployed on.
* `BUYING`: If the player selects a shop building (e.g., base), the game switches to the buying state, where the player can select which unit to buy.
* `END_ROUND`: When the player selects the end-round button, the game switches to the end-round state. In this state, the game switches players and prepares for a new round. After preparing for the new round, it switches to the state `EARNING` to start the new round.

![image](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/2ce9b724-7709-4d8d-90dc-20ace0f62dbe)

## Events
For the FSM, the game utilizes the following events:

* `CLICKED_RIGHT`
* `CLICKED_LEFT`
* `CLICKED_ACTION`
* `CLICKED_SHOP`
* `CLICKED_END_ROUND`

# Animation
![Animations](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/b3c2f9ef-0994-4ab1-a5d7-17e8893a9872)

# Multiplayer
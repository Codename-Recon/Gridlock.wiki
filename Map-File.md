Gridlock will feature maps, scenarios, and full campaigns, organized using a nested structure:

![Untitled-2024-06-08-1654(1)](https://github.com/user-attachments/assets/5c4b2781-1600-4fd7-bfc2-497534df5e2e)

**Maps:**

* The fundamental building block, designed for quick skirmish sessions.
* Stored as a **map.json** file, compressed into a `*.glm` file.

**Scenarios:**

* Enhance maps by adding an additional **scenario.json** file for elements and objectives.
* Combine the **map.json** and **scenario.json** file into a single `*.gls` file.

**Campaigns:**

* Collections of interconnected scenarios, forming a complete narrative.
* Feature a folder structure for each scenario, containing **map.json** and **scenario.json** files.
* A central **campaign.json** file holds all campaign-specific information.
* Content is compressed into a `*.glc` file.

This clear structure allows for modular content creation and flexible gameplay experiences within Gridlock.

# Maps
The game provides its own human-readable map file, which aims to contain all the necessary information for saving the map on disk or synchronizing the full state of a game over multiplayer. The map file plays a crucial role in the game system, and the following image presents an overview of all its connections within the system.

![Untitled-2024-03-09-1551](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/121c2738-a8a0-45bd-b298-645a13973e1a)


The structure of the map is laid out with the following TypeScript types representing its components. The actual map file is saved in JSON format
``` typescript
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

interface IPlayer {
  id: number;  // Neutral, Player 1, Player 2, ...
  money: number;
  team: number;  // None, Team 1, Team 2, ... 
  co: number;  // tbd
  type: number;  // Local, Network, AI
  ai_difficulty: number;  // Easy, Medium, Hard, ...
}
```

Godot also implements for every class a `@path` and `@subpath` string. These values are optional.

The map file is stored as a `*.glm` file and is located in the user folder:
* *Windows*: `%APPDATA%\Gridlock`
* *macOS*: `~/Library/Application Support/Gridlock`
* *Linux*: `~/.local/share/Gridlock`

The *.glm file is a ZIP-compressed file that contains the map.json file, which holds the map JSON information formatted as shown above.
  
![image](https://github.com/user-attachments/assets/1f1a66f9-3993-476c-a5dc-5ad3ed6294dc)
  
  
The following image illustrates the relationship between file, map, and tile map. When creating or editing a map, the tile map is used for auto tiling, with its graphics hidden from the user. By placing a tile in the tile map, the correct tile is automatically set using auto tiling, and the corresponding terrain is created in the map node. The map node is presented to the user and is also used to set properties, such as whether the terrain is player-owned. The file structure is then used to store the map on the file system or for network communication.

![map_handling](https://github.com/Codename-Recon/Codename-Recon/assets/1898454/1be156b3-4e61-4201-a7e8-d2ab3baa96d5)

## Values
 * The players' `id` determine their associated color. An ID of **0** designates a neutral player, whose unit remains immobile and unaffected by others.
* Players possess a `team` attribute, where an ID value of **0** signifies no team affiliation (neutrality), whereas any non-zero values correspond to specific teams that the players belong to.

# Scenarios
``` typescript
interface ScenarioFile {
  version: string;  // Scenario file version number
  id: string; // Identification e.g. for saved progress
  order: number // Mission order e.g. for bootcamp
  stats: IStats;  // Stats of the saved game
  conditions: IConditions;
  events: IEvent[];  // tbd - Events e.g. to trigger dialogs
}

interface IStats {
  killed_value: number;
  lost_value: number;
}

interface IConditions {
  max_round: number;  // Player loses after that number of rounds
  a_round: number;  // The round value where the rank moves from S to A
  c_round: number;  // The round value where the rank moves from B to C
}

interface IEvent {
  // tbd
}
```

# Campaigns
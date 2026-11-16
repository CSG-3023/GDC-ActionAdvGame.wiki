
# 📝 [Game Title] - Game Brief

> [!NOTE]
> This Game Brief is an extension of the **[Concept Document](Concept-Document)**. Review the Concept Document and **[Player Persona(s)](Player-Persona)** before defining the game's requirements.
>
> The Game Brief translates the game's concept and intended player experience into a more concrete description of what will be developed. It establishes the scope, required features, gameplay expectations, controls, and overall game flow.

## Game Level Requirements

The prototype consists of **one interconnected playable level** designed around a short action-adventure experience that provides approximately **1–3 minutes of gameplay**.

The level will:

- Introduce responsive player movement and camera controls appropriate for the game's perspective.
- Establish a clear gameplay objective that encourages exploration, interaction, or engagement with the environment.
- Feature **2–3 distinct gameplay areas, encounters, or challenges** that introduce, develop, and conclude the primary gameplay objective.
- Include at **least two NPCs, enemies, or interactive objects** with distinct scripted behaviors. For example, an enemy that patrols and pursues the player, an NPC that provides information, or an interactive object that responds to player actions.
- Incorporate at **least two distinct environmental interactions or gameplay mechanics** that contribute to level progression, such as collecting quest items, activating switches, unlocking doors, operating mechanisms, or solving environmental puzzles.
- Provide a clear progression through the level, requiring the player to engage with its gameplay mechanics to complete the primary objective.
- Display HUD feedback for relevant gameplay information, such as player health, collected items, or objective progress.
- Establish a clear completion condition that transitions the player to an appropriate end state.

## Game Objects

The level will contain interactive objects and systems that support the core action-adventure gameplay loop.

| Object Type | Purpose |
|---|---|
| Player | Provides player movement, camera controls, interaction capabilities, and any additional abilities required by the gameplay. |
| NPCs / Enemies | Provide characters with scripted behaviors, such as patrolling, pursuing the player, attacking, or responding to interactions. |
| Interactive Objects | Allow the player to interact with environmental elements, such as switches, doors, collectibles, or puzzle objects. |
| Spawned Objects | Support gameplay events through dynamically instantiated objects, such as enemies, projectiles, or pickups. |
| Game Manager | Coordinates gameplay progression, manages game states, and communicates important state changes to other systems. |
| UI / HUD Manager | Displays relevant player information, objective progress, gameplay feedback, and interface menus. |

Specific objects, behaviors, and visual presentation may be adapted to support the game's premise, theme, and intended player experience, provided all required mechanics and technical systems are implemented.


## Game Controls

The game will utilize the provided **Player Controller** framework using the **Unity New Input System**.

| Action | Input |
|---|---|
| Move | **WASD** / **Arrow Keys** / **Left Stick** |
| Fire Projectile | **Spacebar** / **Left Mouse Click** / **South Gamepad Button** |
| Pause / Menu | **Escape** / **P** |

Controls must feel immediate and responsive, with player movement constrained within the screen boundaries.

### Scene Flow

The project consists of three distinct scenes:

| Scene | Purpose |
|---|---|
| **Main Menu** | Provides game start options, control instructions, and displays the current overall High Score. The Main Menu is provided as a package and must be included in the project. |
| **Level 01** | Contains the 2-minute timed playable Action-Adventure gameplay. |
| **End Scene** | Displays the final round score, saved High Score, whether a new High Score was set, the game outcome (Victory / Defeat), and options to restart or return to the Main Menu. |

> [!Note]
> The **Main Menu** will be provided as a package. Its design and functionality are outside the scope of this Game Design Challenge.


### Gameplay Flow

Describe the sequence of events and player interactions that make up the primary gameplay experience, from starting the game through completing or ending a play session.

1. **Explore:** The player navigates the environment, discovers new areas, searches for points of interest, and uncovers items, clues, or hidden paths.
2. **Engage:** The player encounters enemies, hazards, or other challenges that require action, combat, evasion, or strategic decisions.
3. **Interact:** The player communicates with NPCs and interacts with objects in the environment to gather information, collect items, activate mechanisms, or change the world.
4. **Solve:** The player uses collected items, discovered clues, environmental elements, or acquired abilities to overcome puzzles and obstacles.
5. **Progress:** The player uses their discoveries, interactions, and abilities to unlock new areas, overcome challenges, and advance toward the primary objective.
6. **Complete:** The player achieves the primary objective, triggering the Game Manager to transition gameplay into the appropriate completion state and display the end screen.

---

> [!TIP]
> **Game Brief Guidelines**
>
> The Game Brief establishes what the development team is expected to build. Requirements should be specific enough that someone can understand the expected functionality and determine whether it has been implemented successfully.
>
> Keep this document focused on the scope and expected behavior of the game. Detailed explanations of individual mechanics, systems, object behaviors, and technical implementations should be documented in their respective wiki sections.

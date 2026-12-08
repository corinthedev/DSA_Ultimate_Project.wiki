# Ultra Project Documentation

This repository implements a deterministic 2D grid-based procedural level generator and an autonomous pathfinding agent.

## Architecture Overview

| Module | File(s) | Responsibility |
| :--- | :--- | :--- |
| **[[World Entities\|World-Entities]]** | `character.py`, `artifact.py`, `enemy.py` | Base entity hierarchy, ID/position validation, and domain models |
| **[[Terrain Generator\|Terrain-Generator]]** | `terrain_generator.py` | Deterministic grid generation and topology validation |
| **[[Level Generator\|Level-Generator]]** | `level_generator.py` | Endpoint selection, alternate-path verification, and entity placement |
| **[[Agent Controller\|Agent-Controller]]** | `controller.py` | Patrol prediction, artifact valuation, and time-expanded Dijkstra pathfinding |

## Data Flow

1. **Terrain Generation:** `TerrainGenerator` produces a validated `Terrain` grid from a `TerrainGenerationSpec` and integer `seed`.
2. **Level Assembly:** `LevelGenerator` validates branch/dead-end constraints, selects opposite start/exit endpoints, and places artifacts and enemies into a `LevelDefinition`.
3. **Agent Execution:** `AgentController` inspects each turn's `WorldSnapshot` and returns the optimal `WorldAction`.
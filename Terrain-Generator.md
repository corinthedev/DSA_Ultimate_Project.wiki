# Terrain Generator

File: `terrain_generator.py`

Generates deterministic 2D ASCII grids (`"."` for open tiles, `"#"` for walls) that satisfy a `TerrainGenerationSpec` for a given integer `seed`.

## Public API

### `TerrainGenerator.generate_terrain(specification: TerrainGenerationSpec, seed: int) -> Terrain`
Builds and validates a `Terrain` object using `random.Random(seed)`. Raises `TerrainGenerationFailure` if generation or validation fails.

### `TerrainGenerationFailure(GenerationFailure)`
Custom exception carrying:
* `terrain_component: str` — Identifier for the failed stage or rule (e.g., `DisconnectedTerrain`, `InvalidBentPath`).
* `reason: str` — Human-readable error message.
* `attempts: int` — Number of attempts made before failure (appended to the formatted message when greater than `0`).

---

## Supported Topologies

| Topology (`TerrainTopology`) | Generation Strategy | Validation Invariants |
| :--- | :--- | :--- |
| `STRAIGHT_PATH` | Places a single horizontal or vertical line of open tiles (minimum 2). | All open tiles must lie on a single row or a single column. |
| `BENT_PATH` | Builds an L-shaped path on odd seeds when feasible; otherwise runs randomized DFS backtracking (500-step budget) without self-touching tiles. | No loops (`edges == open_tiles - 1`), max tile degree `<= 2`, and at least `1` bend (targets `2` bends on `>= 3x3` grids with `>= 5` open tiles). |
| `BRANCHING_TREE` | Carves a horizontal trunk across `(rows - 1) // 2`, a vertical spine, and an optional bottom-row tail. | Tree structure (`edges == open_tiles - 1`) with at least one branch node (max tile degree `>= 3`). |
| `GENERAL` | Builds either a maximal rectangular ring, an interior-carved connected region, or an L-base, then expands open tiles to match the target count. | Valid dimensions, open tile count within `[min_open_tiles, max_open_tiles]`, and full connectivity. |

## Post-Generation Validation

Every generated grid passes through `__build_game_terrain` before returning:
1. **Grid dimensions** match `(rows, columns)`.
2. **Open tile count** falls within `[min_open_tiles, max_open_tiles]`.
3. **Connectivity check** (iterative DFS) confirms all open tiles belong to a single connected component.
4. **Topology-specific invariants** are verified against neighbor degrees and edge counts.
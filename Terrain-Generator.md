# Terrain Generator

File: `terrain_generator.py`

Generates deterministic 2D ASCII grids (`"."` for open tiles, `"#"` for walls) that satisfy a `TerrainGenerationSpec` for a given integer `seed`.

---

## `TerrainGenerationFailure(GenerationFailure)`

Custom exception raised when terrain generation or validation fails.

| Member | Signature / Type | Description |
| :--- | :--- | :--- |
| `__init__` | `(self, terrain_component: str, reason: str, attempts: int = 0) -> None` | Validates `terrain_component` and `reason` are `str` (raises `TypeError` otherwise); formats `reason` with `(after {attempts} attempts)` when `attempts > 0`. |
| `terrain_component` | `@property` | Returns the component or failure code identifier (e.g., `DisconnectedTerrain`, `InvalidBentPath`). |
| `reason` | `@property` | Returns the raw failure description. |
| `attempts` | `@property` | Returns the number of attempts made before failure. |

---

## `TerrainGenerator`

Deterministic grid generator and validator.

| Member | Signature / Type | Visibility | Description |
| :--- | :--- | :--- | :--- |
| `__init__` | `(self) -> None` | Public | Initializes `__terrain_cardinal_directions` (`N`, `E`, `S`, `W` row/column offsets). |
| `generate_terrain` | `(self, specification: TerrainGenerationSpec, seed: int) -> Terrain` | Public | Entry point. Delegates to `__build_game_terrain` and re-raises `TerrainGenerationFailure` preserving component and reason. |
| `_generate_terrain_topology_type` | `(self, rng: random.Random, terrain_topology: TerrainTopology, rows: int, columns: int, min_open_tiles: int, max_open_tiles: int, max_attempts: int, seed: int) -> tuple[str, ...]` | Protected | Dispatches generation by `TerrainTopology` (`STRAIGHT_PATH`, `BENT_PATH`, `BRANCHING_TREE`, `GENERAL`) and returns the raw tuple of grid rows. |
| `__build_game_terrain` | `(self, specification: TerrainGenerationSpec, seed: int) -> Terrain` | Private | Instantiates `random.Random(seed)`, calls `_generate_terrain_topology_type`, validates grid dimensions, open tile count, full connectivity (iterative DFS), and topology-specific invariants before returning `Terrain`. |

---

## Supported Topologies

| Topology (`TerrainTopology`) | Generation Strategy | Validation Invariants |
| :--- | :--- | :--- |
| `STRAIGHT_PATH` | Places a single horizontal or vertical line of open tiles (minimum 2). | All open tiles lie on a single row or a single column. |
| `BENT_PATH` | Builds an L-shaped path on odd seeds when feasible; otherwise runs randomized DFS backtracking (500-step budget) without self-touching tiles. | No loops (`edges == open_tiles - 1`), max tile degree `<= 2`, and at least `1` bend (targets `2` bends on `>= 3x3` grids with `>= 5` open tiles). |
| `BRANCHING_TREE` | Carves a horizontal trunk across `(rows - 1) // 2`, a vertical spine, and an optional bottom-row tail. | Tree structure (`edges == open_tiles - 1`) with at least one branch node (max tile degree `>= 3`). |
| `GENERAL` | Builds a maximal rectangular ring, an interior-carved connected region, or an L-base, then expands open tiles to match the target count. | Valid dimensions, open tile count within `[min_open_tiles, max_open_tiles]`, and full connectivity. |
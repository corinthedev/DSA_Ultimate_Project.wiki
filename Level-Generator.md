# Level Generator

File: `level_generator.py`

Orchestrates terrain generation, structural filtering, endpoint selection, and entity placement to produce a complete `LevelDefinition`.

---

## `LevelGenerationFailure(GenerationFailure)`

Custom exception raised when no valid level can be built within `max_attempts`.

| Member | Signature / Type | Description |
| :--- | :--- | :--- |
| `__init__` | `(self, level_component: str, reason: str, attempts: int = 0) -> None` | Validates `level_component` and `reason` are `str`; appends `(after {attempts} attempts)` when `attempts > 0`. |
| `level_component` | `@property` | Returns the failing component name. |
| `reason` | `@property` | Returns the raw failure reason. |
| `attempts` | `@property` | Returns the number of attempts executed. |

---

## `LevelGenerator`

| Member | Signature / Type | Visibility | Description |
| :--- | :--- | :--- | :--- |
| `__init__` | `(self, terrain_generator: TerrainGeneratorContract) -> None` | Public | Stores the injected `terrain_generator` and initializes `__level_cardinal_directions` (`N`, `E`, `S`, `W`). |
| `generate_level` | `(self, specification: LevelSpecification, seed: int) -> LevelDefinition` | Public | Validates `seed` is a non-negative `int` (else raises `ValueError`). Retries up to `max_attempts` with `attempt_seed = attempt + seed`, checking branch/dead-end counts, endpoint constraints, and entity placement. Raises `LevelGenerationFailure` if exhausted. |
| `_map_traversable_terrain_neighbors` | `(self, terrain: Terrain) -> dict[Position, tuple[Position, ...]]` | Protected | Scans all traversable tiles in `terrain` and builds an adjacency map of cardinal neighbors. |
| `_compute_shortest_path` | `(self, tile_neighbor_map: dict[Position, tuple[Position, ...]], source: Position) -> tuple[dict[Position, int], dict[Position, Position \| None]]` | Protected | Runs BFS from `source` to compute shortest-path distances and parent pointers to all reachable tiles. |
| `_trace_path` | `(self, tile_parents: dict[Position, Position \| None], target_tile: Position) -> list[Position]` | Protected | Reconstructs the ordered path from `source` to `target_tile` by walking `tile_parents` backward and reversing. |
| `_has_second_route` | `(self, tile_neighbor_map: dict[Position, tuple[Position, ...]], shortest_path: list[Position]) -> bool` | Protected | Iteratively removes each edge along `shortest_path` and runs BFS to check whether `target_tile` remains reachable from `start`. |
| `_choose_opposite_endpoints` | `(self, tile_neighbor_map: dict[Position, tuple[Position, ...]], open_terrain_tiles: list[Position], level_spec: LevelSpecification, seed: int, rng: random.Random) -> tuple[Position, Position] \| None` | Protected | Evaluates all valid `(start, end)` pairs within `[min_route_moves, min(max_route_moves, max_turns)]`, maximizes `(route_moves, manhattan_distance)`, verifies `_has_second_route` if required, and randomly picks orientation. |
| `_place_artifacts_and_enemies` | `(self, open_terrain_tiles: list[Position], start: Position, end: Position, lv_spec: LevelSpecification, rng: random.Random) -> tuple[tuple[ArtifactDefinition, ...], tuple[EnemyDefinition, ...]] \| None` | Protected | Filters candidate tiles based on `allow_entities_on_endpoints`, samples with (`rng.choices`) or without (`rng.sample`) overlap, and builds `ArtifactDefinition` and `EnemyDefinition` tuples with sequential IDs and randomized values/penalties. |
# Level Generator

File: `level_generator.py`

Orchestrates terrain generation, structural filtering, endpoint selection, and entity placement to produce a complete `LevelDefinition`.

## Public API

### `LevelGenerator(terrain_generator: TerrainGeneratorContract)`
Injects a terrain generator conforming to `TerrainGeneratorContract`.

### `generate_level(specification: LevelSpecification, seed: int) -> LevelDefinition`
* Validates that `seed` is a non-negative `int` (raises `ValueError` otherwise).
* Iterates up to `specification.max_attempts`, passing `attempt_seed = attempt + seed` to the terrain generator.
* Raises `LevelGenerationFailure` with the last failure reason if all attempts are exhausted.

---

## Generation Pipeline

1. **Terrain & Graph Mapping (`_map_traversable_terrain_neighbors`)**
   Builds an adjacency map of all traversable tiles using 4-way cardinal neighbors (`N`, `E`, `S`, `W`). Rejects terrains with fewer than 2 open tiles.
2. **Structural Checks**
   * Counts branch tiles (`degree >= 3`) against `specification.min_branch_tiles`.
   * Counts dead-end tiles (`degree == 1`) against `specification.max_dead_end_tiles`.
3. **Endpoint Selection (`_choose_opposite_endpoints`)**
   * Runs BFS (`_compute_shortest_path`) from every open tile.
   * Filters `(start, end)` pairs whose shortest-path distance falls within `[min_route_moves, min(max_route_moves, max_turns)]`.
   * Maximizes `(route_moves, manhattan_distance)`.
   * When `require_alternate_path` is enabled, `_has_second_route` tests removing each edge along the shortest path and confirms `end` remains reachable from `start`.
   * Randomly decides orientation between `(start, end)` and `(end, start)` using the seeded RNG.
4. **Entity Placement (`_place_artifacts_and_enemies`)**
   * Excludes `start` and `end` unless `allow_entities_on_endpoints` is `True`.
   * Samples tiles with replacement (`rng.choices`) if `allow_entity_overlap` is `True`, or without replacement (`rng.sample`) otherwise.
   * Assigns sequential IDs (`artifact-1`, ..., `enemy-1`, ...) and random values/penalties within the specification's min/max bounds.
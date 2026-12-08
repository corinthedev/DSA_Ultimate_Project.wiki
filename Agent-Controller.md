# Agent Controller

File: `controller.py`

Implements `AgentController`, a deterministic decision-making agent that navigates the grid, avoids patrolling enemies, evaluates profitable artifacts, and reaches the exit within the turn limit.

---

## `AgentController`

| Member | Signature / Type | Visibility | Description |
| :--- | :--- | :--- | :--- |
| `__init__` | `(self) -> None` | Public | Initializes `__movement_deltas` mapping `MOVE_NORTH`, `MOVE_SOUTH`, `MOVE_WEST`, `MOVE_EAST`, and `WAIT` to `(delta_row, delta_column)` offsets. |
| `choose_action` | `(self, state: WorldSnapshot, agent_id: str) -> WorldAction` | Public | Entry point called each turn. Delegates directly to `_agent_movement(state)`. |
| `_enemy_patrol` | `(self, state: WorldSnapshot, enemy_turn_offset: int = 1) -> dict[str, Position]` | Protected | Predicts each undefeated patrolling enemy's position `enemy_turn_offset` turns ahead using observed phases (or `(initial_phase + state.turn) % period`) wrapped modulo `period`. |
| `_enemy_movement` | `(self, state: WorldSnapshot, enemy_turn_offset: int = 1) -> dict[Position, int]` | Protected | Builds a tile-to-penalty map for all undefeated enemies at `enemy_turn_offset`, summing `encounter_penalty` for any overlapping enemies using patrol predictions, observations, or default positions. |
| `_agent_movement` | `(self, state: WorldSnapshot) -> WorldAction` | Protected | Runs the full decision pipeline: (1) immediate safe artifact collection, (2) highest net-gain artifact selection within `remaining_turns`, (3) immediate exit if standing on exit, (4) time-expanded Dijkstra search (`heapq`) with patrol avoidance and 2-turn static enemy `ENGAGE` modeling, and (5) fallback ordering (`EXIT` -> `WAIT` -> first traversable move -> `allowed_actions[0]`). |
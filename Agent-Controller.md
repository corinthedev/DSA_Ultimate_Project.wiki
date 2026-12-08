# Agent Controller

File: `controller.py`

Implements `AgentController`, a deterministic decision-making agent that navigates the grid, avoids patrolling enemies, evaluates profitable artifacts, and reaches the exit within the turn limit.

## Public API

### `AgentController.choose_action(state: WorldSnapshot, agent_id: str) -> WorldAction`
Evaluates the current `WorldSnapshot` and returns the next `WorldAction`.

---

## Decision Pipeline (`_agent_movement`)

1. **Immediate Collection**
   If `COLLECT` is allowed, the agent stands on an uncollected artifact, and no patrolling enemy will occupy that tile on the next turn, the agent immediately returns `WorldAction(COLLECT, target_id=...)`.
2. **Objective Selection**
   Defaults to `state.exit_position`. If `COLLECT` is allowed, evaluates each uncollected artifact:
   * Estimates total turns as `dist(agent, artifact) + dist(artifact, exit) + 2` and skips any artifact exceeding `remaining_turns`.
   * Computes `net_gain = artifact.value - (extra_steps * step_cost) - static_enemy_cost`.
   * Targets the artifact with the highest positive `net_gain`.
3. **Immediate Exit**
   If the agent is on `exit_position`, its current objective is the exit, and `EXIT` is allowed, returns `WorldAction(EXIT)`.
4. **Time-Expanded Dijkstra Pathfinding**
   Uses a min-heap (`heapq`) over states `(Position, steps)` up to `min(remaining_turns, rows * columns * 2)`:
   * **Patrol Prediction (`_enemy_patrol`):** Projects each active patrol's tile at offset `t` using `(phase + t) % period`. The agent never steps onto a tile occupied by a patrol at `steps` or `steps + 1`.
   * **Enemy Penalties (`_enemy_movement`):** Adds active enemies' `encounter_penalty` to tile movement costs.
   * **Static Enemy Engagement:** If a tile holds a non-patrolling enemy and `ENGAGE` is allowed, models a 2-turn transition (`ENGAGE` + move) with cost `2 * step_cost + encounter_penalty`, verifying patrol safety across both turns. If the first step of the chosen optimal path is a static enemy, immediately returns `WorldAction(ENGAGE, target_id=...)`.
5. **Fallback Actions**
   If no path reaches the objective, falls back in order to: `EXIT` (if on exit) -> `WAIT` -> any traversable move -> `state.allowed_actions[0]`.
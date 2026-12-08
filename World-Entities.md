# World Entities

Defines the object-oriented entity hierarchy used to represent characters, artifacts, and enemies on the grid.

## Class Hierarchy

* `WorldEntity` *(ABC)* — `character.py`
  * `Character` — `character.py`
  * `PositionedEntity` — `character.py`
    * `Artifact` — `artifact.py`
    * `Enemy` — `enemy.py`

---

## `WorldEntity` (`character.py`)

Abstract base class for all entities in the world.

* **Properties:**
  * `entity_id -> str`: Validated, nonempty, trimmed identifier.
* **Static Validation Methods:**
  * `validate_id(value: str, field_name: str) -> str`: Raises `TypeError` if not a `str`, or `ValueError` if empty or untrimmed.
  * `validate_position(value: Position) -> Position`: Raises `TypeError` if not a `Position`; returns a copy.
* **Abstract Methods:**
  * `kind() -> str`: Returns the entity type name.
  * `to_definition()`: Converts the entity into its corresponding API definition object.
* **Equality:** Two entities are equal if they share the same exact class type and equal `to_definition()` outputs.

## `PositionedEntity` (`character.py`)

Extends `WorldEntity` for entities placed at a specific grid coordinate.

* **Properties:**
  * `position -> Position`
* **Methods:**
  * `distance_to(other: Position) -> int`: Computes Manhattan distance to `other`.
  * `is_adjacent_to(other: Position) -> bool`: Returns `True` if Manhattan distance is `1`.

## `Character` (`character.py`)

Represents the controllable agent (`kind() -> "Character"`).

* **Constructor:** `Character(agent_id: str)`
* **Properties:** `agent_id -> str`
* **Conversion:** `to_definition() -> CharacterDefinition`

## `Artifact` (`artifact.py`)

Represents a collectible score item (`kind() -> "Artifact"`).

* **Constructor:** `Artifact(artifact_id: str, position: Position, value: int)`
* **Properties:** `artifact_id -> str`, `value -> int`
* **Methods:**
  * `is_worth_collecting(extra_cost: int, deduction_rate: int) -> bool`: Returns `True` when `value > extra_cost * deduction_rate`.
  * `to_definition() -> ArtifactDefinition`

## `Enemy` (`enemy.py`)

Represents a hazard on the grid (`kind() -> "Enemy"`).

* **Constructor:** `Enemy(enemy_id: str, position: Position, encounter_penalty: int)`
* **Properties:** `enemy_id -> str`, `encounter_penalty -> int`
* **Methods:**
  * `total_engagement_cost() -> int`: Returns `1 + encounter_penalty`.
  * `to_definition() -> EnemyDefinition`
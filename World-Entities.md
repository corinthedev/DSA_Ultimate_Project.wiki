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

| Member | Signature / Type | Description |
| :--- | :--- | :--- |
| `__init__` | `(self, entity_id: str) -> None` | Validates and stores `entity_id` in `__entity_id`. |
| `entity_id` | `@property -> str` | Returns the validated entity identifier. |
| `validate_id` | `@staticmethod (value: str, field_name: str) -> str` | Raises `TypeError` if not a `str`, or `ValueError` if empty or untrimmed. |
| `validate_position` | `@staticmethod (value: Position) -> Position` | Raises `TypeError` if not a `Position`; returns a copy `Position(value.row, value.column)`. |
| `kind` | `@abstractmethod (self) -> str` | Returns the entity type name. |
| `to_definition` | `@abstractmethod (self)` | Converts the entity into its corresponding API definition object. |
| `__eq__` | `(self, other: object) -> bool` | Checks exact class match and equality of `to_definition()`. |
| `__repr__` | `(self) -> str` | Returns `"{kind}(id={entity_id!r})"`. |

---

## `PositionedEntity` (`character.py`)

Extends `WorldEntity` for entities placed at a specific grid coordinate.

| Member | Signature / Type | Description |
| :--- | :--- | :--- |
| `__init__` | `(self, entity_id: str, position: Position) -> None` | Initializes `WorldEntity` and stores the validated `position` in `__position`. |
| `position` | `@property -> Position` | Returns the entity's grid position. |
| `distance_to` | `(self, other: Position) -> int` | Validates `other` and returns the Manhattan distance to it. |
| `is_adjacent_to` | `(self, other: Position) -> bool` | Returns `True` if `distance_to(other) == 1`. |
| `__repr__` | `(self) -> str` | Returns `"{kind}(id={entity_id!r}, position={position!r})"`. |

---

## `Character` (`character.py`)

Represents the controllable agent.

| Member | Signature / Type | Description |
| :--- | :--- | :--- |
| `__init__` | `(self, agent_id: str) -> None` | Validates via `CharacterDefinition(agent_id)` and initializes `WorldEntity`. |
| `agent_id` | `@property -> str` | Alias for `entity_id`. |
| `kind` | `(self) -> str
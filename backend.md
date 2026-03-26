# Claude Backend Configuration

Extends CLAUDE.md. Rules here apply to Python backend projects.

---

## Python Style and Tooling

### Ruff for Everything
Use **Ruff** as both the formatter and linter. It replaces Black, isort, flake8, and most pylint rules in a single fast tool.

Minimum config in `pyproject.toml`:
```toml
[tool.ruff]
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
# E/F: pycodestyle + pyflakes
# I: isort
# UP: pyupgrade (modernise syntax)
# B: bugbear (common gotchas)
# SIM: simplify (unnecessary complexity)
```

Never hand-format code. If Ruff disagrees with you, update the config — do not work around it.

### Type Hints Always
All function signatures must have type hints. Use `from __future__ import annotations` at the top of every file to enable postponed evaluation (allows forward references without quotes).

**Why:** Type hints make APIs self-documenting, enable static analysis with mypy/pyright, and catch a large class of bugs before runtime.

```python
# Good
def get_user(user_id: int) -> User | None:
    ...

# Bad
def get_user(user_id):
    ...
```

### Use `mypy` or `pyright` in CI
Run a type checker in CI. Do not use `# type: ignore` without a comment explaining why.

### Python Version
Target Python 3.11+ unless there is a documented constraint. Use modern syntax: `match` statements where appropriate, `X | Y` union types instead of `Optional[X]`, `list[str]` instead of `List[str]`.

---

## Project Structure

```
src/
├── api/            # Route handlers / controllers (thin layer only)
├── services/       # Business logic
├── models/         # Data models (ORM models, Pydantic schemas)
├── repositories/   # Data access layer (DB queries, external API calls)
├── lib/            # Pure utility functions
└── tests/          # Mirrors src/ structure
    ├── unit/
    └── integration/
```

Keep route handlers thin — they should parse input, call a service, and return a response. Business logic lives in services, not handlers.

---

## Testing with pytest

### TDD Cycle
Write the test first. Run it to confirm it fails for the right reason (not an import error — a genuine assertion failure). Then implement.

### Test Structure
Use pytest with the `AAA` pattern (Arrange, Act, Assert). Separate sections with a blank line; add a comment if the sections are not obvious.

```python
def test_returns_none_when_user_does_not_exist(db_session):
    # Arrange
    user_id = 999  # known absent

    # Act
    result = get_user(db_session, user_id)

    # Assert
    assert result is None
```

### Fixtures Over Setup Methods
Use pytest fixtures for shared setup. Prefer function-scoped fixtures unless you have a specific reason for a broader scope (and document it).

### Integration Tests Hit the Real Database
Do not mock the database in integration tests. Use a test database (same engine as production — not SQLite if production is PostgreSQL).

**Why:** ORM behaviour, query plans, and constraint enforcement differ between engines. SQLite mocks will pass tests that fail in production.

### Unit Tests Mock External I/O
In unit tests, mock HTTP calls, file I/O, and external service clients. Do not mock internal functions or the database in unit tests — if you feel the need to, the code probably needs to be split.

---

## Data Validation

### Pydantic for All Boundaries
Use Pydantic v2 models to validate and parse data at every system boundary: API request bodies, API responses, config files, external API responses.

**Why:** Pydantic gives you runtime validation, clear error messages, and a typed representation of external data in one place. Parsing raw dicts throughout the codebase is error-prone.

```python
# Good
class CreateUserRequest(BaseModel):
    email: EmailStr
    name: str = Field(min_length=1, max_length=100)

# Bad
def create_user(data: dict):
    email = data["email"]  # KeyError waiting to happen
```

---

## Error Handling

### Raise Specific Exceptions
Define domain-specific exception classes rather than raising bare `ValueError` or `Exception`. This makes error handling at the boundary explicit and testable.

```python
class UserNotFoundError(Exception):
    def __init__(self, user_id: int):
        super().__init__(f"User {user_id} not found")
```

### Catch Specific Exceptions
Never use bare `except:` or `except Exception:` unless you are at the very top of the call stack (e.g. a middleware that converts exceptions to HTTP responses). Catching everything silences bugs.

---

## Dependencies

### Pin Dependencies
Use a lockfile (`poetry.lock`, `uv.lock`, or `pip-compile` output). Do not rely on `~=` or `>=` version constraints alone in production.

### Keep `requirements.txt` (or equivalent) Clean
Separate runtime dependencies from development dependencies (`pyproject.toml` `[dev]` group, or `requirements-dev.txt`). Do not ship test tooling in the production image.

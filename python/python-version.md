# Python version

Rules that depend on the Python version read the project's `requires-python`
(in `pyproject.toml`). Check it before applying them.

## Version gates

- **3.11+:** `typing.Self` is available. Use it for self-referential return types instead of a
  quoted class name.
- **3.12+:** use the `type` statement (PEP 695) for type aliases instead of
  `X: TypeAlias = Y`.

## Below the floor

- If `requires-python` is below 3.11, do not use `typing.Self`. Quote the class name only where
  the project's own rules allow it, and flag the conflict to the user instead of silently
  choosing.
- If it is below 3.12, keep `TypeAlias` annotations for aliases.

## Source of truth

- The project's `pyproject.toml` `requires-python` is the only source. Do not infer the version
  from the installed interpreter or from the container image.

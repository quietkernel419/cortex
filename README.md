# Cortex

Exploring how execution traces can help us understand and evaluate AI systems.

## Status

Early exploration. Scope and architecture will evolve through small working experiments.

## Starting point

Instrument a simple workflow with OpenTelemetry, inspect its traces, and explore how to evaluate successful and failed runs.

## Development

Python, with uv for dependency management.

Install the development tools and project environment:

```sh
uv sync
```

Run tests, lint, and formatting:

```sh
uv run pytest
uv run ruff check .
uv run ruff format .
```

Setup and usage instructions will be added as the first workflow takes shape.

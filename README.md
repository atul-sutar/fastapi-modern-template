# FastAPI Modern Template

A lean, production-minded FastAPI baseline managed by [uv](https://docs.astral.sh/uv/).

## Prerequisites

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Docker Desktop (only for container workflows)

## Included

- `src/` package layout with an application factory and FastAPI lifespan hooks
- Typed settings from environment variables via Pydantic Settings
- JSON structured logging with Structlog
- Versioned API routes and a health endpoint at `/api/v1/health`
- Ruff linting/formatting, ty type checking, pytest coverage, and local pre-commit hooks
- Locked dependencies and a GitHub Actions CI workflow
- Multi-stage, non-root Docker image

## Get started

```bash
uv sync --all-groups
uv run pre-commit install
uv run uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the OpenAPI UI.

## Quality checks and Git hooks

Run the complete quality gate manually:

```bash
uv run ruff check .
uv run ruff format --check .
uv run ty check
uv run pytest
```

`uv run pre-commit install` installs the Git hook used on every commit. The hook runs Ruff linting, Ruff formatting, ty type checking, and pytest using the versions locked in `uv.lock`—it does not download or use separate hook environments.

To run the same hooks on demand:

```bash
uv run pre-commit run --all-files
```

## Keeping dependencies current

`uv.lock` pins the exact, tested dependency set for reproducible local, CI, and container builds. Update dependencies intentionally, then rerun the full quality gate before committing:

```bash
uv lock --upgrade
uv sync --all-groups
uv run pre-commit run --all-files
```

## Configuration

The starter runs with built-in defaults. Override `APP_APP_NAME`, `APP_ENVIRONMENT`, `APP_DEBUG`, and `APP_VERSION` through the environment as needed. See [`.env.example`](.env.example) for the sample settings. If you add a feature that needs secrets, inject them through its runtime environment.

## Container

```bash
docker build -t fastapi-service .
docker run --rm -p 8000:8000 fastapi-service
```

The health check is available at `http://127.0.0.1:8000/api/v1/health`.

## Template scope

This starter provides the service foundation. Add database migrations, authentication, background jobs, telemetry, and deployment manifests when the product requirements call for them; keeping them out of the baseline prevents unused infrastructure and credentials from becoming template baggage.

## License

Distributed under the [MIT License](LICENSE).

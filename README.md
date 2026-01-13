# Poetry Monorepo

A Poetry-based monorepo structure with multiple services and a shared library.

## Structure

```
poetry-monorepo/
├── pyproject.toml              # Root/main project file
├── services/
│   ├── api/
│   │   ├── pyproject.toml      # API service configuration
│   │   └── api/
│   │       └── __init__.py
│   └── worker/
│       ├── pyproject.toml      # Worker service configuration
│       └── worker/
│           └── __init__.py
└── shared/
    ├── pyproject.toml          # Shared library configuration
    └── shared/
        └── __init__.py
```

## Setup

### Install Poetry

If you haven't installed Poetry yet:

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

### Install Dependencies

From the root directory, install dependencies for each package:

```bash
# Install shared library
cd shared
poetry install
cd ..

# Install API service
cd services/api
poetry install
cd ../..

# Install Worker service
cd services/worker
poetry install
cd ../..
```

## Development

### Working with Services

Each service has its own `pyproject.toml` and can be developed independently. The services depend on the shared library using path dependencies, which allows for local development.

### Adding Dependencies

- **Service-specific dependencies**: Add them to the respective service's `pyproject.toml`
- **Shared dependencies**: Add them to `shared/pyproject.toml`
- **Common dev dependencies**: Add them to the root `pyproject.toml`

### Running Services

Each service can be run independently. Navigate to the service directory and use Poetry to run your scripts:

```bash
cd services/api
poetry run python -m api
```

## Path Dependencies

Services reference the shared library using relative path dependencies:

```toml
shared = { path = "../../shared", develop = true }
```

The `develop = true` flag ensures that changes to the shared library are immediately available to services without reinstalling.

## Building and Publishing

When building packages for production, you may want to replace path dependencies with versioned package dependencies. Consider using the `poetry-monorepo-dependency-plugin` for automated dependency management during builds.

## License

[Your License Here]

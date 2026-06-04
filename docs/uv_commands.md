# UV Commands

UV is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools.

## Installation

Install UV using the official installer:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Or via pip:

```bash
pip install uv
```

## Basic Usage

### Creating a Virtual Environment

```bash
uv venv
```

This creates a virtual environment in `.venv` by default.

### Activating the Virtual Environment

- On Unix or MacOS:
  ```bash
  source .venv/bin/activate
  ```

- On Windows:
  ```bash
  .venv\Scripts\activate
  ```

### Installing Dependencies

Install from `pyproject.toml` or `requirements.txt`:

```bash
uv pip install -e .
```

Or to install dependencies without installing the project in editable mode:

```bash
uv pip install .
```

To install only the dependencies (not the project):

```bash
uv pip install -r requirements.txt
```

### Adding a Dependency

```bash
uv add <package_name>
```

Example:
```bash
uv add requests
```

### Adding a Development Dependency

```bash
uv add --dev <package_name>
```

Example:
```bash
uv add --dev pytest
```

### Removing a Dependency

```bash
uv remove <package_name>
```

### Synchronizing the Environment

To ensure the environment matches the lock file:

```bash
uv sync
```

### Updating Dependencies

To update all dependencies to the latest compatible versions:

```bash
uv lock --upgrade
```

Then sync:
```bash
uv sync
```

### Running Commands in the Virtual Environment

```bash
uv run <command>
```

Example:
```bash
uv run python script.py
uv run pytest
```

### Building the Project

```bash
uv build
```

This will create a source distribution and a wheel in the `dist` directory.

### Publishing to PyPI

```bash
uv publish
```

Note: You need to have an account on PyPI and configure your credentials (e.g., via `.pypirc` or environment variables).

### Checking for Vulnerabilities

```bash
uv pip audit
```

### Generating a Requirements Lock File

UV generates a `uv.lock` file by default when you run `uv pip install` or `uv add`. This file locks the exact versions of dependencies.

### Other Useful Commands

- Show the current environment:
  ```bash
  uv pip list
  ```

- Show the dependency tree:
  ```bash
  uv pip show <package>
  ```

- Clean up the UV cache:
  ```bash
  uv cache clean
  ```

## Configuration

UV can be configured via environment variables or a configuration file (`~/.config/uv/uv.toml`).

Example `uv.toml`:
```toml
[uv]
# Set the Python version to use for new virtual environments
python = "3.11"

# Use system-site-packages for virtual environments
system-site-packages = true

# Default to editable installs
editable = true
```

## Troubleshooting

- If you encounter issues with UV, try clearing the cache:
  ```bash
  uv cache clean
  ```

- For more verbose output, use the `-v` flag:
  ```bash
  uv pip install -v <package>
  ```

## Resources

- Official Documentation: https://docs.astral.sh/uv/
- GitHub Repository: https://github.com/astral-sh/uv

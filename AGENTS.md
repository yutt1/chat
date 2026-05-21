# Agents

## Cursor Cloud specific instructions

### Project Overview

This is an empty/greenfield Python project named "chat". As of this writing, the repository contains only a `README.md` and a Python-focused `.gitignore`. No application code, dependency files, or build configuration exist yet.

### Environment

- **Python**: 3.12.3 (system, `/usr/bin/python3`)
- **Virtual environment**: Create with `python3 -m venv .venv` and activate with `source .venv/bin/activate`
- **Package manager**: `pip` (available inside the venv)
- The `python3.12-venv` system package must be installed for `python3 -m venv` to work. The update script handles this.

### Development Notes

- Once application code and a dependency manifest (e.g. `requirements.txt`, `pyproject.toml`) are added, install dependencies with `pip install -r requirements.txt` or `pip install -e .` as appropriate.
- The `.gitignore` covers common Python tooling: Django, Flask, Celery, Redis, Jupyter, Streamlit, Ruff, mypy, etc. Follow whichever framework is adopted.
- No lint, test, or build commands exist yet. Add them as the project grows.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

- Python 3.13, managed with `uv`
- Virtual environment at `.venv/`

## Commands

```bash
# Install dependencies
uv sync

# Run the main script
uv run main.py

# Add a dependency
uv add <package>
```

## Project Structure

This is a LangChain learning project. Currently minimal — `main.py` is the entry point. Dependencies are declared in `pyproject.toml` and locked in `uv.lock`.

Key dependency: `langchain>=1.2.13`

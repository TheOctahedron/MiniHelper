# MiniHelper (Python Edition, CLI)
**An open-source CLI tool designed to solve minor inconveniences. It is simple and practical: just run the minihelper command followed by an operation and the required data from any terminal location. Installation and usage instructions are provided below.**

![alt text](assets/screenshots/minihelper.png)

### Installation
To install MiniHelper locally in editable mode, run:
```bash
pip install -e .
```

### Usage
Once installed, you can use the tool from anywhere in your terminal:
```bash
minihelper plus 5 3
# Output: 8
```
OR
```bash
mh plus 5 3
# Output: 8
```
---
### Architecture

```text
MiniHelper/
├── main.py                             ← CLI entry point (argparse + dispatch)
├── pyproject.toml                      ← Project configuration, dependencies, and pytest setup
├── README.md                           ← Project documentation
├── LICENSE                             ← Open-source license (MIT)
├── .gitignore                          ← Git ignore rules (e.g., __pycache__, .venv)
├── .gitattributes                      ← Git line ending normalization
│
├── data/                               ← Data & registries (non-code)
│   ├── __init__.py                     ← Package initializer
│   └── commands/                       ← All data about the all commands.
│       ├── __init__.py                 ← Package initializer
│       ├── add_numeric_aliases.py      ← A function that assigns numeric aliases to a given set of commands
│       └── commands_data/              ← A folder that stores information about each group of commands
│           ├── __init__.py             ← Package initializer
│           ├── arithmetic_commands.py  ← Information about each arithmetic command
│           └── ...                     ← etc.
│
├── docs/                               ← Containing images and other assets for the docs CLI
│
├── core/                               ← Core logic
│   ├── __init__.py                     ← Primary facade (aggregates operations via `__all__`)
│   ├── dispatcher.py                   ← Routes command name to the correct function
│   └── operations/                     ← Actual operation functions
│       ├── __init__.py                 ← Exposes subdirectories (arithmetic, etc.)
│       │
│       ├── arithmetic/                 ← Math operations
│       │   ├── __init__.py             ← Exposes functions via `__all__`
│       │   ├── plus.py                 ← def plus(a, b): return a + b
│       │   ├── minus.py                ← def minus(a, b): return a - b
│       │   ├── multiply.py             ← def multiply(a, b): return a * b
│       │   ├── divide.py               ← def divide(a, b): return a / b
│       │   └── ...                     ← etc.
│       │
│       ├── utility/                    ← Utility commands
│       │   ├── __init__.py             ← Exposes functions via `__all__`
│       │   ├── show_help.py            ← Prints all available commands
│       │   └── ...                     ← etc.
│       │
│       └── ...                         ← Other operation categories.
│
└── tests/                              ← Automated tests
```
---
### Facade Pattern
MiniHelper uses the Facade pattern to keep imports clean and simple.

- `core/operations/arithmetic/__init__.py` — aggregates functions from the files within its directory (e.g., `plus.py`, `minus.py`).

- `core/operations/__init__.py` — collects exports from its subdirectories (e.g., `arithmetic`) into a single interface.

- `core/__init__.py` — the primary facade for the entire minihelper.core. It exposes all operations (and future modules) to the rest of the application.
---
### Testing
To run the test suite, **install the dev dependencies and run pytest**:
```bash
pip install -e ".[dev]"
pytest -v
```




Copyright © 2026 [TheOctahedron](https://github.com/TheOctahedron)

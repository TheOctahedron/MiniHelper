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
├── .gitattributes                                ← Git line ending normalization
├── .gitignore                                    ← Git ignore rules (e.g., __pycache__, .venv)
├── assets/                                       ← Project graphic data
│   └── screenshots/                              ← Directory for storing screenshots
├── LICENSE                                       ← Open-source license (MIT)
├── pyproject.toml                                ← Project configuration, dependencies, and pytest setup
├── README.md                                     ← Project overview and documentation
├── src/                                          ← Src layout
│   └── minihelper/                               ← Main directory
│       ├── core/                                 ← Core logic
│       │   ├── __init__.py                       ← Primary facade (aggregates operations via '__all__')
│       │   ├── dispatcher.py                     ← Routes command name to the correct function
│       │   └── operations/                       ← Actual operation functions
│       │       ├── __init__.py                   ← Exposes subdirectories (arithmetic, etc.)
│       │       ├── api/                          ← API operations
│       │       ├── arithmetic/                   ← Math operations
│       │       ├── text/                         ← Text operations
│       │       ├── utility/                      ← Utility operations
│       │       └── ...                           ← Similarly with other groups
│       ├── data/                                 ← Data & registries (non-code)
│       │   ├── __init__.py                       ← Package initializer
│       │   ├── config.json                       ← Configs
│       │   └── operations/                       ← Operations groups data
│       │       ├── __init__.py                   ← Package initializer
│       │       ├── api.py                        ← API operations group data
│       │       ├── arithmetic.py                 ← Arithmetic operations group data
│       │       ├── helper/                       ← Utility for operations data
│       │       │   ├── __init__.py               ← Package initializer
│       │       │   └── add_numeric_aliases.py    ← A function that assigns numeric aliases to a given set of commands
│       │       ├── text.py                       ← Text operations group data
│       │       ├── utility.py                    ← Utility operations group data
│       │       └── ...                           ← Similarly with other groups
│       └── main.py                               ← CLI entry point (argparse + dispatch)
└── tests/                                        ← Automated tests
    ├── __init__.py                               ← Package initializer
    ├── test_api.py                               ← Tests for API operations group
    ├── test_arithmetic.py                        ← Tests for arithmetic operations group
    ├── test_text.py                              ← Tests for text operations group
    ├── test_utility.py                           ← Tests for utility operations group
    └── ...                                       ← Similarly with other groups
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

# Architecture

## Overview

Midna is designed as a modular Python package manager assistant with a clean separation of concerns.

---

## System Architecture

```
┌─────────────────────────────────────────┐
│           CLI Interface (core.py)       │
│         Command-line argument parser    │
└────────────┬────────────────────────────┘
             │
             ├────────────────────────────┐
             │                            │
    ┌────────▼─────────┐         ┌────────▼────────┐
    │   Discovery      │         │    Parser       │
    │  (discovery.py)  │         │  (parser.py)    │
    │                  │         │                 │
    │ - Find files     │         │ - Parse TOML    │
    │ - Extract imports│         │ - Parse txt     │
    │ - Filter stdlib  │         │ - Parse setup.py│
    └────────┬─────────┘         └────────┬────────┘
             │                            │
             └──────────┬─────────────────┘
                        │
              ┌─────────▼──────────┐
              │      Checker       │
              │   (checker.py)     │
              │                    │
              │ - Verify packages  │
              │ - Check installed  │
              └─────────┬──────────┘
                        │
          ┌─────────────┴────────────┐
          │                          │
  ┌───────▼────────┐        ┌────────▼──────────┐
  │   Installer    │        │   Uninstaller     │
  │(installer.py)  │        │(uninstaller.py)   │
  │                │        │                   │
  │ - Install pkgs │        │ - Remove packages │
  └────────────────┘        └───────────────────┘
          │                           │
          └─────────────┬─────────────┘
                        │
              ┌─────────▼──────────┐
              │  Package Classifier│
              │(package_classifier)│
              │                    │
              │ - Get versions     │
              │ - Classify types   │
              └────────────────────┘
```

---

## Module Responsibilities

### core.py
**Role:** CLI Interface & Orchestration

**Responsibilities:**
- Parse command-line arguments
- Coordinate between modules
- Handle user interaction
- Manage workflow execution

**Key Functions:**
- `create_parser()` - Set up argument parser
- `main()` - Main entry point and orchestration

---

### discovery.py
**Role:** Package Discovery

**Responsibilities:**
- Find requirements files (requirements.txt, pyproject.toml, etc.)
- Extract imports from Python files using AST
- Filter standard library modules
- Auto-discover project dependencies

**Key Functions:**
- `find_requirements_files()` - Locate requirement files
- `extract_imports_from_file()` - Parse Python imports
- `filter_standard_library()` - Remove stdlib modules
- `analyze_project_imports()` - Scan entire project
- `auto_discover_requirements()` - Complete discovery workflow

**Dependencies:** ast, pathlib

---

### parser.py
**Role:** Requirements File Parsing

**Responsibilities:**
- Parse requirements.txt files
- Parse pyproject.toml (PEP 621)
- Extract package specifications
- Handle version constraints

**Key Functions:**
- `read_requirements()` - Main parsing dispatcher
- `parse_txt_requirements()` - Parse .txt format
- `parse_toml_requirements()` - Parse TOML format
- `parse_package_name()` - Extract package names

**Dependencies:** tomli (for TOML parsing)

---

### checker.py
**Role:** Package Verification

**Responsibilities:**
- Get list of installed packages
- Check which packages are installed
- Verify package versions

**Key Functions:**
- `get_installed_packages()` - Query installed packages
- `check_packages_to_install()` - Find missing packages

**Dependencies:** subprocess (pip list)

---

### installer.py
**Role:** Package Installation

**Responsibilities:**
- Install packages via pip
- Handle installation errors
- Log installation results

**Key Functions:**
- `install_packages()` - Install package list

**Dependencies:** subprocess (pip install)

---

### uninstaller.py
**Role:** Package Removal

**Responsibilities:**
- Uninstall packages via pip
- Handle dependencies
- Interactive confirmation

**Key Functions:**
- `check_packages_to_uninstall()` - Verify packages exist
- `uninstall_packages()` - Remove packages
- `uninstall_from_requirements()` - Batch uninstall

**Dependencies:** subprocess (pip uninstall)

---

### package_classifier.py
**Role:** Package Metadata

**Responsibilities:**
- Get package versions
- Classify package types (stdlib, third-party)
- Extract package information

**Key Functions:**
- `get_package_version()` - Get version info
- `classify_packages()` - Categorize packages
- `get_detailed_package_info()` - Full metadata

**Dependencies:** importlib.metadata

---

### logger.py
**Role:** Logging Configuration

**Responsibilities:**
- Set up logging
- Configure log handlers
- Manage log files

**Key Functions:**
- `setup_logger()` - Initialize logging

**Dependencies:** logging, pathlib

---

## Data Flow

### Discovery Workflow
```
1. User runs: midna discover
2. core.py calls discovery.auto_discover_requirements()
3. discovery.py:
   - Finds Python files
   - Extracts imports using AST
   - Filters stdlib modules
4. Returns list of third-party packages
5. core.py outputs results
```

### Installation Workflow
```
1. User runs: midna install -r requirements.txt
2. core.py calls parser.read_requirements()
3. parser.py extracts package list
4. core.py calls checker.check_packages_to_install()
5. checker.py filters already-installed packages
6. core.py calls installer.install_packages()
7. installer.py invokes pip install
8. Results logged and displayed
```

---

## Design Decisions

### 1. Minimal Dependencies
**Decision:** Only use tomli as runtime dependency

**Rationale:**
- Keep package lightweight
- Reduce security surface
- Easier to maintain
- Faster installation

### 2. Subprocess for pip
**Decision:** Use subprocess to call pip rather than pip API

**Rationale:**
- Pip doesn't have stable Python API
- Subprocess is more reliable
- Follows pip best practices
- Better isolation

### 3. AST for Import Parsing
**Decision:** Use ast module to parse Python files

**Rationale:**
- Reliable and accurate
- Handles all Python syntax
- Part of stdlib
- Fast performance

### 4. Modular Design
**Decision:** Separate concerns into distinct modules

**Rationale:**
- Easier to test
- Clear responsibilities
- Maintainable codebase
- Reusable components

---

## Security Considerations

### Input Validation
- Validate file paths
- Sanitize package names
- Check file permissions

### Subprocess Safety
- Always use `shell=False`
- Pass arguments as list
- Validate commands

### File Operations
- Check paths before writing
- Use context managers
- Handle permissions gracefully

---

## Related Documents

- [Roadmap](Roadmap) - Development roadmap and future plans
- [CONTRIBUTING.md](/jassem-manita/midna/blob/main/CONTRIBUTING.md) - Development setup and code standards

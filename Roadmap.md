# Development Roadmap

## Overview

This roadmap outlines planned improvements for Midna. The current scope focuses on code quality, reliability, and maintainability to enhance the tool's effectiveness and developer experience.

---

## Current State

**Strengths:**
-  Well-structured codebase with clear module separation
-  Good CI/CD pipeline with automated testing
-  Active security scanning (Bandit, pip-audit)
-  Code quality checks (Black, Flake8, mypy)
-  Minimal dependencies (tomli only)


---

## Current Priorities

### High Priority (Immediate Focus)

#### 1. Configuration Standardization
**Status:** In Progress  
**Goal:** Align all linting and formatting configurations

**Actions:**
- Standardize line-length settings across pyproject.toml and .flake8
- Choose either 79 or 100 characters and apply consistently
- Update CI/CD to enforce consistent settings

#### 2. Standard Library Detection Enhancement
**Status:** Planned  
**Goal:** Improve third-party package detection accuracy

**Actions:**
- Replace hardcoded stdlib list with dynamic detection
- Use `sys.stdlib_module_names` for Python 3.10+
- Add fallback for older Python versions
- Test with modern Python packages (graphlib, zoneinfo, tomllib)

#### 3. Test Suite Improvements
**Status:** Planned  
**Goal:** Ensure all tests pass reliably

**Actions:**
- Review and fix any failing tests
- Add integration tests for core workflows
- Improve test documentation
- Add test coverage reporting

#### 4. Pre-commit Hooks Setup
**Status:** In Progress  
**Goal:** Run quality checks automatically before commits

**Actions:**
- Set up .pre-commit-config.yaml with Black, flake8, isort, mypy
- Configure hooks to run on commit
- Add pre-commit to dev dependencies
- Update CONTRIBUTING.md with setup instructions

#### 5. Code Refactoring
**Status:** Planned  
**Goal:** Improve code maintainability and readability

**Actions:**
- Break down large functions into smaller, testable units
- Extract complex logic into dedicated functions
- Improve function documentation
- Add more type hints (targeting 95%+ coverage)

#### 6. Logging Improvements
**Status:** Planned  
**Goal:** Consistent and user-friendly logging

**Actions:**
- Standardize log file locations
- Improve log message clarity
- Add debug mode for troubleshooting
- Document logging behavior for users

#### 7. User Experience Enhancements
**Status:** Planned  
**Goal:** Better user interaction and safety

**Actions:**
- Add confirmation prompts for destructive operations
- Improve error messages with helpful suggestions
- Add progress indicators for long operations
- Validate user inputs more thoroughly

---

### Low Priority (Future Enhancements)

#### 8. Documentation Cleanup
**Goal:** Improve code documentation quality

**Actions:**
- Remove redundant docstrings
- Ensure all public functions have proper documentation
- Add usage examples to docstrings
- Update README with more examples

#### 9. Performance Optimizations
**Goal:** Improve speed for large projects

**Actions:**
- Profile import scanning on large codebases
- Optimize file parsing
- Cache stdlib lookups
- Parallel file processing for large projects

#### 10. New Features
**Goal:** Expand functionality

**Ideas:**
- Support for more requirement formats (Poetry, Conda)
- Virtual environment detection and management
- Package update checking
- Dependency tree visualization
- Export to different formats (TOML, JSON, YAML)

---

## How to Contribute

See [CONTRIBUTING.md](/jassem-manita/midna/blob/main/CONTRIBUTING.md) for details on how to help implement this roadmap.

**Good First Issues:**
- Documentation improvements
- Adding type hints
- Writing additional tests
- Fixing linter warnings

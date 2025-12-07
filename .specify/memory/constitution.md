<!--
Sync Impact Report:
- Version: Initial constitution creation (1.0.0)
- Principles created: Blueprint-First, CLI Interface, Test-First, Integration Testing, Simplicity-First
- Templates requiring updates: ✅ All templates reviewed for consistency
- TODOs: None
-->

# Flask API Project Constitution

## Core Principles

### I. Blueprint-First
Every feature starts as a standalone Blueprint. Blueprints must be self-contained, one feature per file, independently testable. Clear purpose required - no organizational-only blueprints.

**Rationale**: Blueprint pattern enables modular Flask applications with clear separation of concerns. Each blueprint should solve a specific API feature and be maintainable independently.

### II. CLI Interface
Flask runs via CLI on localhost:8080. Main processing called through uv package management. Text in/out protocol with HTTP status codes 400/500 only for server errors.

**Rationale**: CLI-based startup enables consistent deployment patterns. Simplified error handling reduces complexity while maintaining clear API contracts.

### III. Test-First (NON-NEGOTIABLE)  
pytest 8.4 mandatory: Tests written → User approved → Tests fail → Then implement. Minimal test cases only, one test file per Blueprint file.

**Rationale**: Test-driven development ensures requirements are understood before implementation. Minimal testing approach balances quality with simplicity.

### IV. Static Analysis
ruff static analysis and formatting required. All code must pass ruff checks before commit. No type annotations required - simplicity over type safety.

**Rationale**: Automated code quality ensures consistency without manual overhead. Avoiding type annotations reduces verbosity while ruff catches common issues.

### V. Simplicity-First
Extreme simplicity in exception handling and input processing. No logging required. Minimal complexity preferred over comprehensive features.

**Rationale**: Simpler code is easier to understand, debug, and maintain. Removing unnecessary features reduces cognitive load and potential failure points.

## Technology Stack

**Language/Version**: Python 3.13  
**Framework**: Flask 3.1  
**Package Management**: uv  
**Testing**: pytest 8.4  
**Code Quality**: ruff (static analysis + formatting)  
**Build Tool**: hatching  
**Server**: localhost:8080 via CLI

## Quality Gates

All code must pass: ruff static analysis, ruff formatting, pytest unit tests. Blueprint files require corresponding test files.

**Enforcement**: No commits allowed without passing ruff and pytest checks.

## Development Workflow

Blueprint development follows: specification → blueprint implementation → test implementation → ruff validation → pytest validation cycle.

**Architecture**: One feature per Blueprint file, corresponding test file per Blueprint, minimal exception handling.

## Governance

This constitution supersedes all other development practices. Amendments require documentation and approval. Simplicity principle cannot be violated.

**Compliance**: All PRs must verify constitutional compliance. Complexity additions explicitly forbidden unless constitutionally justified.

**Version**: 1.0.0 | **Ratified**: 2025-12-07 | **Last Amended**: 2025-12-07
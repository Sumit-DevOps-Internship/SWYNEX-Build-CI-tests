# SWYNEX – Build CI Tests

## Project overview
A simulated delivery pipeline project demonstrating
Continuous Integration (CI) quality gates.

The project uses SWYNEX-supplied synthetic practice data.

## Technology stack
- Python 3.14
- pytest
- Ruff
- GitHub Actions
- Git

## Repository structure
- data/input: Original supplied datasets
- data/output: Separate working dataset
- validation: CSV validation implementation and results
- tests: Automated pytest tests
- evidence: Actual validation execution logs
- docs: Assumptions and implementation decisions
- .github/workflows: GitHub Actions CI configuration

## Setup

Create and activate a virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate

Install dependencies:

    python -m pip install -r requirements-dev.txt

## Run quality gates

Lint:

    ruff check .

Formatting:

    ruff format --check .

Automated tests:

    python -m pytest

## Validation scenarios

| Test | Expected validator result |
|---|---|
| T01 Normal input | PASS |
| T02 Empty input | FAIL |
| T03 Negative duration | FAIL |

The expected FAIL results represent correct rejection
of invalid inputs.

## CI workflow

GitHub Actions runs linting, formatting and pytest
on pushes to main, develop and feature/task-2-ci-tests,
and on pull requests targeting these branches.

See .github/workflows/ci.yml.

## Evidence
See evidence/ and validation/validation-results.csv.

## Assumptions and limitations
See docs/assumptions.md and
docs/implementation-decisions.md.

This is a synthetic learning project, not a production
delivery pipeline.

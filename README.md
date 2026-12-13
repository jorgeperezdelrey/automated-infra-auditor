# Automated Infrastructure Auditor

[![DevSecOps CI](https://github.com/jorgemusin2005-droid/automated-infra-auditor/actions/workflows/devsecops.yml/badge.svg?branch=main)](https://github.com/jorgemusin2005-droid/automated-infra-auditor/actions/workflows/devsecops.yml)

A Python CLI that converts Linux and Docker configuration evidence into a repeatable report. Each control shows whether the evidence passed, failed or was unavailable. The bundled fixture demonstrates the report and CI exit codes.

![Formatted sample report showing five passed checks and the expected failed kernel log control](docs/screenshots/audit.jpg)

*Visual summary of the CLI output for `examples/evidence.json`. The sample intentionally fails one control. The tool writes Markdown or JSON.*

## Architecture

```mermaid
flowchart LR
    A["JSON evidence"] --> B["Python evidence reader"]
    B --> C["Configuration checks"]
    C --> D["Markdown or JSON report"]
    C --> E["Exit status"]
```

**Stack** · Python, unittest, Docker, GHCR and GitHub Actions. CI runs Ruff, strict mypy, Bandit and Trivy alongside the unit tests.

## Quickstart

Requires Docker for the published image or Python 3.13 for the source path, matching CI.

```sh
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/automated-infra-auditor:v1.0.0 --format markdown
```

The fixture contains six checks and one expected failure, so this run prints the report and returns status `1`. The container uses its bundled evidence and runs with networking disabled.

To run from source:

```sh
git clone https://github.com/jorgemusin2005-droid/automated-infra-auditor.git
cd automated-infra-auditor
python main.py --input examples/evidence.json --format markdown
python -m unittest discover -s tests -v
```

Status `0` means all checks passed, `1` means at least one check failed or had unknown evidence, and `2` indicates an evidence read or parse error. Use `--format json` for structured output.

## Demo and verification

- [Read the evidence fixture](examples/evidence.json) and [the test for its six checks](tests/test_main.py).
- [Inspect a successful CI run](https://github.com/jorgemusin2005-droid/automated-infra-auditor/actions/runs/48353580593) or [open the v1.0.0 release](https://github.com/jorgemusin2005-droid/automated-infra-auditor/releases/tag/v1.0.0).
- The checks cover a selected set of CIS-inspired settings. The report records both findings and gaps in the evidence available for each check.

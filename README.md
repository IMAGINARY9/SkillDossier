# SkillDossier

> Swiss Sovereign Precision AI skill lifecycle platform (pivot in progress)

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Pivot Execution](https://img.shields.io/badge/Status-Pivot%20Execution-orange.svg)]()

---

## Overview

SkillDossier is being restructured from a generic prompt-optimization project into a **sovereign skill and compliance layer** for high-stakes workflows.

Target product direction:

- **Skill-first:** produce `agentskills.io`-compatible artifacts
- **Compliance-first:** attach audit-ready evidence to every released skill
- **Interop-first:** bridge skills to `.mdc`, `.vibe`, and MCP-based execution
- **Sovereignty-first:** support local-first operation and policy-controlled data access

The existing evolutionary optimization engine remains in the codebase and is now treated as a supporting capability for skill hardening and drift remediation.

---

## Current State (Reality Check)

Validation artifacts under `output/mvp3_validation/mvp3` show:

- Strong outcomes on selected extraction/routing tasks (best observed scores up to 0.9322)
- Inconsistent optimization lift (most runs plateau at seed prompt quality)
- Non-trivial runtime/call budgets for modest gains in many scenarios

Implication: optimization-only positioning is not enough for long-term differentiation; the pivot prioritizes reusable skills, governance, and interoperability.

---

## Strategic Roadmap

See [docs/development/ROADMAP.md](docs/development/ROADMAP.md) for full details.

1. **Phase A (Weeks 1-4):** markdown-first Swiss skillset MVP
2. **Phase B (Weeks 5-12):** Skill Bridge (`.mdc`, `.vibe`)
3. **Phase C (Month 4+):** MCP connector server with sovereign controls
4. **Phase D (Month 6+):** drift resilience and production hardening

---

## What Is In Scope Now

- Skill pack authoring, validation, testing, and versioning
- Compliance evidence generation for release gates
- Export/interop workflows with external agent ecosystems
- MCP-integrated execution with auditable policy controls

## What Is De-Prioritized

- Broad expansion of optimization methods as headline features
- Web UI as near-term primary delivery surface
- Generic prompt-library positioning without domain or governance framing

---

## Quick Start (Current Codebase)

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/SkillDossier.git
cd SkillDossier
pip install -e ".[dev]"
```

### Existing CLI (available today)

```bash
python -m SkillDossier optimize --task examples/sentiment_task.yaml --seed-prompt "Classify sentiment: {input}"
python -m SkillDossier validate --config config/config.example.yaml
python -m SkillDossier report output/your_run.json
python -m SkillDossier list-evaluators
```

These commands represent the legacy optimization-centered interface and will be incrementally complemented by skill lifecycle commands in the pivot roadmap.

---

## Documentation

| Document | Purpose |
|----------|---------|
| [docs/development/ROADMAP.md](docs/development/ROADMAP.md) | Post-pivot execution roadmap and phase outputs |
| [docs/development/RESEARCH_INTEGRATION.md](docs/development/RESEARCH_INTEGRATION.md) | Phase-to-research mapping and entry/exit checklists |
| [docs/development/EVIDENCE_MODEL.md](docs/development/EVIDENCE_MODEL.md) | E1/E2/E3 confidence model, KPI registry, baseline snapshot |
| [docs/development/THEORETICAL_BASIS.md](docs/development/THEORETICAL_BASIS.md) | Development-only theory used for feature prioritization |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Product/system requirements for sovereign skills, compliance, and anti-obsolescence |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Target architecture for skill lifecycle orchestration, bridge, and MCP |
| **[docs/research/README.md](docs/research/README.md)** | **Research topics, interrelationship map, and progress tracker** |
| —— [docs/research/Market Positioning and Differentiation.md](docs/research/Market%20Positioning%20and%20Differentiation.md) | Market positioning research questions and progress |
| —— [docs/research/Regulatory and Governance Requirements.md](docs/research/Regulatory%20and%20Governance%20Requirements.md) | Regulatory mapping research questions and progress |
| —— [docs/research/Interoperability Standards and Ecosystem Fit.md](docs/research/Interoperability%20Standards%20and%20Ecosystem%20Fit.md) | Ecosystem compatibility research questions and progress |
| —— [docs/research/MCP Security Privacy and Access Control.md](docs/research/MCP%20Security%20Privacy%20and%20Access%20Control.md) | MCP security and policy research questions and progress |
| —— [docs/research/Capability Drift and Anti-Obsolescence.md](docs/research/Capability%20Drift%20and%20Anti-Obsolescence.md) | Drift and resilience research questions and progress |
| —— [docs/research/Evaluation Science and Benchmark Validity.md](docs/research/Evaluation%20Science%20and%20Benchmark%20Validity.md) | Evaluation methodology research questions and progress |
| —— [docs/research/Domain Knowledge Packaging.md](docs/research/Domain%20Knowledge%20Packaging.md) | Skill packaging research questions and progress |
| [docs/TASKS.md](docs/TASKS.md) | Legacy benchmark task catalog used by current optimization subsystem |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Runtime and YAML configuration reference |
| [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) | Documentation standards and maintenance rules |

---

## Development

Project commands:

```bash
pytest -v
mypy src/SkillDossier --ignore-missing-imports
ruff check src/SkillDossier --fix
ruff format src/SkillDossier
```

On Windows, prefer the virtual environment interpreter to avoid global-environment drift:

```bash
.\.venv\Scripts\python.exe -m pytest -v
```

---

## License

MIT License - see [LICENSE](LICENSE) for details.

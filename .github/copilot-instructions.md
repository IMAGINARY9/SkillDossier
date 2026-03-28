# SkillDossier Copilot Instructions

> Single source of truth for AI-assisted development. Reference authoritative docs, don't duplicate.

## Project Overview

SkillDossier is a Swiss Sovereign Precision AI skill lifecycle platform. The project focus is skill packaging, compliance evidence, interoperability bridges, and resilience to model drift.

**Tech Stack:** Python 3.10+, Pydantic 2.x, httpx, Typer CLI, pytest

## Authoritative Documentation

| Topic | Source | Purpose |
|-------|--------|---------|
| Requirements | [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | FR-xxx, NFR-xxx specifications |
| Architecture | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Layered design, domain models, data flow |
| Development Roadmap | [docs/development/ROADMAP.md](docs/development/ROADMAP.md) | Phase sequencing, deliverables, exits |
| Research Integration | [docs/development/RESEARCH_INTEGRATION.md](docs/development/RESEARCH_INTEGRATION.md) | How research feeds phases; evolving integration items |
| Evidence Model | [docs/development/EVIDENCE_MODEL.md](docs/development/EVIDENCE_MODEL.md) | E1/E2/E3 confidence and KPI registry |
| Theoretical Basis | [docs/development/THEORETICAL_BASIS.md](docs/development/THEORETICAL_BASIS.md) | Development-only value layers for prioritization |
| Research Topics | [docs/research/README.md](docs/research/README.md) | Topic list, interrelationship map, progress tracker |
| Documentation Standards | [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) | Code quality, hygiene rules |
| Configuration | [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | YAML config schema |

## Documentation Placement Rules

1. Keep process-only planning and execution docs under [docs/development](docs/development).
2. Keep independent research topics and progress tracking under [docs/research](docs/research).
3. Prefer links to authoritative docs over repeated summaries.

## Development Guidance

Before making roadmap or planning changes:

1. Update [docs/development/ROADMAP.md](docs/development/ROADMAP.md) for phase changes.
2. Update [docs/development/RESEARCH_INTEGRATION.md](docs/development/RESEARCH_INTEGRATION.md) when new development items emerge from research or implementation.
3. Update [docs/development/EVIDENCE_MODEL.md](docs/development/EVIDENCE_MODEL.md) when confidence/KPI assumptions change.
4. Update [docs/research/README.md](docs/research/README.md) progress tracking when topic status changes.
5. Reflect product-level requirement changes in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

## Local LLM Configuration

See [docs/CONFIGURATION.md#6-local-llm-setup](../docs/CONFIGURATION.md) for full setup.

**Quick start:**
```python
from SkillDossier.llm import LLMConfig, OpenAICompatClient

config = LLMConfig.for_local_model()  # defaults to localhost:5000
client = OpenAICompatClient(config)
```

**Test:** `python scripts/test_llm_connection.py`

## Development Workflow

### Commands
```bash
# Activate venv
.\.venv\Scripts\Activate.ps1

# Run tests
pytest -v

# Type check (strict mode)
mypy src/SkillDossier --ignore-missing-imports

# Lint + auto-fix
ruff check src/SkillDossier --fix

# Format
ruff format src/SkillDossier
```

### Adding New Strategy
1. Create `src/SkillDossier/strategies/{name}.py`
2. Implement `OptimizationStrategy` protocol from `core/protocols.py`
3. Register in `strategies/__init__.py`
4. Add tests in `tests/test_strategies.py`

### Adding New Evaluator
1. Create evaluator class implementing `Evaluator` protocol
2. Add to `evaluators/__init__.py`
3. Usage: `evaluate(predicted, expected, metadata)`

## Code Quality Rules

1. **Type annotations required** on all public functions
2. **Docstrings required** on all public classes/methods
3. **No `Any` types** in return positions (use explicit types)
4. **Protocol over ABC** for interfaces
5. **Frozen dataclasses** for domain objects

## Git Workflow

```bash
# Commit convention
git commit -m "feat(core): add new feature"
git commit -m "fix(evaluators): correct fuzzy match"
git commit -m "docs: update architecture"
```

## Extension Points

When extending SkillDossier:
1. **New optimization algorithm** → Implement `OptimizationStrategy` protocol
2. **New LLM backend** → Implement `LLMClient` protocol  
3. **New evaluator** → Implement `Evaluator` protocol
4. **New mutation** → Implement `MutationOperator` protocol

All protocols defined in `src/SkillDossier/core/protocols.py`.

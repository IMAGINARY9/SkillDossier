# Evidence Model and KPI Registry

> Purpose: Define confidence levels, release-confidence rules, and KPI ownership. This file does not repeat phase dependencies (see [RESEARCH_INTEGRATION.md](RESEARCH_INTEGRATION.md)).

## 1) Evidence Levels

| Level | Meaning | Typical Sources | Allowed Decisions |
|------|---------|-----------------|-------------------|
| E1 | Exploratory signal | Interviews, literature, ecosystem docs | Reversible design choices only |
| E2 | Operationally reliable | Repeated internal tests, pilot feedback, policy review | Development decisions and phase progression with tracked risks |
| E3 | Release-critical confidence | Reproducible suites, cross-team validation, compliance sign-off | Production release and external claims |

## 2) Release Confidence Rule

No release-critical requirement may be justified by E1 evidence alone.

- Phase transitions should be based on E2+ for blocking items.
- Final production release claims should be backed by E3 where required by compliance, safety, or reliability policy.

## 3) KPI Registry

| KPI | Category | Owner | Update Cadence |
|-----|----------|-------|----------------|
| Active skill count by vertical | Product | Product lead | Monthly |
| Skill reuse rate across projects | Product | Product lead | Monthly |
| Evidence bundle completeness rate | Governance | Compliance lead | Per release |
| Bridge contract-test pass rate | Interop | Engineering lead | Per release |
| Regression pass rate by skill | Quality | QA lead | Weekly |
| Drift incidents per model update | Resilience | QA lead | Per model update |
| Mean time to remediation | Resilience | Engineering lead | Weekly |
| MCP policy violation rate in testing | Security | Security lead | Per test cycle |

## 4) Baseline Snapshot (Current)

Source: `output/mvp3_validation/mvp3/*.json` analyzed on 2026-03-25.

- Total runs: 15
- Runs with measurable seed lift: 2 (13.3%)
- Mean best fitness: 0.3981
- Mean elapsed runtime: 1127.48s
- Mean LLM calls per run: 70.13

Use these values as a baseline reference only. Statistical claims require larger and controlled samples.

## 5) What Lives Where

To avoid duplication:

- Phase dependency and entry/exit checks: [RESEARCH_INTEGRATION.md](RESEARCH_INTEGRATION.md)
- Delivery sequencing and scope: [ROADMAP.md](ROADMAP.md)
- Topic-level research progress: [../research/README.md](../research/README.md)

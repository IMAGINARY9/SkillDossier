# SkillDossier — Development Roadmap

> Version: 5.1.0  
> Status: Pivot execution (simplified structure)  
> Last updated: 2026-03-26  
> Purpose: Source of truth for delivery sequencing and phase outputs.

## 1) Strategic Direction

SkillDossier is positioned as a sovereign skill and compliance layer for high-stakes workflows.

Primary pillars:

1. Standardized skill artifacts
2. Compliance-ready evidence generation
3. Interoperability bridges
4. Sovereign/local-first deployment posture

The optimization engine remains a supporting quality subsystem.

## 2) Current Baseline (Summary)

Validation snapshot from `output/mvp3_validation/mvp3/*.json`:

- Runs analyzed: 15
- Runs with measurable seed lift: 2 (13.3%)
- Mean best fitness: 0.3981
- Mean elapsed runtime: 1127.48s
- Mean LLM calls per run: 70.13

Implication: optimization-only positioning is insufficient as the primary product narrative.

## 3) Delivery Roadmap

### Phase A (Weeks 1-4): Skill Authoring Foundation

Deliver:

- Skill pack contract and metadata
- Initial vertical skill packs
- Skill validation and testing CLI commands
- Basic compliance companion templates

Exit:

- 10+ internal production-oriented skills
- Reproducible tests for each skill
- Evidence manifest per skill

### Phase B (Weeks 5-12): Compliance and Interop Operationalization

Deliver:

- Evidence bundle generation and validation
- Export bridge for target formats
- Compatibility contract tests in CI

Exit:

- No critical compatibility failures in two consecutive release cycles
- Compliance validation path operational for pilot skills

### Phase C (Month 4+): MCP Integration

Deliver:

- MCP connector server with policy controls
- Audit logging and retention-safe mode
- Integration examples for regulated workflows

Exit:

- End-to-end skill -> MCP tool -> compliant output flow in tests
- Security controls validated in integration testing

### Phase D (Month 6+): Drift Resilience and Hardening

Deliver:

- Compatibility matrix by model family
- Automated drift checks and alerting
- Remediation workflow for degraded skills

Exit:

- Drift detected before release impact
- Remediation SLA achieved in staging

## 4) Research and Confidence Alignment

This plan intentionally avoids duplicating research and evidence detail.

- Phase-to-research dependencies: [RESEARCH_INTEGRATION.md](RESEARCH_INTEGRATION.md)
- Confidence levels and KPI registry: [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md)
- Topic progress and overlaps: [../research/README.md](../research/README.md)

## 5) Documentation Co-Update Rule

When phase state changes, update in the same PR:

1. [../REQUIREMENTS.md](../REQUIREMENTS.md)
2. [../ARCHITECTURE.md](../ARCHITECTURE.md)
3. [../../README.md](../../README.md)
4. [../TASKS.md](../TASKS.md) or successor skill catalog docs
5. [RESEARCH_INTEGRATION.md](RESEARCH_INTEGRATION.md)
6. [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md)
7. [../research/README.md](../research/README.md)

## 6) Revision History

| Version | Date | Changes |
|---------|------|---------|
| 5.1.0 | 2026-03-26 | Renamed from implementation plan to roadmap and aligned research references to merged research README and renamed research integration doc. |
| 5.0.0 | 2026-03-26 | Moved implementation plan to docs/development, simplified phase definitions, and aligned references with Evidence Model and Phase Research Integration. |
| 4.0.0 | 2026-03-25 | Pivot to Swiss Sovereign Precision AI documented. |

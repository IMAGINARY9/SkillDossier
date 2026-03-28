# Research Integration

> Purpose: Link development phases to required research outputs without repeating evidence definitions or KPI details.

## Canonical References

- Phase and delivery scope: [ROADMAP.md](ROADMAP.md)
- Evidence levels and release confidence: [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md)
- Topic coupling and status: [../research/README.md](../research/README.md)

## Phase to Research Mapping

| Phase | Required Research Inputs | Output Used in Development |
|------|---------------------------|----------------------------|
| Phase A: Skill Authoring | Market Positioning, Regulatory and Governance, Interoperability, Domain Packaging | Initial skill scope, authoring rubric, compliance fields |
| Phase B: Compliance and Governance | Regulatory and Governance, Evaluation Science | Evidence bundle implementation, validation protocol |
| Phase C: Bridge and MCP | Interoperability, MCP Security | Bridge contracts, MCP policies and security tests |
| Phase D: Drift and Hardening | Capability Drift, Evaluation Science | Regression gates, remediation rules, compatibility matrix |

## Minimal Phase Entry Checklist

Use this checklist before starting a phase.

1. Required topic files exist and have an owner assigned.
2. Required topic files include at least one concrete deliverable draft.
3. Interrelationship map has updated status and overlap notes.
4. Evidence confidence for blocking items is tracked in [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md).
5. New research or implementation items discovered during development are added here and linked to the relevant topic files.

## Minimal Phase Exit Checklist

1. Phase deliverables are updated in [ROADMAP.md](ROADMAP.md).
2. Related topic files in [../research](../research) are updated with findings.
3. Confidence and KPI updates are recorded in [EVIDENCE_MODEL.md](EVIDENCE_MODEL.md).
4. Topic status updates are reflected in [../research/README.md](../research/README.md).

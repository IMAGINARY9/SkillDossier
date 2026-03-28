# Research Topics

This folder is organized by independent topic. Each topic file is intentionally self-contained so it can be replaced later by completed research output.

## Topic Files

1. [Market Positioning and Differentiation.md](Market%20Positioning%20and%20Differentiation.md)
2. [Regulatory and Governance Requirements.md](Regulatory%20and%20Governance%20Requirements.md)
3. [Interoperability Standards and Ecosystem Fit.md](Interoperability%20Standards%20and%20Ecosystem%20Fit.md)
4. [MCP Security Privacy and Access Control.md](MCP%20Security%20Privacy%20and%20Access%20Control.md)
5. [Capability Drift and Anti-Obsolescence.md](Capability%20Drift%20and%20Anti-Obsolescence.md)
6. [Evaluation Science and Benchmark Validity.md](Evaluation%20Science%20and%20Benchmark%20Validity.md)
7. [Domain Knowledge Packaging.md](Domain%20Knowledge%20Packaging.md)

## Interrelationship Map

### Topic References

| Topic | File | Main Downstream Consumers |
|------|------|----------------------------|
| Market Positioning and Differentiation | [Market Positioning and Differentiation.md](Market%20Positioning%20and%20Differentiation.md) | [../development/ROADMAP.md](../development/ROADMAP.md), [../REQUIREMENTS.md](../REQUIREMENTS.md) |
| Regulatory and Governance Requirements | [Regulatory and Governance Requirements.md](Regulatory%20and%20Governance%20Requirements.md) | [../development/ROADMAP.md](../development/ROADMAP.md), [../REQUIREMENTS.md](../REQUIREMENTS.md), [../ARCHITECTURE.md](../ARCHITECTURE.md) |
| Interoperability Standards and Ecosystem Fit | [Interoperability Standards and Ecosystem Fit.md](Interoperability%20Standards%20and%20Ecosystem%20Fit.md) | [../development/ROADMAP.md](../development/ROADMAP.md), [../ARCHITECTURE.md](../ARCHITECTURE.md) |
| MCP Security Privacy and Access Control | [MCP Security Privacy and Access Control.md](MCP%20Security%20Privacy%20and%20Access%20Control.md) | [../development/ROADMAP.md](../development/ROADMAP.md), [../ARCHITECTURE.md](../ARCHITECTURE.md) |
| Capability Drift and Anti-Obsolescence | [Capability Drift and Anti-Obsolescence.md](Capability%20Drift%20and%20Anti-Obsolescence.md) | [../development/ROADMAP.md](../development/ROADMAP.md), [../development/EVIDENCE_MODEL.md](../development/EVIDENCE_MODEL.md) |
| Evaluation Science and Benchmark Validity | [Evaluation Science and Benchmark Validity.md](Evaluation%20Science%20and%20Benchmark%20Validity.md) | [../development/EVIDENCE_MODEL.md](../development/EVIDENCE_MODEL.md), [../development/RESEARCH_INTEGRATION.md](../development/RESEARCH_INTEGRATION.md) |
| Domain Knowledge Packaging | [Domain Knowledge Packaging.md](Domain%20Knowledge%20Packaging.md) | [../development/RESEARCH_INTEGRATION.md](../development/RESEARCH_INTEGRATION.md), [../development/ROADMAP.md](../development/ROADMAP.md) |

### Overlap Matrix

| Topic A | Topic B | Overlap | Shared Artifact |
|--------|---------|---------|-----------------|
| Regulatory | MCP Security | High | Access policy model and audit controls |
| Interoperability | Evaluation | Medium | Compatibility contract tests and pass criteria |
| Drift | Evaluation | High | Regression protocol and degradation thresholds |
| Domain Packaging | Regulatory | Medium | Evidence bundle completeness at skill level |
| Market Positioning | Domain Packaging | Medium | Priority vertical skill packs |
| Interoperability | Drift | Medium | Version compatibility matrix |

### Research Progress Tracker

| Topic | Status | Owner | Last Update | Next Milestone |
|------|--------|-------|-------------|----------------|
| Market Positioning and Differentiation | Not started | TBD | TBD | Interview guide drafted |
| Regulatory and Governance Requirements | Not started | TBD | TBD | Control-to-artifact draft |
| Interoperability Standards and Ecosystem Fit | Not started | TBD | TBD | Contract test matrix v1 |
| MCP Security Privacy and Access Control | Not started | TBD | TBD | Threat model draft |
| Capability Drift and Anti-Obsolescence | Not started | TBD | TBD | Drift threshold draft |
| Evaluation Science and Benchmark Validity | Not started | TBD | TBD | Benchmark protocol v1 |
| Domain Knowledge Packaging | Not started | TBD | TBD | Skill rubric draft |

## Update Rule

When updating any research topic file, also update this README:

1. Status and last update in the progress table
2. Overlap row if new coupling appears
3. Downstream consumer links if documentation dependencies change

## Development Documents That Consume Research

- [../development/ROADMAP.md](../development/ROADMAP.md)
- [../development/RESEARCH_INTEGRATION.md](../development/RESEARCH_INTEGRATION.md)
- [../development/EVIDENCE_MODEL.md](../development/EVIDENCE_MODEL.md)
- [../development/THEORETICAL_BASIS.md](../development/THEORETICAL_BASIS.md)

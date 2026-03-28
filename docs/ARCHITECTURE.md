# SkillDossier — Architecture Document

> **Version:** 2.0.0  
> **Status:** Active (Post-Pivot Target Architecture)  
> **Last Updated:** 2026-03-25  
> **Authoritative Source:** This document is the source of truth for architectural structure and boundaries.

---

## 1. Overview

SkillDossier architecture is pivoted to deliver a **sovereign, auditable skill lifecycle** for regulated domains.

Primary architecture objective:

- turn procedural expertise into portable skill artifacts,
- validate and version those artifacts with compliance evidence,
- bridge them into external agent ecosystems,
- execute with controlled data access via MCP.

The legacy prompt optimization engine remains as an internal quality subsystem.

---

## 2. Layered Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          User Interfaces                           │
│                     (CLI + SDK Integrations)                       │
├─────────────────────────────────────────────────────────────────────┤
│                     Skill Lifecycle Orchestration                  │
│       (init, validate, test, release, export, drift checks)       │
├───────────────┬──────────────────┬──────────────────────────────────┤
│ Skill Domain  │ Compliance Layer │ Interop Bridge                   │
│ (Skill Packs) │ (Evidence Bundles│ (.mdc/.vibe Export + Validation) │
│               │ + Policy Gates)  │                                  │
├───────────────┴──────────────────┴──────────────────────────────────┤
│                          MCP Integration                            │
│      (Tool contracts, policy enforcement, connector adapters)       │
├─────────────────────────────────────────────────────────────────────┤
│             Quality and Evaluation Services (Shared)                │
│   (staged evaluators, benchmark gates, drift regression harness)    │
├─────────────────────────────────────────────────────────────────────┤
│                 Infrastructure and Persistence                       │
│    (config, logging, run history, artifact storage, HTTP client)    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Core Architectural Modules

## 3.1 Skill Domain Module

Responsibilities:

- Skill pack schema and metadata model
- Skill content validation (`SKILL.md` contract)
- Versioning and immutable release manifests

Key abstractions:

- `SkillPack`
- `SkillManifest`
- `SkillValidator`
- `SkillCatalog`

## 3.2 Compliance Evidence Module

Responsibilities:

- Execute skill tests and collect outcomes
- Generate evidence bundles (scores, traces, policy checks)
- Enforce mandatory release-gate artifacts

Key abstractions:

- `EvidenceBundle`
- `ComplianceGate`
- `PolicyCheck`
- `ReleaseDecision`

## 3.3 Interoperability Bridge Module

Responsibilities:

- Export skill packs to `.mdc` and `.vibe`
- Validate bridge schema compatibility
- Verify round-trip integrity for supported formats

Key abstractions:

- `SkillExporter`
- `SkillImporter`
- `BridgeContractTest`
- `FormatVersionPolicy`

## 3.4 MCP Integration Module

Responsibilities:

- Expose MCP server-compatible tool interfaces
- Manage connector adapters (local PostgreSQL, optional Notion)
- Apply tool-level policy enforcement and audit logging

Key abstractions:

- `McpToolRegistry`
- `ConnectorAdapter`
- `AccessPolicyEngine`
- `McpAuditLogger`

## 3.5 Quality and Drift Module (Reused + Extended)

Responsibilities:

- Reuse staged evaluator pipelines
- Run benchmark and regression suites for skills
- Detect model capability drift and trigger remediation workflow

Key abstractions:

- `RegressionSuite`
- `DriftMonitor`
- `CapabilityMatrix`
- `RemediationPlanner`

---

## 4. Data Flows

## 4.1 Skill Authoring to Release

```
Author Skill Pack
      │
      ▼
Validate Structure + Metadata
      │
      ▼
Run Skill Tests + Evaluator Pipelines
      │
      ▼
Generate Evidence Bundle
      │
      ▼
Policy/Compliance Gate
      │
      ├── fail ──► remediation workflow
      │
      └── pass ──► versioned release artifact
```

## 4.2 Bridge Export Flow

```
Released Skill Pack
      │
      ▼
Select Target Format (.mdc/.vibe)
      │
      ▼
Transform + Validate Schema
      │
      ▼
Round-Trip Contract Test
      │
      ├── fail ──► compatibility issue report
      │
      └── pass ──► publish bridge artifact
```

## 4.3 Drift Management Flow

```
Scheduled or Triggered Regression Run
      │
      ▼
Cross-Model Evaluation
      │
      ▼
Compare Against Capability Matrix Thresholds
      │
      ├── within threshold ──► keep active release
      │
      └── degraded ──► remediation plan (rewrite/re-optimize/retest)
```

---

## 5. Architectural Decisions

## 5.1 Markdown-first artifacts as primary product object

Rationale:

- Locally governable and inspectable by enterprise controls
- Tool-agnostic and portable
- Lower operational friction than platform-only workflows

Consequence:

- Internal models and APIs exist to support artifact lifecycle, not replace artifact transparency.

## 5.2 Optimization as subsystem, not product core

Rationale:

- Current validation shows selective gains but inconsistent lift and high runtime cost.
- Differentiation is stronger in compliance, interoperability, and sovereignty.

Consequence:

- Search-method expansion is behind evidence gates and no longer drives roadmap order.

## 5.3 Policy-gated MCP integration

Rationale:

- Regulated deployments need controlled access and auditable actions.

Consequence:

- Every connector invocation is policy-scoped and logged.

---

## 6. Target Package Structure (Incremental)

```
src/SkillDossier/
├── cli.py
├── core/
│   ├── skill.py                # SkillPack, manifest, metadata models
│   ├── compliance.py           # Evidence and release gate models
│   ├── bridge.py               # Export/import contracts
│   ├── drift.py                # Capability matrix and drift events
│   └── protocols.py            # Protocols for validators/exporters/connectors
├── skills/
│   ├── validator.py            # Skill structure/content validation
│   ├── catalog.py              # Registry operations
│   └── packaging.py            # Versioned artifact assembly
├── compliance/
│   ├── runner.py               # Evidence generation pipeline
│   ├── policies.py             # Compliance gate checks
│   └── reports.py              # Exportable compliance reports
├── bridge/
│   ├── mdc.py                  # `.mdc` exporter/importer
│   ├── vibe.py                 # `.vibe` exporter/importer
│   └── contracts.py            # Round-trip schema tests
├── mcp/
│   ├── server.py               # MCP server entry point
│   ├── policies.py             # MCP access policies
│   └── connectors/
│       ├── postgres_local.py
│       └── notion.py
├── quality/
│   ├── regressions.py          # Cross-model regression orchestration
│   ├── drift_monitor.py        # Degradation detection
│   └── capability_matrix.py    # Per-model skill compatibility tracking
├── evaluators/                 # Reused staged evaluator stack
├── strategies/                 # Reused optimization internals (supporting)
└── llm/
```

The structure is aspirational and should be implemented incrementally in roadmap order.

---

## 7. Security and Governance Boundaries

1. Skill content and evidence are immutable per release version.
2. Sensitive connector usage requires explicit policy grants.
3. Audit logs are mandatory for test and MCP execution paths.
4. Zero-retention operational mode must be available where connectors and models support it.

---

## 8. Migration Guidance From Existing Architecture

### 8.1 Reuse

- Existing evaluator pipelines
- Existing diagnostics/history patterns
- Existing optimization engine as remediation utility

### 8.2 Refactor

- CLI command grouping around skill lifecycle (`skill`, `compliance`, `bridge`, `mcp`)
- Existing benchmark flow into release-grade regression suites

### 8.3 Defer

- Additional generic optimization strategies until post-pivot adoption evidence exists

---

## 9. Open Technical Questions

1. Canonical metadata schema for Swiss-sector policy tags (banking vs medtech legal constraints).
2. Minimum viable evidence bundle contract for EU AI Act alignment in mixed Swiss/EU operations.
3. Connector hardening strategy for multi-tenant deployments.

These must be resolved before completion of Phase C.

---

## 10. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 2.0.0 | 2026-03-25 | GitHub Copilot | Replaced generic optimizer-centered architecture with sovereign skill lifecycle architecture, bridge, compliance, and MCP modules. |
| 1.0.0 | 2026-03-06 | Initial | Original layered architecture for generic prompt optimization. |

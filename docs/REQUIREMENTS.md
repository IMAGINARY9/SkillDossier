# SkillDossier — Requirements Specification

> **Version:** 2.0.0  
> **Status:** Active (Post-Pivot)  
> **Last Updated:** 2026-03-25  
> **Authoritative Source:** This document is the source of truth for product and system requirements.

---

## 1. Overview

SkillDossier is a **Swiss Sovereign Precision AI enablement platform** focused on producing and operating standardized, auditable agent skill artifacts for regulated workflows.

The product is no longer defined primarily as a generic prompt optimizer. Optimization is a supporting subsystem used for skill hardening and drift remediation.

---

## 2. Functional Requirements

## 2.1 Skill Registry and Packaging

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-001 | Create and manage `agentskills.io`-compatible skill folders with `SKILL.md` and metadata | Must | A |
| FR-002 | Validate skill structure, metadata, and required sections via CLI | Must | A |
| FR-003 | Support versioned skill artifacts with immutable release manifests | Must | A |
| FR-004 | Provide Swiss-domain starter skill packs (Banking, Pharma/MedTech, Legal) | Must | A |
| FR-005 | Support procedural playbooks (checklists, routing policies, evidence steps) as first-class skill content | Must | A |

## 2.2 Compliance and Evidence Generation

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-020 | Generate model-card-compatible documentation per skill release | Must | A |
| FR-021 | Persist skill test evidence and regression traces for audit | Must | A |
| FR-022 | Attach evaluator contracts and scoring policies to each skill | Must | A |
| FR-023 | Support retention-policy metadata and zero-retention runtime modes where applicable | Must | C |
| FR-024 | Export compliance bundles (skill + tests + evidence + metadata) for external review | Should | C |

## 2.3 Interoperability and Skill Bridge

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-040 | Export SkillDossier skills to `.mdc` format | Must | B |
| FR-041 | Export SkillDossier skills to `.vibe` format | Must | B |
| FR-042 | Validate round-trip integrity of exported/imported skills | Must | B |
| FR-043 | Provide compatibility checks against supported agent environments | Should | B |
| FR-044 | Maintain schema versioning and migration utilities for bridge formats | Should | D |

## 2.4 MCP Connector and Data Access

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-060 | Provide MCP server integration for skill execution with external tools | Must | C |
| FR-061 | Support local PostgreSQL connector under policy-controlled access | Must | C |
| FR-062 | Support optional Notion connector for non-sensitive workflow integration | Could | C |
| FR-063 | Support tool-level allow/deny policy enforcement | Must | C |
| FR-064 | Provide full audit log for MCP tool invocations | Must | C |

## 2.5 Optimization and Quality Engine (Supporting Capability)

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-080 | Preserve evolutionary optimization for internal skill hardening workflows | Must | D |
| FR-081 | Reuse staged evaluator pipelines for structured-output skill regression tests | Must | D |
| FR-082 | Provide drift-triggered re-optimization recommendations per skill | Should | D |
| FR-083 | Keep additional search methods behind explicit benchmark evidence gates | Could | D |

## 2.6 Anti-Obsolescence and Drift Management

| ID | Requirement | Priority | Target Phase |
|----|-------------|----------|--------------|
| FR-100 | Run cross-model regression checks before every skill release | Must | D |
| FR-101 | Maintain a capability compatibility matrix by model family and skill version | Must | D |
| FR-102 | Alert when model updates degrade critical skill outcomes beyond threshold | Must | D |
| FR-103 | Support automated remediation workflow (retest, rewrite suggestion, re-optimize) | Should | D |
| FR-104 | Record degradation incidents and mitigation actions for auditability | Must | D |

---

## 3. Non-Functional Requirements

## 3.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-001 | Skill validation execution time | < 5 seconds for a single skill package under local execution |
| NFR-002 | Export operation time per skill (`.mdc` or `.vibe`) | < 3 seconds on standard developer hardware |
| NFR-003 | MCP invocation overhead introduced by SkillDossier layer | < 10% over direct connector invocation |
| NFR-004 | Drift regression pipeline runtime budget for release check | configurable, default <= 30 minutes per critical skill suite |

## 3.2 Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-010 | Deterministic validation results for identical input artifacts | Required |
| NFR-011 | Graceful handling of connector or model endpoint failures | Required |
| NFR-012 | Reproducible evidence bundles with traceable run identifiers | Required |
| NFR-013 | No release without complete mandatory compliance metadata | Required |

## 3.3 Security and Governance

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-020 | Zero-retention mode support for sensitive workflows | Required |
| NFR-021 | Policy-enforced connector access controls | Required |
| NFR-022 | Auditable logs for all skill test and MCP tool events | Required |
| NFR-023 | No hard dependency on non-sovereign managed services for core workflows | Required |

## 3.4 Maintainability and Portability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-030 | Python 3.10+ support | Required |
| NFR-031 | Cross-platform developer workflow (Windows, Linux, macOS) | Required |
| NFR-032 | Typed public APIs and documented extension interfaces | Required |
| NFR-033 | Documentation updated in lockstep with requirement changes | Required |

---

## 4. Constraints

| ID | Constraint |
|----|------------|
| C-001 | Must preserve compatibility with local/offline execution for regulated environments |
| C-002 | Must support OpenAI-compatible endpoints but avoid vendor lock-in |
| C-003 | Skill artifacts must remain human-reviewable text files |
| C-004 | Configuration must remain file-driven and auditable |
| C-005 | Product claims must be backed by reproducible benchmarks and evidence bundles |

---

## 5. Explicit De-Scopes (Near-Term)

1. Standalone web UI as primary delivery surface.
2. Feature-led expansion of generic optimization algorithms without proven customer pull.
3. Broad non-vertical template libraries lacking compliance or procedural framing.

---

## 6. Assumptions

1. Users operate in regulated or governance-sensitive workflows where auditability matters.
2. Teams require interoperability with existing agent tooling rather than a new isolated platform.
3. At least one supported model endpoint is available in customer environments (local and/or hosted).
4. Domain experts can curate procedural skill content with engineering support.

---

## 7. Dependencies

| Dependency | Purpose | Status |
|------------|---------|--------|
| `pydantic` | Validation and schema models | Required |
| `typer` | CLI surface for skill workflows | Required |
| `pyyaml` | Config and metadata parsing | Required |
| `httpx` | Connector/client transport | Required |
| Existing evaluator pipeline modules | Skill regression and evidence scoring | Reused |
| MCP-compatible runtime integration | Controlled external tool execution | Planned |

---

## 8. Glossary

| Term | Definition |
|------|------------|
| Skill Pack | A versioned folder containing `SKILL.md`, metadata, tests, and evidence references |
| Skill Bridge | Export/import layer between SkillDossier and external skill formats (`.mdc`, `.vibe`) |
| Evidence Bundle | Audit package containing tests, outputs, scores, and release metadata |
| Capability Drift | Behavior degradation in a skill caused by model/version updates |
| Sovereign Mode | Deployment and runtime posture minimizing foreign dependency and retention exposure |

---

## 9. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 2.0.0 | 2026-03-25 | GitHub Copilot | Rewrote requirements for Swiss sovereign skill strategy, interoperability, compliance evidence, and anti-obsolescence controls. |
| 1.0.0 | 2026-03-06 | Initial | Document created for generic optimization roadmap. |

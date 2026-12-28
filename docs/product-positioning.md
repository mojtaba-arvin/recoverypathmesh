# RecoveryPathMesh Product Positioning

**Status: candidate. Product readiness, clinical implementation, patient-data processing, and deployment remain DEFERRED. The name is provisional and is not legally or commercially cleared.**

## One-sentence concept

RecoveryPathMesh is a proposed adaptive exercise and rehabilitation-support concept spanning home, gym, and outdoor settings. Its intended direction is movement-informed progress tracking and exercise-program adaptation, with qualified clinician oversight wherever rehabilitation or patient care is involved. This describes a candidate concept, not implemented or clinically validated functionality.

## Problem hypothesis

The current hypothesis is that people may need support to track exercise progress and adapt programs across different settings. The repository does not contain validated evidence for distinct users, buyers, care providers, observed workflows, clinical outcomes, or a differentiated solution. This hypothesis must not be presented as demonstrated need or clinical benefit.

## Proposed scope — not implemented

The concept under consideration is limited to:

- Movement-informed progress tracking across home, gym, and outdoor settings.
- Support for adapting exercise programs as progress and context change.
- Qualified clinician oversight wherever rehabilitation or patient care is involved.

These are proposed boundaries only. No movement model, exercise-plan adaptation engine, sensor integration, patient-monitoring workflow, or clinician-review workflow is implemented or verified.

The boundary between general exercise support and clinical prescription remains **OPEN**. No exercise prescription is implemented or authorized by this repository. Any future program adaptation that could affect rehabilitation or patient care requires a clinically reviewed intended-purpose statement, qualified clinical/safety review, contraindications, escalation rules, human oversight, and override behavior before implementation.

## Current evidence state

| Decision or evidence area | Current status | What is still required |
|---|---|---|
| Accountable product owner | OPEN | Named owner and explicit maintenance commitment |
| Qualified clinical and safety reviewers | OPEN | Named reviewers with appropriate scope and authority |
| Users, buyers, and workflows | OPEN | Direct evidence of distinct users/buyers and validated workflows across the proposed settings |
| Product non-overlap | OPEN | Evidence-backed boundary against HomePhysioCoachMesh and existing prescribed home-exercise workflows |
| Intended purpose and clinical boundary | OPEN | Clinically reviewed purpose, contraindications, escalation, human oversight, and override rules |
| Jurisdictions and regulatory applicability | OPEN | Assessment of medical-device and health-data obligations in each target jurisdiction |
| Health-data rights and privacy | OPEN | Data ownership, lawful basis/consent where applicable, sensitivity classification, privacy, security, access, tenant isolation, retention/deletion, and audit controls |
| Validation and safety evidence | OPEN | Ethically sourced, permissioned data; clinically meaningful outcomes; subgroup/error analysis; reproducible evaluation; and safety testing |
| Deployment and operations | OPEN | Approved deployment, monitoring, incident response, support, and maintenance model |
| Product naming | PROVISIONAL | Legal and commercial clearance before package or product publication |

The authoritative readiness gates and deferred decision are maintained in [Product Readiness](PRODUCT-READINESS.md). OPEN means evidence has not been established in this repository; it is not a pass.

## Candidate shared dependencies

The planning record identifies `learning-assessment-engine`, `ai-evaluation-model-operations-toolkit`, and `health-longitudinal-record-interop-pack` as candidate shared dependencies. Verify ownership, contracts, permitted data, security, and operational status before any integration; no availability is assumed.

## Explicit non-claims and use boundary

The repository is a prepared engineering foundation, not a working exercise or rehabilitation service. It currently has no validated clinical protocol, medical-device determination, patient dataset, sensor integration, or outcome evidence connected.

Do not claim diagnosis, treatment, exercise prescription, triage, patient monitoring, clinical decision support, clinical effectiveness, safety, regulatory conformity, or medical-device status. Do not use this repository or a future prototype to make real clinical decisions or to prescribe, change, or approve exercise programs for patients.

Do not commit real patient or health data, credentials, or private records to this public repository. Use synthetic material only until lawful data access, consent where applicable, privacy/security controls, and an approved validation-data process are evidenced.

## Relationship to this repository's engineering baseline

This repository also contains the inherited GitHub Repository Bootstrap engineering and operating foundation. Its template-adoption, maintenance, command, Pending Work, and Gateway documentation describes repository infrastructure; it is not RecoveryPathMesh product functionality.

- [Product readiness gates](PRODUCT-READINESS.md) are the source of truth for the DEFER disposition and required evidence.
- [Project Execution Specification](EXECUTION-SPECIFICATION.md) remains a DRAFT scaffold; its OPEN fields are not commitments.
- [Bootstrap project positioning and repository metadata](project-positioning.md) describes GitHub Repository Bootstrap, not RecoveryPathMesh.

## Go/no-go rule

RecoveryPathMesh remains **NO-GO for clinical/product implementation, patient-data processing, deployment, and public clinical/safety claims** until the readiness gates have inspectable evidence and an accountable owner records an explicit decision. Documentation of a proposal, a green repository CI run, or the presence of Bootstrap engineering workflows does not satisfy those gates.

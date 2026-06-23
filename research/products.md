# Product And Design Patterns Around Ontology

## Pattern 1: Ontology As Enterprise Operating Model

Examples:

- Palantir Foundry / AIP-style ontology
- TrustGraph context graph
- enterprise knowledge graph platforms

Design:

- Ontology defines business objects, relations, events, states, actions, and permissions.
- Applications and agents operate on ontology objects instead of raw tables.
- Business users see meaningful concepts rather than database schema.

Approval-system translation:

- Objects: applicant, organization, matter, material, policy clause, approval item, reviewer, department, risk, decision.
- Relations: submitted, requires, satisfies, conflicts_with, reviewed_by, escalated_to, approved_under, rejected_for.
- Actions: request_material, validate_material, recommend_approval, approve, reject, escalate, revoke.

## Pattern 2: Ontology Workbench / Studio

Examples:

- Protege
- WebProtege
- OrionBelt Ontology Builder

Design:

- Domain experts can author classes, relations, constraints, labels, synonyms, and examples.
- Engineers can export RDF/OWL/TTL/JSON-LD.
- Reviewers can inspect graph structure visually.

Approval-system translation:

- Build an approval ontology studio:
  - manage policy clauses
  - define materials and evidence requirements
  - edit SHACL checks
  - preview validation failures
  - publish versioned ontology packages

## Pattern 3: Agent Memory / Context Graph

Examples:

- TrustGraph
- Cortex
- ontology-aware memory prototypes

Design:

- Agent memory is not a bag of chat logs.
- Facts are typed, related, queryable, and versioned.
- Agents can retrieve graph neighborhoods and provenance.

Approval-system translation:

- Each approval case has a case graph.
- Every fact has source, timestamp, extraction method, confidence, and reviewer status.
- Agents retrieve only relevant facts and policy paths.

## Pattern 4: Governed Action Layer

Examples:

- Operational Semantics Lab
- Agent Swarm
- Palantir-style action governance

Design:

- Agents may propose actions.
- Policy and approval gates decide whether an action can execute.
- Every action has actor, input, policy basis, evidence, and audit trace.

Approval-system translation:

- Low-risk cases may auto-pass after deterministic validation.
- Medium-risk cases get agent recommendation plus reviewer confirmation.
- High-risk cases require multi-party approval or escalation.

## Pattern 5: Ontology-Guided Extraction

Examples:

- OntoGPT
- ODKE+ style research

Design:

- LLM extracts facts into ontology-defined classes and relations.
- Output is validated against shapes and constraints.
- Extraction errors become review tasks.

Approval-system translation:

- Extract material facts from uploaded documents.
- Normalize entities and concepts.
- Produce structured evidence graph.
- Let SHACL and policy rules decide completeness.

## Product Opportunity Map

| Product idea | Target user | Core ontology value |
| --- | --- | --- |
| Approval ontology studio | policy experts / admins | edit approval concepts and constraints |
| Case graph viewer | reviewers | inspect applicant, materials, policy evidence |
| Missing-material explainer | applicants / clerks | explain failed requirements from shapes |
| Agent approval cockpit | managers | review recommendations, risks, evidence |
| Policy impact analyzer | policy teams | compare ontology versions and affected cases |
| Cross-department vocabulary mapper | platform team | align form fields, policy terms, APIs |


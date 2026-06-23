# Ontology-Driven Intelligent Approval Blueprint

## Goal

Create an approval system where ontology defines the domain, policy shapes define deterministic constraints, agents extract and recommend, and governed action gates decide what can be executed.

## Core Modules

### 1. Approval Ontology

Defines:

- `Applicant`
- `Organization`
- `ApprovalMatter`
- `ApprovalItem`
- `Material`
- `Evidence`
- `PolicyClause`
- `Requirement`
- `Decision`
- `Reviewer`
- `Department`
- `Risk`
- `Action`
- `AuditEvent`

Key relations:

- `submits`
- `requiresMaterial`
- `satisfiesRequirement`
- `derivedFrom`
- `reviewedBy`
- `approvedUnder`
- `rejectedFor`
- `escalatedTo`
- `hasRisk`
- `executesAction`

### 2. Shape And Policy Layer

Use SHACL for:

- required materials
- required fields
- datatype checks
- cardinality checks
- deadline checks
- jurisdiction-specific variants
- cross-field constraints

Use policy rules for:

- risk scoring
- reviewer routing
- escalation
- conflict of interest
- threshold-based human approval
- action authorization

### 3. Extraction Agents

Agents read:

- application forms
- uploaded PDFs/images
- policy documents
- legacy database records
- external registry records

Agents output:

- normalized RDF/JSON-LD facts
- source citations
- extraction confidence
- unresolved fields
- contradiction candidates

### 4. Deterministic Validation

Pipeline:

```text
extracted facts
  -> RDF graph
  -> SHACL validation
  -> policy/risk evaluation
  -> validation report
```

Important rule:

The LLM may explain validation results, but deterministic validators produce the authoritative pass/fail status.

### 5. Recommendation Agent

Inputs:

- case graph
- failed and passed shapes
- policy clauses
- risk report
- historical precedents if available

Outputs:

- recommend approve / reject / request_material / escalate
- evidence graph paths
- reviewer-facing rationale
- applicant-facing explanation

### 6. Governed Action Gateway

Every action must include:

- actor
- target case
- proposed action
- action payload
- policy basis
- evidence links
- validation status
- approval status

Execution rule:

```text
execute(action) only if:
  action schema is valid
  required evidence exists
  SHACL validation passes or allowed exception exists
  policy authorization passes
  required human approval is present
  audit event can be written
```

### 7. Audit And Provenance Graph

Track:

- source document
- extraction version
- ontology version
- shape version
- policy version
- agent prompt/model/tool version
- reviewer identity
- action payload hash
- decision timestamp

## Minimum Viable Prototype

1. Choose one approval matter.
2. Model 10-20 core classes and relations.
3. Encode 5-10 SHACL shapes for required materials and fields.
4. Build a document-to-facts extraction prompt or script.
5. Validate extracted case graph.
6. Generate a reviewer recommendation from graph evidence.
7. Require manual approval before final state change.
8. Write an audit event for every proposed and executed action.

## Suggested Tech Stack

Python-first:

- RDFLib for RDF graph operations
- pySHACL for validation
- FastAPI for API
- SQLite/PostgreSQL for action/audit persistence
- Neo4j or RDF store for graph exploration if needed
- LangGraph/CrewAI/AutoGen/Symbio-style runtime for agent workflows

Java-first:

- Apache Jena
- Fuseki
- Jena SHACL
- Spring Boot

## Reuse Targets From Research

- Operational Semantics Lab: governed action and approval graph ideas
- TrustGraph: graph-first context and agent memory
- OrionBelt / Protege: ontology authoring UI ideas
- OntoGPT / ODKE+ style extraction: ontology-guided material extraction
- Symbio / Hephaestus / Agent Swarm: workflow, routing, HITL, and security gate ideas


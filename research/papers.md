# Recent Paper Directions

Scope: recent papers and research directions found or rechecked around 2025-06-23 to 2026-06-23. Some items are preprints, so treat claims as research signals rather than production evidence.

## Ontology As Executable Constraint Layer

### Ontology-to-tools compilation for executable semantic constraint enforcement in LLM agents

- URL: https://arxiv.org/abs/2602.03439
- Date: 2026
- Core idea:
  - Compile ontology into tools or constrained interfaces that LLM agents must use.
  - Enforce semantic constraints at action time, not only in prompts.
- Why it matters:
  - This is directly relevant to intelligent approval.
  - Instead of asking an LLM to "follow policy", expose only policy-aware tools that validate candidate actions before execution.
- Approval-system application:
  - Generate or maintain tool schemas from approval ontology.
  - Validate every proposed approval, rejection, escalation, or missing-material request against semantic constraints.

## Ontology-Guided Knowledge Graph Construction

### ODKE+ style ontology-guided LLM KG construction

- Representative URL: https://arxiv.org/abs/2509.04696
- Date: 2025
- Core idea:
  - Use ontology to guide LLM extraction and knowledge graph construction.
  - Ontology supplies classes, relations, constraints, and normalization targets.
- Why it matters:
  - Approval depends on extracting structured facts from unstructured policies and submitted materials.
  - Ontology-guided extraction is less free-form than generic RAG.
- Approval-system application:
  - Extract applicant, matter, material, license, qualification, time, location, risk, and exception facts.
  - Feed extracted facts into SHACL and policy checks.

## Ontology Matching / Alignment With Agents

### Agent-OM and related LLM-agent ontology matching

- Project URL: https://github.com/qzc438/ontology-llm
- Core idea:
  - Use LLM agents to match or align concepts across ontologies.
- Why it matters:
  - Enterprise approval systems often have multiple vocabularies: policy terms, form fields, legacy database fields, API objects, and user-facing labels.
- Approval-system application:
  - Map policy clauses to form fields.
  - Map jurisdiction-specific approval terms into a shared upper ontology.
  - Align imported department ontologies.

## Ontology-Guided RAG

Common direction found across 2025-2026 work:

- Use ontology as retrieval schema.
- Retrieve by semantic class/relation rather than only vector similarity.
- Validate generated answers against graph constraints.
- Return citations and graph paths as evidence.

Approval-system application:

- Policy Q&A should cite policy clauses and graph evidence.
- Approval recommendations should cite which material satisfied which condition.
- Missing-material explanations should be generated from failed SHACL shapes and policy graph paths.

## Research Gap

The most important gap is not "can an LLM read policy". The gap is:

```text
Can an LLM propose an action that is executable only when ontology constraints,
policy checks, evidence requirements, approval gates, and audit requirements pass?
```

This is the research-to-product bridge for intelligent approval.


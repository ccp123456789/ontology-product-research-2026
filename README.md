# Ontology Product Research 2026

Last updated: 2026-06-23

This repository tracks recent ontology-centered products, open-source projects, and papers from the last year window: 2025-06-23 to 2026-06-23.

The research focus is practical: how ontology can drive products and agents, especially intelligent approval, governed actions, policy evaluation, semantic memory, RAG, and enterprise knowledge operations.

## Executive Takeaways

1. Ontology is becoming an execution layer, not only a modeling artifact.
   Recent projects increasingly use ontology to route agents, validate actions, constrain writes, shape tool schemas, and provide explainable audit trails.

2. The strongest product pattern is "ontology + governed action".
   This is visible in Palantir-style operational platforms, policy/approval prototypes, and enterprise agent frameworks. The ontology defines objects, relations, roles, actions, permissions, evidence, and state transitions.

3. The most relevant intelligent approval architecture is compositional.
   There is no single mature open-source "ontology-driven intelligent approval" product. The practical stack combines RDF/OWL/SHACL, a policy engine, an agent workflow runtime, human approval gates, and immutable provenance.

4. Recent open-source energy is split across two areas.
   Mature ontology tooling remains in Protege, WebProtege, Apache Jena, RDFLib, pySHACL, and related semantic-web infrastructure. Newer agent projects use ontology more loosely as memory, routing, safety, or business-context structure.

5. For approval systems, SHACL and policy graphs are more immediately useful than pure OWL reasoning.
   OWL is strong for class hierarchy and inference. SHACL is stronger for field completeness, cardinality, document requirements, cross-field constraints, and actionable validation reports.

## Research Files

- [Projects](research/projects.md): curated open-source projects and what to borrow from each.
- [Papers](research/papers.md): recent papers and research directions.
- [Products](research/products.md): product/design patterns around ontology.
- [Intelligent Approval Blueprint](blueprints/ontology-driven-approval.md): reference architecture for an ontology-driven approval system.
- [Catalog](data/catalog.yml): machine-readable source catalog.

## Best Current Signals

| Area | Best references | Why it matters |
| --- | --- | --- |
| Enterprise ontology product | Palantir Foundry/AIP, TrustGraph | Ontology as operational object/action layer |
| Ontology workbench | Protege, WebProtege, OrionBelt | Ontology authoring, review, visualization, imports |
| Agent governance | Operational Semantics Lab, Agent Swarm, Symbio, Hephaestus | Policy, approval, provenance, human-in-the-loop gates |
| Agent memory/context | TrustGraph, Cortex, ontology-aware memory projects | Structured memory beats loose vector-only memory |
| KG/RAG extraction | OntoGPT, ODKE+ style papers, ontology-guided extraction | Converts policy and materials into validated facts |
| Validation | pySHACL, Apache Jena SHACL, SHACL-AF patterns | Deterministic checks before model-generated decisions |

## Recommended Direction For Intelligent Approval

Build around this flow:

```text
policy documents / forms / attachments
  -> ontology-guided extraction
  -> applicant / matter / material instance graph
  -> SHACL + policy checks
  -> agent recommendation with evidence links
  -> human approval gate for high-risk actions
  -> signed action execution
  -> provenance / audit graph
```

The key design decision is to make the LLM propose structured facts and actions, while the ontology, SHACL constraints, policy rules, and approval gate decide whether those actions are executable.


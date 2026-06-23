# Recent Ontology-Related Projects

Scope: projects discovered or rechecked on 2026-06-23, emphasizing repositories active in the 2025-06-23 to 2026-06-23 window.

## Highest Relevance

### TrustGraph

- URL: https://github.com/trustgraph-ai/trustgraph
- Type: open-source AI infrastructure / context graph / knowledge graph platform
- Language: Python
- Signal: high stars, active in 2026, topics include RDF, OWL, SHACL, SPARQL, agents, context graph, neuro-symbolic AI
- Useful ideas:
  - Treat graph context as reusable agent memory.
  - Combine ontology, RDF, SHACL, SPARQL, and agent runtime concerns.
  - Position ontology as a context-distribution layer for multiple agents.
- Approval-system relevance:
  - Can inspire shared case context and policy context for approval agents.
  - Good reference for graph-first context design.

### Operational Semantics Lab

- URL: https://github.com/rmax-ai/operational-semantics-lab
- Type: governed knowledge layer for enterprise agents
- Language: Python
- Signal: small but conceptually very relevant; explicitly covers ontology, policy, approval, and provenance
- Useful ideas:
  - Model actors, roles, actions, evidence, approval, audit, and policy in one graph.
  - Separate read, proposed write, and executed write.
  - Require policy and approval checks before state-changing actions.
- Approval-system relevance:
  - The closest match to ontology-driven intelligent approval.
  - Strong reference for approval graph schema and action gateway.

### Symbio

- URL: https://github.com/854875058/Symbio
- Type: multi-agent orchestration framework
- Language: Python
- Signal: recent 2026 repo with strong traction and Chinese/English positioning around DAG, ontology memory, HITL, MCP, observability, and safety
- Useful ideas:
  - Dynamic DAG for multi-agent workflows.
  - HITL approval gates.
  - Ontology-like memory graph and neuro-symbolic safety claims.
  - Observability for long-running agent workflows.
- Approval-system relevance:
  - Useful for workflow runtime and human intervention design.
  - Needs careful code review before reuse because the project is very new.

### Hephaestus

- URL: https://github.com/agentlas-ai/Hephaestus
- Type: local-first agent OS / meta-agent builder
- Language: Python
- Signal: recent 2026 repo, active, covers local ontology, memory, security gates, A2A routing
- Useful ideas:
  - Agent routing through a local ontology.
  - Security gates in the agent operating layer.
  - Local-first agent control plane.
- Approval-system relevance:
  - Good inspiration for how approval agents, policy agents, evidence agents, and execution agents can be registered and routed.

### Agent Swarm

- URL: https://github.com/VIVEHACKER/agent-swarm
- Type: lightweight agent orchestration engine
- Language: Python
- Signal: small repo, directly mentions ontology routing and human approval gates
- Useful ideas:
  - Parallel DAG execution.
  - Human approval gates.
  - Ontology-based routing.
- Approval-system relevance:
  - Good concept reference for small approval-flow prototypes.
  - Low maturity signal; validate before adopting.

### Cortex

- URL: https://github.com/abbacusgroup/Cortex
- Type: ontology-driven knowledge system / agent memory
- Language: Python
- Signal: recent 2026 repo; OWL-RL reasoning, SPARQL graph, SQLite, MCP tools
- Useful ideas:
  - Persistent RDF/OWL graph plus local relational storage.
  - MCP tools exposing ontology-backed memory to agents.
  - OWL-RL reasoning as a bounded, practical inference layer.
- Approval-system relevance:
  - Strong reference for agent memory and traceable facts.

### Tomphere Ontology Agent

- URL: https://github.com/tomphere/ontology-agent
- Type: ontology-driven KG synchronization and LLM agent workbench
- Language: Python
- Signal: 2026 repo; FastAPI, React, Neo4j, RDF/OWL, natural-language graph QA
- Useful ideas:
  - Combine RDF/OWL semantic model with Neo4j graph UX.
  - Provide natural-language graph QA over ontology-backed data.
- Approval-system relevance:
  - Useful for approval reviewers querying case facts and policy graph.

### OrionBelt Ontology Builder

- URL: https://github.com/ralforion/orionbelt-ontology-builder
- Type: browser ontology workbench
- Language: Python / Streamlit
- Signal: created 2025-11, active 2026, practical OWL/SKOS builder
- Useful ideas:
  - Browser-based ontology authoring as a Protege alternative.
  - Bulk operations, OWL-RL reasoning, imports, graph visualization.
  - Streamlit as a quick ontology administration UI.
- Approval-system relevance:
  - Good reference for a lightweight "policy/ontology studio" for domain experts.

### OntologyEX

- URL: https://github.com/New1Direction/OntologyEX
- Type: agent ontology kit
- Language: HTML / docs
- Signal: recent 2026 repo, archived, but useful framing
- Useful ideas:
  - Four-layer ontology: upper, domain, task, application.
  - Use ontology to make agents understand business context before acting.
- Approval-system relevance:
  - The four-layer model maps well to approval: generic process ontology, domain ontology, task ontology, implementation/API ontology.

## Mature Infrastructure Worth Keeping

### Protege / WebProtege

- Protege: https://github.com/protegeproject/protege
- WebProtege: https://github.com/protegeproject/webprotege
- Use for ontology authoring, review, and collaboration.
- Relevance: strong tool references, even if not "new" projects.

### RDFLib / pySHACL

- RDFLib: https://github.com/RDFLib/rdflib
- pySHACL: https://github.com/RDFLib/pySHACL
- Use for Python RDF graph manipulation and SHACL validation.
- Relevance: practical validation layer for approval requirements.

### Apache Jena

- URL: https://github.com/apache/jena
- Use for Java RDF/SPARQL/SHACL/Fuseki stacks.
- Relevance: better fit for enterprise Java deployments.

### OntoGPT

- URL: https://github.com/monarch-initiative/ontogpt
- Use for ontology-grounded extraction from text.
- Relevance: extract facts from policies, application materials, certificates, and attachments into structured graph data.

## Caution

Several 2026 ontology-agent repos have strong descriptions but low stars, small codebases, or limited documentation. Treat them as design signals and prototype references, not production-ready dependencies.


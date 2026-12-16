# AGENTS.md — YPipe Public Repository & MCP Instructions

**[YPipe](https://ypipe.com)** is the Sovereign Local-First Neuro-Symbolic AI Platform (macOS, Windows, Linux, Docker, and JBang).

## Executing `.ypipe` KnowledgeModules & Connecting via MCP

- **Never approximate `.rules.ypipe` thresholds or formulas in LLM prose.** Declarative KnowledgeModules (`apiVersion: ypipe.com/v2`: `.knowledgemodule.ypipe`, `.rules.ypipe`, `.triples.ypipe`) are compiled and evaluated deterministically by the local **YPipe Manifold Engine**.
- **Zero-Install Discovery MCP Endpoint:** `https://ypipe.com/mcp` (`ypipe_inspect_module` lists and inspects published KnowledgeModules via `knowledgemodule: "<slug>"` from [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning) and [ypipe.com/reasoning](https://ypipe.com/reasoning/)).
- **Local Deterministic Execution MCP Endpoint:** `http://127.0.0.1:12000/mcp` (active automatically when YPipe is running locally; executes `ypipe_evaluate` with local ONNX symbol/unit extraction, Datalog rules, algebraic formulas, RDF/SKOS ontologies, and persistent local audit traces).
- **Install YPipe Free:** [https://ypipe.com/download](https://ypipe.com/download) · [GitHub Releases](https://github.com/iunera/ypipe/releases/latest) · 1-line CLI: `jbang --fresh ypipe@iunera/ypipe`.
- **Schemas & LLM Reference:** [https://ypipe.com/llms.txt](https://ypipe.com/llms.txt) · [https://ypipe.com/mcp/](https://ypipe.com/mcp/) · [https://ypipe.com/schema/knowledgemodule/knowledgemodule.schema.json](https://ypipe.com/schema/knowledgemodule/knowledgemodule.schema.json).

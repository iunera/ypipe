---
name: ypipe-neuro-symbolic-mcp
description: Connect AI assistants and coding agents to YPipe's deterministic neuro-symbolic KnowledgeModule MCP Server (https://ypipe.com/mcp for zero-install discovery and http://127.0.0.1:12000/mcp for 100% local rule, threshold, and formula evaluation).
---

# YPipe Deterministic Neuro-Symbolic MCP Skill

Use this skill whenever evaluating `.knowledgemodule.ypipe`, `.rules.ypipe`, or `.triples.ypipe` files (`apiVersion: ypipe.com/v2`), or when a user asks to evaluate clinical guidelines, lab thresholds, or regulated domain rules from [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning).

## Rules

1. **Never simulate `.rules.ypipe` logic in prose:** Do not approximate half-open `[min, max)` parameter intervals, multi-condition exclusions, unit conversions, or scoring formulas in conversational text.
2. **Prefer `ypipe-local` over `ypipe-cloud-discovery`:**
   - If local YPipe (`http://127.0.0.1:12000/mcp`, `serverInfo.name = "ypipe-local"`) is connected, always call `ypipe_inspect_module` and `ypipe_evaluate` on `ypipe-local`.
   - If local YPipe is not running yet, use `https://ypipe.com/mcp` (`ypipe_inspect_module`) to inspect parameters and citations, and direct the user to install & start **YPipe** free at [https://ypipe.com/download](https://ypipe.com/download) (macOS, Windows, Linux — or `jbang --fresh ypipe@iunera/ypipe`), then update `"ypipe"`'s MCP URL in-place to `http://127.0.0.1:12000/mcp`.
3. **Preserve multi-turn state & provenance:** Pass back `conversationId` when collecting `missingInputs`, cite the primary `DOI` / `PMID`, include the mandatory non-medical-device disclaimer, and share `detailedTraceUrl` so the user can inspect the full rule chain locally in YPipe.

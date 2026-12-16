# Accessing YPipe MCP Endpoints via Streamable HTTP (`YPipe MCP Server` vs. `MCP Controller`)

When YPipe runs locally or on-premise, it starts **two distinct Spring Boot services**, each exposing its own Model Context Protocol (`streamable-http`) `/mcp` endpoint for a completely different architectural purpose—plus an optional SSE MCP endpoint for published **SmartPipes** workflows.

This guide explains what each MCP endpoint does, which ports they bind to in Desktop vs. Headless mode, and how to connect external MCP clients (such as Claude Desktop, Claude Code, Cursor, Windsurf, VS Code, LibreChat, or Spring AI).

---

## 🧭 Overview: Which MCP Endpoint Should You Connect To?

```
                    ┌────────────────────────────────────────────────────────────┐
                    │ 1. YPipe Coordinator — KnowledgeModule MCP Server          │
External AI Client ─┼──► http://localhost:12000/mcp   (Headless: :8080/mcp)      │
(Claude, Cursor,    │    serverInfo.name = "ypipe-local"                         │
 VS Code, LibreChat)│    • Deterministic neuro-symbolic KnowledgeModule engine   │
                    │    • Exposes ONLY: ypipe_inspect_module & ypipe_evaluate   │
                    │    • Zero internal/downstream MCP tool leakage             │
                    └────────────────────────────────────────────────────────────┘

                    ┌────────────────────────────────────────────────────────────┐
                    │ 2. YPipe MCP Controller — Downstream MCP Gateway           │
External AI Client ─┼──► http://localhost:12001/mcp   (Headless: :8888/mcp)      │
                    │    serverInfo.name = "ypipe-mcp-controller"                │
                    │    • Polyglot MCP Switchboard (bundled Node, Python/uv,    │
                    │      JBang, and native binaries)                           │
                    │    • Aggregates installed MCP Couplings (<server>_<tool>)  │
                    │    • Exposes catalog & manifest management MCP tools       │
                    └───────────────┬────────────────────────────────────────────┘
                                    │ spawns & governs
                                    ▼
                    ┌────────────────────────────────────────────────────────────┐
                    │ Downstream MCP Servers (Playwright, PostgreSQL, MariaDB,   │
                    │ ClickHouse, chDB, Apache Druid, Neo4j, Filesystem, Email…) │
                    └────────────────────────────────────────────────────────────┘
```

### Side-by-Side Comparison

| Feature | 1. YPipe KnowledgeModule MCP Server (`Coordinator`) | 2. YPipe MCP Controller / Gateway (`mcp-controller`) | 3. SmartPipes Workflow MCP Endpoint *(Optional)* |
| :--- | :--- | :--- | :--- |
| **Default URL (Desktop / UI Mode)** | `http://localhost:12000/mcp` | `http://localhost:12001/mcp` | `http://localhost:12000/v1/smartpipes/mcp/sse` |
| **Default URL (Headless Mode)** | `http://localhost:8080/mcp` | `http://localhost:8888/mcp` | `http://localhost:8080/v1/smartpipes/mcp/sse` |
| **CLI Port Override Flag** | `--server.port=<port>` | `--mcp.port=<port>` | `--server.port=<port>` |
| **Transport Protocol** | Stateless MCP `streamable-http` (`2025-06-18`) | Stateful MCP `streamable-http` (with live `tools/list_changed` notifications) | MCP SSE (`/mcp/sse` + `/mcp/message`) |
| **MCP `serverInfo.name`** | `ypipe-local` *(pairs with `https://ypipe.com/mcp` `ypipe-cloud-discovery`)* | `ypipe-mcp-controller` | SmartPipe flow server |
| **Primary Purpose** | Deterministic neuro-symbolic evaluation of `.knowledgemodule.ypipe` studies (Datalog rules, `[min, max)` intervals, unit conversions, algebraic formulas, RDF/SKOS ontologies) via the local **ypipe Manifold Engine** with zero cloud data egress. | Central **MCP Gateway & Switchboard** aggregating all installed downstream MCP Couplings (with tool filtering, description overrides, and bundled Node.js / Python `uv` / JBang runtimes) plus catalog management tools. | Exposes multi-step visual **SmartPipes** (configured with an `mcp` trigger) as callable MCP tools. |
| **Exposed Tools** | Fixed 2-tool contract:<br>• `ypipe_inspect_module`<br>• `ypipe_evaluate` | • All enabled downstream tools prefixed as `<serverName>_<toolName>` (e.g. `postgres_execute_sql`, `browser_navigate`)<br>• Proxied MCP prompts & `ypipe://<server>/...` resources<br>• Blueprint catalog & registration tools (`listMcpIntegrationBlueprintCatalog`, `instantiateMcpIntegrationBlueprint`, `importMcpManifest`, etc.) | One MCP tool per SmartPipe workflow with an active `mcp` trigger (and `/v1/smartpipes/drafts/mcp/sse` for drafts). |

> [!IMPORTANT]
> **Strict Architectural Separation:**
> YPipe intentionally isolates `Coordinator` (`/mcp` on `:12000` / `:8080`) from `MCP Controller` (`/mcp` on `:12001` / `:8888`). The Coordinator's `/mcp` endpoint **never** leaks your internal database/filesystem MCP Couplings to external assistants, and blocks internal self-registration loops—exposing strictly the deterministic KnowledgeModule evaluation engine (`ypipe_inspect_module` and `ypipe_evaluate`). Conversely, if you want an external client (like LibreChat or Claude Desktop) to use the downstream MCP servers managed by YPipe's bundled polyglot runtimes, connect it to the **MCP Controller** port (`:12001` or `:8888`).

---

## 1. Starting YPipe & Checking Active Ports

You can run YPipe via **JBang** or using the native desktop/server installers from [GitHub Releases](https://github.com/iunera/ypipe/releases):

```bash
# Desktop / UI Mode (defaults: Coordinator = 12000, MCP Controller = 12001)
jbang --fresh ypipe@iunera/ypipe

# Headless Server Mode (defaults: Coordinator = 8080, MCP Controller = 8888)
ypipe --headless

# Custom explicit ports for both services
ypipe --headless --server.port=12000 --mcp.port=12001
```

If a default port is already occupied on startup, `ServiceOrchestrator` automatically shifts to the next free port. In headless mode, YPipe prints both active MCP URLs directly to the console once healthy:

```text
==================================================
 YPipe is running in headless mode.
 YPipe Web UI: http://localhost:8080/index.html
 YPipe MCP Server: http://localhost:8080/mcp
 MCP Controller: http://localhost:8888/mcp
==================================================
```

---

## 2. Endpoint A: Connecting to the YPipe KnowledgeModule MCP Server (`:12000/mcp` or `:8080/mcp`)

Use this endpoint when you want external AI assistants (Claude Code, Claude Desktop, Cursor, Windsurf, VS Code, Codex) to inspect and deterministically evaluate `.knowledgemodule.ypipe` rule packs (such as [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning) or enterprise compliance modules) locally on your machine instead of guessing thresholds or formulas in LLM prose.

* **Stage 1 (Zero-Install Cloud Discovery):** `https://ypipe.com/mcp` (`ypipe-cloud-discovery`) lets clients browse and inspect published KnowledgeModules, parameters, units, and DOI/PMID citations without local installation.
* **Stage 2 (100% Local Deterministic Execution):** `http://127.0.0.1:12000/mcp` (or `http://127.0.0.1:8080/mcp` in default headless mode) runs `ypipe_inspect_module` and `ypipe_evaluate` locally through the neuro-symbolic **ypipe Manifold Engine** (local ONNX symbol/unit extraction, Datalog forward chaining, and persistent local audit traces at `detailedTraceUrl`).

### Client Configuration (`mcpServers.json` / `.mcp.json`)

```json
{
  "mcpServers": {
    "ypipe": {
      "type": "http",
      "url": "http://127.0.0.1:12000/mcp"
    }
  }
}
```

*(For Claude Code CLI: `claude mcp add --transport http ypipe http://127.0.0.1:12000/mcp` — see [https://ypipe.com/mcp/](https://ypipe.com/mcp/) for 1-click Cursor and VS Code links.)*

---

## 3. Endpoint B: Connecting to the MCP Controller Gateway (`:12001/mcp` or `:8888/mcp`)

Use this endpoint when you want YPipe to act as a **centralized MCP Gateway & Polyglot Runtime Host** for external clients (such as LibreChat, Spring AI, or Claude Desktop).

Why route external clients through YPipe's MCP Controller instead of configuring raw `stdio` servers in every client?
1. **Zero Host Runtime Setup:** YPipe ships self-contained **Node.js (`npx`), Python (`uv`), JBang, and native binary downloaders** out of the box—no local Python venvs or Node installations needed.
2. **Tool Governance & Description Tuning:** Disabled tools (`disabledTools`) stay blocked, parameter injections (`x-ypipe-inject` / `x-ypipe-hidden`) are enforced, and tuned tool descriptions from your **Couplings** / Blueprints are served automatically to every connected client.
3. **Single Unified Endpoint:** Aggregate PostgreSQL, MariaDB, ClickHouse, Apache Druid, Neo4j, Playwright Browser, Nextcloud, LibreOffice, and Filesystem behind one `streamable-http` URL, with automatic `<serverName>_<toolName>` namespacing and live tool-list updates.

### Registering Downstream MCP Integrations (`kind: McpIntegration`)

You can install integrations with one click in the **Couplings** UI (`MCP Integrations`), via the MCP Controller's own `instantiateMcpIntegrationBlueprint` tool, or declaratively by placing a `.ypipe` manifest in `${ypipe.data}/workspace/repos/<namespace>/` (where `${ypipe.data}` defaults to `~/.ypipe`):

```yaml
apiVersion: "ypipe.com/v2"
kind: "McpIntegration"
metadata:
  name: "playwright"
  namespace: "default"
spec:
  displayName: "Web Browser Automation"
  mcpConfig:
    type: "stdio"
    command: "npx"
    args:
      - "@playwright/mcp@latest"
```

Once saved, the MCP Controller automatically boots the server using YPipe's bundled polyglot runtime and publishes its enabled tools (prefixed as `playwright_<toolName>`).

> [!TIP]
> **Reusable Blueprints:** To create parameterized templates with credential schemas, starter suggestions, and tool description overrides, see [MCP Integration Blueprints](McpIntegrationBlueprints.md) and browse the synced [`McpIntegrationBlueprints/`](../McpIntegrationBlueprints/) catalog.

### Client Configuration for the MCP Controller Gateway

Point your MCP client to the **MCP Controller port** (`12001` in Desktop mode, or `8888` in Headless mode):

```json
{
  "mcpServers": {
    "ypipe-mcp-gateway": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:12001/mcp"
    }
  }
}
```

*(Note: Some clients such as Cursor, VS Code, or Claude Code use `"type": "http"`, while LibreChat and Spring AI use `"type": "streamable-http"`. Replace `12001` with `8888` when connecting to a default headless YPipe instance, or with your custom `--mcp.port` value.)*

---

## 4. Endpoint C (Optional): Exposing SmartPipes Workflows as MCP Tools

In addition to KnowledgeModules and MCP Couplings, any visual multi-step **SmartPipe** workflow (`kind: SmartPipe`, `apiVersion: "ypipe.com/v2"`) configured with an MCP trigger (`type: "mcp"`) is automatically exposed by the Coordinator over MCP SSE:

* **Published SmartPipes MCP SSE:** `http://127.0.0.1:12000/v1/smartpipes/mcp/sse` *(Headless default: `:8080/v1/smartpipes/mcp/sse`)*
* **Draft SmartPipes MCP SSE (during visual editing):** `http://127.0.0.1:12000/v1/smartpipes/drafts/mcp/sse`

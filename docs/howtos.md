 # YPipe Guides & How-Tos

Welcome to the YPipe documentation index. Below you will find step-by-step guides, configuration how-tos, and references for setting up and orchestrating local AI workflows.

---

## 🚀 Running & Deploying YPipe

*   **[Headless & Web Mode Guide](HEADLESS.md)**
    Deploy YPipe on servers or Docker without a desktop JavaFX shell, and enable browser-based Web Mode (`ypipe.ui.webmode.enabled=true`) with customizable navigation tabs.
*   **[Proxy Settings Configuration](howto-configure-proxies.md)**
    Configure YPipe to download models and runtimes in restricted corporate network environments requiring HTTP/HTTPS proxies.
*   **[UI Scaling & Resolution Fixes](howto-fix-windows-scaling.md)**
    Resolve overlapping window, clipped borders, or high-DPI scaling issues on Windows 11 systems.
*   **[Install Guide (Debian / Ubuntu via `dpkg`)](howto-install-deb-package.md)**
    Step-by-step instructions to install the `.deb` package via `dpkg` and resolve missing system dependencies using `apt-get install -f`.
*   **[Uninstall & Purge Guide (Debian / Ubuntu)](howto-uninstall-and-purge-linux.md)**
    Step-by-step instructions to uninstall or completely purge YPipe and user data from `dpkg`/`apt`.

---

## 🔌 MCP Couplings & Endpoints

*   **[Accessing YPipe MCP Endpoints (`YPipe MCP Server` vs. `MCP Controller`)](howto-access-mcp-endpoints.md)**
    Understand the difference between the deterministic KnowledgeModule MCP Server (`:12000/mcp` / `:8080/mcp`), the downstream MCP Controller Gateway (`:12001/mcp` / `:8888/mcp`), and SmartPipes MCP SSE—and connect external clients over `streamable-http`.
*   **[MCP Integration Blueprints (`apiVersion: "ypipe.com/v2"`)](McpIntegrationBlueprints.md)**
    Author and orchestrate custom MCP servers, define tool metadata, and inspect the synced [`McpIntegrationBlueprints/`](../McpIntegrationBlueprints/) catalog.

---

## 🌊 SmartPipe & Model Manifest Schemas (`apiVersion: "ypipe.com/v2"`)

*   **[SmartPipe Schema Properties Reference](smartpipes-schema-properties.md)**
    Detailed property spec for configuring `.ypipe` (`kind: SmartPipe`) workflows, triggers, validation rules, and multi-modal steps.
*   **[Predefined System Models Catalog (`Models/`)](../Models/)**
    Official `kind: Model` (`apiVersion: "ypipe.com/v2"`) manifests for LLMs, VLMs, Whisper STT, Piper VITS TTS, and Stable Diffusion / FLUX.

---

## 📚 KnowledgePipes (RAG & Grounding Subsystem)

*   **[KnowledgePipes Overview & Domain Model](knowledgepipes-overview.md)**
    Architecture, declarative manifests triplet (`Asset` ➔ `Store` ➔ `Context`), and lifecycle.
*   **[PostgreSQL Store Integration (`PGVECTOR` & Relational)](knowledgepipes-store-postgres.md)**
    `pgvector` extension setup, DDL scripts, HNSW cosine index, structured relational SQL, and query templates.
*   **[MariaDB Store Integration (`MARIADB_VECTOR` & Relational)](knowledgepipes-store-mariadb.md)**
    Native MariaDB 11.7+ `VECTOR` datatype, DDL, `VEC_DISTANCE_COSINE`, and relational query execution.
*   **[Embedded H2 Dynamic Vector Store](knowledgepipes-store-embedded-h2.md)**
    Self-contained, zero-external-dependency local database with dynamic table persistence.
*   **[Assets & Ingestion Pipelines](knowledgepipes-assets-and-ingestion.md)**
    Document (`.md`, `.pdf`, `.docx`), directory, pre-chunked JSON, and CSV ingestion with streaming SSE progress.
*   **[Contexts & Retrieval Surface](knowledgepipes-contexts-and-retrieval.md)**
    Semantic retrieval boundaries, parameter pinning vs. dynamic bindings, metadata suggestions, and retrieval flows.



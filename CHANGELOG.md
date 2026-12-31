# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - Augmented Vision MCP Server, Live Media Streaming & Interactive MCP Apps

YPipe 2.2.0 introduces the new **Augmented Vision MCP Server** alongside **live local video/screen streaming** and **interactive MCP Apps** inside Chat and SmartPipes—plus dramatically faster startup, a collapsible Web Mode chat history sidebar, parallel local model slots, and smoother neuro-symbolic reasoning.

### 🚀 Key Features

* **New Augmented Vision MCP Server (`augmented-vision-mcp`):**
  * Available as a one-click blueprint in **Couplings**, bringing 100% local, in-memory real-time computer vision, analytics, and AR video studio capabilities directly into YPipe—no manual Python or environment setup required.
  * Works with your webcam or a selected region of your screen and supports ready-to-use live layers such as **Screen Co-Pilot**, people and vehicle counting, visual trigger alerts, contactless biometrics HUD, live lip-reading (research opt-in), privacy auto-blur, virtual webcam output, MP4 recording, and interactive AR effects (face-swap puppeteering, 3D avatar, neon air-drawing, and gesture rocket launcher).
* **Live Video & Screen Streaming in Chat:**
  * Stream your camera or screen directly into YPipe with guided privacy/permission controls, a larger resizable video viewport, fullscreen and popout views, and a **Keep Alive** toggle to keep long-running streams active without inactivity timeouts.
* **Interactive MCP Apps & Applets:**
  * MCP servers can now display rich, interactive UI applets directly inside Chat and be connected as dedicated steps inside **SmartPipes** workflows.

### 🛠 Improvements

* **Significantly Faster Application Startup:**
  * Dramatically reduced launch times so YPipe opens and becomes ready to use much faster—even with multiple MCP integrations installed.
* **Web Mode Chat History & Navigation:**
  * Added a **New Chat** button and a collapsible chat history sidebar in Web Mode that preserves your active agent and KnowledgeModule, while keeping the native desktop view clean.
* **Faster Concurrent Local Inference:**
  * Enabled parallel processing slots in `llama.cpp` so simultaneous chat, streaming, and background requests remain responsive.
* **KnowledgeModule Organization & Discovery:**
  * Added hierarchical domain categories, faster parallel discovery crawling that skips already-known sources, structured review layers, and an open-license clinical drug-interaction KnowledgeModule.
* **Sharper Neuro-Symbolic Tool Tracking:**
  * Refined how the **ypipe Manifold Engine** tracks multi-step tool executions and prior conversation context for more reliable, repeatable answers.

### 🐛 Bug Fixes

* **Clean Application Shutdown (No Lingering Background Processes):**
  * Fixed an issue where child MCP server processes could remain running in the background after closing YPipe (causing macOS to show "Running in Background" in the Dock).
* **Live Studio & UI Polish:**
  * Fixed clipped popovers in the live studio toolbar, improved video viewport sizing and fullscreen behavior, and cleaned up UI details for smaller models.
* **Headless & Large Module Stability:**
  * Disabled the desktop log window appender in headless mode, fixed auto-confirm settings in the KnowledgeBase crawl queue, and raised YAML loader limits to handle larger KnowledgeModules smoothly.

### 📦 Upgrade Notes

* Existing `2.1.1` installations upgrade seamlessly—the new **Augmented Vision MCP** blueprint is immediately available in the **Couplings** catalog.

## [2.1.1] - Faster Shared ONNX Runtime, Upgraded Neuro-Symbolic Models & Scoped Sub-Intents

YPipe 2.1.1 significantly reduces memory usage and latency through **process-wide shared ONNX model caching** and **batched NLI checks**, upgrades the bundled **YNST** and **ModernBERT-NLI** neuro-symbolic models, and adds **scoped KnowledgeModule sub-intents and trigger conditions** for sharper reasoning and suggestions.

### 🚀 Key Features

* **Scoped KnowledgeModule Sub-Intents & Trigger Conditions:**
  * KnowledgeModules now support scoped `sub_intents` and `triggerConditions` across the declarative reasoning engine, KnowledgeModule JSON schema, interactive **Reasoning Trace** cards in Chat, `ypipe.com/reasoning` pages, and the public MCP schema.
  * Expanded local KnowledgeModule MCP evaluations (`/mcp`) to return structured verdicts and synthesize verified follow-up suggestions.

### 🛠 Improvements

* **Lower Memory Usage & Faster Turns via Shared ONNX Caching:**
  * Native ONNX Runtime sessions and HuggingFace tokenizers (YNST, ModernBERT-NLI, embeddings, reranker, and CodeT5) are now cached and reused process-wide by file fingerprint instead of being reloaded per turn, eliminating off-heap native memory growth during long sessions.
* **Upgraded Bundled Neuro-Symbolic ONNX Models:**
  * Deployed newly verified INT8 quantized **YNST (EuroBERT-210m)** and **ModernBERT-NLI** model weights for higher extraction precision and zero-leak verification.
  * Added **batched ONNX NLI evaluation** so multi-slot rule and parameter checks run in a single pass.
* **Richer Unit, Frequency & Formula Extraction:**
  * Added **UCUM frequency units**, vector frequency scaling, and clinical posology normalization (e.g., dosing intervals and frequency spectra) alongside **direct formula-slot extraction** for faster, more accurate numeric reasoning.
  * Improved extraction and normalization for shared enum values, antonym clauses, and verified numeric facts.
* **Turn-Pinned KnowledgeModule Snapshots & Provenance Schema:**
  * Pinned active KnowledgeModule definitions per turn in live Chat and YAgent sessions with ETag-aware remote resource caching for consistent, reproducible evaluations, and extended the KnowledgeModule & provenance JSON schemas.

### 🐛 Bug Fixes

* **Live-Session Multi-Turn Reliability & Circuit-Breaker Fixes:**
  * Scoped the `TextBabbleCircuitBreaker` strictly to the current user turn so consistent status responses across separate turns in long live sessions no longer trigger false cross-turn repetition breaks.
  * Hardened the query normalization safety gate, stateless turn hydration, conditional tool argument resolution, and rising-edge tool planning to prevent duplicate or stale tool re-executions and ensure reliable session persistence on stream completion.
* **YNST Extraction & Synthesis Edge Cases:**
  * Fixed parsing of Unicode minus signs (`−`), compound units followed by sentence-final periods, and identifier boundaries in YNST extraction.
  * Removed spurious precedence mappings and guarded passive producer entities during final response synthesis so answers stay tightly grounded in verified facts.
* **Bundled Clinical Example Update:**
  * Updated the bundled WHO ATC drug-drug interaction example KnowledgeModule and canonical mappings.

### 📦 Upgrade Notes

* Existing `2.1.0` installations upgrade seamlessly—the updated **YNST** and **ModernBERT-NLI** models refresh automatically on startup via fingerprint checking.

## [2.1.0] - Open Medical Reasoning & Local Launcher, YNST Extraction, OpenAI-Compatible API & Unified Manifest v2

YPipe 2.1.0 brings one-click local execution for open neuro-symbolic KnowledgeModules—starting with [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning) via [ypipe.com/reasoning](https://ypipe.com/reasoning)—alongside a faster native **YNST** extraction pipeline, an **OpenAI-compatible `/openai/v1` API**, a dedicated **KnowledgeModule MCP Server**, and unified `ypipe.com/v2` manifests with automatic upgrade migration.

### 🚀 Key Features

* **Open Medical Reasoning & One-Click "Open Locally in YPipe" (`ypipe.com/reasoning`):**
  * Seamlessly launch verified open neuro-symbolic KnowledgeModules—such as peer-reviewed clinical rules, thresholds, mathematical formulas, and RDF/SKOS ontologies from [neurosymbolic-ai/open-medical-reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning)—directly from [ypipe.com/reasoning](https://ypipe.com/reasoning) into your local YPipe instance for 100% local, auditable reasoning.
  * Supports clean GitHub KnowledgeModule URLs, automatic local workspace synchronization, and privacy-preserving external-source checks without manual file downloads or cloud dependencies.
* **YNST Neuro-Symbolic Extraction & Enhanced Deduction Engine:**
  * Updated the GLiNER extraction pipeline with the faster, self-contained extractor across the Manifold Engine.
  * Expanded symbolic deduction, grounding, planning, and orchestration with direct projection output, 4-tier unit conversions, steady-state rule suppression, and improved multi-turn canonical entity linking.
* **OpenAI-Compatible API (`/openai/v1`):**
  * Added an OpenAI-compatible chat completions endpoint with stateless turn hydration, non-streaming support, Private Network Access (PNA) CORS headers, and `/v1/ping` health checks for seamless integration with external clients and the `ypipe.com/reasoning` web launcher.
* **KnowledgeModule MCP Server (`/mcp`):**
  * Exposes YPipe's deterministic KnowledgeModules over a stateless Streamable HTTP MCP endpoint (`/mcp`), allowing external MCP clients and agents to inspect module schemas, parameters, and citations (`ypipe_inspect_module`) and run local neuro-symbolic evaluations (`ypipe_evaluate`) directly.
* **Interactive Reasoning Traces & UI Enhancements:**
  * Added an interactive reasoning trace card in the Chat UI to inspect neuro-symbolic reasoning steps, alongside improved chat suggestions, real-time system event updates, an expanded KnowledgePipes overview, and a new About view.
  * Enhanced the desktop application shell with improved settings management, an updated About tab, and guided workspace/data reset controls.

### 🛠 Improvements
* **Upgraded Bundled Neuro-Symbolic ONNX Models:** Updated the built-in quantized INT8 ONNX model bundles—including the calibrated **YNST (EuroBERT-210m)** extractor, **ModernBERT-base-NLI** rule checker, **BART-Base** query rewriter, and **CodeT5+ 220M** stated-rules parser—for higher extraction accuracy and faster local inference.
* **Uniform `ypipe.com/v2` Manifest Schema & Auto-Migration:** Standardized `.ypipe` manifest `apiVersion` headers across Coordinator, KnowledgePipes RAG, MCP Controller, and Scenarios onto `ypipe.com/v2`, backed by automatic upgrade migration in `MigrateTo_2_1_0`.
* **MCP Blueprint Catalog Cleanup:** Removed obsolete draft and experimental MCP blueprint definitions to keep the built-in catalog focused and maintainable.
* **Workspace Path Anchoring:** Improved workspace and KnowledgeBase data directory anchoring under `${ypipe.data}`.

### 🐛 Bug Fixes
* **JBang MCP Server Auto-Trust:** Isolated `JBANG_DIR` under `${ypipe.data}`, automatically trusted configured JBang MCP source URLs to prevent startup timeouts from interactive trust prompts (e.g., Apache Druid MCP), and logged STDIO `stderr` output.
* **Coordinator & Extraction Reliability:** Hardened coordinator and extraction pipelines against edge cases in multi-turn conversation reasoning, startup dependency binding, and structured fact extraction.
* **Reliable Model & Registry Loading:** Hardened KnowledgeModule and YAgent registry resolution, unit conversion fallbacks, and settings reset behavior.

### 📦 Upgrade Notes
* Upgrading from `2.0.1` (or earlier) to `2.1.0` automatically runs `MigrateTo_2_1_0` to update legacy `.ypipe` manifest `apiVersion` headers under `${ypipe.data}` to `ypipe.com/v2` and remove obsolete ONNX model files without modifying non-YPipe files.

## [2.0.1] - Faster Startup & Smaller Downloads

### 🚀 Improvements
* **Noticeably Faster Startup & First Response:** Built-in AI models are now stored once in your YPipe data folder and reused across restarts instead of being unpacked from scratch every time you launch the app—significantly cutting startup and first-message load times (especially on Windows) while keeping your temporary folder clean. Whenever YPipe ships updated models in a future release, they refresh automatically.
* **Smaller, Cleaner Downloads Across All Platforms:**
  * Trimmed duplicate runtime files from the Windows, macOS, and Linux installers so downloads are noticeably lighter and faster.
  * Reduced the size of the cross-platform `.jar` / JBang package by automatically fetching only the native runtime needed for your operating system on first launch, while keeping all AI models included out of the box.

## [2.0.0] - Neuro-Symbolic Manifold Engine, KnowledgePipes RAG, Multi-Modal Workflows & Engine Foundry Rework

YPipe 2.0.0 establishes **The Sovereign Local-First AI Platform** powered by the **Neuro-Symbolic `ypipe` Manifold Engine**—enabling compact local models (`800M`–`32B`) to reliably execute deterministic tool chains and verifiable safety policies while running 100% locally or on-premise. This major release also introduces declarative **KnowledgePipes** RAG, multi-modal audio and vision workflows in **SmartPipes**, tamper-evident EU AI Act audit logging, and a completely reworked **Engine Foundry**—bridging IT-affine business users and IT/DevOps through Kubernetes-style `.ypipe` YAML manifests.

### 🚀 Key Features

* **Neuro-Symbolic ypipe Manifold Engine:**
  * **Deterministic Tool Calling & Chaining:** Enables compact local models (starting at `800M` parameters) to reliably discover schemas and autonomously chain multi-step MCP tool calls in a single turn—eliminating small-model tool-calling loops.
  * **Safe Abstention & Grounded Answers:** Prevents silent parameter guessing when required inputs are missing and keeps final responses grounded in verified facts and tool outputs.
  * **Consistent Multi-Turn Memory & Resource Efficiency:** Preserves conversation facts and active rules across long multi-turn sessions with a low memory footprint on standard hardware.
  * **Explainable Safety & Policy Guardrails:** Enforces domain rules, clinical contraindication checks, and cumulative posology limits with transparent step-by-step reasoning traces.
  * **Live Conversational Rule Learning:** Teach YPipe operational rules in plain English directly in chat; the Manifold Engine extracts, deduplicates, and enforces them immediately.
  * **Auto-Gear Hardware Optimization:** Automatically inspects system CPU, RAM, and GPU topology to recommend and switch between fast compact models and deep reasoning models on a vanilla OS.
* **KnowledgePipes — Declarative Local & On-Premise RAG:**
  * **Three-Layer RAG Architecture:** Cleanly separates storage credentials (**KnowledgePipe Store**), scoped retrieval boundaries (**KnowledgePipe Context**), and document chunking (**KnowledgePipe Asset**).
  * **Vector & Zero-ETL SQL Stores:** Supports local **Embedded H2**, **PostgreSQL (`pgvector`)**, and **MariaDB Vector** stores alongside **Zero-ETL Read-Only Relational SQL Stores** with parameterized SQL joins and autocomplete.
  * **SmartPipe RAG Sink:** Automatically chunk, embed, and index workflow outputs directly into a KnowledgePipe Store.
* **Image Generation & Image Description:**
  * Added native local image generation powered by Stable Diffusion (`stable-diffusion.cpp`).
  * Integrated vision model inference for multi-modal image description and visual understanding workflows.
* **Audio Intelligence (TTS & STT):**
  * **Meeting & System Audio Capture:** Easily record live audio from meetings, applications, or browser tabs with one click for direct transcription.
  * **Text-to-Speech (TTS):** Added high-speed, local speech synthesis using lightweight VITS / Piper ONNX models via `sherpa-onnx`.
  * **Speech-to-Text (STT):** Integrated local audio transcription via `whisper.cpp` *(beta, with ongoing latency optimizations)*.
* **SmartPipes Multi-Modal Workflows & System Templates:**
  * **Three-Way Automatic Exposure:** Every SmartPipe automatically exposes a **Human Web Form**, a **Production REST Webhook**, and a reusable **MCP Tool** for other agents.
  * **Tool Calling & Chained Inference Steps:** Enabled dynamic MCP tool calling and multi-step chained inference handoffs across LLMs, vision/image generators, audio models, and deterministic transforms in a single flow.
  * **New Built-In System Templates:** Added ready-to-run templates covering meeting audio recording (`audiorecord`), image generation & vision description (`bilder-gen-and-explain`, `landscape`), Apache Druid health checks (`druid-health`), hardware diagnostics (`hardwaregerman`), structured receipt JSON extraction (`json-receipt-scanner`), and local TTS (`tts-tell-a-joke`).
* **Complete Engine Foundry UI Rework:**
  * Redesigned and overhauled the entire user interface of the **Engine Foundry**, offering an intuitive view to inspect, monitor, and manage running inference runtimes, loaded models, assigned ports, and active lifecycle states.
* **Enterprise Audit Trail & EU AI Act Compliance:**
  * **One-Click Workflow & Global Controls:** Easily turn audit logging on or off for individual SmartPipes directly in the editor, or enable it globally across all workflows and chat sessions from the settings panel. Live status badges make it clear at a glance when logging is active.
  * **Comprehensive Run History:** Automatically captures a full, untruncated record of every execution—including prompts, model responses, reasoning steps, tool calls, and generated media (images and audio)—stored conveniently alongside each run's artifacts.
  * **Tamper-Evident Verification:** Every log entry is cryptographically chained so you can verify that logs have not been altered, manipulated, or deleted after execution, satisfying EU AI Act record-keeping standards (Article 12).
  * **Execution Context & Traceability:** Automatically logs the exact model used, system environment, and execution steps for every run, making post-run review, troubleshooting, and compliance audits straightforward.
  * **Retention & Storage Management:** Keep logs for as long as required by compliance policies (such as the EU AI Act 6-month mandate) with automated retention settings and easy cleanup options to purge older runs when you need to free up storage.

### 🛠 Improvements & Runtimes
* **Expanded Self-Contained Runtimes & Multi-Arch Packaging:**
  * Integrated dedicated, managed runtimes for Whisper (`whisper.cpp`), Stable Diffusion (`stable-diffusion.cpp`), and `sherpa-onnx`, upgraded `llama.cpp` (`b10775`), and added **Linux ARM64** packages.
* **SmartPipe Execution UI & Real-Time Step Progress:**
  * Added live SSE event streaming to task output and run views so step status (`In Progress...`, `Completed`, `Pending`) updates in real time as each step executes.
  * Extracted and modernized standalone React/JSX components for execution output, replacing legacy controller HTML templates with dedicated pages.
  * Added collapsible execution details panels on output pages to inspect per-step progress and task metadata on demand.
  * Cleaned up execution view to hide empty parameter blocks when input payloads contain no values.
* **Redesigned File Writer Step:** A clean, intuitive editor for saving pipeline results to files with built-in path presets, automatic folder creation, and quick variable insertion.

### 🐛 Bug Fixes
* **SmartPipe Execution & Output Page Fixes:**
  * Fixed an issue where form submissions remained stuck on the "Starting Process..." button by pre-generating client-side Task IDs and navigating immediately to the live output view.
  * Fixed output completion detection and polling hangs when `returnOnlyLastResult` is enabled.
  * Improved audio output extraction to reliably parse generated audio URLs from markdown links, direct audio URLs, and response objects.
  * Resolved undefined reference and iterable errors in form and stream response processing.
* **Runtime & Catalog Fixes:**
  * Resolved runtime path and execution issues across background inference processes.
  * Corrected model catalog configurations, SHA-256 checksum verifications, and parameter resolution.
  * General stability fixes across the SmartPipes execution engine and proxy services.

### 📦 Upgrade Notes
* Existing `1.3.x` Kubernetes-style `.ypipe` manifests (models, Couplings, and SmartPipes) remain compatible when upgrading to `2.0.0`.

## [1.3.2] - Production Blueprint Catalog Update

### 🚀 Key Features / Added Blueprints
* **Gmail MCP Blueprint**: Graduated from experimental status and added to the production blueprint catalog.
* **Custom Email Blueprint**: Graduated from experimental status and added to the production blueprint catalog.

### 🐛 Bug Fixes
* **Gemma 4 12B Model Manifest & Verification**: Fixed model download and checksum verification for `gemma-4-12b` (`sys-ggml-org-gemma-4-12b-it-q4km-vlm`) by updating outdated SHA-256 checksums, enabling staging module cache reuse in `DownloadService`, adding automated catalog hash verification, and displaying explicit error messages prompting the user to update the `.model.ypipe` checksum when hashes mismatch.
* **Headless Launcher Port Parameter Handling & Auto Workspace Sync**: Fixed startup failure caused by multiple or forwarded `--server.port` / `--mcp.port` CLI arguments being merged into invalid comma-separated port strings in the MCP Controller and Coordinator. Added automatic workspace synchronization on startup to ensure all active SmartPipes, YAgents, and model manifests from `${ypipe.data}/workspace/repos/` are loaded immediately upon boot in headless mode.

## [1.3.1] - Directory Architecture & Migration Bugfix

### 🚀 Changes
* **Storage Path Standardization**: Standardized all storage locations (workspace repos, draft caches, and execution uploads) under `${ypipe.data}`, removing legacy unanchored directory paths.
* **Execution Task Storage Alignment**: Uploaded process files are now saved strictly under `${ypipe.data}/data/smartpipes/uploads/{slug}/{taskId}/`, matching execution Task IDs 1-to-1.
* **Automated Upload Migration**: Added auto-migration in `MigrateTo_1_3_1` moving legacy uploads from `${ypipe.data}/smartpipes/uploads` to `${ypipe.data}/data/smartpipes/uploads`.

### 🐛 Bug Fixes
* **System Overrides Namespace Directories**: Fixed system override manifests being saved directly under `${ypipe.data}/workspace/systemoverrides/` by enforcing namespace subfolder paths (`${ypipe.data}/workspace/systemoverrides/{namespace}/`).
* **Migration Bootstrapping**: Resolved issues when upgrading from version 1.2.4 by switching to persistent version tracking under `${ypipe.data}/config/version`.
* **MCP Installed Variables Masking**: Fixed an issue where sensitive configuration variables on the Installed Couplings tab were displayed in plain text instead of masked placeholders.
* **Double Subfolder & Route Cleanup**: Fixed duplicate directory nesting (`.../slug/slug`) and removed legacy endpoints.
* **Task Trace UUID & File Cleanup**: Fixed Task Trace UUID mismatches and enabled automatic directory deletion when clearing runs (`DELETE /runs/{taskId}`) or deleting flows (`DELETE /{namespace}/{slug}`).
* **Migration Bootstrapping**: Resolved v1.2.4 upgrade issues via persistent version tracking under `${ypipe.data}/config/version`.
* **Structured Logging**: Replaced raw console output in chat handling with structured logging.
* **Fix Version**: Addressed issues with versioning. You might need to download the new version manually.

## [1.3.0] - Headless Deployment, Visual Smart Pipes Builder & Agentic Workflows

This major release introduces headless execution capability for server/daemon environments and the brand-new visual Smart Pipes builder. It features a complete pipeline interpreter, agentic drafting helper, step-by-step debugging, and cron/webhook triggers for declarative AI workflows.

### 🚀 Key Features
* **Visual Smart Pipes Workspace for Agentic Flow Conception:**
  Introduced a new visual canvas tab in the UI (`SmartPipes`) for drafting, editing, and orchestrating local agentic flows and pipelines.
* **Smart Pipes Interpreter & Execution Engine:**
  Implemented a robust pipeline execution engine capable of running multi-step DAG workflows. Supports diverse built-in execution steps:
* **Headless Startup & Self-Provisioning:**
  Added a dedicated `--headless` launcher (controlled via environment variables or CLI flags) that boots the MCP Controller and Coordinator services without launching the JavaFX GUI (see [HEADLESS.md]([github-ypipe-public/docs](https://github.com/iunera/ypipe/tree/main/docs)/HEADLESS.md) for configuration details). In headless mode, the system auto-detects system hardware, dynamically registers and downloads required runtime engines (including custom ggml/ROCm releases), and fetches model weights automatically prior to service activation.

### 🛠 Improvements
* **Data Sanitization and Utilities:**
  Added a dedicated data wiping utility to safely reset workspace caches, runtimes, and local files.
* **Lifecycle Refinements:**
  Refactored bootstrap orchestrators to resolve lifecycle race conditions, ensuring all event listeners are registered prior to download events firing.
* **Updated Runtimes:**
  Updated LamaCpp runtimes to the `b10092`, ensuring compatibility and performance improvements.

### 🐛 Bug Fixes
* **Hugging Face Model Links:**
  Updated system catalog configurations for Google Gemma 4 12B to point to the correct Hugging Face repository file structures (`Q4_0` quant weights and updated vision projector files), resolving 404 test failures.

## [1.2.4] - Binary MCP Server Downloads, System Proxy Integration & Trusted Windows Releases

This release introduces automated binary downloads for platform-specific MCP servers, integrates support for system proxy configurations, and resolves Windows executable trust warnings. It also enhances the dynamic variable input dialogs with combo box suggestions.

### 🚀 Key Features
* **Binary-Downloaded MCP Support:**
  Added platform-specific binary download and extraction capabilities in `McpBinaryDownloadService`, resolving placeholders for `binaryDownloads` inside MCP configs to support tools like VictoriaLogs natively. See example: https://github.com/iunera/ypipe/blob/main/McpIntegrationBlueprints/experimental/mcp-victorialogs.ypipe
* **System Proxy Integration:**
  YPipe respect now System Proxy configuration to ensure seamless network operations in enterprise and restricted network environments.
* **Trusted Windows Packages:**
  Redesigned the Windows release workflow to sign the internal `YPipe.exe` binary *prior* to wrapping it in the MSI installer, establishing clean signature reputation with Microsoft Defender and third-party antivirus software.
* **Smart Variable Inputs:**
  Enhanced the variable input dialog to support dropdown suggestions parsed directly from variable descriptions, allowing for faster and less error-prone configurations.

### 🛠 Improvements
* **SSL and Download Security:**
  Introduced optional trust-all SSL configurations for handling local/untrusted certificates.
* **Refactored Tool Registration:**
  Streamlined dynamic tool registration and metadata preservation within `DynamicToolUpdate` for consistent specification generation.
* **Druid MCP Server:** `druid-mcp-server` is updated to the latest version 2.0.0 and supporting the latest profile-based tools.https://github.com/iunera/druid-mcp-server

### 🐛 Bug Fixes
* **Windows Executable Signature:**
  Fixed a packaging bug where the extracted `YPipe.exe` installed via MSI was unsigned, triggering false positive heuristic antivirus alerts.
* **OCR and Architecture Fixes:**
  Resolved environment-specific runtime issues with LightOnOCR and ROCm configurations.

## [1.2.3] - Tool Registry Refinements, Model Configuration Upgrades & Ollama Adapter Enhancements

This release introduces key parameter configuration upgrades for LLMs, refines tool registry search behavior, and enhances model adapter handling for Spring AI Ollama execution pipelines.

### 🚀 Key Features
* **Ollama Adapter & Execution Enhancements:** Overhauled local inference engine adapters (including Falcon, Gemma, Llama, and Qwen) with robust support for `temperature`, modality logic, and custom message types (`EngineAssistantMessage`/`EngineUserMessage`).
* **Tool Registry Refinements:** Optimized query similarity thresholds, streamlined callback lookups, and refined fallback mechanisms in the search registry for more responsive and reliable tool integration.
* **Model Configuration Sanitization:** Implemented automatic DNS-1123 compliance validation for model names and namespaces, instantly validating input when editing fields in the YAML configuration popups.

### 🛠 Improvements
* **Blueprint Action Updates:** Enhanced Clickhouse Playground and Druid blueprints with clarified action descriptions and more detailed server status checks.
* **Model Parameter Defaults:** Adjusted standard prompt configurations and default settings for Falcon and Gemma models, including optimized temperature defaults and an expanded context window of 65536 tokens for Gemma.
* **Release Artifacts & Runtimes:** Updated release dependencies, download URLs, and notification durations. Upgraded bundled execution environment toolchains to Node v26.3.1, uv 0.11.24, and JBang 0.139.3.

## [1.2.2] - Model Integration Fixes, Falcon Support & Prompt Optimization

This release addresses several startup and activation stability issues, introduces initial support for Falcon-based architectures, and refines system prompt formatting for improved model performance.

### 🛠 Improvements & Fixes
* **Model Activation:** Fixed a startup error when activating the first model on fresh, vanilla systems.
* **Concurrent Startup:** Resolved startup race conditions by disabling synchronous MCP client initialization on boot and increasing service health-check timeouts.
* **System Prompt & YAML Serialization:** Configured system prompt editing to correctly target the REST API, and enabled YAML literal block styling (`|`) for cleaner prompt serialization.
* **Falcon Model Support:** Introduced early-stage dialect adapter support for Falcon models.
* **Model Compatibility:** Optimized prompt adapters (including Qwen models) and improved context rendering, resulting in more reliable text generation.

## [1.2.1] - Performance Improvements, Resilient Service Boot, Live Log Console

This release significantly optimizes the YPipe startup time by introducing concurrent service initialization and improves boot resilience under slow-starting or offline MCP controller environments.

### 🚀 Key Features
* **Concurrent Service Startup:** Overhauled the main startup orchestrator to boot both the Spring Boot MCP Controller and the Coordinator applications in parallel background threads, cutting down cold boot and initialization latency by up to 60%.
* **Parallel McpIntegration Registration:** Parallelized the registration and handshake process of all persisted MCP servers. This cuts startup latency from the sum of all server connection times down to the duration of the single slowest server.
* **Resilient MCP Client Connection:** Introduced a background connection retry loop for the Coordinator's Spring AI MCP client. Bypassing the eager, blocking startup health verification prevents context initialization failures when the MCP Controller is not yet fully listening.
* **Granular Service Boot UI Overlay:** Reworked the application startup splash overlay to present individual status cards for each background service.
* **Live Log Console:** Integrated a standalone, monospaced live log viewer.
* **Theme Color Alignment:** Unified the dark theme background styling across the startup screen.
* **Parallelized Tool-Vectorstore Embedding:** Parallelized the generation of vector embeddings for all tools in the tool registry to optimize background synchronization performance.

### 🛠 Improvements
* **Runtime Dependency Updates:** Runtime build versions `lamacpp` updated to `b9596` and `lemonadeSdk` updated to `b1293`.

## [1.2.0] - Dynamic GitOps Auto-Discovery & Hot-Reloading & Couplings Architecture

This release builds upon the Unified GitOps Workspace by introducing zero-downtime hot-reloading and automated manifest generation. It ensures that the YPipe engine can dynamically adapt to file system changes, imports, and forks instantly without requiring an application restart, while aggressively protecting shared hardware resources.
In addition it's introduces the brand-new **Couplings** view. It formally introduces declarative `McpIntegration` and `McpIntegrationBlueprint` resource Kinds, providing a native management UI for MCP servers with granular control over tool naming, descriptions, and active status.
Last but not least we YPipe now supports the latest awesome Gemma4 12B model.

### 🚀 Key Features
* **"Couplings" MCP Integration View:** Introduced a complete, native management UI ("Couplings") for MCP servers. Backed by declarative `McpIntegration` and `McpIntegrationBlueprint` resource Kinds, it grants granular control to customize tool names, rewrite descriptions, toggle individual tools on/off, and dynamically persist configurations on the fly.
* **Zero-Downtime Hot-Reloading:** Completely overhauled the Spring Context configuration binder. Dropping a new `.ypipe` file into the workspace, or forking an existing model, now synchronously hot-reloads the manifest into memory and instantly broadcasts state changes to the UI without crashing or requiring a reboot.
* **Auto-Import Pipeline (`import/`):** Introduced a dedicated `~/.ypipe/models/import/` staging directory. Dropping raw `.gguf` files here triggers an automated workflow that moves the file to managed storage, auto-detects its metadata, generates a pristine Kubernetes-style `.ypipe` manifest  `Kind: Model` on `apiVersion: coordinator.ypipe.com/v1`  in your GitOps repository, and injects the model live into the active catalog.
* **Reference-Counted Deletions:** Deleting models is now completely safe. The engine utilizes the `ypipe-fh1` FastHash registry to track physical file ownership across the entire catalog. Deleting a model fork will now safely preserve the underlying 40GB `.gguf` weights if they are still being referenced by the base model or other active agents.

### 🛠 Improvements
* **Always-Available Manifest Management:** Unlocked the model management context menu (`...`) in the UI. Users can now edit, configure, or delete `.ypipe` manifests at any time, even if the underlying physical weights are currently missing or deleted from the disk.
* **Evaluation Stability:** Added pre-flight readiness checks to the hardware evaluation service, preventing system crashes when attempting to benchmark models that are not fully downloaded or hydrated.
* **Synchronous State Resolution:** Eliminated race conditions between the backend property registry and the JavaFX UI, ensuring that visual components only refresh when the underlying data is fully validated and bound in RAM.

### 🤖 Model Catalog
* **Gemma 4 12B (ggml-org, Q4_K_M):** Added `gemma-4-12b` to the system model catalog. Dense 12B instruct model from Google, quantized to Q4_K_M by ggml-org. Available in two variants: text-only (LLM) and multimodal (VLM with SigLIP2 vision projector — requires a llama.cpp build with SigLIP2 support).

### ⚠️ Breaking Changes
* **Model Naming Convention:** YPipe now enforces a strict SDR (Standard Directory Registry) naming format for model files (e.g., prefixing with `ax_`). Existing model files in `~/.ypipe/models/gguf/` must be renamed to the new format or moved to the `import/` directory for automated migration. Alternatively, they can be downloaded again through the UI.
* **MCP Integration Migration:** Legacy MCP configurations are no longer supported. All MCP servers must be re-connected using the new "Couplings" management UI to generate the required declarative `.ypipe` manifests.
* **MCP Controller Management Tools:** The MCP tools used for managing the MCP controller itself have been updated and replaced by the new internal lifecycle management system.
* **Removal of MCP Example Tool:** The legacy MCP example tool has been removed from the distribution as it is superseded by the new declarative integration patterns.



## [1.1.2] - Inference Stability & Core Runtime Updates

Version 1.1.2 reinforces the internal inference execution pipeline by addressing environment-specific hardware acceleration constraints on Linux. This release ensures a more consistent and predictable runtime behavior across deployments while maintaining alignment with the latest underlying inference SDKs.

### 🚀 Key Features

* **Inference Pipeline Refinement:**
  Updated the core LlamaCPP and LemonadeSDK build configurations. This ensures seamless integration with recent upstream optimizations, providing a more robust foundation for high-performance, stateless model execution.

### 🛠 Improvements
* Synchronized internal application properties with the latest build versions for improved underlying SDK compatibility.

### 🐛 Bug Fixes
* Resolved an initialization and execution problem specific to OpenVINO hardware acceleration on Linux environments, restoring stable local inference.

## [1.1.1] - Runtime Environment Stabilization

This patch release prioritizes the predictability and isolation of the application's underlying execution environment. We have hardened the integration layer handling dynamically executed components to ensure strict adherence to bundled dependencies, preventing environmental drift.

### 🚀 Key Features

* **Strict Runtime Isolation:**
  The JBang execution pipeline has been restructured to strictly enforce the use of the bundled Java Runtime Environment (JRE) distributed via jpackage. By explicitly overriding `JAVA_HOME` and sanitizing the environment `PATH` prior to invocation, the application guarantees execution consistency and eliminates conflicts with pre-existing, system-level software installations.

### 🛠 Improvements
* Refined macOS DMG packaging scripts to better support bundled execution contexts.
* Synchronized version identifiers and release asset linkages across the project ecosystem.

### 🐛 Bug Fixes
* Resolved a critical startup sequence failure on macOS where the application would fail to launch when the `druid-mcp-server` was activated.

## [1.1.0] - Declarative Configuration & Expanded Execution Runtimes

Version 1.1.0 introduces a declarative, Kubernetes-inspired approach to model configurations, systematically replacing legacy catalog systems. This structural adjustment simplifies environment reproducibility and broadens the native runtime support for standard integrations.

### 🚀 Key Features

* **Declarative Configuration Architecture:**
  Transitioned model and MCP instance configurations to a Kubernetes-style definition pattern, accompanied by a new local file registry. This replaces the deprecated `LocalModelCatalogService` and legacy catalog structures, offering cleaner, immutable state definitions.
* **Expanded Stdio Client Ecosystem:**
  The Standard I/O Client Provider now natively supports industry-standard execution commands (`node` and `uv`). This facilitates seamless, low-overhead integration of JavaScript and modern Python-based MCP servers directly within the platform.
* **Enhanced Tool Orchestration:**
  Refined integration profiles and tool descriptions for data sources like Apache Druid and SQLite. Added new cluster monitoring actions and fine-tuned disabled-tool configurations to improve operational observability and execution safety.

### 🛠 Improvements
* Upgraded underlying runtime build targets, including LlamaCPP and LemonadeSDK, to maintain downstream compatibility and optimize performance.
* Re-engineered the UI notification system.
* Integrated core telemetry and metrics tracking into the stable deployment track.
* Optimized pipeline build steps and streamlined dependencies to reduce packaging overhead and artifact size.
* Improved Apache Druid support by enhancing query optimization and reducing latency.

### 🐛 Bug Fixes
* Addressed potential payload validation and checksum interference issues during application packaging.
* Resolved styling inconsistencies within notification cards to ensure cleaner presentation across environments.

### 🚀 Changes
* Remove GPT-OSS 20B support due to mishandling the tool calling. We will introduce a more robust alternative in the next releases.

## [1.0.3] - Unified Release Intelligence & Protocol Resilience

This release bridges the transparency gap between development cycles and the end-user experience by synchronizing architectural insights across both GitHub and the native application interface. In addition to these visibility improvements, version 1.0.3 hardens the MCP lifecycle with critical timing optimizations, ensuring the reliable deployment of data-intensive services and heavy-duty runtimes.

### 🚀 Key Features

*   **Automated Architectural Changelogs:**
    Introduction of an AI-driven release intelligence engine that translates complex commit histories into high-level technical narratives. This system ensures that every architectural shift is documented with precision, providing users with a clear understanding of the platform's evolution through interactive, refined Markdown delivery.

*   ** Release Synchronization:**
    Implementation of a unified delivery pipeline for release documentation, making technical updates natively accessible within both the YPipe UI and GitHub. This dual-presence strategy ensures that users remain informed of feature updates and breaking changes directly within their operating environment, maintaining a continuous feedback loop.

### 🛠 Improvements
*   **Protocol Stability:** Optimized request and initialization thresholds for `McpClient`, providing greater resilience during complex service handshakes and resource-heavy registrations.

### 🐛 Bug Fixes
*   **SQL MCP Installation Determinism:** Resolved a critical timing regression that previously obstructed the SQL MCP Server provisioning process. This fix addresses a race condition during initialization, ensuring reliable service registration for data-intensive runtimes.
*   **Polyglot Extraction Hardening:** Addressed minor regressions in the runtime extraction logic to maintain environment consistency across different host platforms.

## [1.0.2] - 2026-05-11

### 🚀 Features
- **models**: Integrated new model definitions into the system catalog.
- **ui**: Added default IQ column sorting and improved null value handling in ModelManagement table.
- **notifications**: Refactored `NotificationCard` into a standalone component and improved overlay handling.

### 🛠 Improvements
- **packaging**: Enabled native access for JavaFX graphics and web components in packaging scripts.
- **suggestions**: Unified toast styling across web and JavaFX, and simplified global suggestions handling.
- **gemma4**: Refined Gemma4 extraction and enhanced argument parsing.
- **filesystem**: Improved filesystem suggestions with allowed directory validation.

### 🐛 Bug Fixes
- **macos**: Fixed macOS update installer issues.
- **ui**: Removed unnecessary warning icon from system hint formatting.
- Fixed various styling and status handling issues in the notification system.

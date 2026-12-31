# YPipe — The Sovereign Local-First Neuro-Symbolic (Neurosymbolic) AI Platform

[![Neuro-Symbolic AI](https://img.shields.io/badge/Engine-Neuro--Symbolic_AI-C7123A?style=for-the-badge)](https://ypipe.com)
[![Java Compatible](https://img.shields.io/badge/Platform-Java_Enterprise-38E7C1?style=for-the-badge)](https://iunera.com)

<p align="center">
  <img src="assets/logo-animation.svg" alt="YPipe Logo Animation" width="180">
</p>

**[YPipe](https://ypipe.com) is the Sovereign Local-First Neuro-Symbolic AI Platform (neurosymbolic AI) built for real data workflows, not just chat.** Wrapped in the deterministic **ypipe Manifold Engine**, compact `800M`–`32B` local models reliably chain **MCP** tools, ask when required inputs are missing, and enforce verifiable safety rules on standard CPUs and GPUs—without a cloud API. Combine 1-click **MCP Couplings**, declarative **KnowledgePipes** RAG over private documents and live SQL, and visual multi-modal **SmartPipes** (speech, Vision OCR, image generation), then publish them as web forms or REST webhooks—100% local and on-premise, with every model and MCP runtime bundled out of the box.

> **Note:** YPipe is the successor to **Data-Philter**. The legacy Data-Philter documentation and codebase are archived in [archive/data-philter/README.md](archive/data-philter/README.md).

---

## Quick Start & Download (Community Edition)

### Quick Start with JBang (Community Edition · Zero Setup)
Run the YPipe Community Edition instantly without manual installation using JBang:

```bash
jbang --fresh ypipe@iunera/ypipe
```

### Download Desktop Client — Community Edition
Grab the free Community Edition binaries for your OS at **[ypipe.com](https://ypipe.com)** or download them directly from **[GitHub Releases](https://github.com/iunera/ypipe/releases)** *(for Enterprise Edition & custom rollouts, [contact our architecture team](#skip-the-learning-curve))*:

*   **Windows:** [Installer (.exe — x64 / amd64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Windows/2.2.0/ypipe-2.2.0-windows-x64.exe) | [Portable (.zip — x64 / amd64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Windows/2.2.0/ypipe-2.2.0-windows-x64.zip)
*   **macOS:** [Disk Image (.dmg — Apple Silicon)](https://ypiperesources.fsn1.your-objectstorage.com/releases/macOS/2.2.0/ypipe-2.2.0-macos-arm64.dmg)
*   **Linux:** [Package (.tar.xz — amd64 / x64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe-2.2.0-linux-x64.tar.xz) | [Package (.tar.xz — arm64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe-2.2.0-linux-arm64.tar.xz) | [Ubuntu (.deb — amd64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe_2.2.0_amd64.deb) | [Ubuntu (.deb — arm64)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe_2.2.0_arm64.deb)
*   **Any (Java):** [Executable (.jar — Cross-Platform)](https://ypiperesources.fsn1.your-objectstorage.com/releases/Jar/2.2.0/ypipe-2.2.0.jar)

---

## Neuro-Symbolic AI (Neurosymbolic AI) — How YPipe Works

Pure LLMs are statistical next-token predictors, not logic engines—scaling parameters alone does not make them deterministic. YPipe's **neuro-symbolic AI** architecture splits the job: compact local neural models (`800M`–`32B`) turn messy text, audio, and images into typed symbols, and the **ypipe Manifold Engine** reasons over explicit entities, semantic relations, domain ontologies, and precondition rules on the CPU—before any tool runs or any answer reaches the user.

| Standard Standalone LLMs | YPipe 2.0 · Neuro-Symbolic Manifold Engine |
| :--- | :--- |
| ✕ **Tool-calling loops & silent guesses** — invents missing IDs or parameters | ✓ **Reliable MCP chains at 800M+** — discovers schemas, chains queries, and asks when inputs are missing (Safe Abstention) |
| ✕ **Context drift** — long sessions quietly lose earlier constraints | ✓ **Consistent multi-turn memory** — domain facts and active rules persist on everyday laptops |
| ✕ **Fragile prompt-only rules** — policies break under rephrasing | ✓ **Live conversational rule learning** — plain-English rules enforced immediately |
| ✕ **Black-box outputs** — no verifiable reasoning | ✓ **Grounded & explainable** — Fact Guard and step-by-step proof traces |

**Proof:** On BFCL V4, Qwen 3.5 `0.8B` jumps from **19.62% → 79.17%** tool-calling accuracy with the Manifold Engine — [reproducible benchmarks](https://ypipe.com/benchmarks/) · [live demo video](https://youtu.be/PCb2k9RXb0I).

**Learn more:** [Neuro-Symbolic AI Platform](https://ypipe.com/neuro-symbolic-ai/) · [Deutsch: Neurosymbolische KI (neuro-symbolische KI)](https://ypipe.com/de/neurosymbolische-ki/) · [What Is Neuro-Symbolic AI?](https://www.iunera.com/kraken/machine-learning-ai/what-is-neuro-symbolic-ai/) · [Neural vs. Symbolic vs. Neuro-Symbolic AI](https://www.iunera.com/kraken/uncategorized/neural-vs-symbolic-vs-neuro-symbolic-ai/)

---

## Democratizing Enterprise-Grade Local AI.

We believe local AI should be accessible, secure, and easy to use. YPipe brings the power of offline models directly to your local and on-premise hardware—enabling every business to orchestrate private agentic workflows, securely dock with legacy systems and databases, and execute complex automations with absolute data sovereignty.

<p align="center">
  <a href="https://youtu.be/e5wJbm9GQV0">
    <img src="https://img.youtube.com/vi/e5wJbm9GQV0/maxresdefault.jpg" alt="Watch Full-Stack Neuro-Symbolic Local AI at 800M on YouTube" width="760">
  </a>
  <br>
  <em>Click to watch Full-Stack Neuro-Symbolic Local AI at 800M: Deterministic Rules, Fact Guard &amp; BFCL V4 on YouTube</em>
</p>

* **[Full-Stack Neuro-Symbolic Local AI at 800M — Deterministic Rules, Fact Guard & BFCL V4](https://youtu.be/e5wJbm9GQV0)**
* **[Neuro-Symbolic Local AI, Everywhere — Supported Hardware & OS Showcase](https://youtu.be/4ndYaeDWuas)**
* **[ypipe Manifold Engine — 800M Qwen 3.5 Tool Calling & Safety Guardrails](https://youtu.be/PCb2k9RXb0I)**
* **[SmartPipes Workflows — Visual Multi-Model Pipelines (Whisper, Vision OCR & Webhooks)](https://youtu.be/HbvZdx6Jq7g)**
* **[KnowledgePipes RAG — Declarative Local & On-Premise RAG (Vector DBs & Zero-ETL SQL)](https://youtu.be/ivY_E26wqwA)**

---

## Inside the Platform

Uniting **Neuro-Symbolic AI** with the **ypipe Manifold Engine**, multi-modal **SmartPipes**, local **KnowledgePipes RAG**, 1-click **MCP Couplings**, and bundled runtimes in the **Engine Foundry**—all in one sovereign client at **[ypipe.com](https://ypipe.com)**.

### 1. Chat & Neuro-Symbolic ypipe Manifold Engine
The [neuro-symbolic](#neuro-symbolic-ai-neurosymbolic-ai--how-ypipe-works) **ypipe Manifold Engine** takes the lead over compact local models (starting at 800M parameters) so standard Intel Core, AMD Ryzen, and Apple Silicon laptops execute complex multi-step tool chains and domain guardrails deterministically.

*   **Autonomous Chained Multi-Step Tool Calling:** Reliable MCP tool calling at the 800M scale—discovering database schemas and chaining consecutive SQL queries or diagnostics in a single turn.
*   **Explainable Safety & Policy Guardrails:** Enforce multi-criteria enterprise policies with step-by-step reasoning traces—shown, for example, in a clinical demo scenario with WHO ATC contraindication and cumulative dosage rules (not a medical device; not intended for diagnostic or therapeutic decisions).

### 2. SmartPipes Multi-Model Workflows
Visually chain local speech-to-text (STT), text-to-speech (TTS), image recognition & Vision OCR, image generation, compact LLMs, JavaScript validators, and KnowledgePipes RAG sinks—with one-click publishing.

*   **Build Once → Publish:** Ground workflow steps with **KnowledgePipes RAG** and define your inputs once to instantly expose a **Human Web Form**, a **Production REST API Webhook (cURL)**, and a callable **MCP Tool**.
*   **STT, TTS, Image Recognition & Image Generation:** Capture live microphone or meeting audio for **Speech-to-Text (STT)**, synthesize natural voices via **Text-to-Speech (TTS)**, extract structured JSON via **Image Recognition & Vision OCR**, and run local **Image Generation** (Stable Diffusion)—all 100% offline.
*   **Tamper-Evident Execution Audit Trail:** Cryptographically chained execution history capturing prompts, step outputs, tool calls, and media artifacts for compliance verification.
*   **14+ Built-In Workflow Blueprints:** Fork ready-to-run templates for meeting transcription, receipt scanning, clinical dictation, and database health monitoring in one click.

### 3. KnowledgePipes Declarative RAG
A clean, composable three-layer RAG architecture separating database credentials (**KnowledgePipe Store**), scoped retrieval boundaries (**KnowledgePipe Context**), and document chunking (**KnowledgePipe Asset**).

*   **Embedded H2, PostgreSQL `pgvector` & MariaDB Vector:** Start with zero-config local H2 vector storage or scale to enterprise PostgreSQL (`pgvector`) and MariaDB 11.7+ `VECTOR` stores on-premise.
*   **Zero-ETL Read-Only Relational SQL Stores:** Query live MariaDB and PostgreSQL tables with parameterized SQL joins and autocomplete—zero vector duplication or sync delay.
*   **Strict Parameter Scope Pinning:** Lock filter parameters (like `patient_id` or `department`) inside a **KnowledgePipe Context** so unauthorized records never enter the prompt.
*   **Continuous SmartPipe RAG Sinks:** Automatically chunk, embed, and index new meeting transcripts or ward-round notes into your KnowledgePipe Store at the end of every workflow.

### 4. Two-Part MCP Couplings Solution
As a [local MCP platform](https://ypipe.com/local-mcp-platform/), YPipe solves both halves of the Model Context Protocol challenge: zero-configuration runtimes for business users, and deterministic tool governance for compact local models.

*   **1. Bundled Node.js, Python (`uv`) & JBang Runtimes:** Install 17+ MCP blueprints (SQLite, PostgreSQL, MariaDB, ClickHouse, chDB, Apache Druid, Gmail, Custom Email, GitHub, Filesystem, Brave) with zero terminal setup.
*   **2. Fine-Grained Tool Control & Description Tuning:** Disable unneeded tools, rename operations, and refine tool descriptions visually so compact models never get lost in noisy schemas.
*   **Declarative K8s-Style `.ypipe` YAML Manifests (`apiVersion: "ypipe.com/v2"`):** Every MCP Coupling, SmartPipe, KnowledgePipe, KnowledgeModule, and Model is stored as a clean `.ypipe` YAML manifest ready for GitOps and headless servers.
*   **Built-In Neuro-Symbolic KnowledgeModule MCP Server ([`https://ypipe.com/mcp/`](https://ypipe.com/mcp/)):** YPipe also acts as a stateless MCP Streamable HTTP (`2025-06-18`) server for Claude, ChatGPT, Cursor, Windsurf, and VS Code—exposing `ypipe_inspect_module` and `ypipe_evaluate` across verified [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning) and domain `.knowledgemodule.ypipe` studies (`https://ypipe.com/mcp` for zero-install discovery, upgrading in-place to `http://127.0.0.1:12000/mcp` for 100% local deterministic execution).

### 5. Engine Foundry & Runtimes
Manage 21+ curated local models and 8 self-contained native inference runtimes (`llama.cpp`, `whisper.cpp`, `stable-diffusion.cpp`, `sherpa-onnx`) with zero external dependencies.

*   **Runs on Everyday CPUs & GPUs:** Optimized native runtimes for Intel Core (AVX2), AMD Ryzen & Radeon (Vulkan/ROCm), NVIDIA CUDA, and Apple Silicon (Metal).
*   **Multi-Modal Model Catalog:** Filter and download Text LLMs, Vision-Language Models (VLMs), Whisper STT, Piper/VITS TTS, Stable Diffusion, and Embedding models in one click.
*   **Desktop, Web Mode & Headless Parity:** Run natively in the macOS/Windows/Linux desktop app, open the full multi-tab browser UI on `localhost:3000`, or deploy headlessly via Docker.

---

## Built for Real-World Operations

Everything else you need to take local AI from a laptop desktop client to a sovereign, production-ready enterprise platform.

*   **UI Mode, Headless & Web Mode:** Run YPipe natively in **UI Mode** on Windows, macOS, and Linux, open the full multi-tab workspace in your browser via **Web Mode** (`localhost:3000`), or deploy it as a **Headless** server background service and Docker container with full enterprise logging and plausibility checks.
*   **Zero-Setup Portability & Bundled Runtimes:** Just download and go—no hassle with inference engines or MCP servers, and no need to manage Python, Java, or Node.js environments. Self-contained native runtimes (`llama.cpp`, `whisper.cpp`, `stable-diffusion.cpp`, `sherpa-onnx`) and **Node.js, Python (`uv`), and Java (`JBang`)** are bundled out of the box.
*   **Auto-Gear & Intelligent Model Switchboard:** Don't force a massive, slow model to do a simple task. YPipe acts as an intelligent switchboard where **Auto-Gear** matches each job—Vision OCR on CPU, Whisper speech transcription, SQL generation, or synthesis—to the fastest compact local model, saving compute and latency.
*   **Visual Prototyping to GitOps (`.ypipe` YAML):** Bridge business domain experts and IT/DevOps. Business users design and test workflows visually on desktop or Web Mode, while every resource serializes to declarative Kubernetes-style **`.ypipe` YAML** manifests for Git versioning and automated deployment.
*   **Free, Enterprise Java & Cross-Platform:** No fragile Python dependency hell—built on rock-solid **Enterprise Java** that fits right into corporate IT setups. Completely free to download and run across Windows, macOS, Linux, or any JVM with curated models ready out of the box.
*   **EU AI Act Article 12 Tamper-Evident Audit Trail:** Cryptographically chained execution logs, untruncated run histories, and configurable retention policies support EU AI Act Article 12 record-keeping obligations—built for regulated healthcare, finance, public sector, and industrial environments.

---

## Supported Hardware & OS — Neuro-Symbolic Local AI, Everywhere

YPipe ships self-contained native inference engines (`llama.cpp`, `whisper.cpp`, `stable-diffusion.cpp`, `sherpa-onnx`) and bundled **Node.js, Python (`uv`), and Java (`JBang`)** MCP runtimes across every major operating system and architecture—scaling from **800M zero-GPU business laptops** up to multi-GPU workstations via **Auto-Gear**.

<p align="center">
  <a href="https://youtu.be/4ndYaeDWuas">
    <img src="assets/ypipe-everywhere-hardware-os.png" alt="Watch YPipe — Neuro-Symbolic Local AI, Everywhere on YouTube" width="760">
  </a>
  <br>
  <em>Click to watch YPipe — Neuro-Symbolic Local AI, Everywhere (Hardware &amp; OS Showcase) on YouTube</em>
</p>

| Platform & Architecture | Native Runtime Target | Supported Hardware & Acceleration |
| :--- | :--- | :--- |
| **macOS · Apple Silicon** | `macos-arm64` | MacBook Air, MacBook Pro & Mac Studio — native **Apple Silicon Metal** ([`.dmg`](https://ypiperesources.fsn1.your-objectstorage.com/releases/macOS/2.2.0/ypipe-2.2.0-macos-arm64.dmg)) |
| **Windows 11 · x64** | `windows-x64` | Everyday business laptops (**800M Zero-GPU / AVX2**) up to workstation GPUs (**Vulkan**, **OpenVINO**, **CUDA 12/13**, **ROCm 7**, **SYCL**) ([`.exe`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Windows/2.2.0/ypipe-2.2.0-windows-x64.exe), [`.zip`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Windows/2.2.0/ypipe-2.2.0-windows-x64.zip)) |
| **Windows 11 · ARM64** | `windows-arm64` | **Snapdragon X Elite** Copilot+ laptops (**Adreno OpenCL** & **Vulkan**) |
| **Linux · x86_64** | `linux-x86_64` | Ubuntu, Debian & RHEL laptops, workstations & servers (**CPU/AVX2**, **Vulkan**, **OpenVINO**, **CUDA 12.8/13.4**, **ROCm 7**) ([`.deb`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe_2.2.0_amd64.deb), [`.tar.xz`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe-2.2.0-linux-x64.tar.xz), `Docker`) |
| **Linux · ARM64** | `linux-arm64` | ARM64 workstations, cloud instances & edge nodes (**CPU**, **Vulkan**, **CUDA 13.4**, **Snapdragon**) ([`.deb`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe_2.2.0_arm64.deb), [`.tar.xz`](https://ypiperesources.fsn1.your-objectstorage.com/releases/Linux/2.2.0/ypipe-2.2.0-linux-arm64.tar.xz), `Docker`) |
| **Dedicated GPUs & NPUs** | `Auto-Gear` | **AMD Ryzen AI Max+ Halo** (`gfx1151`) & **Radeon RX** (`ROCm 7` / `Vulkan`), **NVIDIA RTX** (`CUDA 12 & 13`), **Intel Core Ultra & Arc** (`OpenVINO` / `SYCL`) |

---

## Documentation & What's New

*   **[Release Changelog (`CHANGELOG.md`)](CHANGELOG.md)** — Stay up to date with the latest features, improvements, and fixes from our active release stream.
*   **[How-To Guides Index](docs/howtos.md)** — Step-by-step guides for models, MCP couplings, and workflows (including [Accessing YPipe MCP Endpoints](docs/howto-access-mcp-endpoints.md)).
*   **[KnowledgePipes Architecture & User Guide](docs/knowledgepipes-overview.md)** — Deep dive into Stores, Contexts, and Assets.
*   **[Headless & Server Deployment Guide](docs/HEADLESS.md)** — Running YPipe headlessly via CLI, systemd, Docker, and Kubernetes.
*   **[Predefined Models (`Models/`)](Models/)** & **[MCP Integration Blueprints (`McpIntegrationBlueprints/`)](McpIntegrationBlueprints/)** — Browse ready-to-use `apiVersion: "ypipe.com/v2"` model and MCP blueprint manifests ([Blueprint Schema Guide](docs/McpIntegrationBlueprints.md) · [SmartPipe Schema Guide](docs/smartpipes-schema-properties.md)).
*   **[Neuro-Symbolic AI Platform Hub](https://ypipe.com/neuro-symbolic-ai/)** ([Deutsch: Neurosymbolische KI](https://ypipe.com/de/neurosymbolische-ki/)) — Deep dive into the neuro-symbolic `ypipe Manifold Engine`, Safe Abstention, and ontology grounding.
*   **[Local MCP Platform & Couplings](https://ypipe.com/local-mcp-platform/)** ([Deutsch: Lokale MCP-Plattform](https://ypipe.com/de/lokale-mcp-plattform/)) — Bundled Node.js, Python (`uv`), and Java (`JBang`) MCP runtimes with zero cloud SQL row egress.
*   **[YPipe Neuro-Symbolic KnowledgeModule MCP Server (`https://ypipe.com/mcp/`)](https://ypipe.com/mcp/)** — Connect Claude, ChatGPT, Cursor, Windsurf, and VS Code to discover and deterministically evaluate `.knowledgemodule.ypipe` packs locally (`http://127.0.0.1:12000/mcp`).
*   **[YPipe Reasoning Hub & Open Medical Reasoning](https://ypipe.com/reasoning/)** ([GitHub: `neurosymbolic-ai/open-medical-reasoning`](https://github.com/neurosymbolic-ai/open-medical-reasoning)) — Machine-verifiable neuro-symbolic KnowledgeModules with 1-click local launchers.
*   **[Reproducible Neuro-Symbolic Benchmarks](https://ypipe.com/benchmarks/)** ([Deutsch: Benchmarks](https://ypipe.com/de/benchmarks/)) — BFCL V4 tool-calling (800M jumping 19.62% → 79.17%) and 22 ms CPU INT8 ONNX Schema.org JSON-LD extraction.
*   **[AI Agent, MCP & EU AI Act Readiness Scorecard](https://ypipe.com/scorecard/)** ([Deutsch](https://ypipe.com/de/scorecard/)) — Free 60-second browser-local governance check.
*   **[Free Text-to-Schema.org JSON-LD Extractor](https://ypipe.com/tools/json-ld-extractor/)** — In-browser neuro-symbolic extraction with an INT8 ONNX GLiNER model.

---

## Skip the Learning Curve

Move beyond generic chatbots and bring sovereign **Local AI** into your core business operations. Our **Local AI & MCP Architecture Team** at **[iunera](https://www.iunera.com)** helps you size hardware, tune compact models, and dock your enterprise data and functions via hardened **[Enterprise MCP Servers](https://www.iunera.com/enterprise-mcp-server-development/)**:

*   **Tailored Local AI Rollout:** We match the right compact local models to your existing CPUs and GPUs, engineer Neuro-Symbolic Manifold rules, and set up headless or on-premise YPipe deployments.
*   **Custom Enterprise MCP Servers:** We design and build production-hardened [MCP servers](https://www.iunera.com/enterprise-mcp-server-development/)—with SSO/OAuth 2.0, permission checks, and enterprise semantics—so local AI agents safely execute business functions.
*   **Legacy & Big Data Integration:** We bridge YPipe and KnowledgePipes RAG with your internal SQL databases, SAP, Apache Druid time-series clusters, and private document silos—fully offline, supporting GDPR-compliant processing because data never leaves your infrastructure.

**[Talk to Our Local AI Architects (`contact@iunera.com`)](mailto:contact@iunera.com)** | **[Visit iunera.com →](https://www.iunera.com/)**

---

## Terms of Use & Proprietary Status

**YPipe** is currently released as an **Exclusive Technical Preview**.

*   **Free for Use:** You are free to download, run, and integrate YPipe into your personal or enterprise workflows during this preview period.
*   **Proprietary Rights:** All rights, title, and interest in and to the software (including the **ypipe Manifold Engine** and underlying orchestration architecture) remain the exclusive property of **iunera** and the respective developers.
*   **Restrictions:** Redistribution, modification, or decompilation of the YPipe binaries is strictly prohibited without express written consent from iunera.
*   **Future Licensing:** iunera reserves the right to introduce commercial licensing tiers or modified terms of use as the project evolves toward full production release.

**Regulatory Notice:** YPipe is not a medical device within the meaning of Regulation (EU) 2017/745 (MDR). Clinical examples in this README and on ypipe.com are demo scenarios and are not intended for diagnostic or therapeutic decisions.

For custom licensing or white-label integration requests, please **[Contact our Architectural Team](mailto:contact@iunera.com)**.

<p align="left">
  <img src="assets/logo-corporate.svg" alt="iunera Corporate Logo" width="150">
</p>

© 2026 YPipe by iunera. All Rights Reserved.
[Imprint](https://iunera.com/imprint/) | [Privacy Policy](https://iunera.com/privacy-policy/) | [Cookie Policy](https://iunera.com/cookie-policy/)

[![mcptry](https://mcptry.com/badge/com.ypipe/mcp)](https://mcptry.com/servers/com.ypipe/mcp)

# YPipe SmartPipe Schema Properties

This document outlines the complete structural schema for a YPipe SmartPipe `.ypipe` manifest file. SmartPipes use a Kubernetes-style YAML declarative syntax to define complex AI agent workflows, DAGs (Directed Acyclic Graphs), triggers, and configuration metadata.

---

## 1. Root Manifest Structure

Every `.ypipe` file requires standard Kubernetes-style metadata wrappers.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `apiVersion` | String | The uniform API schema version for `.ypipe` manifests. | `"ypipe.com/v2"` |
| `kind` | String | The manifest kind. Must be `SmartPipe`. | `"SmartPipe"` |
| `metadata` | Object | Metadata grouping block. | *(See below)* |
| `spec` | Object | The primary specification block containing the logic. | *(See below)* |

### 1.1. `metadata` Block

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `name` | String | **Required.** The unique, URL-friendly identifier/slug for this flow. *Note: `metadata.name` + `metadata.namespace` must be strictly unique across the system.* | `customer-support-triage` |
| `namespace` | String | The tenant namespace this flow belongs to. Defaults to `default`. | `system` |
| `version` | String | Version tracking for the pipeline. | `1.0.0` |
| `author` | String | The author or owner of the pipeline. | `John Doe` |

---

## 2. The `spec` Block

The `spec` block contains the actual workflow logic, configurations, and step definitions.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `label` | String | **Required.** Human-readable display name for the flow. | `Support Ticket Triage` |
| `description` | String | Description of the flow's purpose. | `Categorizes support tickets.` |

| `inputs` | Map | Schema of expected inbound payload variables. | `ticket_subject: { type: "string" }` |
| `triggers` | List | Array of trigger configurations (HTTP Webhooks, Web Forms, etc.). | `[{ type: "http", method: "POST", generateWebInterface: true }]` |
| `secrets` | Map | Declared secrets required by this flow. | `api_key: { type: "env" }` |
| `knowledge` | Map | Bound vector knowledge bases or contextual memories. | *(Internal Map)* |
| `steps` | List | **Required.** Array of execution steps forming the DAG. | *(See Steps below)* |
| `audit_trail` | Boolean | Optional per-flow override for cryptographic execution audit trail recording. | `true` |

---

## 3. Step Definitions

Steps in the `spec.steps` array define the actual execution nodes of the DAG. Every step shares a common set of base properties, and requires a `type` that dictates its specific functionality.

### 3.1. Common Step Properties (All Types)

These properties can be applied to **any** step regardless of its `type`.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `id` | String | **Required.** Unique node identifier within the DAG. | `extract_entities` |
| `type` | String | **Required.** The execution type of the step. | `inference` |
| `input` | String | The generic SpEL template or input string fed to the step. | `${inputs.ticket_body}` |
| `nocheckpoint`| Boolean | If true, the output of this step is not saved to history. | `false` |
| `exclude` | List | A list of string keys to strip/redact from the step's output map before it gets checkpointed to history. Very useful for hiding sensitive data or massive payloads from the database. | `["password", "raw_image"]` |
| `stateless` | Boolean | Controls conversational memory. By default (`false`), the step shares a continuous chat history with the entire flow. If `true`, the LLM starts with a completely fresh, isolated context window for this step. **Defaults to false.** | `true` |
| `runIf` | String | SpEL boolean condition evaluating if this step should run. | `${outputs.step_1.confidence > 0.8}` |
| `iterateOver` | String | SpEL expression resolving to an Array to execute this step in a loop. | `${outputs.list_generator}` |

---

### 3.2. Step-Specific Properties

Depending on the `type` specified, the step requires or supports additional configuration properties.

#### `inference` (LLM/Vision Execution)
Executes a prompt against an AI model.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `model` | String | The YPipe model identifier to use, typically formatted as `namespace/model_id`. | `system/qwen-3p5-text-only-bs-0p8b` |
| `parameters` | Map | Generation constraints (temperature, tokens, etc.). | `temperature: 0.2` |
| `prompts.system` | String | The system prompt template. | `You are a helpful assistant.` |
| `prompts.user` | String/Object | The user prompt template or structured JSON input. | `Summarize this: ${prior.output}` |
| `mcpIntegrations` | List | Specific MCP servers/tools granted to this inference step. | `[{ serverName: "filesystem" }]` |
| `ragIntegrations` | List | Scoped KnowledgePipe Contexts bound to this inference step for RAG retrieval. | `[{ contextRef: "default/corporate-docs" }]` |

#### `audio_transcribe` (Local Speech-to-Text / Whisper)
Transcribes an audio input or recording offline via `whisper.cpp`.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `model` | String | The STT model identifier. | `system/whisper-small-q8-0` |
| `audio_url` | String | Audio payload or SpEL expression resolving to audio input. | `${prior.output}` |
| `language` | String | Language code (`auto`, `en`, `de`, etc.). | `auto` |
| `temperature` | Float | Decoding temperature. | `0.0` |
| `stepMs` / `lengthMs` / `keepMs` | Integer | Optional sliding-window live transcription parameters (ms). | `3000` / `10000` / `200` |

#### `audio_gen` (Local Text-to-Speech / Piper VITS)
Synthesizes speech audio from text offline via `sherpa-onnx`.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `model` | String | The TTS model identifier. | `system/piper-vits-en-us-amy-low` |
| `prompt` | String | Text to synthesize (falls back to `input`). | `${prior.output}` |
| `format` | String | Output audio format (e.g., `wav`). | `wav` |
| `speed` | Float | Speech playback speed multiplier. | `1.0` |

#### `image_gen` (Local Image Generation / Stable Diffusion & FLUX)
Generates images locally via `stable-diffusion.cpp`.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `model` | String | The image generation model identifier. | `system/flux-2-klein-base-4b` |
| `prompt` | String | Image generation prompt. | `${prior.output}` |
| `samplingMethod` | String | Diffusion sampler (e.g., `euler_a`, `euler`). | `euler_a` |
| `steps` | Integer | Number of denoising steps. | `4` |
| `cfgScale` | Double | Classifier-free guidance scale. | `1.0` |
| `width` / `height` | Integer | Output image dimensions in pixels. | `1024` / `1024` |
| `seed` | Long | Deterministic RNG seed (`-1` for random). | `42` |

#### `knowledgepipe_rag_sink` (KnowledgePipes Vector RAG Sink)
Chunks, embeds, and indexes pipeline output directly into a `KnowledgePipeStore`.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `storeRef` | String | Target `KnowledgePipeStore` reference (`namespace/name`). | `default/local-knowledge` |
| `metadata` | Map | Metadata key-value tags stamped onto every ingested chunk. | `{ category: "WORK", doc_type: "NOTE" }` |
| `enableChunking` | Boolean | Split text into overlapping token chunks before embedding. | `true` |
| `chunkSize` | Integer | Maximum token size per chunk. | `500` |
| `chunkOverlap` | Integer | Token overlap between consecutive chunks. | `50` |
| `saveChunksToDisk` | Boolean | Persist chunk artifacts on disk alongside vector indexing. | `true` |

#### `javascript` (Code Execution)
Executes a raw server-side Javascript snippet.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `script` | String | The JS code to execute. Can mutate the context state. | `return input.toUpperCase();` |

#### `file_writer` (Write File to Disk)
Writes the evaluated `input` property into a local file.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `filePath` | String | Absolute or relative path to the destination file. | `/tmp/output.txt` |
| `append` | Boolean | If true, appends to the file instead of overwriting. | `true` |

#### `file_reader` (Read File from Disk)
Reads content from a local file and loads it into the state.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `filePath` | String | Absolute or relative path to the source file. | `/tmp/data.csv` |
| `targetVariable` | String | The context variable to assign the file contents to. | `file_data` |
| `isPicture` | Boolean | Read the file as a base64 encoded image for VLM. | `false` |

#### `http_caller` (Webhook/API Call)
Triggers a REST API call. *(Note: Standard HTTP headers and body properties are planned for future expansions).*

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `url` | String | The destination URL to invoke. | `https://api.example.com/data` |
| `method` | String | The HTTP Method to use. | `POST`, `GET` |

#### `output_page_sink` (Web Page Generation)
Creates a human-readable web UI rendering the pipeline results.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `generateWebInterface`| Boolean| If true, auto-generates a standard web UI for the output. | `true` |
| `useCallback` | Boolean | Whether to trigger an asynchronous callback on completion. | `false` |
| `callbackUrl` | String | The webhook URL to hit upon completion. | `https://.../callback` |
| `titlePicture` | String | Image URL for the generated page header. | `/images/hero.png` |
| `useCustomHtml`| Boolean | If true, uses the provided raw HTML string instead of standard UI.| `false` |
| `customHtml` | String | Raw HTML template to render the output state. | `<h1>${outputs.summary}</h1>` |

#### `human_interaction_gate` (Human-in-the-Loop)
Pauses execution and sends an interactive form to a human operator for input before resuming.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `allowPictureUpload` | Boolean | Whether the human user can attach an image. | `true` |
| `customFormFields` | List | Array defining the form schema (`name`, `type`, `label`). | `[{name: "approval", type: "boolean"}]` |

#### `context_memory_sink` (Vector/Memory Sink)
Stores the output result into a Long-Term Vector Memory collection.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `memoryCollectionId` | String | The ID of the Vector Memory collection to write to. | `support_kb` |

#### `input_required` (Blocking Request)
Asserts that a specific user message or payload is present.

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `userMessage` | String | The prompt shown if the required input is missing. | `Please provide your ID.` |

---

## Example SmartPipe YAML

```yaml
apiVersion: "ypipe.com/v2"
kind: "SmartPipe"
metadata:
  name: "ticket-triage"
  namespace: "system"
spec:
  label: "Ticket Triage"
  description: "Categorize inbound tickets"
  triggers:
    - type: "http"
      id: "trigger_http"
      method: "POST"
      generateWebInterface: true
      formFields:
        - name: "ticket_body"
          type: "text"
          label: "Support Ticket"
  steps:
    - id: "analyze_sentiment"
      type: "inference"
      model: "system/qwen-3p5-text-only-bs-0p8b"
      input: "${inputs.ticket_body}"
      stateless: true
      prompts:
        system: "You categorize support tickets. Return JSON."
        user: "${inputs.ticket_body}"
    - id: "render_result"
      type: "output_page_sink"
      input: "${analyze_sentiment.output}"
      generateWebInterface: true
```

# EdgeAnalyzer Mobile — Architecture & Design Specification 📱⚡

**EdgeAnalyzer Mobile** is an on-device multimodal AI assistant, **LAN Thick Mobile Compute Worker**, and **One-Tap Multi-Agent Remote Control** for Android. Built with React Native, Expo SDK 54, native `llama.cpp` bindings (`llama.rn`), and a custom Kotlin Expo foreground service, it seamlessly executes local inference (using Adreno/OpenCL GPU acceleration), serves OpenAI-compatible edge completions to the Desktop `HybridMeshRouter`, orchestrates Python agents with cross-device HITL approvals, and tracks distributed telemetry waterfalls synced to self-hosted Langfuse.

This document details the system design, mobile worker runtime, Agent Control Plane UI, database schemas, hybrid RAG pipelines, and distributed telemetry outbox architecture.

---

## 1. System Overview & Technology Stack

| Layer | Technology | Operational Role |
| --- | --- | --- |
| **App Framework** | React Native 0.81.5 / Expo SDK 54 | Native Android application lifecycle, navigation, and UI components |
| **On-Device Inference** | `llama.rn` (v0.13.0-rc.0) / `llama.cpp` | Local GGUF LLM and VLM execution via JNI/C++ bindings (`streamCompletion` & `streamOpenAIChat`) |
| **Local Acceleration** | OpenCL / Qualcomm Adreno GPU | On-device hardware acceleration for mobile Snapdragon SoCs |
| **Native Mobile Worker** | Kotlin `EdgeComputeWorkerService.kt` (Port `8765`) | Foreground HTTP/SSE server handling `/v1/edge/chat`, `/api/mesh/telemetry`, & on-demand GGUF hot-swap |
| **Distributed Mesh** | `MeshClientService` (WS `/mcp` + `/24` Auto-IP Healing) | LAN peer discovery, self-healing IP sync, remote streaming, and Agent Control Plane RPC/REST client |
| **Agent Control Plane UI** | `AgentsHubScreen.tsx` + `AgentRunScreen.tsx` | 2-level READY agents hub, dynamic input forms, live Todos/badges, cross-device HITL modal & Artifact reader |
| **Vision & Preprocessing** | Google ML Kit + `expo-image-manipulator` | ~25ms on-device OCR and 448px visual downscaling |
| **Persistence Engine** | `expo-sqlite` / SQLite 3 (WAL mode) | Local persistence for conversations, notebooks, vector blobs, mesh peers, and telemetry spans |
| **Full-Text & Vector Search** | SQLite FTS5 + Cosine Similarity (`Float32Array`) | On-device hybrid RAG search |
| **Telemetry & Observability** | `TelemetryService` + SQLite Outbox + `TelemetryInspectorScreen` | Offline-first distributed waterfall trace capture and Langfuse sync engine |
| **Secure Key Store** | `expo-secure-store` / Android Keystore | AES-256 encrypted storage for search API credentials |

---

## 2. Comprehensive Directory Structure

```text
app-code/
├── app/
│   ├── _layout.tsx                         # Safe Area Provider, Root Theme & Navigation Shell
│   └── index.tsx                           # Main Controller, Workspace Router & Worker SSE Hot-Swap Bridge
├── modules/
│   └── model-file/                         # Custom Native Android Expo Module
│       ├── android/src/main/java/expo/modules/modelfile/
│       │   ├── EdgeComputeWorkerService.kt # Foreground HTTP/SSE Worker Server (Port 8765: /v1/edge/chat)
│       │   ├── ModelFileModule.kt          # SAF Content Resolver, GGUF Validator & JS/Kotlin Event Bridge
│       │   └── ModelFileView.kt            # Native view helper
│       └── src/
│           └── ModelFileModule.ts          # TypeScript native method & listener declarations
├── src/
│   ├── components/
│   │   ├── ComputeTargetSwitcher.tsx       # Compute target selector pill & quick mesh status bar
│   │   ├── ConversationDrawer.tsx          # Workspace navigation (Chat, Studio, MindSpace, Advisor, Telemetry, 🤖 Agents)
│   │   ├── MobileWorkerToggle.tsx          # Foreground Mobile Compute Worker toggle (Port 8765)
│   │   ├── ModelRegistryModal.tsx          # Text GGUF / Vision Pair (Base + mmproj) manager
│   │   ├── PairDesktopModal.tsx            # PIN/IP Desktop Supernode pairing modal
│   │   ├── SearchSettingsModal.tsx         # Brave / Tavily search configuration
│   │   └── UniversalNodePickerModal.tsx    # Modal for selecting active LAN mesh compute target
│   ├── database/
│   │   ├── db.ts                           # SQLite initialization, WAL mode, FTS5 virtual tables, indexing
│   │   └── repository.ts                   # Unified CRUD, mesh_peers & Telemetry span persistence layer
│   ├── models/
│   │   └── types.ts                        # Core domain contracts, trace models, and metadata schemas
│   ├── types/
│   │   └── agentTypes.ts                   # MVP-4 Agent manifest, run, event, interrupt & WS notification types
│   ├── screens/
│   │   ├── StudioScreen.tsx                # Ephemeral multimodal vision playground & receipt scanner
│   │   ├── TelemetryInspectorScreen.tsx    # Multi-conversation waterfall inspector + trace deep-link filter
│   │   ├── agents/
│   │   │   ├── AgentsHubScreen.tsx         # 2-level READY Agents catalog, "Needs Your Input" banner & per-agent runs
│   │   │   └── AgentRunScreen.tsx          # Dynamic launch form, Prompt banner, Todos, badges, HITL modal & Artifact reader
│   │   ├── advisor/
│   │   │   ├── AdvisorWorkspaceScreen.tsx  # Communication subtext analyzer & 3-tier reply generator
│   │   │   ├── ContactDetailScreen.tsx     # Contact dynamics, style preferences & timeline
│   │   │   └── RelationshipHubScreen.tsx   # Contact directory & quick mode launcher
│   │   └── mindspace/
│   │       ├── AssetViewerModal.tsx        # Asset detail viewer with OCR, knowledge cards, and notes
│   │       ├── MindspaceHomeScreen.tsx     # Notebook project directory
│   │       └── NotebookDetailScreen.tsx    # Dual-Scope RAG chat & scratchpad editor
│   ├── services/
│   │   ├── CommunicationAdvisorService.ts  # Dialogue extraction & style evolution
│   │   ├── ContextManager.ts               # Token sliding-window context assembly
│   │   ├── DocumentInspectorService.ts     # ML Kit OCR + 448px image preprocessing
│   │   ├── EmbeddingService.ts             # On-device background embedding generator
│   │   ├── LLMService.ts                   # Native llama.rn lifecycle, streaming & OpenAI tool-calling engine
│   │   ├── MeshClientService.ts            # LAN peer sync, /24 Auto-IP healing, WS /mcp & Agent Control Plane API
│   │   ├── MeshIdentityService.ts          # Persistent node_id / node_name / tier identity manager
│   │   ├── MindspaceIngestionService.ts    # Asset staging, knowledge card building & chunking
│   │   ├── MindspaceRAGService.ts          # Modality-Balanced Hybrid RRF retrieval
│   │   ├── MindspaceSynthesisService.ts    # Two-stage autonomous web synthesis report generator
│   │   ├── MobileWorkerService.ts          # Lifecycle controller for EdgeComputeWorkerService
│   │   ├── ModelManager.ts                 # Storage staging & safe GGUF loader
│   │   ├── SecureStorageService.ts         # Encrypted API key management
│   │   ├── SemanticMemoryService.ts        # Turn fact extraction & cross-session memory recall
│   │   ├── TelemetryService.ts             # Trace orchestrator, local SQLite outbox & Langfuse flusher
│   │   └── ToolOrchestrator.ts             # Bounded multi-step ReAct tool execution loop
│   └── tools/
│       ├── ToolRegistry.ts                 # Central tool registry
│       ├── types.ts                        # Tool interface definitions
│       └── builtin/                        # calculator.ts, location.ts, weather.ts, webSearch.ts
```

---

## 3. Core Architecture & Execution Pipelines

### A. Compute Routing, Auto-IP Healing & Hybrid Mesh Failover

The application routes LLM inference across local Snapdragon hardware (`llama.rn`), paired Desktop GPU supernodes (Ollama via `/mcp`), and peer Thick Mobile Workers (port `8765`). If a paired peer's IP changes across Wi-Fi DHCP leases, `MeshClientService.healUnreachablePeers()` performs a batched `/24` subnet sweep probing `/api/mesh/telemetry` and silently updates `mesh_peers` in SQLite based on self-reported `nodeId`/`nodeName`.

```mermaid
flowchart TD
    PROMPT["User Query / Request"]
    TARGET{"Selected Compute Target"}

    PROMPT --> TARGET

    TARGET -->|Local Device| LOCAL["LLMService (llama.rn)<br/>Snapdragon OpenCL GPU"]
    TARGET -->|Desktop GPU Node| MESH["MeshClientService (WS /mcp)<br/>Priority Queue & Tool Resume"]
    TARGET -->|Mobile Worker Peer| WORKER["Mobile Peer (:8765)<br/>SSE Stream"]
    TARGET -->|Peer Unreachable| HEAL["/24 Subnet Auto-IP Healing<br/>Silent SQLite mesh_peers Update"]

    LOCAL --> TRACE["TelemetryService: End-to-End Tracing"]
    MESH --> TRACE
    WORKER --> TRACE
```

---

### B. Thick Mobile Compute Worker & OpenAI Tool-Calling Bridge (MVP 4)

When enabled via `MobileWorkerToggle`, `EdgeComputeWorkerService.kt` runs a foreground HTTP/SSE server on port `8765` that integrates directly with the Desktop Daemon's `HybridMeshRouter`:

- **Capability & Catalog Advertisement (`GET /api/mesh/telemetry`)**: Publishes `nodeId`, `nodeName`, `activeModel`, `availableModels` (synced from SQLite via `setWorkerInstalledModels`), `nCtx` (`4096`), `supportsTools`, `supportsStructuredOutput`, `supportsVision`, `batteryPct`, and `thermalState`.
- **OpenAI Worker Endpoint (`POST /v1/edge/chat`)**: Emits `onWorkerEdgeChatRequest` to `app/index.tsx`, executing `LLMService.streamOpenAIChat()` and streaming typed SSE events (`status`, `delta`, `tool_calls`, `done`, `error`) back to Desktop's `MobileWorkerAdapter`.
- **Native Tool Calling & Raw Prefix Suppression (`LLMService.streamOpenAIChat`)**:
    - Uses `llama.rn`'s native `jinja: true` + OpenAI `tools` / `response_format` path first, falling back to prompt-injected tool schemas + `extractFallbackToolCalls()` when needed.
    - Buffers raw tool-call prefixes (`{`, `<|python_tag|>`, `<tool_call>`) while tools are active so raw syntax never leaks into `delta.content` ahead of structured `delta.tool_calls` chunks.
- **On-Demand GGUF Hot-Swap**: When `POST /v1/edge/chat` targets an installed GGUF that is not currently loaded, `app/index.tsx` immediately emits a pre-stream `status` event (`model_switching`), shows an amber hot-swap banner (`🔄 Switching mobile model...`) in the UI, loads the requested weights onto the Snapdragon GPU via `ensureModelLoaded()`, and begins streaming without triggering premature Desktop failover. Standard error codes (`WORKER_BUSY`, `MODEL_NOT_FOUND`, `CTX_EXCEEDED`, `OOM`) allow Desktop to fail over cleanly before the first token.

---

### C. Mobile Agent Control Plane & Cross-Device HITL (MVP 4)

Accessible via `ConversationDrawer` → **WORKSPACES → 🤖 Agents**, powered by the persistent Desktop WebSocket (`/mcp`) inside `MeshClientService` (which stays active even when chat targets a local model).

```mermaid
sequenceDiagram
    participant Phone as Android App (AgentRunScreen)
    participant Daemon as Desktop Daemon (AgentRunManager)
    participant Runner as Python Agent (edge_runner.py)
    participant Admin as Desktop Admin UI

    Phone->>Daemon: WS RPC `agent.run_start` (agentId, inputs, originClientId)
    Daemon->>Runner: Spawn `uv run ... edge_runner.py` (ephemeral edge_run_* token)
    Runner-->>Daemon: JSONL `todo_update` / `node_step` + Gateway `route_decision`
    Daemon-->>Phone: Broadcast `agent.run_event` (Live Todos + 💻/📱 Device Badges)
    Runner-->>Daemon: JSONL `interrupt` (WAITING_FOR_INPUT)
    Daemon-->>Phone: Broadcast `agent.run_interrupt` (priorityTargetClientId = mobile)
    Daemon-->>Admin: Broadcast `agent.run_interrupt` (Take Over Banner)
    Note over Phone,Admin: Either device answers (Approve / Edit / Reject + constraints)
    Admin->>Daemon: WS RPC `agent.run_resume` (Atomic SQLite CAS)
    Daemon->>Runner: Write resume JSONL to stdin -> Command(resume=...)
    Daemon-->>Phone: Broadcast `agent.run_resumed` (Auto-Dismisses Mobile Modal)
    Runner-->>Daemon: JSONL `completed` + `_scan_artifacts()`
    Phone->>Daemon: GET /api/v1/agents/runs/:runId/artifacts/report.md
```

#### Key Mobile Agent UI Flows:
1. **Two-Level `AgentsHubScreen.tsx`**:
    - **Level 1 (Agents Tab)**: Displays only `READY` agents (`GET /api/v1/agents?onlyReady=true`) plus a highlighted top **"Needs Your Input"** banner for any run paused in `WAITING_FOR_INPUT` (regardless of whether it was launched on Desktop or Mobile).
    - **Level 2 (Per-Agent Runs View)**: Tapping an agent opens its dedicated history view featuring **New Run** and up to 25 recent runs filtered strictly to that agent (`GET /api/v1/agents/runs?limit=25&agentId=<id>`).
2. **Live Execution & HITL in `AgentRunScreen.tsx`**:
    - **Dynamic Pre-Run Form**: Renders native inputs from `manifest.inputs[]` (`string`, `textarea`, numeric `-`/`+` stepper, `boolean` `Switch`, and `select` chips).
    - **Full-Width Prompt Banner**: Keeps the submitted task brief/prompt clearly visible across the top of the live run view.
    - **Live Todos & `route_decision` Device Badges**: Syncs real-time checklists from `todo_update` and renders color-coded `💻 Desktop` / `📱 Mobile` routing badges showing the requested alias, resolved model, and `routing_reason`.
    - **Foreground Catch-Up Replay**: Listens to React Native `AppState` (`active`) and replays missed events via `GET /api/v1/agents/runs/:runId/events?afterSeq=<lastSeq>`.
    - **Cross-Device Keyboard-Aware HITL Modal**: Auto-opens when `priorityTargetClientId` matches the phone (`mobile:<node_id>`); lifts smoothly above the Android keyboard via `Keyboard.addListener`; supports `hitl_approval` (**Approve**, **Edit** inline task list, **Reject**, plus optional constraints) and `user_input` (text / JSON-Schema); auto-dismisses immediately on `agent.run_resumed` if resolved on Desktop.
    - **Safe-Area In-App Artifact Reader**: Conditionally mounted `<Modal>` honoring `insets.top` / `StatusBar.currentHeight` and `insets.bottom` for reading and copying `.md`/`.json` artifacts.
    - **One-Tap Trace Jump**: Header **Trace** button navigates directly into `TelemetryInspectorScreen` filtered to that run's `traceId` and `sessionId`.

---

### D. Offline-First Distributed Telemetry Architecture

Every turn across Chat, MindSpace, Studio, and Advisor generates hierarchical telemetry spans stored in the local SQLite table `local_telemetry_spans`. The spans are pushed to the Desktop Daemon when connected, which relays them to self-hosted Langfuse via `LangfuseOtlpForwarder`.

```mermaid
sequenceDiagram
    participant App as Mobile App Workspace
    participant Tel as TelemetryService
    participant DB as SQLite (local_telemetry_spans)
    participant Outbox as Background Flusher
    participant Desktop as Desktop Daemon (LangfuseOtlpForwarder)

    App->>Tel: startSpan('client.turn_orchestration')
    App->>Tel: startSpan('desktop.ollama_inference') / ('client.llm')
    Tel->>DB: Save Span Record (synced_to_server = 0)

    loop Heartbeat Ready or Manual Sync
        Outbox->>DB: Query unsynced spans (LIMIT 50)
        DB-->>Outbox: Return span batch
        Outbox->>Desktop: POST /api/mesh/telemetry/sync (or WS mcp.telemetry_sync)
        Desktop-->>Outbox: ACK synced_span_ids
        Outbox->>DB: UPDATE local_telemetry_spans SET synced_to_server = 1
    end
```

#### Telemetry Metrics Tracked per Turn:
- **TTFT (Time To First Token)**: Latency in milliseconds from request invocation to the first emitted token chunk ($t_{\text{first}} - t_{\text{start}}$).
- **Generation Speed**: Measured in output tokens per second ($\text{tok/s}$).
- **Distributed Latency Breakdown**: Proportional visualization of `retriever`, `desktop.queue_wait`, `generation`, and `tool` execution spans.

---

### E. Multimodal Knowledge Ingestion & Hybrid RAG

To preserve VRAM and prevent context degradation, images ingested into MindSpace notebooks are transformed into structured Markdown knowledge cards via Google ML Kit OCR and VLM processing:

```mermaid
flowchart TD
    ASSET["Uploaded Photo / Screenshot / PDF"]
    OCR["Google ML Kit OCR (~25ms)"]
    VLM["SmolVLM / Qwen2-VL Analysis Pass"]

    ASSET --> OCR
    ASSET --> VLM

    OCR --> K_CARD["Structured Knowledge Card<br/>Extracted text, UI elements, subjects, dates"]
    VLM --> K_CARD

    K_CARD --> CHUNK["Sliding Window Chunking<br/>350 chars, 50 overlap"]
    CHUNK --> EMBED["EmbeddingService Float32Array"]

    EMBED --> DB[("SQLite: asset_chunks & asset_chunks_fts")]
```

#### Retrieval Algorithm: Modality-Balanced Reciprocal Rank Fusion (RRF)

When querying a notebook across both visual and text assets, EdgeAnalyzer combines dense vector similarity with sparse FTS5 lexical matching. For a document chunk $d$, its RRF score $S_{\text{RRF}}(d)$ is calculated as:

$$S_{\text{RRF}}(d) = \frac{1}{60 + r_{\text{dense}}(d)} + \frac{1}{60 + r_{\text{sparse}}(d)}$$

where $r_{\text{dense}}(d)$ and $r_{\text{sparse}}(d)$ represent the ordinal ranks from dense vector cosine search and SQLite FTS5 BM25 search, respectively. Top candidates are partitioned equally between visual assets and text documents to prevent large PDFs from swamping image snippets.

---

## 4. Hardware Parameters & VRAM Tuning

Model loading configurations in `LLMService.ts` are optimized for mobile Qualcomm Snapdragon Adreno GPUs:

| Parameter | Configuration | Technical Explanation |
| --- | --- | --- |
| `use_mlock` | `false` | Disables memory locking to prevent Android `SurfaceFlinger` UI freezes |
| `n_gpu_layers` | `99` | Offloads all transformer blocks to Adreno GPU via OpenCL |
| `n_threads` | `4` | Prevents CPU thread starvation on Kryo performance cores |
| Text `n_ctx` | `4096` | Allocated context window size for textual turns & mobile worker admission gate |
| Text `n_batch` | `512` | Token processing batch size |
| Vision `n_ctx` | `2048` | Restricted context size to conserve VRAM during multimodal passes |
| Vision `n_batch` | `256` | Reduced batch evaluation size for `mmproj` tensor evaluation |

---

## 5. Local Database Schema (`edge_analyzer.db`)

SQLite handles data persistence with Write-Ahead Logging (WAL) enabled.

### A. Telemetry Storage (`local_telemetry_spans`)

| Column | Type | Description |
| --- | --- | --- |
| `span_id` | `TEXT PRIMARY KEY` | UUID identifying the individual span |
| `trace_id` | `TEXT NOT NULL` | Root UUID representing the entire conversation turn |
| `session_id` | `TEXT NOT NULL` | Conversation, notebook, studio, or agent session ID |
| `parent_span_id` | `TEXT` | Parent span ID for nested waterfall trees |
| `name` | `TEXT NOT NULL` | Span name (e.g., `client.turn_orchestration`, `desktop.ollama_inference`) |
| `observation_type` | `TEXT NOT NULL` | `'span'` \| `'generation'` \| `'tool'` \| `'retriever'` |
| `target_device` | `TEXT NOT NULL` | Target host (e.g., `'local_snapdragon'`, `'desktop_legion'`) |
| `start_time` | `INTEGER NOT NULL` | Span start epoch (ms) |
| `end_time` | `INTEGER` | Span completion epoch (ms) |
| `duration_ms` | `INTEGER NOT NULL` | Total span execution duration (ms) |
| `ttft_ms` | `INTEGER` | Time to first token (ms) for generation spans |
| `tok_per_sec` | `REAL` | Tokens per second generation rate |
| `prompt_tokens` | `INTEGER` | Input token count |
| `completion_tokens` | `INTEGER` | Output token count |
| `status` | `TEXT DEFAULT 'OK'` | `'OK'` \| `'ERROR'` |
| `error_message` | `TEXT` | Exception snippet if execution failed |
| `attributes_json` | `TEXT` | JSON key-value store for tool args, VRAM, and model metadata |
| `synced_to_server` | `INTEGER DEFAULT 0` | `0` = pending in offline outbox; `1` = synced to Desktop/Langfuse |
| `created_at` | `INTEGER NOT NULL` | Insertion timestamp |

### B. Core Application & Mesh Persistence

- **`conversations` & `messages`**: Manages thread state, active model assignments, timestamps, and full-text search indexed in `messages_fts`.
- **`notebooks`, `notebook_assets` & `asset_chunks`**: Stores MindSpace project containers, scratchpad notes, OCR/Markdown knowledge cards, 350-character chunks with `Float32Array` vector embeddings (`BLOB`), and `asset_chunks_fts` FTS5 index.
- **`contacts`, `contact_interactions` & `contact_facts`**: Tracks interpersonal relationships, subtext analyses, user reply choices, and extracted contact facts.
- **`mesh_peers` & `mesh_node_config`**: Stores paired Desktop and Mobile peers (`node_id`, `node_name`, `device_tier`, `shared_token`, `last_known_ip`, `last_known_port`) silently updated by `/24` Auto-IP healing, along with local worker identity and cluster configuration.

---

## 6. Telemetry Inspector User Interface

The full-screen Telemetry Inspector (`TelemetryInspectorScreen.tsx`) is accessible via the Navigation Drawer (`WORKSPACES` $\rightarrow$ `📊 Telemetry Inspector`) or directly from `AgentRunScreen` via the **Trace** button.

### Inspector Features:
1. **Live Sync Status Strip & Trace Filter Bar**:
    - Displays `Langfuse Connected • All spans synced` vs `Offline Outbox • N span(s) queued` with a manual **Sync** trigger that flushes local SQLite spans to the Desktop `LangfuseOtlpForwarder` → self-hosted Langfuse.
    - When deep-linked from `AgentRunScreen` (`initialTraceId` / `initialSessionId`), displays a dismissible **Trace Filter** bar isolating matching spans.
2. **Level 1: Multi-Conversation Directory**:
    - Filter pills (`All`, `Chat`, `MindSpace`, `Studio`).
    - Displays turn counts, total span counts, average TTFT, average generation speed (`tok/s`), active session marker, and pending outbox count.
3. **Level 2: Turn-by-Turn Waterfall Visualizer**:
    - Proportional latency bars color-coded by observation type:
        - 🟦 **Blue**: RAG & Knowledge Retrieval
        - 🟧 **Amber**: Desktop Queue Wait & Dispatch
        - 🟩 **Green**: LLM Token Generation
        - 🟪 **Purple**: Agent Tool Execution
        - 🟥 **Red**: Execution Errors
    - Tap-to-expand inspector displaying device (`💻` vs `📱`), prompt/completion tokens, VRAM consumption (MB), queue priority, tool arguments, output previews, completion snippets, sync status, and error messages.

---

## 7. Security & Privacy Model

1. **100% On-Device Persistence**: Conversations, vectors, OCR outputs, contact memory, and telemetry logs are stored exclusively in app-private SQLite tables.
2. **Encrypted Key Storage**: External Search API keys (Brave / Tavily) are secured using hardware-backed AES-256 encryption via Android Keystore (`expo-secure-store`).
3. **Controlled LAN Offloading & Agent Control**: Remote mesh inference and Agent Control Plane calls (`agent.*` RPCs and `/api/v1/agents*` REST requests) execute strictly over user-paired local network endpoints authenticated with PIN-issued bearer tokens and `x-edge-privacy` correlation policies.
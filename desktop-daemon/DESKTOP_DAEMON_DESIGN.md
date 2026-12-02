# EdgeAnalyzer Desktop Daemon & Admin UI Specification 🖥️⚡

The **EdgeAnalyzer Desktop Daemon** is a high-performance local supernode, **OpenAI-compatible Mesh Gateway**, **Python Agent Control Plane**, and web dashboard. It exposes desktop GPU inference (Ollama) and paired mobile compute workers (`llama.rn`) across the local network, orchestrates external Python/LangGraph agents via `uv`, manages priority inference queues, monitors system VRAM, and relays distributed telemetry spans to self-hosted or cloud Langfuse instances.

---

## 1. System Overview & Technology Stack

| Layer | Technology | Functional Description |
| --- | --- | --- |
| **Daemon Core** | Node.js v22.5+ / TypeScript / Express 5 | Asynchronous HTTP/WebSocket server, mDNS beacon, and mesh coordinator |
| **Local Inference Server** | Ollama API (CUDA / Metal / ROCm) | Local desktop GGUF LLM/VLM execution host (`thick_desktop`) |
| **OpenAI Mesh Gateway** | `OpenAIGatewayRoutes.ts` + `HybridMeshRouter` | Drop-in `/v1/chat/completions` & `/v1/models` router across Desktop & Mobile nodes |
| **Agent Control Plane** | `AgentRegistryService`, `AgentRunManager`, `edge_runner.py` | 5-gate pre-flight validation, `uv run` subprocess manager, JSONL bridge, atomic CAS HITL |
| **Persistence Engine** | Native `node:sqlite` (WAL Mode) | Persists `registered_agents`, `agent_runs`, `agent_run_events`, task queues, and telemetry |
| **Real-Time Transport** | `ws` (WebSocket `/mcp`) + HTTP REST / SSE | Bi-directional streaming RPC (`mcp.*` & `agent.*`) for mobile clients and Admin UI |
| **Hardware Telemetry** | `nvidia-smi` / OS probes + Mobile Worker Telemetry | Real-time monitoring of GPU VRAM, mobile battery/thermals, `nCtx`, and queue depth |
| **Telemetry Relay** | `LangfuseOtlpForwarder` (OTLP / Langfuse REST) | Batched ingestion of mobile & gateway spans and forwarding to self-hosted Langfuse |
| **Admin Dashboard** | React 19 / Tailwind CSS v4 / Vite (`admin-ui/`) | Live Compute Mesh monitor, 5-gate Agent Registry, and Per-Agent Run Console |

---

## 2. Desktop System Architecture

```text
desktop-daemon/
├── agents/
│   └── edge_runner.py                      # Generic Python/LangGraph JSONL bridge (FD stdout isolation)
├── db/
│   ├── desktop_mesh.db                     # SQLite WAL DB (registered_agents, agent_runs, agent_run_events)
│   └── agent_runs/<runId>/                 # Isolated per-run working directory (EDGE_RUN_DIR) & artifacts
├── src/
│   ├── server.ts                           # Express 5 + WS (/mcp) server, pairing, & control-plane broadcasts
│   ├── db/
│   │   └── DesktopDb.ts                    # SQLite WAL schema initialization & UUIDv7 generator
│   ├── router/
│   │   └── OpenAIGatewayRoutes.ts          # /v1/chat/completions, /v1/models, HybridMeshRouter, AuthTokenRegistry
│   ├── agents/
│   │   ├── AgentRegistryService.ts         # 5-gate pre-flight validator & registered_agents CRUD
│   │   ├── AgentRunManager.ts              # uv run spawner, edge_run_* tokens, atomic CAS resume, artifact jail
│   │   └── AgentRoutes.ts                  # /api/v1/agents* REST API (catalog, runs, replay, artifacts)
│   ├── mcp/
│   │   ├── MCPProtocol.ts                  # Shared WS JSON-RPC router (mcp.* inference & agent.* control plane)
│   │   └── OllamaBridge.ts                 # Streaming wrapper for local Ollama API
│   ├── queue/
│   │   └── DesktopTaskQueue.ts             # Priority inference scheduler (Priority 2 tool-resume preemption)
│   ├── mesh/
│   │   └── DeviceStore.ts                  # Paired device token store & cluster roster manager
│   ├── telemetry/
│   │   └── LangfuseOtlpForwarder.ts        # Mobile outbox & gateway span relay to self-hosted Langfuse
│   └── utils/
│       └── processUtils.ts                 # Cross-OS resolveUvBinary, killProcessTree, OS mount deny-list
├── docker-compose.langfuse.yml             # Self-hosted Langfuse + PostgreSQL stack
└── admin-ui/                               # Desktop Web Control Panel (React 19 + Tailwind v4 SPA)
    └── src/
        ├── App.tsx                         # Compute Mesh & 2-level Agents Control Plane + Takeover banner
        ├── hooks/
        │   ├── useMeshAdmin.ts             # Mesh roster, GPU/RAM stats, and Ollama shelf polling
        │   └── useAgentControlPlane.ts     # Loopback /api/v1/admin/ws-token WS client & per-agent run state
        ├── types/
        │   └── agentTypes.ts               # Shared manifest, gate diagnostic, run, and event contracts
        └── components/
            ├── OllamaModelShelf.tsx        # GPU VRAM gauge & installed Ollama model shelf
            ├── DeviceTable.tsx             # Connected/paired LAN mesh nodes directory
            ├── PairingModal.tsx            # 6-digit PIN & QR device pairing modal
            ├── LinkNodeModal.tsx           # Manual desktop-to-desktop peer linking modal
            ├── AgentRegistryPanel.tsx      # 5-gate folder registration & READY/FAILED agent card grid
            ├── AgentLaunchModal.tsx        # Dynamic input form modal built from manifest.inputs[]
            └── AgentRunConsole.tsx         # Per-agent run sidebar, Prompt banner, Todos, HITL, Artifacts
```

---

## 3. Core Execution Pipelines

### A. Mesh Connection, Pairing & Peer Discovery

The Desktop Daemon advertises its presence via mDNS (`_edgeanalyzer._tcp.local.`) and supports explicit PIN/QR pairing (`POST /api/mesh/pair`) with bearer token issuance. Paired mobile clients maintain a persistent WebSocket to `ws://<desktop-ip>:8080/mcp?token=<sharedToken>` and also self-heal DHCP IP changes using `/24` subnet sweeps against `/api/mesh/telemetry`.

```mermaid
sequenceDiagram
    participant Mobile as EdgeAnalyzer Mobile
    participant LAN as Local Network (mDNS / Subnet)
    participant Daemon as Desktop Daemon (Port 8080)
    participant Ollama as Local Ollama Service

    Daemon->>LAN: Advertise `_edgeanalyzer._tcp` & `/api/mesh/telemetry`
    Mobile->>Daemon: POST /api/mesh/pair (6-digit PIN + Device Identity)
    Daemon-->>Mobile: Issue `meshToken` + `knownPeers`
    Mobile->>Daemon: WebSocket Connect `ws://<ip>:8080/mcp?token=...`
    Daemon-->>Mobile: Heartbeat Pong (Telemetry status, active models, queue depth)

    Mobile->>Daemon: WS RPC `mcp.submit_task` (Prompt, Model, Priority, TraceContext)
    Daemon->>Ollama: POST /api/chat (Stream)
    Ollama-->>Daemon: Token Chunks
    Daemon-->>Mobile: WS Frame `mcp.token_chunk` (Token, Task ID)
    Daemon-->>Mobile: WS Frame `mcp.task_completed` (Spans, TTFT, tok/s)
```

---

### B. Fair-Share Priority Queueing & VRAM Guard

To prevent GPU OOM faults and minimize latency during multi-step tool-calling turns, `DesktopTaskQueue` processes requests through a priority queue with `AWAITING_TOOL` GPU slot yielding:

```mermaid
flowchart TD
    REQ["Incoming Streaming Request"]
    EVAL{"VRAM & Queue Slot Check<br/>GPU Idle & Free VRAM Safe?"}

    REQ --> EVAL

    EVAL -->|Yes| EXEC["Dispatch to Ollama API"]
    EVAL -->|No| QUEUE["Enqueue in DesktopTaskQueue<br/>Priority 2: Tool Resume > Priority 1: Interactive Chat > Priority 0: Batch"]

    EXEC --> TOOL{"Model Emitted Tool Call?"}
    TOOL -->|Yes| YIELD["Transition to AWAITING_TOOL<br/>Yield GPU Slot to Next Task"]
    YIELD --> RESUME["Mobile Executes Tool & Sends mcp.resume_task (Priority 2)"]
    RESUME --> QUEUE
    TOOL -->|No| DONE["Stream Completion & Emit Spans"]

    QUEUE --> WAIT["Wait for active turn completion"]
    WAIT --> EVAL
```

---

### C. OpenAI-Compatible Mesh Gateway & `HybridMeshRouter` (MVP 4)

`src/router/OpenAIGatewayRoutes.ts` exposes standard OpenAI endpoints (`/v1/chat/completions` and `/v1/models`) so LangGraph, LangChain, OpenAI SDKs, and external Python agents target the local LAN mesh transparently.

#### 1. Semantic Model Aliases
| Model Alias | Target Selection Policy |
| --- | --- |
| `mesh/supervisor` | Routes to `thick_desktop` GPU nodes (Ollama) for heavy planning, critique, synthesis, and large-context calls. |
| `mesh/worker` | Routes to `thick_mobile` worker nodes (Android `EdgeComputeWorkerService` on port `8765`) for fast, parallel edge execution. |
| `mesh/auto` | Dynamically picks the best eligible node across desktop and mobile tiers based on queue depth, latency (`avgTtftMs`), battery/thermal state, and capability fit. |
| `mesh/model:<name>` | Explicitly targets a node advertising `<name>` in `availableModels`; triggers on-demand GGUF hot-swap on mobile workers if `<name>` is installed but not currently loaded. |

#### 2. Capability & Context Admission Gates
Before dispatching a request, `HybridMeshRouter` validates candidate nodes against four admission gates:
- **`nCtx`**: Compares estimated input + tool schema tokens (`estimatedInputTokens`) plus output reserve against the node's advertised `nCtx` (e.g., `8192` on Desktop vs. `4096` on Mobile).
- **`supportsTools`**: Enforced whenever `tools[]` is present in the request body.
- **`supportsStructuredOutput`**: Enforced whenever `response_format` (`json_object` / `json_schema`) is requested **or** `x-edge-requires-structured-output: true` is set.
- **`supportsVision`**: Enforced when multimodal image content blocks are present.

#### 3. Work-Stealing, Escalation Reasons & Pre-Stream Failover
```mermaid
flowchart TD
    IN["POST /v1/chat/completions<br/>model: mesh/supervisor | mesh/worker | mesh/auto<br/>headers: x-edge-*"]
    AUTH["AuthTokenRegistry<br/>Resolve edge_run_* / Admin / Device Token"]
    GATES{"Admission Gates<br/>nCtx • supportsTools<br/>supportsStructuredOutput • supportsVision"}
    ROUTE["Rank Eligible Nodes<br/>Preferred Tier → Work-Stealing → Context/Capability Escalation"]
    DISPATCH{"Dispatch Target"}
    DESK["Desktop Ollama Adapter"]
    MOB["MobileWorkerAdapter<br/>POST /v1/edge/chat (SSE + On-Demand Hot-Swap)"]
    FAIL{"Pre-Stream Error?<br/>(WORKER_BUSY / CTX_EXCEEDED / OOM)"}
    EVENT["Emit route_decision Event<br/>(DesktopDb + Live WS Broadcast + Langfuse Span)"]

    IN --> AUTH --> GATES --> ROUTE --> DISPATCH
    DISPATCH -->|thick_desktop| DESK --> EVENT
    DISPATCH -->|thick_mobile| MOB --> FAIL
    FAIL -->|Yes, before 1st token| ROUTE
    FAIL -->|No, streaming OK| EVENT
```

Every routing choice emits a `route_decision` event into `agent_run_events` (when associated with an active run) containing `requested_model`, `resolved_node_id`, `resolved_node_name`, `resolved_tier`, `resolved_model`, `estimated_tokens`, and `routing_reason` (e.g., preferred tier match, context escalation, capability escalation, work-stealing on busy/offline peer, or pre-stream failover).

#### 4. Correlation & Routing Headers
| Header | Purpose |
| --- | --- |
| `x-edge-privacy` | Declares privacy policy (e.g., `local_only`, `mesh_lan`) to enforce local execution and tag telemetry spans. |
| `x-edge-agent-role` | Tags the calling agent role (`supervisor`, `planner`, `worker`, `critic`, `publisher`) for routing and observability. |
| `x-edge-session-id` | Correlates multi-turn generations into a unified Langfuse session (defaults to `edge_run_*` token session). |
| `x-edge-trace-id` | Attaches gateway generation spans to the parent distributed trace ID. |
| `x-edge-run-id` | Binds gateway calls to an `agent_runs.run_id` so live `route_decision` badges stream to Desktop & Mobile consoles. |
| `x-edge-requires-structured-output` | Activates the `supportsStructuredOutput` admission gate even when structured schemas are enforced via tool/prompt strategy. |

---

### D. Python Agent Control Plane (`AgentRegistryService`, `AgentRunManager`, `edge_runner.py`)

#### 1. `edge-agent.json` Manifest Contract
External Python agent folders are self-describing via an `edge-agent.json` manifest at the folder root:

```json
{
  "id": "meshmind-edge",
  "name": "MeshMind Edge Agent",
  "version": "1.0.0",
  "description": "Multi-agent workflow orchestrated across Desktop & Mobile mesh nodes.",
  "runtime": {
    "entrypoint": "agent_app.graph:build_agent",
    "timeout_sec": 900
  },
  "inputs": [
    { "key": "brief", "label": "Task Prompt", "type": "textarea", "required": true },
    { "key": "max_rounds", "label": "Review Rounds", "type": "number", "default": 2, "min": 1, "max": 5 }
  ],
  "mounts": {
    "skills": { "path": "./skills", "mode": "ro" },
    "workspace": { "path": "./workspace", "mode": "rw" }
  },
  "mesh_profile": {
    "supervisor_model": "mesh/supervisor",
    "worker_model": "mesh/worker",
    "default_model": "mesh/auto"
  },
  "required_env": ["TAVILY_API_KEY"]
}
```

#### 2. Five Sequential Pre-Flight Validation Gates (`AgentRegistryService.ts`)
Every `POST /api/v1/agents/register` or `/revalidate` call runs five gates sequentially. Failure at any gate short-circuits downstream gates, persists `validation_status = 'FAILED_PREFLIGHT'`, returns HTTP `422` with per-gate diagnostics, and hides the agent from mobile `?onlyReady=true` catalogs:

| Gate | Name | Enforcement |
| --- | --- | --- |
| **1** | **Manifest Schema** | Validates JSON structure, `id`, `name`, `version`, `runtime.entrypoint` (`^[a-zA-Z0-9_./-]+:[a-zA-Z0-9_]+$`), `inputs[]` (`string` \| `textarea` \| `number` \| `boolean` \| `select`), and `required_env[]`. |
| **2** | **Mount Containment** | Canonicalizes all mounts with `fs.realpathSync`; verifies `ro` mounts exist; rejects paths intersecting OS deny-lists (`~/.ssh`, `~/.aws`, `~/.gnupg`, `C:\Windows`, `Program Files`, `/etc`, `/System`, `/usr`, `/var/run`); rejects any path escaping the agent folder and `ALLOWED_AGENT_ROOTS`. |
| **3** | **Secret Binding** | Reads folder `.env` and host `process.env` to verify every `required_env[]` key is present and non-empty without leaking secret values in reports or SQLite. |
| **4** | **Python Env Check** | Resolves `uv` cross-OS (`resolveUvBinary()`) and executes `uv sync --frozen --no-dev` (when `pyproject.toml` + `uv.lock` exist) or `uv pip check` with a 60s timeout. |
| **5** | **Dry-Run Compile** | Executes a 10s-timeout `uv run --project <folder> python -c ...` probe that imports the entrypoint module and asserts `callable(fn)`. |

#### 3. Isolated Subprocess Runner (`agents/edge_runner.py`) & Lifecycle (`AgentRunManager.ts`)
- **Launch Command**: `uv run --project <folderPath> python <daemonRoot>/agents/edge_runner.py --manifest <folderPath>/edge-agent.json`.
- **Isolated JSONL Stdout Framing**: Before importing any user module, `edge_runner.py` duplicates FD `1` (`_PROTO_FD = os.dup(1)`) for dedicated JSONL control frames (`status`, `todo_update`, `node_step`, `interrupt`, `artifact`, `completed`, `failed`), redirects FD `1` $\rightarrow$ FD `2` (`os.dup2(2, 1)`), and points `sys.stdout = sys.stderr`. Stray `print()` calls and library logs are safely captured as `stderr_log` events without ever corrupting protocol framing.
- **Ephemeral `edge_run_*` Tokens**: `AgentRunManager` mints a per-run bearer token via `AuthTokenRegistry.issueRunToken(runId, traceId, sessionId, ttlMs)`, injects it as `OPENAI_API_KEY` alongside `OPENAI_BASE_URL=http://127.0.0.1:<PORT>/v1`, and revokes it immediately upon exit, timeout, or cancellation.
- **Sync/Async LangGraph & Interrupt Loop**: Supports both `def build_agent(context)` and `async def build_agent(context)` (for `AsyncPostgresSaver` and MCP clients), streams `astream`/`stream` updates, classifies `__interrupt__` payloads (`hitl_approval` vs `user_input`), blocks on `stdin` for matching `interrupt_id`, and resumes via `Command(resume=...)`.
- **Atomic Cross-Device HITL Resume**: `AgentRunManager.resumeRun()` executes a `BEGIN IMMEDIATE` SQLite compare-and-swap (`WHERE run_id = ? AND status = 'WAITING_FOR_INPUT' AND pending_interrupt_id = ?`). Duplicate or concurrent answers from another device fail cleanly with `INTERRUPT_ALREADY_RESOLVED` (HTTP `409`).
- **Artifact Collection (`_scan_artifacts()`)**: Recursively scans `EDGE_RUN_DIR` (`desktop-daemon/db/agent_runs/<runId>`) for `.md`, `.json`, `.txt`, `.csv`, and `.html` files before interrupt pauses and at completion, emitting deduplicated `artifact` frames served through path-jailed `GET /api/v1/agents/runs/:runId/artifacts/*relPath`.
- **Process-Tree Kill (`processUtils.ts`)**: `cancelRun()` and watchdog timeouts invoke `killProcessTree(pid)` — `taskkill /pid <pid> /T /F` on Windows and detached process-group `SIGTERM` $\rightarrow$ `SIGKILL` on POSIX — leaving zero orphaned `uv` or `python` processes.

---

### E. Telemetry Ingestion & Langfuse Relay Pipeline

The Desktop Daemon acts as a centralized telemetry proxy for mobile nodes and OpenAI Gateway calls. Mobile devices accumulate trace spans in their local SQLite outboxes while offline and push them to the Desktop Daemon when reconnected.

```mermaid
flowchart LR
    MOBILE["EdgeAnalyzer Mobile App<br/>(local_telemetry_spans)"]
    GW["OpenAI Mesh Gateway<br/>(route_decision + generation spans)"]
    DAEMON["LangfuseOtlpForwarder<br/>(Desktop Telemetry Relay)"]
    LANGFUSE["Self-Hosted Langfuse Instance<br/>(http://localhost:3000)"]

    MOBILE -->|POST /api/mesh/telemetry/sync<br/>or WS mcp.telemetry_sync| DAEMON
    GW -->|In-Process Span Ingestion| DAEMON
    DAEMON -->|Validate & Transform| BATCH["Langfuse Event Collector Buffer"]
    BATCH -->|Flushed periodically| LANGFUSE
```

#### Transformed Telemetry Span Contract:
```json
{
  "traceId": "trace_1710000000_abc123",
  "id": "span_987654321",
  "name": "desktop.ollama_inference",
  "startTime": "2026-11-23T16:00:00.000Z",
  "endTime": "2026-11-23T16:00:02.150Z",
  "attributes": {
    "target.compute_node": "desktop_legion",
    "gen_ai.request.model": "phi3.5:latest",
    "gen_ai.completion.ttft_ms": 142,
    "gen_ai.completion.tok_per_sec": 48.5,
    "hardware.vram_used_mb": 4096,
    "edge.routing_reason": "preferred_tier_desktop",
    "client.id": "node_mu9cca01_pm1b7i"
  }
}
```

---

## 4. SQLite Persistence Schema (`desktop_mesh.db`)

Managed in `src/db/DesktopDb.ts` (WAL mode):
- **`registered_agents`**: `agent_id` (PK), `name`, `version`, `folder_path`, `manifest_json`, `validation_status` (`READY` | `FAILED_PREFLIGHT` | `DISABLED`), `validation_report_json`, `registered_at_ms`, `updated_at_ms`.
- **`agent_runs`**: `run_id` (PK, UUIDv7), `agent_id`, `trace_id`, `session_id`, `origin_client_id`, `pid`, `status` (`QUEUED` | `RUNNING` | `WAITING_FOR_INPUT` | `COMPLETED` | `FAILED` | `CANCELLED`), `inputs_json`, `pending_interrupt_id`, `pending_interrupt_json`, `artifacts_json`, `started_at_ms`, `completed_at_ms`, `error_message`.
- **`agent_run_events`**: `seq` (AUTOINCREMENT PK), `run_id`, `event_type` (`status` | `todo_update` | `node_step` | `route_decision` | `interrupt` | `interrupt_resolved` | `artifact` | `stderr_log`), `payload_json`, `created_at_ms`.

---

## 5. Web Admin Dashboard Features (`admin-ui/`)

Served directly at `http://localhost:8080`, authenticated for live WebSocket events via loopback `GET /api/v1/admin/ws-token` (`useAgentControlPlane.ts`).

### Primary Workspace Tabs:
1. **Compute Mesh Tab**:
   - **GPU & Model Shelf (`OllamaModelShelf`)**: Live GPU VRAM consumption, host system RAM, Ollama engine status, and installed models.
   - **Mesh Node Directory (`DeviceTable`)**: Connected Android & desktop peers with status, IP, tier, revocation controls, **Pair New Device** (`PairingModal`), **Link Desktop Node** (`LinkNodeModal`), and **Sync Mesh Roster**.
2. **Agents Control Plane Tab (2-Level Per-Agent Architecture)**:
   - **Global Cross-Device Takeover Banner**: Whenever any run enters `WAITING_FOR_INPUT` while on another tab or agent, a top amber **"Action Required — Take Over"** banner jumps directly to that paused run's console.
   - **Level 1 — `AgentRegistryPanel`**: Folder registration bar with expandable 5-gate diagnostic grid, registered agent cards (`READY` / `FAILED_PREFLIGHT` + per-agent `Needs Input` badges), **Revalidate**, **Remove**, **View Runs**, and **Launch Run** (`AgentLaunchModal` generated from `manifest.inputs[]`).
   - **Level 2 — `AgentRunConsole` (Per-Agent Scoped)**:
      - **Per-Agent Navigation Header**: `← All Agents`, agent metadata, **Refresh**, and **New Run** buttons aligned under the agent title/description.
      - **Filtered Recent Runs Sidebar**: Shows up to 30 recent runs scoped strictly to the selected agent (`?agentId=<id>`), labeled by each run's submitted prompt/brief and origin badge (`📱` vs `💻`).
      - **Full-Width Prompt Banner**: Displays the run's submitted prompt/brief prominently across the top of the console above the execution stream.
      - **Inline `WAITING_FOR_INPUT` HITL Action Card**: Shows a **Cross-Device Takeover** badge when launched from mobile; supports **Approve**, **Edit** (editable task list), and **Reject** plus optional reviewer constraints/feedback, as well as `user_input` text and JSON-Schema forms.
      - **Live Execution Stream**: Displays `route_decision` device badges (`💻 Desktop` vs `📱 Mobile` with requested alias, resolved model, and `routing_reason`), `node_step` updates, interrupt/resume markers, and toggleable `[stderr]` logs.
      - **Live Todos & Slide-Over Artifact Drawer**: Real-time `todo_update` checklist panel and clickable `.md`/`.json` artifacts with full-height viewer and one-click Copy.

---

## 6. REST & WebSocket API Protocol

### A. Mesh Health, Queue & Cluster Discovery
- `GET /api/mesh/telemetry` — Node identity, active Ollama models, GPU/RAM stats, queue depth, and Langfuse readiness.
- `GET /api/mesh/queue/status` — Real-time priority queue depth and processing state.
- `GET /api/v1/mesh/cluster` — Full heterogeneous cluster snapshot (`desktop_legion` + paired mobile workers with `availableModels`, `nCtx`, `capabilities`, `avgTtftMs`, `thermalState`, `batteryPct`).
- `POST /api/mesh/pair` — PIN-authenticated device pairing returning `meshToken` and `knownPeers`.
- `POST /api/mesh/telemetry/sync` — Batched mobile outbox span ingestion into `LangfuseOtlpForwarder`.

### B. OpenAI-Compatible Mesh Gateway
- `GET /v1/models` — Lists `mesh/supervisor`, `mesh/worker`, `mesh/auto`, and online node models.
- `POST /v1/chat/completions` — OpenAI-compatible SSE streaming & non-streaming completions routed via `HybridMeshRouter`.

### C. Agent Control Plane REST & WebSocket RPCs
- **Auth**: `GET /api/v1/admin/ws-token` (loopback-only ephemeral session token for Admin UI).
- **Registry**: `GET /api/v1/agents` (`?onlyReady=true`), `POST /api/v1/agents/register`, `POST /api/v1/agents/:agentId/revalidate`, `DELETE /api/v1/agents/:agentId`.
- **Runs & Artifacts**: `GET /api/v1/agents/runs` (`?limit=30&agentId=<id>&status=<status>`), `POST /api/v1/agents/runs`, `GET /api/v1/agents/runs/:runId`, `GET /api/v1/agents/runs/:runId/events?afterSeq=0`, `POST /api/v1/agents/runs/:runId/resume`, `POST /api/v1/agents/runs/:runId/cancel`, `GET /api/v1/agents/runs/:runId/artifacts/*relPath`.
- **WebSocket `/mcp` RPCs**:
   - Client $\rightarrow$ Daemon: `mcp.submit_task`, `mcp.resume_task`, `mcp.cancel_task`, `mcp.telemetry_sync`, `agent.run_start`, `agent.run_resume`, `agent.run_cancel`.
   - Daemon $\rightarrow$ Clients (Broadcast): `agent.catalog_updated`, `agent.run_event`, `agent.run_interrupt`, `agent.run_resumed`.

---

## 7. Security & LAN Access Guarantees

1. **LAN-Bound & Loopback-Guarded Scope**: The daemon binds strictly to local LAN interfaces; admin WebSocket tokens (`/api/v1/admin/ws-token`) are issued only to loopback clients (`127.0.0.1` / `::1`).
2. **Paired & Ephemeral Bearer Tokens**: Mobile devices authenticate via PIN-issued `meshToken` values; Python agent subprocesses receive short-lived `edge_run_*` tokens automatically revoked on run completion or cancellation.
3. **Mount Containment & Artifact Jailing**: Gate 2 enforces realpath containment and OS credential/system deny-lists on agent mounts; artifact reads enforce strict containment inside `EDGE_RUN_DIR`.
4. **Local Telemetry Privacy**: Telemetry spans honor `x-edge-privacy` policies and are forwarded exclusively to the user's configured self-hosted or private Langfuse instance.
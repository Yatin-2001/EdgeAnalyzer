# EdgeAnalyzer — Distributed Personal Compute Mesh & Agent Control Plane

EdgeAnalyzer turns your personal desktop GPU and flagship Android smartphones into a private, LAN-native **Distributed Compute Mesh** and **Multi-Agent Control Plane**. Instead of routing every prompt to cloud APIs, EdgeAnalyzer unifies Ollama (Desktop) and `llama.rn` GGUF inference (Android Snapdragon/Adreno) behind a single **OpenAI-compatible Mesh Gateway** (`/v1/chat/completions`, `/v1/models`) and orchestrates external Python/LangGraph agents from both a Desktop Web Admin UI and an Android mobile client.

---

## Core Capabilities (MVP 1 – MVP 4)

### 1. On-Device Mobile Intelligence (MVP 1 & MVP 2)
* **Local GGUF Inference (`llama.rn`)**: Run quantized text and multimodal vision models directly on Android with GPU layer offloading, streaming metrics (`tok/s`, `TTFT`), and a local SQLite model registry.
* **ReAct Tool Orchestrator**: Native and fallback tool-calling loop with built-in offline/online tools (`calculator`, `location`, `weather`, `webSearch`).
* **MindSpace Notebooks (Local RAG)**: Ingest local documents into SQLite + FTS5 + on-device embeddings for grounded retrieval and synthesis.
* **Relationship & Communication Advisor**: Context-aware contact history and drafting workspace stored privately on-device.
* **Studio**: Dedicated workspace for side-by-side prompt testing and model benchmarking.

### 2. Distributed LAN Compute Mesh & Observability (MVP 3)
* **Heterogeneous LAN Mesh**: Pair Windows/macOS/Linux Desktop Supernodes (Ollama on port `8080`) with Android Thick Mobile Workers (native Kotlin foreground service on port `8765`) via PIN/QR pairing and bearer tokens.
* **Self-Healing Discovery**: Zero-dependency `/24` subnet sweeping with self-reported node identity silently heals stale peer IPs in SQLite (`mesh_peers`) across DHCP renewals.
* **Priority Task Queue & Persistent WebSocket RPC (`/mcp`)**: Priority-queued inference (`mcp.submit_task`, `mcp.resume_task`, `mcp.cancel_task`) with live heartbeat monitoring.
* **Distributed Telemetry & Self-Hosted Langfuse**: Mobile spans buffer offline in a local SQLite outbox (`TelemetryService`) and flush automatically to the Desktop daemon's `LangfuseOtlpForwarder` → self-hosted Langfuse stack (`docker-compose.langfuse.yml`).

### 3. OpenAI-Compatible Mesh Gateway & `HybridMeshRouter` (MVP 4)
* **Drop-In OpenAI API**: Exposes `POST /v1/chat/completions` (SSE streaming & non-streaming) and `GET /v1/models` on the Desktop Daemon (`http://127.0.0.1:8080/v1`) so LangChain, LangGraph, OpenAI SDK, and `curl` clients target the local mesh without custom SDKs.
* **Semantic Model Aliases**:
    * `mesh/supervisor` — Routes heavy planning, synthesis, and large-context calls to `thick_desktop` GPU nodes.
    * `mesh/worker` — Routes lightweight or parallel worker steps to `thick_mobile` workers (e.g., OnePlus 15 on port `8765`) with on-demand GGUF hot-swap.
    * `mesh/auto` — Dynamically selects the optimal online node based on queue depth, context fit, thermal/battery state, and capabilities.
    * `mesh/model:<model_name>` — Explicitly targets a node hosting the requested model, triggering on-demand hot-swap on mobile workers when needed.
* **Capability & Context Admission Gates**: Evaluates `nCtx`, `supportsTools`, `supportsStructuredOutput`, and `supportsVision` before dispatch, performing automatic context escalation, work-stealing, and pre-stream failover if a node is busy or out of context budget.
* **Correlation & Routing Headers**: Propagates `x-edge-privacy`, `x-edge-agent-role`, `x-edge-session-id`, `x-edge-trace-id`, `x-edge-run-id`, and `x-edge-requires-structured-output` into routing decisions, live run events, and Langfuse traces.

### 4. Python Agent Control Plane & Cross-Device HITL (MVP 4)
* **5-Gate Pre-Flight Agent Registry (`AgentRegistryService`)**: Validates any external Python agent folder containing `edge-agent.json` across five sequential gates (Manifest Schema, Mount Containment, Secret Binding, `uv sync --frozen --no-dev`, and Dry-Run Compile) before marking it `READY`.
* **Isolated Subprocess Runtime (`AgentRunManager` + `edge_runner.py`)**: Launches agents via `uv run` with OS-level FD stdout isolation (`os.dup(1)`), ephemeral per-run `edge_run_*` bearer tokens, recursive `_scan_artifacts()` collection, and cross-OS process-tree cancellation (`taskkill /T /F` on Windows, process-group `SIGTERM`/`SIGKILL` on POSIX).
* **Unified Desktop & Mobile Control Plane**: Launch agents with dynamic `manifest.inputs[]` forms, inspect the full-width Prompt banner, Live Todos, `route_decision` device badges (`💻` vs `📱`), and generated `.md`/`.json` artifacts, and resolve `WAITING_FOR_INPUT` Human-in-the-Loop (HITL) interrupts (Approve / Edit / Reject + constraints) from **either** device with an atomic SQLite CAS guard preventing double-resumes.

---

## Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Control Plane Clients (LAN / Loopback)               │
│  ┌──────────────────────────────┐   ┌────────────────────────────────┐  │
│  │ Desktop Web Admin UI (Vite)  │   │ Android App (Expo SDK 54 / RN) │  │
│  │ • Compute Mesh & Pairing     │   │ • Chat / MindSpace / Advisor   │  │
│  │ • 5-Gate Agent Registry      │   │ • 🤖 Agents Hub & Run Screen   │  │
│  │ • Per-Agent Run Console      │   │ • Cross-Device HITL Modal      │  │
│  │ • Inline HITL & Artifacts    │   │ • Telemetry Waterfall Inspector│  │
│  └──────────────┬───────────────┘   └───────────────┬────────────────┘  │
└─────────────────┼───────────────────────────────────┼───────────────────┘
                  │ REST + WS (/mcp)                  │ REST + WS (/mcp)
                  ▼                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                 Desktop Daemon (Node.js + Express 5 + SQLite)           │
│  • OpenAI Gateway (/v1/chat/completions, /v1/models) & HybridMeshRouter │
│  • AgentRegistryService (5-Gate Validator) & AgentRunManager (CAS/Kill) │
│  • DesktopTaskQueue + OllamaBridge + LangfuseOtlpForwarder              │
└───────────┬──────────────────────────┬──────────────────────────┬───────┘
            │ uv run + JSONL stdio     │ HTTP /api/chat           │ SSE /v1/edge/chat
            ▼                          ▼                          ▼
┌───────────────────────┐  ┌───────────────────────┐  ┌───────────────────────────┐
│ External Python Agent │  │ Local Ollama Runtime  │  │ Android Worker (:8765)    │
│ • edge_runner.py      │  │ • phi3.5 / llama3.1   │  │ • EdgeComputeWorkerService│
│ • LangGraph / MCP     │  │ • RTX GPU VRAM        │  │ • llama.rn (GGUF hot-swap)│
│ • edge_run_* token    │  │ • nCtx: 8192+         │  │ • Native jinja tool_calls │
└───────────────────────┘  └───────────────────────┘  └───────────────────────────┘
```

---

## Repository Structure

```text
EdgeAnalyzer/
├── README.md                              # Project overview & architecture
├── RUNNING_INSTRUCTIONS.md                # End-to-end setup, run & verification guide
├── desktop-daemon/                        # Node.js Control Plane & OpenAI Mesh Gateway
│   ├── DESKTOP_DAEMON_DESIGN.md           # Daemon, Gateway & Agent Control Plane design
│   ├── docker-compose.langfuse.yml        # Self-hosted Langfuse observability stack
│   ├── agents/
│   │   └── edge_runner.py                 # Generic Python/LangGraph JSONL runtime bridge
│   ├── src/
│   │   ├── server.ts                      # Express 5 + WS /mcp server & broadcast hub
│   │   ├── db/DesktopDb.ts                # SQLite schema (registered_agents, agent_runs, events)
│   │   ├── router/OpenAIGatewayRoutes.ts  # /v1/chat/completions, /v1/models, HybridMeshRouter
│   │   ├── agents/                        # AgentRegistryService, AgentRunManager, AgentRoutes
│   │   ├── mcp/                           # MCPProtocol (mcp.* & agent.* RPCs), OllamaBridge
│   │   ├── queue/DesktopTaskQueue.ts      # Priority inference queue
│   │   ├── telemetry/LangfuseOtlpForwarder.ts
│   │   └── utils/processUtils.ts          # Cross-OS uv lookup, mount deny-list, killProcessTree
│   └── admin-ui/                          # React 19 + Tailwind CSS v4 Admin Dashboard
│       └── src/
│           ├── App.tsx                    # Compute Mesh & 2-level Agents Control Plane
│           ├── hooks/useAgentControlPlane.ts
│           └── components/                # AgentRegistryPanel, AgentRunConsole, AgentLaunchModal
└── app-code/                              # Expo SDK 54 / React Native Android Client
    ├── MOBILE_APP_DESIGN.md               # Mobile app, Worker Service & Agent UI design
    ├── app/index.tsx                      # Root workspace router & worker SSE bridge
    ├── modules/model-file/                # Custom Kotlin Expo module (EdgeComputeWorkerService.kt)
    └── src/
        ├── services/                      # LLMService, MeshClientService, TelemetryService, etc.
        ├── screens/agents/                # AgentsHubScreen, AgentRunScreen
        ├── screens/TelemetryInspectorScreen.tsx
        ├── screens/mindspace/             # Local RAG Notebooks
        ├── screens/advisor/               # Communication Advisor
        └── components/                    # ConversationDrawer, ComputeTargetSwitcher, Modals
```

---

## Documentation Index

* **[Running Instructions](RUNNING_INSTRUCTIONS.md)**: Prerequisites, starting Ollama, Langfuse, Desktop Daemon, Admin UI, Android app, registering your first Python agent, and verifying gateway routing.
* **[Desktop Daemon Design](desktop-daemon/DESKTOP_DAEMON_DESIGN.md)**: Deep dive into `HybridMeshRouter`, capability gates, correlation headers, the 5-gate agent validator, `edge_runner.py` FD isolation, atomic CAS interrupt handling, and Admin UI flows.
* **[Mobile App Design](app-code/MOBILE_APP_DESIGN.md)**: Deep dive into `EdgeComputeWorkerService.kt`, `LLMService.streamOpenAIChat`, on-demand GGUF hot-swap, `AgentsHubScreen`/`AgentRunScreen`, cross-device HITL modal synchronization, and the SQLite Telemetry Waterfall Inspector.
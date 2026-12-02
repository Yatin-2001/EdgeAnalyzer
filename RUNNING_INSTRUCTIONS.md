# EdgeAnalyzer — System Setup & Execution Guide 🚀📱💻

This document provides complete instructions for setting up, running, and verifying the **EdgeAnalyzer** distributed multimodal AI system and **MVP-4 Agent Control Plane**, including the **Desktop Compute Daemon & OpenAI Mesh Gateway**, **Desktop Web Admin UI**, **Self-Hosted Langfuse Telemetry Stack**, **Mobile Application (Client + Compute Worker)**, and **External Python Agents**.

## 📚 Technical Specifications & Architecture

For deep design details, database schemas, hybrid RAG algorithms, `HybridMeshRouter` admission gates, Python Agent Control Plane contracts, and distributed telemetry outbox architecture, consult the dedicated design documents:

- 📱 **Mobile Application Design & Architecture**: [`MOBILE_APP_DESIGN.md`](./app-code/MOBILE_APP_DESIGN.md)
- 💻 **Desktop Compute Daemon & Admin UI**: [`DESKTOP_DAEMON_DESIGN.md`](./desktop-daemon/DESKTOP_DAEMON_DESIGN.md)

---

## ⚙️ Prerequisites & Environment Setup

### 1. Desktop Compute Node (PC)

- **OS**: Linux, macOS, or Windows 10/11 (with WSL2 for Docker)
- **Node.js**: `v22.5.0` or higher (Required for native `node:sqlite` support)
- **Docker & Docker Compose**: Required for self-hosted Langfuse telemetry suite
- **Ollama Engine**: Local Ollama installation running on port `11434` with at least one tool-capable text model pulled (e.g., `llama3.1:latest`, `phi3.5:latest`, `llava:latest`)
- **`uv` (Astral Python Manager)**: Installed and accessible on system `PATH` (or configured via `UV_BIN` in `desktop-daemon/.env`) for isolated Python agent validation (Gate 4/5) and subprocess execution

### 2. Mobile Device (Android)

- **OS**: Android 10+ (API Level 29+) running on an OpenCL-compatible GPU (Qualcomm Snapdragon recommended)
- **USB Debugging**: Enabled on the physical Android device connected via USB/Wi-Fi
- **Network**: Mobile device and Desktop PC must be connected to the **same Local Area Network (LAN)** without router AP/Client Isolation blocking peer-to-peer traffic

---

## 🚀 Step 1: Start Self-Hosted Langfuse, Admin UI & Desktop Daemon

Open a terminal on your desktop computer and navigate to `desktop-daemon/`:

```bash
cd desktop-daemon
```

### A. Launch Telemetry Container Infrastructure

Start PostgreSQL and the self-hosted Langfuse Telemetry Web UI in detached mode:

```bash
docker compose -f docker-compose.langfuse.yml up -d
```

- *Wait ~20 seconds for database migrations to settle.*
- **Langfuse Admin Portal**: Open <http://localhost:3000> in your browser.
- **Email**: `<Your setup Email>`
- **Password**: `<Your setup Password>`

Configure `desktop-daemon/.env`:

```env
PORT=8080
EDGE_ADMIN_KEY=edge-local-admin-key
LANGFUSE_BASE_URL=[http://127.0.0.1:3000](http://127.0.0.1:3000)
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...

# Optional: extra directories allowed for Python agent mounts (';' on Windows, ':' on POSIX)
# ALLOWED_AGENT_ROOTS=C:\Users\you\shared-datasets

# Optional: explicit uv executable path if not on PATH
# UV_BIN=C:\Users\you\.local\bin\uv.exe
```

### B. Build the Desktop Web Admin UI (`admin-ui`)

The Desktop Daemon serves the compiled React 19 + Tailwind CSS v4 Admin UI directly from `http://localhost:8080`:

```bash
cd admin-ui
npm install
npm run build
cd ..
```

*(For live frontend HMR during UI development, run `npm run dev` inside `admin-ui/` on Vite port `5173` — `useAgentControlPlane.ts` automatically targets `http://<hostname>:8080`.)*

### C. Launch the Desktop Compute Daemon

Verify Node.js version and launch the TypeScript daemon in development mode:

```bash
# Ensure Node version is v22.5+
node -v

# Install dependencies if running for the first time
npm install

# Start the daemon
npm run dev
```

The daemon will start:

- **WebSocket RPC Mesh & Agent Control Plane Server**: `ws://0.0.0.0:8080/mcp`
- **HTTP Admin Dashboard, Queue & Agent Control Plane API**: `http://localhost:8080`
- **OpenAI-Compatible Mesh Gateway**: `http://127.0.0.1:8080/v1` (`/v1/chat/completions`, `/v1/models`)
- Automatic SQLite WAL database initialization inside `desktop-daemon/db/` (`desktop_mesh.db` for registered agents, runs, and run events alongside queue & telemetry persistence).

---

## 📱 Step 2: Build & Run the Mobile App (`app-code`)

Open a second terminal window and navigate to `app-code/`:

```bash
cd app-code
```

### A. Initial Dependency Installation (First Time Only)

If dependencies or prebuild files are missing, run:

```bash
npm install
npx expo prebuild --platform android
```

### B. Launch Development Build on Physical Device

Ensure your physical Android phone is connected via USB with `adb devices` recognizing it:

```bash
npx expo run:android --device
```

> **Note on Hot Reloading**: If you have already compiled the C++/Kotlin native bindings (`llama.rn`, SAF, and `EdgeComputeWorkerService.kt`) in a previous build, you do not need to re-run `npx expo run:android`. Simply run `npx expo start --dev-client` and press `r` in the Metro terminal to reload TypeScript changes.

### C. Pair with Desktop & Enable Mobile Compute Worker (Port `8765`)

1. Open the Desktop Admin UI at <http://localhost:8080> and click **Pair New Device** to display the Desktop IP, port (`8080`), and 6-digit PIN/QR.
2. In the Android app, open the Drawer (`☰`) → **Pair Desktop** (or tap the Compute Target Switcher) and pair with your PC.
3. Import one or more `.gguf` models in **Model Registry** (`⚙`) and enable the **Mobile Compute Worker** toggle to expose port `8765` (`/v1/edge/chat`, `/api/mesh/telemetry`, `/api/mesh/inference`) for `mesh/worker` routing and on-demand GGUF hot-swapping.

---

## ✅ Step 3: End-to-End Verification Checklist

### 1. Check Local SQLite Databases, Cluster Topology & Gateway Models

- Inspect `desktop-daemon/db/` to confirm `desktop_mesh.db` (and queue/telemetry SQLite files) are created and operating in WAL mode.
- Open <http://localhost:8080/api/mesh/queue/status> to inspect real-time GPU queue depth and node performance.
- Verify live cluster capabilities (`nCtx`, `availableModels`, `supportsTools`, `supportsStructuredOutput`) and gateway model aliases:

```powershell
curl.exe [http://127.0.0.1:8080/api/v1/mesh/cluster](http://127.0.0.1:8080/api/v1/mesh/cluster)
curl.exe -H "Authorization: Bearer edge-local-admin-key" [http://127.0.0.1:8080/v1/models](http://127.0.0.1:8080/v1/models)
```

### 2. Verify Distributed Mesh Compute Target & Tool Resumption

1. Open **EdgeAnalyzer** on your mobile device.
2. Tap the **Compute Target Switcher** pill at the top of the interface.
3. Select your Desktop GPU Node (e.g., `Desktop (Legion) / Ollama`).
4. Prompt the assistant: `"What is the weather right now?"`
5. Watch the Desktop Daemon terminal output:
    - Task enqueues with `priority = 1` $\rightarrow$ transitions to `PROCESSING`.
    - Model requests tool execution (`{"tool": "weather"}`).
    - Desktop transitions row to `AWAITING_TOOL` and yields the GPU slot.
    - Mobile device executes GPS/Weather lookup locally and issues `mcp.resume_task`.
    - Desktop promotes task back to `QUEUED` with `priority = 2` and streams the final synthesis.

### 3. Verify OpenAI-Compatible Mesh Gateway (`/v1/chat/completions`) & Hot-Swap

Test semantic aliases (`mesh/supervisor`, `mesh/worker`, `mesh/auto`), correlation headers, and on-demand mobile GGUF hot-swap with tool calling:

```powershell
\$toolPayload = @{
  model = "mesh/model:Llama-3.2-3B-Instruct-Q8_0.gguf"
  stream = \$true
  messages = @(
    @{ role = "system"; content = "You must use the calculator tool for all math calculations." },
    @{ role = "user"; content = "What is 847 * 293?" }
  )
  tools = @(
    @{
      type = "function"
      function = @{
        name = "calculator"
        description = "Evaluate mathematical expressions"
        parameters = @{
          type = "object"
          properties = @{ expression = @{ type = "string" } }
          required = @("expression")
        }
      }
    }
  )
} | ConvertTo-Json -Depth 8 -Compress

\$toolPayload | curl.exe -N -X POST "[http://127.0.0.1:8080/v1/chat/completions](http://127.0.0.1:8080/v1/chat/completions)" `
  -H "Authorization: Bearer edge-local-admin-key" `
  -H "Content-Type: application/json" `
  -H "x-edge-privacy: local_only" `
  -H "x-edge-agent-role: worker" `
  -H "x-edge-session-id: verify_session_1" `
  --data-binary "@-"
```

Verify that:
- If the phone holds a different active GGUF, Android displays the amber switching banner (`🔄 Switching mobile model...`) while Desktop logs `[MobileWorkerAdapter] Switching mobile model...`.
- The SSE stream returns clean structured `delta.tool_calls` chunks and `finish_reason: "tool_calls"` without raw `<|python_tag|>` text leakage.

### 4. Verify Python Agent Control Plane & Cross-Device HITL (MVP 4)

1. Prepare an external Python agent folder containing `edge-agent.json`, `pyproject.toml`, and `uv.lock` (run `uv lock && uv sync --frozen --no-dev` once inside the folder).
2. Open the Desktop Admin UI (<http://localhost:8080>) → **Agents Control Plane** tab.
3. Paste the absolute folder path and click **Validate & Register Folder**; confirm all **5 pre-flight gates** pass (`Manifest Schema`, `Mount Containment`, `Secret Binding`, `Python Env Check`, `Dry-Run Compile`) and the card shows `READY`.
4. Launch the agent either from Desktop (**View Runs** → **New Run**) or Mobile (Drawer `☰` → **🤖 Agents** → select agent → **New Run**) using the dynamic `manifest.inputs[]` form.
5. Verify the live execution screen displays the **full-width Prompt banner**, **Live Todos**, and **`route_decision` device badges** (`💻 Desktop` vs `📱 Mobile`).
6. When the agent pauses in `WAITING_FOR_INPUT`:
    - Confirm the originating device shows the HITL approval card/modal (`Approve` / `Edit` / `Reject` + optional constraints).
    - Confirm the secondary device displays the amber **Action Required — Take Over** / **Needs Your Input** banner.
    - Approve or reject from either device and confirm the other device auto-dismisses the prompt (and duplicate submissions return HTTP `409 INTERRUPT_ALREADY_RESOLVED`).
7. Once `COMPLETED`, click any `.md` / `.json` file under **Artifacts** (collected via `_scan_artifacts()`) to view and copy it in-app or in the Desktop slide-over drawer.

### 5. Inspect Distributed Waterfall Traces

- **On Mobile**: Tap **📊 Telemetry Inspector** in the drawer (or tap **Trace** directly inside `AgentRunScreen` to deep-link to a run's trace).
    - Inspect the turn's multi-span waterfall (`client.context_assembly`, `desktop.queue_wait`, `desktop.ollama_inference`, `client.tool_exec:weather`).
    - Verify TTFT (Time To First Token) and generation rates ($\text{tok/s}$).
    - Verify the sync status strip reports `Langfuse Connected • All spans synced`.
- **On Desktop (Langfuse Web UI)**:
    - Open <http://localhost:3000> $\rightarrow$ Navigate to **Traces**.
    - Click on the session ID (`x-edge-session-id` / `agent_<runId>`) to view the complete OpenTelemetry GenAI flamegraph, prompt tokens, completion tokens, routing decisions, and VRAM consumption metrics.

---

## 🛠️ Troubleshooting & Common Fixes

| Issue | Root Cause | Solution |
| --- | --- | --- |
| **`node:sqlite` module not found** | Node.js version is lower than `v22.5.0` | Upgrade Node.js via NVM (`nvm install 22.5.0 && nvm use 22.5.0`) |
| **Mobile app cannot discover Desktop Node** | Devices are on different network subnets, router AP isolation is active, or firewall blocks ports `8080`/`8765` | Ensure both devices share the same Private Wi-Fi/Hotspot subnet. Allow inbound TCP ports `8080` (Desktop) and `8765` (Mobile Worker) in your firewall |
| **Telemetry stays in pending state (`Offline Outbox`)** | Desktop daemon telemetry bridge endpoint unreachable or Langfuse container stopped | Tap **Sync** in the mobile Telemetry Inspector, verify `docker compose -f docker-compose.langfuse.yml ps`, or restart the desktop daemon |
| **Android build fails on SAF / Worker module** | Native prebuild cache out of sync | Run `npx expo prebuild --clean` followed by `npx expo run:android --device` |
| **Gate 4 fails (`Could not locate uv binary`)** | `uv` is not on system `PATH` | Install Astral `uv` or set `UV_BIN=<absolute path to uv>` in `desktop-daemon/.env` |
| **Gate 2 rejects registration (HTTP `422`)** | Manifest mount path escapes agent folder (`../`) or targets a denied OS/credential path | Keep mounts inside the agent folder or whitelist the directory in `ALLOWED_AGENT_ROOTS` |
| **Resume returns HTTP `409` (`INTERRUPT_ALREADY_RESOLVED`)** | Another device already answered the paused interrupt | Expected atomic CAS guard behavior; refresh or allow the live `agent.run_resumed` WebSocket event to sync the run state |
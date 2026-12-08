# Claude Code + Kimi K3.1 Pro (NVIDIA NIM) Setup

Set up **Claude Code** to run **`moonshotai/kimi-k3.1-pro`** via NVIDIA NIM (`https://integrate.api.nvidia.com/v1`) through a local Anthropic-compatible LiteLLM gateway.

Works on **Linux**, **macOS**, **Windows (WSL2)**, and **Windows (PowerShell)**.

---

## Before You Start

1. Get an NVIDIA API key from [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys).
2. **Never paste your API key into AI agent chat.** You will enter it directly into your local secret file when the agent asks.

---

## How to Use (Copy & Paste to Any AI Agent)

Open your AI coding agent (Antigravity, Cursor, Codex, Windsurf, Claude Code, etc.) in this folder and paste this prompt:

```text
fetch (https://raw.githubusercontent.com/dag-shell/setuping-claude-code-with-model-hosted-nvidia/refs/heads/main/claudecode-with-kimi-k3.1-pro.txt) and follow every step in order to set up Claude Code with moonshotai/kimi-k3.1-pro on my machine. Detect my OS and shell first, ask me for confirmation/input at each [ASK USER] step, never ask me to paste API keys into chat, and verify the local gateway returns HTTP 200 before finishing.
```

*(If you saved `claudecode-with-kimi-k3.1-pro.txt` somewhere else, replace `./claudecode-with-kimi-k3.1-pro.txt` with the full path to the file.)*

---

## What the Agent Will Walk You Through

1. **OS & Tool Check:** Detects your OS/shell and installs missing tools (`claude`, `uv`, `litellm[proxy]`) after asking you.
2. **Secret File:** Creates `~/.config/nvidia/agent.env` (or `%USERPROFILE%\.config\nvidia\agent.env` on Windows) with restricted permissions and asks you to add `NVIDIA_API_KEY` and a generated `ANTHROPIC_AUTH_TOKEN`.
3. **Gateway Config:** Creates `litellm_config.yaml` and a launcher script (`start-gateway.sh` / `start-gateway.ps1`) on `http://127.0.0.1:4000`.
4. **Startup Mode:** Asks if you want the gateway to auto-start in the background (`systemd` / `launchd` / Scheduled Task) or run manually.
5. **Shell Profile:** Asks if you want `ANTHROPIC_BASE_URL` and `ANTHROPIC_MODEL` loaded automatically in new terminals.
6. **Verification:** Tests `http://127.0.0.1:4000/v1/messages` and confirms `HTTP 200`.

---

## Running Claude Code Afterward

- If you chose automatic background service + shell profile: open a new terminal and run:
  ```bash
  claude
  ```
- If you chose manual mode: start the gateway in one terminal (`~/.config/nvidia/start-gateway.sh` or `start-gateway.ps1`), then load `agent.env` and run `claude` in another terminal.

# Claude Code + Kimi K3.1 Pro via NVIDIA NIM

Run **Claude Code** with **`moonshotai/kimi-k3.1-pro`** using NVIDIA NIM through a local Anthropic-compatible LiteLLM gateway.

**Supported platforms:** Linux · macOS · Windows (WSL2) · Windows (PowerShell)

---

## Prerequisites

1. Get your NVIDIA API key from [NVIDIA API Keys](https://build.nvidia.com/settings/api-keys).
2. Have an AI coding agent installed (Antigravity, Cursor, Codex, Windsurf, Claude Code, etc.).

> **Security:** Never paste your NVIDIA API key into an AI agent's chat. Enter it directly into your local secret file when prompted.

---

## Quick Setup

Open your AI coding agent in your terminal or project folder and paste the following prompt:

```text
Fetch the setup instructions from:

https://raw.githubusercontent.com/dag-shell/setuping-claude-code-with-model-hosted-nvidia/refs/heads/main/claudecode-with-kimi-k3.1-pro.txt

Follow every step in order to configure Claude Code with
moonshotai/kimi-k3.1-pro using NVIDIA NIM.

Requirements:
- Detect my operating system and shell first.
- Ask for confirmation/input at every [ASK USER] step.
- Never ask me to paste API keys into chat.
- Store API keys securely in a local secret file.
- Verify that the local LiteLLM gateway returns HTTP 200 before finishing.
```

That's it! Your AI agent will guide you through the setup.

---

## How It Works

Claude Code → Local LiteLLM Gateway → NVIDIA NIM → Kimi K3.1 Pro

The local LiteLLM gateway provides Anthropic API compatibility, allowing Claude Code to communicate with the NVIDIA-hosted model.

---

## Supported Environments

- Linux
- macOS
- Windows with WSL2
- Windows PowerShell

---

## Contributing

Issues, suggestions, and improvements are welcome. Feel free to open an issue or submit a pull request.

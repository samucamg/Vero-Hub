<div align="center">

# 🧲 Vero Hub — Unified Google Free & PRO Quotas + OpenAI Models in Antigravity

<p align="center">
  <img src="assets/brand/banner-hero.webp" alt="Vero Hub Banner" width="100%">
</p>

[![Download v0.5.0](https://img.shields.io/github/v/release/samucamg/Vero-Hub?style=for-the-badge&label=Download%20Windows%20%7C%20Linux%20%7C%20macOS&color=0ea5e9)](https://github.com/samucamg/Vero-Hub/releases)
[![Linux & macOS Preview](https://img.shields.io/badge/Linux_%26_macOS_Preview-v0.5.1--unix.1-f59e0b?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1)
[![Freeware](https://img.shields.io/badge/License-Freeware_365_Days-00E5FF?style=for-the-badge&logo=shield&logoColor=00E5FF)](https://tutoria.br5.com.br/vero-hub/ativar)
[![Pool Free & PRO](https://img.shields.io/badge/Quotas-Free_%26_PRO_Pool-8B5CF6?style=for-the-badge&logo=google&logoColor=8B5CF6)](https://samucamg.github.io/Vero-Hub/)
[![Failover 85%](https://img.shields.io/badge/Failover-85%25_%26_HTTP_429-10B981?style=for-the-badge&logo=fastapi&logoColor=10B981)](https://samucamg.github.io/Vero-Hub/)
[![Local Security](https://img.shields.io/badge/Security-100%25_Local-E11D48?style=for-the-badge&logo=shield&logoColor=E11D48)](.github/SECURITY.md)

[🇧🇷 Português (Brasil)](README.md) · [🇺🇸 English](#-why-this-changes-everything) · [📋 Changelog](CHANGELOG.md)

[⬇️ **Download v0.5.0 (Windows)**](https://github.com/samucamg/Vero-Hub/releases/latest) &nbsp;·&nbsp; [🐧🍎 **Linux & macOS Preview (v0.5.1-unix.1)**](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1) &nbsp;·&nbsp; [🌐 **Official Site & Lessons**](https://verohub.br5.com.br/) &nbsp;·&nbsp; [🚀 **Interactive Simulator**](https://samucamg.github.io/Vero-Hub/) &nbsp;·&nbsp; [🔑 **Activate Free License**](https://tutoria.br5.com.br/vero-hub/ativar)

</div>

---

## 🎯 Why this changes everything

You know that moment when the agent is mid-task and you hit:

```text
HTTP 429 RESOURCE_EXHAUSTED
```

With **Vero Hub**, manual account switching and lost context are over:

- 🔁 **Automatic account switching at 85%:** When an account reaches **85% usage** in a quota group (Gemini or Claude & GPT), upcoming requests route to another account with headroom. If an `HTTP 429` still happens, the call is retried on another account seamlessly.
- 💰 **Unified quotas (5h and weekly):** Reads real quotas across **5-hour** and **weekly** windows, with live reset countdowns in the dashboard, prioritizing the account that resets soonest.
- 👑 **Automatic PRO detection:** Paid accounts receive the **PRO** badge and handle exclusive models (Claude 5.5, Gemini 4 Neon, Argon, Carbon). With *"Prefer Free Accounts"*, Flash, Hydrogen, and all 6 **Gemini Helium** variants route to Free accounts first.
- 🧠 **External models in the same chat & PT/EN/ES dashboard:** Any OpenAI-compatible API (Google AI Studio, OpenRouter, Groq, DeepSeek, Ollama, LM Studio) appears in the Antigravity picker with an **API** badge, supports **multi-key rotation** with **per-model cooldowns**, and powers the virtual tiers (`vero-rapido`, `vero-equilibrado`, `vero-profundo`, `vero-fallback`).
- 🧩 **Claude Code (`/v1/messages`) & Codex (`/v1/responses`):** Local gateway for Claude Code (IDE extension) and Codex (including the `vero` profile and `/v1/codex/models`), plus **Esquadrão Vero** over MCP.
- 🛡️ **Layer policy (`modelpolicy`) & Privacy Mode:** Configurable per-layer routing rules with local decision telemetry, **Privacy Mode (`P` key)** to mask sensitive info before screen recording, and optional **Cloudflare Tunnel** (Quick Tunnel / Zero Trust).

> ✨ **Want to test the quota pool, 85%/429 failover, layer router, and 3-step installer?** Try the [Live Interactive Simulator on GitHub Pages](https://samucamg.github.io/Vero-Hub/).

<p align="center">
  <img src="assets/brand/quota-pool.webp" alt="Unified Free and PRO Quota Pool" width="100%">
</p>
<p align="center">
  <img src="assets/sims/quota-pool.svg" alt="Unified Quota Pool Simulation" width="100%">
</p>

---

## Why use Vero Hub if I already use OmniRoute or 9Router?

If you want to bring providers together and choose which model takes over when another fails, [OmniRoute](https://github.com/cheaper-inference/OmniRoute) or [9Router](https://github.com/decolua/9router) may already cover your needs. Vero Hub helps you **choose who answers in the chat and who works in parallel**.

Say Gemini has proposed a fix and you want a second opinion. In **Antigravity**, you can continue the conversation with an external model you selected in the dashboard. Those models appear alongside native models in the picker, with a provider label and an **API** badge. For requests using Google accounts, the Hub tracks quotas across Free and PRO accounts and can switch accounts before a quota runs out.

Want to **keep Gemini in charge**? With **Esquadrão Vero** connected over MCP, try this request in the same chat.

> Ask one agent to investigate the cause of the bug and another to check whether the tests cover it. Give me one report and leave the files unchanged.

In the dashboard, you choose the models behind tiers such as `vero-rapido` and `vero-profundo`. You can change the model that reviews code without rewriting your request. During the trial or with an active license, up to six subagents can work in parallel using their own tools in the folder you authorize. You control file edits and command execution separately.

In **Codex**, the `vero` profile adds external models and tiers to the picker and keeps your ChatGPT login. For the **Claude Code extension in Antigravity IDE on Windows**, select **Configure Claude Code** in the dashboard, reload the window and start a new session. Look for Vero Hub options in `/model`. In either client, you can also connect Esquadrão Vero over MCP and request a review without switching your main model.

### Can I use an aggregator with Vero Hub?

**Yes. You can keep your providers, keys and routing rules in OmniRoute.** Suppose you have a combo called `review` that tries your preferred model first and falls back to another. If the combo appears in OmniRoute’s catalog and supports the chat API, you can select it in Vero Hub. Keep the same combo ID and you can change the fallback in OmniRoute without reconfiguring your editor.

With OmniRoute running, click **+ New provider** in Vero Hub. Enter the API base URL (for example, `http://localhost:20128/v1`) and the aggregator key if required. Under **Models in the picker**, click **Fetch models**, select `review` and save. To delegate tasks to the combo, also enable it in **Esquadrão Vero**.

You can still manage routes through OmniRoute’s dashboard and MCP server, and delegate project work through Esquadrão Vero’s MCP server. The Hub sends external requests through `/v1/chat/completions`, where OmniRoute applies the rules supported by that route. For subagents, choose models that support tool calls. Provider costs and limits still apply.

---

## ⚡ Automatic Failover & Subagent Layers

<p align="center">
  <img src="assets/sims/failover-flow.svg" alt="85% and HTTP 429 Automatic Failover Flow" width="100%">
</p>

<p align="center">
  <img src="assets/brand/antigravity-bridge.webp" alt="Antigravity Bridge for External Models and Subagents" width="100%">
</p>
<p align="center">
  <img src="assets/sims/subagent-layers.svg" alt="Subagent Layers Routing" width="100%">
</p>

- **`vero-rapido`:** Multi-file reading, text search, logs, and triage.
- **`vero-equilibrado`:** Tests, lint, builds, automation, and targeted fixes.
- **`vero-profundo`:** Architecture, critical audits, security, and complex bugs.
- **`vero-fallback`:** Automatically triggered after errors, timeouts, or `HTTP 429`.

Per-layer routing rules (`modelpolicy`) are configurable in the dashboard with local decision telemetry (`policytelemetry`) and multi-key rotation with per-model cooldowns.

### 🤖 Esquadrão Vero (MCP), Claude Code & Codex

- **Esquadrão Vero (MCP):** Launches up to **6 parallel subagents** on your external models. Read-only by default (file writes and command execution sit behind separate toggles in the dashboard and per call). Requires an active license or trial.
- **Claude Code (`/v1/messages`):** Click **"Configurar Claude Code"** in the dashboard or run `vero-hub claude-setup --agents` to connect the IDE extension to the Hub virtual tiers.
- **Codex (`/v1/responses`):** Click **"Configurar Codex"** in the dashboard or run `vero-hub codex-setup --agents --instructions` to register the Hub in `config.toml` (keeping your ChatGPT login), create the `vero` profile, wire Esquadrão Vero MCP, and add tier subagents.

> **Routing note:** the local gateway exposes `/v1/messages` (Anthropic) and `/v1/responses` (Codex) **inbound**. `/v1/chat/completions` is used only **outbound** when translating calls to OpenAI-compatible external providers.

#### Google AI Studio (Direct API)
1. Create a key at [aistudio.google.com](https://aistudio.google.com/apikey) and click **+ Google AI Studio** (`GAI` and `https://generativelanguage.googleapis.com/v1beta/openai` are pre-filled).
2. Paste one or more keys (one per line for automatic rotation and 429 failover), click **Testar conexão**, **Salvar**, then **Buscar modelos**.
3. Gemini 3 tool-call `thought_signature` fields are forwarded automatically.

---

## 📦 Installation (Windows, Linux & macOS)

### 🪟 Windows — stable v0.5.0 (3 steps, no admin)

<p align="center">
  <img src="assets/sims/install-flow.svg" alt="3-Step Windows Installation with DPAPI" width="100%">
</p>

1. **Download** `Vero-Hub_v0.5.0_windows_amd64.zip` from [Releases](https://github.com/samucamg/Vero-Hub/releases/latest) (optionally verify SHA-256 with `checksums.txt`).
2. **Extract** the zip and **double-click `Instalar.bat`**. It installs in your user folder (no admin required) and creates the **"Vero Hub"** shortcut on Desktop and Start Menu.
3. The dashboard (**PT**, **EN**, or **ES**) opens at `http://127.0.0.1:1831`. Click **Add Account** and sign in with your Google accounts (Free & PRO).

> **Requirement:** **Google Antigravity 2.0** (app/CLI) or **Antigravity IDE** installed. For optional Cloudflare Tunnels (1-click Quick Tunnel or Zero Trust): `winget install --id Cloudflare.cloudflared`.

### 🐧🍎 Linux & macOS — CLI & gateway preview (v0.5.1-unix.1)

| OS | Asset ([`v0.5.1-unix.1` preview](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1)) |
| :--- | :--- |
| Linux x64 (Intel or AMD) | `vero-hub-v0.5.1-unix.1-linux-amd64.tar.gz` |
| macOS Apple Silicon (M1–M4) | `vero-hub-v0.5.1-unix.1-darwin-arm64.tar.gz` |
| macOS Intel | `vero-hub-v0.5.1-unix.1-darwin-amd64.tar.gz` |

1. **Download** the archive for your OS and `SHA256SUMS` from the [Linux & macOS preview (`v0.5.1-unix.1`)](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1). Verify SHA-256 with `sha256sum FILE_NAME` (Linux) or `shasum -a 256 FILE_NAME` (macOS).
2. **Extract** the archive, open a terminal inside the extracted folder, and install without `sudo`:

```sh
sh install.sh
~/.local/bin/vero-hub serve --no-auto-import --port 1831
```

3. Open the dashboard at `http://127.0.0.1:1831`. Press `Ctrl+C` to stop. Run `sh uninstall.sh` from the extracted folder to remove the binary while keeping your data.

> **Preview limits:** This CLI and gateway preview **excludes the Antigravity shim**. Desktop integration, full Google sign-in, and live provider failover still need validation. External provider keys are stored in plaintext with file mode `0600`. macOS builds lack Developer ID signing and notarization and may be blocked by Gatekeeper until manually allowed.

### 🔑 Free License (14d → 365d → basic) & Local Security
- **14-day initial trial:** Full features unlocked automatically upon install.
- **After trial:** Activate a **free 365-day license** (free renewal) at [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar).
- **Basic mode (no license):** 1 active account, no auto-switching, 1 external model, and **Esquadrão Vero disabled**.
- **Privacy & Privacy Mode:** OAuth2 + PKCE Google login, API keys protected locally (**DPAPI** on Windows; file mode `0600` on Linux and macOS), **zero telemetry**, and **Privacy Mode (`P` key)** to hide sensitive info before screen recording.

---

## 🖼️ Real Dashboard Screenshots

| Accounts & Quotas (5h & Weekly) | Automatic PRO Badge |
| :---: | :---: |
| ![Accounts](docs/assets/screenshots/dashboard-contas.png) | ![PRO](docs/assets/screenshots/dashboard-pro.png) |

| Routing Rules | Live Metrics & Events |
| :---: | :---: |
| ![Routing](docs/assets/screenshots/dashboard-roteamento.png) | ![Metrics](docs/assets/screenshots/dashboard-metricas.png) |

| Model Selection | OpenAI-Compatible Provider |
| :---: | :---: |
| ![Models](docs/assets/screenshots/dashboard-modelos.png) | ![Provider](docs/assets/screenshots/dashboard-provedor-externo.png) |

---

## 🌐 Official Links & Ecosystem

- **Official Site & Lessons:** [verohub.br5.com.br](https://verohub.br5.com.br/) · **Portal:** [tutoria.br5.com.br](https://tutoria.br5.com.br/) · **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **Companion AI Gateway:** [VeroRoute Edge](https://github.com/samucamg/veroroute-edge) · **YouTube:** [@SamucaTutoriais](https://www.youtube.com/@SamucaTutoriais)

---

## 📄 License & Credits

Freeware, closed source. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Copyright (c) 2026 **Samuel de Sousa Santos**.
Originally based on the MIT project [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher) by Muriel Gasparini.

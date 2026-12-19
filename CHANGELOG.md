# Changelog

All notable changes to Vero Hub are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-12-18

### Added
- **Gemini Helium routing to Free accounts:** *"Preferir Contas Free"* / *"Prefer Free Accounts"* now includes all 6 Gemini Helium variants alongside Flash and Hydrogen.
- **OmniRoute 1-click preset:** the **+ OmniRoute** button pre-fills the name, `OMNI` code, and `http://localhost:20128/v1`. Save and click **Buscar modelos** (direct connection tests block local addresses for security).
- **Claude Code gateway (Anthropic Messages):** port `1831` serves `POST /v1/messages` and `GET /v1/models` for the Claude Code extension in Antigravity IDE (`vero-hub claude-setup` and the **"Configurar Claude Code"** button).
- **Codex gateway (`POST /v1/responses`):** supports Codex with `/v1/responses`, `/v1/responses/compact` (where supported), and `/v1/codex/models`. The **"Configurar Codex"** button (or `vero-hub codex-setup --agents --instructions`) registers the Hub in `config.toml` while preserving your ChatGPT login, creates the `vero` profile, wires Esquadrão Vero MCP, and adds tier subagents.
- **Virtual tiers (`vero-rapido`, `vero-equilibrado`, `vero-profundo`, `vero-fallback`):** pre-stream failover with a 60s cooldown for failing models, reserved selector slots `M1646`–`M1649`, and layer routing policies (`modelpolicy`) with local decision telemetry (`policytelemetry`).
- **Esquadrão Vero (MCP):** up to 6 parallel subagents running on external models via `POST /mcp` (local only, own token) and `vero-hub mcp`. Read-only by default; file writes and command execution sit behind separate toggles. Requires an active license or trial.
- **Google AI Studio & multi-key rotation:** **+ Google AI Studio** quick-fill button (`GAI`), multiple API keys per provider (one per line) with automatic round-robin and HTTP 429 failover using **per-(provider, key, model) cooldowns**, and automatic `thought_signature` forwarding on Gemini 3 tool calls.
- **Live quota countdowns:** dashboard shows remaining time until 5-hour and weekly quota window resets.
- **Trilingual dashboard:** available in **PT**, **EN**, and **ES**.
- **Privacy Mode (`P` key):** masks sensitive information in the dashboard before screen recording.

### Changed
- External models use selector slots `M1500`–`M1645`.
- Free accounts hide the empty Claude/GPT block in the dashboard.
- Removed the "Substituir por Hydrogen Sonar" rewrite options.
- Event history is bounded and quota warnings emit once per transition instead of repeating every poll.

### Notes
- Inbound gateway routes on `127.0.0.1:1831` are `/v1/messages` (Claude Code) and `/v1/responses` (Codex). `/v1/chat/completions` is used **outbound** to talk to OpenAI-compatible external providers.
- Claude Desktop is not supported.

## [0.4.0] - 2026-11-26

### Added
- First public Windows release of Vero Hub.
- Unified Google Free & PRO quota pooling with automatic account switching at 85% usage per quota group (Gemini; Claude & GPT).
- Automatic PRO account detection so exclusive models go to PRO accounts and shared models prefer Free accounts.
- External OpenAI-compatible models (OmniRoute, DeepSeek, Groq, Ollama, etc.) directly inside the Google Antigravity model picker.
- Free licensing flow: 14-day full trial, then free 365-day activation (free renewal) at `https://tutoria.br5.com.br/vero-hub/ativar`; basic mode without a license (1 active account, no auto-switching, 1 external model).

## [0.2.0] - 2026-09-05

### Added
- Multi-tier model fallback engine and routing dashboard/CLI controls.
- Optional Cloudflare Tunnels integration (1-click Quick Tunnel and Zero Trust Named Tunnels).
- 1-click Windows launcher and desktop shortcut setup.
- Client timezone awareness for daily token usage charts.

## [0.1.0] - 2026-09-04

### Added
- Proactive quota switching (85% threshold) and real-time quota warning alerts (80% threshold).
- Configurable quota thresholds in `config.json`.
- Native Windows support alongside Linux and WSL2.

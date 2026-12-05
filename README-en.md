<div align="center">

# 🧲 Vero Hub — Unified Google Free & PRO Quotas + OpenAI Models in Antigravity

<p align="center">
  <img src="assets/brand/banner-hero.webp" alt="Vero Hub Banner" width="100%">
</p>

[![Freeware](https://img.shields.io/badge/License-Freeware_365_Days-00E5FF?style=for-the-badge&logo=shield&logoColor=00E5FF)](https://tutoria.br5.com.br/vero-hub/ativar)
[![Pool Free & PRO](https://img.shields.io/badge/Quotas-Free_%26_PRO_Pool-8B5CF6?style=for-the-badge&logo=google&logoColor=8B5CF6)](https://samucamg.github.io/Vero-Hub/)
[![Failover 85%](https://img.shields.io/badge/Failover-85%25_%26_HTTP_429-10B981?style=for-the-badge&logo=fastapi&logoColor=10B981)](https://samucamg.github.io/Vero-Hub/)
[![OpenAI Bridge](https://img.shields.io/badge/Bridge-OpenAI_%26_OmniRoute-F59E0B?style=for-the-badge&logo=openai&logoColor=F59E0B)](https://github.com/diegosouzapw/OmniRoute)
[![Windows DPAPI](https://img.shields.io/badge/Security-Local_DPAPI-E11D48?style=for-the-badge&logo=windows&logoColor=E11D48)](.github/SECURITY.md)

[🇧🇷 Português (Brasil)](README.md) · [🇺🇸 English](#-why-this-changes-everything)

[🚀 **Try Live Interactive Simulator**](https://samucamg.github.io/Vero-Hub/) &nbsp;·&nbsp; [🛒 **Professional Setup & Support**](https://tutoria.br5.com.br/produtos/vero-antigravity-hub) &nbsp;·&nbsp; [🔑 **Waitlist & Activation**](https://tutoria.br5.com.br/vero-hub/lista?origem=github)

</div>

---

## 🎯 Why this changes everything

You know that moment when the agent is mid-task and you hit:

```text
HTTP 429 RESOURCE_EXHAUSTED
```

With **Vero Hub**, manual account switching and lost context are over:

- 🔁 **Automatic account switching at 85%:** When an account reaches **85% usage** in a quota group (Gemini or Claude & GPT), upcoming requests route to another account with headroom. If an `HTTP 429` still happens, the call is retried on another account seamlessly.
- 💰 **Unified quotas (5h and weekly):** Reads real quotas across **5-hour** and **weekly** windows, prioritizing the account that resets soonest.
- 👑 **Automatic PRO detection:** Paid accounts receive the **PRO** badge and handle exclusive models (Claude 5.5, Gemini 4 Neon, Argon, Carbon). Models available on free accounts are routed to Free accounts first (*"Prefer Free Accounts"*).
- 🧠 **External models in the same chat:** Any OpenAI-compatible API (OmniRoute, OpenRouter, Groq, DeepSeek, Ollama, LM Studio) appears in the Antigravity model selector with an **API** badge and can run as **subagents or executors** (`vero-rapido`, `vero-equilibrado`, `vero-profundo`, `vero-fallback`).

> ✨ **Want to test the quota pool, 85%/429 failover, layer router, and 3-step installer?** Try the [Live Interactive Simulator on GitHub Pages](https://samucamg.github.io/Vero-Hub/).

<p align="center">
  <img src="assets/brand/quota-pool.webp" alt="Unified Free and PRO Quota Pool" width="100%">
</p>
<p align="center">
  <img src="assets/sims/quota-pool.svg" alt="Unified Quota Pool Simulation" width="100%">
</p>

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

---

## 📦 Windows Installation (3 steps, no admin)

<p align="center">
  <img src="assets/sims/install-flow.svg" alt="3-Step Windows Installation with DPAPI" width="100%">
</p>

1. **Download** `Vero-Hub_..._windows_amd64.zip` (join the [waitlist](https://tutoria.br5.com.br/vero-hub/lista?origem=github)).
2. **Extract** the zip and **double-click `Instalar.bat`**. It installs in your user folder (no admin required) and creates the **"Vero Hub"** shortcut on Desktop and Start Menu.
3. The dashboard opens at `http://127.0.0.1:1831`. Click **Add Account** and sign in with your Google accounts (Free & PRO).

### 🔑 Free 365-Day License & Local Security
- **14-day trial:** Full features unlocked during the trial.
- **After trial:** Activate a **free 365-day license** (free renewal) at [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar).
- **Basic mode (no license):** 1 active account + 1 external model.
- **Privacy:** OAuth2 + PKCE Google login, API keys encrypted locally via Windows **DPAPI**, and **zero telemetry**.

---

## 🖼️ Real Dashboard Screenshots

| Accounts & Quotas (5h & Weekly) | Automatic PRO Badge |
| :---: | :---: |
| ![Accounts](docs/assets/screenshots/dashboard-contas.png) | ![PRO](docs/assets/screenshots/dashboard-pro.png) |

| Routing Rules | Live Metrics & Events |
| :---: | :---: |
| ![Routing](docs/assets/screenshots/dashboard-roteamento.png) | ![Metrics](docs/assets/screenshots/dashboard-metricas.png) |

| Model Selection | OpenAI-Compatible Provider | + OmniRoute in 1 Click |
| :---: | :---: | :---: |
| ![Models](docs/assets/screenshots/dashboard-modelos.png) | ![Provider](docs/assets/screenshots/dashboard-provedor-externo.png) | ![OmniRoute](docs/assets/screenshots/dashboard-omniroute.png) |

---

## 📄 License & Credits

Freeware, closed source. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Copyright (c) 2026 **Samuel de Sousa Santos**.
Originally based on the MIT project [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher) by Muriel Gasparini.

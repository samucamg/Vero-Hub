<p align="center"><sub>First public release in preparation</sub></p>

<p align="center">
  <img src="assets/hero.png" alt="Vero Hub: many Free and PRO accounts feeding one hub that delivers continuous quota to the editor" width="100%"/>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Vero Hub logo" width="96"/>
</p>

<h1 align="center">Vero Hub</h1>

<p align="center"><b>For Google Antigravity: every quota of every Google account you own, Free and PRO, pooled in one place.<br/>Plus any OpenAI-compatible model inside the same Antigravity chat.</b></p>

<p align="center">
  <a href="../README.md">🇧🇷 Português (Brasil)</a> · 🇺🇸 English
</p>

<!-- REATIVAR NA v0.4.0 -->
<!--
<p align="center">
  <a href="https://github.com/samucamg/Vero-Hub/releases/latest"><img src="https://img.shields.io/github/v/release/samucamg/Vero-Hub?style=for-the-badge&label=Download%20for%20Windows&color=0ea5e9" alt="Download for Windows"/></a>
  <a href="https://github.com/samucamg/Vero-Hub/releases"><img src="https://img.shields.io/github/downloads/samucamg/Vero-Hub/total?style=for-the-badge&label=Downloads&color=0ea5e9" alt="Downloads"/></a>
</p>
-->

---

## 🎯 Why it is a game changer

You know the moment: the agent is halfway through a task and you get

```text
HTTP 429 RESOURCE_EXHAUSTED
```

You switch accounts by hand, reopen, lose context. With **Vero Hub** that stops happening:

- 🔁 **It switches accounts by itself, before running out.** When an account reaches **85% usage** in a quota group (Gemini, or Claude and GPT), the next calls go to an account with headroom. If a 429 still comes, the call is retried on another account without you noticing.
- 💰 **No quota is left unused.** It reads the real quota of every account, over the **5-hour** and **weekly** windows, and spends first the quota that resets sooner (which would otherwise be lost).
- 👑 **Detects PRO accounts automatically.** Paid accounts get a **PRO** badge in the dashboard and receive the models only they have (Claude 5.5, Gemini 4 Neon, Argon). Models that Free accounts also serve go to Free accounts first, saving paid quota for what matters.
- 🧠 **External models in the same chat.** Any OpenAI-compatible API (OmniRoute, aggregators, OpenRouter, Ollama, LM Studio...) shows up in Antigravity's model picker with an **API** tag. Use them as **subagents or executors inside the same conversation**, alongside Gemini and Claude.

<p align="center">
  <img src="assets/cotas.png" alt="Illustration: Free and PRO accounts pool quota into the Hub, which switches accounts at 85% usage" width="90%"/>
</p>

### Hub vs. an IDE extension

| | Typical IDE extension | **Vero Hub** |
|:---|:---:|:---:|
| Uses the quota of **all** accounts, free and paid | ❌ one at a time | ✅ all of them, pooled |
| Switches **before** exhaustion (85%) | ❌ | ✅ |
| Separate quota groups (Gemini × Claude and GPT) | ❌ | ✅ one running out never blocks the other |
| Detects **PRO** accounts and routes the right models | ❌ | ✅ |
| External OpenAI-compatible models **in the same chat**, as subagents | ❌ | ✅ |
| Works with Antigravity 2.0 (app and CLI) **and** Antigravity IDE | varies | ✅ |
| Accounts, tokens and keys stay on your machine | varies | ✅ no server in between |

---

## 🖼️ See it running

> Real screenshots of the dashboard at `http://127.0.0.1:1831`. E-mail addresses were replaced with fictitious ones.

**Every account and its live quota** (5h and weekly, per group; exhausted accounts show the time until reset):

<p align="center"><img src="assets/screenshots/dashboard-contas.png" alt="Dashboard with the account pool and the Claude and GPT and Gemini quotas of each account" width="100%"/></p>

**PRO accounts detected automatically** (green **PRO** badge: they have Neon, Argon and Carbon in the Gemini group):

<p align="center"><img src="assets/screenshots/dashboard-pro.png" alt="Account cards with the PRO badge next to the e-mail" width="100%"/></p>

**Routing rules as switches, no file editing:**

<p align="center"><img src="assets/screenshots/dashboard-roteamento.png" alt="Fallback and routing options: primary and secondary model, Sonar, prefer Free accounts" width="100%"/></p>

**Token usage and live events** (every account switch shows up here):

<p align="center"><img src="assets/screenshots/dashboard-metricas.png" alt="14-day token usage chart and live event stream" width="100%"/></p>

---

## 🧠 External (OpenAI-compatible) models inside Antigravity

Antigravity keeps running in normal Google mode. The Hub **adds** to the picker the models of any OpenAI-compatible endpoint. When you pick one, the Hub translates the conversation (tool calls included) to `/v1/chat/completions` and streams the answer back in the format Antigravity expects.

So, **in the same chat**:
- the main agent runs on Gemini or Claude (your Google accounts' quota);
- subagents or executors run on an external model (DeepSeek, Kimi, GLM, Qwen, local models...).

<p align="center">
  <img src="assets/subagentes.png" alt="Illustration: the main agent delegates tasks to a subagent and an executor running external models in the same chat" width="90%"/>
</p>

### Set it up from the dashboard (no files)

In the **"Provedor OpenAI-compatível"** card (OpenAI-compatible provider):
1. Click **+ Novo provedor** (new provider) or **+ OmniRoute** (see below).
2. Fill in the **Endpoint (base URL)** and the **API key**.
3. Click **Testar conexão** (test connection): it shows how many models the endpoint offers, or the error (a wrong key shows `http 401`).
4. Click **Salvar** (save).
5. Under **Modelos no seletor** (models in the picker), click **Buscar modelos** (fetch models) and **tick only the ones you want** in Antigravity. **No model gets in until you tick it**: new ones arrive unticked. You can filter, tick or untick all. Click **Salvar seleção de modelos** (save selection).
6. Restart the Hub ("Encerrar Tudo", then open the shortcut again).

<p align="center"><img src="assets/screenshots/dashboard-modelos.png" alt="Provider model list with checkboxes: only ticked models enter the picker" width="100%"/></p>

The key is stored **encrypted** on this computer (DPAPI on Windows) and is never shown back.

<p align="center"><img src="assets/screenshots/dashboard-provedor-externo.png" alt="OpenAI-compatible provider card with endpoint, key, enabled switch, and Test connection and Save buttons" width="100%"/></p>

### <img src="assets/omniroute-logo.png" alt="" width="28" align="center"/> Using it with OmniRoute

**[OmniRoute](https://github.com/diegosouzapw/OmniRoute)** is a free, open-source (MIT) AI gateway that puts hundreds of providers, many with free tiers, behind a single `/v1` endpoint. They complement each other: OmniRoute gathers external providers, and the Hub brings them all into Antigravity, next to your Google accounts.

1. Install and start OmniRoute (it runs on `http://localhost:20128`) and create an **API key** in its dashboard.
2. In the Hub dashboard, click **+ OmniRoute**: name and endpoint (`http://localhost:20128/v1`) are filled in for you.
3. Paste the OmniRoute API key, click **Testar conexão**, then **Salvar**. Then **Buscar modelos** and tick the ones you want (OmniRoute offers hundreds).
4. Restart the Hub. OmniRoute's models show up in the picker with the **API** tag.

<p align="center"><img src="assets/screenshots/dashboard-omniroute.png" alt="+ OmniRoute button filling in OmniRoute's local name and endpoint" width="100%"/></p>

> Works the same with any other OpenAI-compatible endpoint: OpenRouter, Groq, DeepSeek, your own aggregator, Ollama (`http://localhost:11434/v1`) or LM Studio.

---

## 📦 Windows install (3 steps, no coding)

<p align="center">
  <img src="assets/instalar-3-passos.png" alt="Three steps: download the zip, double-click Instalar.bat, use the shortcut and add your account" width="90%"/>
</p>

<!-- REATIVAR NA v0.4.0 -->
The first public release is coming soon: follow it on Releases (https://github.com/samucamg/Vero-Hub/releases).

Step by step, once the release is available:

1. **Download** `Vero-Hub_..._windows_amd64.zip`.
2. **Extract** it and **double-click `Instalar.bat`**. It installs into your user folder (no administrator needed) and creates the **"Vero Hub"** shortcut on the **Desktop** and in the **Start Menu**.
3. The dashboard opens by itself. Click **Add Account** and sign in with your Google accounts (free and paid). Done.

Day to day, just open the **Vero Hub** shortcut: it starts the Hub, opens the dashboard and opens Antigravity already connected.

> **Already signed in to Antigravity?** The Hub imports the active account automatically on first run.
>
> **Updating:** download the new zip and run `Instalar.bat` again. Accounts, settings and providers are kept.
>
> **"Windows protected your PC"?** That is the standard warning for apps without a paid signature. Click **More info → Run anyway**.

**Requirement:** **Google Antigravity 2.0** (app/CLI) or **Antigravity IDE** installed. For Cloudflare tunnels (optional): `winget install --id Cloudflare.cloudflared`.

---

## 🛠️ How it works

```text
  Google Antigravity 2.0 (app/CLI) or Antigravity IDE
          │  (local proxy on port 1831 + language_server shim)
          ▼
  🧲 Vero Hub
          │
          ├─ external model (API tag)     → 🌐 translated to /v1/chat/completions (OmniRoute, aggregator, local...)
          │
          │  Google model: checks the quota group (Gemini | Claude and GPT) and account type (PRO | Free)
          ├─ group ≥ 80% on the account   → 🔔 dashboard warning
          ├─ group ≥ 85% on the account   → 🔁 next calls go to another account
          ├─ group exhausted on account   → 🚫 blocks only that group until the real reset
          ├─ unexpected HTTP 429          → 🔄 retries the same call on another account, same model
          └─ Sonar out of capacity (503)  → 🛡️ falls back to the requested model
          ▼
  ☁️ Google Cloud Code
```

---

## 🔑 Free license

- **14-day trial:** the Hub works with everything unlocked during the trial period.
- **After the trial:** you activate a **free 365-day license**, with free renewal.
- **How to activate:** go to [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar), or click **Ativar licença grátis** (activate free license) in the Hub dashboard.

### Basic mode (without a license)

Without a license, the Hub keeps working in **basic mode**:
- only the active account (no automatic switching between accounts);
- 1 external model.

---

## 🔒 Security and privacy

- **All local:** accounts and tokens stay only on your computer.
- **Secure Google sign-in:** OAuth2 with PKCE (RFC 7636 / RFC 8252).
- **API keys encrypted** (DPAPI on Windows) and never displayed by the dashboard.
- **No telemetry:** the Hub does not send usage data to anyone.
- **Where model calls go:** model calls go to Google (your Google accounts) and, when you use an external model with the **API** tag, to the endpoint **you** configured.
- **License:** when you activate, the portal opens in your browser, you sign in with your portal account, and the license comes back to the Hub on your computer. The Hub checks the license offline (signature), with no server query after that.

To report a vulnerability, see [SECURITY.md](../.github/SECURITY.md).

---

## 🧑‍💼 Professional installation (optional)

Prefer the team to install and set everything up for you? There is an **optional professional installation for R$ 100.00** at **[tutoria.br5.com.br/produtos/vero-antigravity-hub](https://tutoria.br5.com.br/produtos/vero-antigravity-hub)**.

Vero Hub stays **100% free**. Professional installation is only a help service.

---

## ⚡ Together with VeroRoute Edge

The Hub also works with **[VeroRoute Edge](https://github.com/samucamg/veroroute-edge)**, our serverless AI gateway on Cloudflare Workers (OpenAI and Anthropic compatible). The **Túneis & Acesso Remoto** (Tunnels & Remote Access) card exposes the Hub through a 1-click Quick Tunnel or Zero Trust with your own domain.

[![How to install and configure VeroRoute Edge](https://i.ytimg.com/vi/Qv4iJX8XCD8/maxresdefault.jpg)](https://www.youtube.com/watch?v=Qv4iJX8XCD8)

---

## ⭐ Links

- 🌐 Portal: [tutoria.br5.com.br](https://tutoria.br5.com.br/)
- 📺 YouTube: [@SamucaTutoriais](https://www.youtube.com/@SamucaTutoriais)

If the Hub saved you time (or quota), leave a ⭐!

---

## 🌱 Credits and origin

Vero Hub started from the MIT-licensed project [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher) by Muriel Gasparini. Thank you, Muriel. It has evolved a lot since then (real quota groups, PRO × Free, external models, Windows supervisor).

Third-party software notices are in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

---

## 📄 License

Free to use (freeware), closed source. See [LICENSE](../LICENSE). Copyright (c) 2026 **Samuel de Sousa Santos**.

OmniRoute is an independent project by its authors, referenced here only as an integration example; its logo belongs to its owners.

Vero Hub is an independent project, not affiliated with Google, Anthropic or OpenAI. You are responsible for complying with the terms of use of the accounts and providers you connect.

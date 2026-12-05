<div align="center">

# 🧲 Vero Hub — Cotas Unificadas Google Free & PRO + Modelos OpenAI no Antigravity

<p align="center">
  <img src="assets/brand/banner-hero.webp" alt="Vero Hub Banner" width="100%">
</p>

[![Freeware](https://img.shields.io/badge/Licença-Freeware_365_Dias-00E5FF?style=for-the-badge&logo=shield&logoColor=00E5FF)](https://tutoria.br5.com.br/vero-hub/ativar)
[![Pool Free & PRO](https://img.shields.io/badge/Cotas-Pool_Free_%26_PRO-8B5CF6?style=for-the-badge&logo=google&logoColor=8B5CF6)](https://samucamg.github.io/Vero-Hub/)
[![Failover 85%](https://img.shields.io/badge/Failover-85%25_%26_HTTP_429-10B981?style=for-the-badge&logo=fastapi&logoColor=10B981)](https://samucamg.github.io/Vero-Hub/)
[![OpenAI Bridge](https://img.shields.io/badge/Bridge-OpenAI_%26_OmniRoute-F59E0B?style=for-the-badge&logo=openai&logoColor=F59E0B)](https://github.com/diegosouzapw/OmniRoute)
[![Windows DPAPI](https://img.shields.io/badge/Segurança-Local_DPAPI-E11D48?style=for-the-badge&logo=windows&logoColor=E11D48)](.github/SECURITY.md)

[🇧🇷 Português (Brasil)](#-por-que-isso-muda-o-jogo) · [🇺🇸 English](README-en.md)

[🚀 **Testar Simulador Interativo ao Vivo**](https://samucamg.github.io/Vero-Hub/) &nbsp;·&nbsp; [🛒 **Instalação Profissional & Suporte**](https://tutoria.br5.com.br/produtos/vero-antigravity-hub) &nbsp;·&nbsp; [🔑 **Lista & Ativação**](https://tutoria.br5.com.br/vero-hub/lista?origem=github)

</div>

---

## 🎯 Por que isso muda o jogo

Sabe aquele momento em que o agente está no meio da tarefa e aparece:

```text
HTTP 429 RESOURCE_EXHAUSTED
```

Você troca de conta na mão, reabre, perde o contexto. Com o **Vero Hub** isso deixa de existir:

- 🔁 **Troca de conta automática aos 85%:** Quando uma conta chega a **85% de uso** num grupo de cota (Gemini ou Claude e GPT), as próximas chamadas vão para outra conta com folga. Se mesmo assim vier um `HTTP 429`, a chamada é repetida em outra conta, sem perder o contexto.
- 💰 **Cotas unificadas (5h e semanal):** Lê a cota real de cada conta nas janelas de **5 horas** e **semanal**, usando primeiro a que vai renovar antes.
- 👑 **Reconhece contas PRO automaticamente:** Contas pagas ganham o selo **PRO** no painel e recebem os modelos exclusivos (Claude 5.5, Gemini 4 Neon, Argon, Carbon). Modelos servidos por contas grátis vão primeiro para as Free (opção *"Preferir Contas Free"*).
- 🧠 **Modelos externos no mesmo chat:** Qualquer API compatível com OpenAI (OmniRoute, OpenRouter, Groq, DeepSeek, Ollama, LM Studio) aparece no seletor do Antigravity com o selo **API**, podendo rodar como **subagentes ou executores** (`vero-rapido`, `vero-equilibrado`, `vero-profundo`, `vero-fallback`) na mesma conversa.

> ✨ **Quer testar o pool de cotas, o failover aos 85%/429, o roteador de camadas e o instalador em 3 passos?** Acesse o [Simulador Interativo ao Vivo no GitHub Pages](https://samucamg.github.io/Vero-Hub/).

<p align="center">
  <img src="assets/brand/quota-pool.webp" alt="Pool de Cotas Unificadas Free e PRO" width="100%">
</p>
<p align="center">
  <img src="assets/sims/quota-pool.svg" alt="Simulação do Pool de Cotas Unificadas" width="100%">
</p>

### Hub ou extensão de IDE?

| Recurso | Extensão de IDE comum | **Vero Hub** |
| :--- | :---: | :---: |
| Usa a cota de **todas** as contas, grátis e pagas | ❌ uma conta por vez | ✅ todas, somadas |
| Troca de conta **antes** de esgotar (85%) | ❌ | ✅ |
| Separa grupos de cota (Gemini × Claude e GPT) | ❌ | ✅ esgotar um não bloqueia o outro |
| Detecta conta **PRO** e direciona os modelos certos | ❌ | ✅ |
| Modelos externos (OpenAI-compatível) **no mesmo chat**, como subagentes | ❌ | ✅ |
| Funciona com Antigravity 2.0 (app/CLI) **e** Antigravity IDE | depende | ✅ |
| Contas, tokens e chaves só no seu computador (DPAPI) | varia | ✅ sem servidor no meio |

---

## ⚡ Failover Automático & Camadas de Subagentes

<p align="center">
  <img src="assets/sims/failover-flow.svg" alt="Fluxo de Failover Automático 85% e HTTP 429" width="100%">
</p>

### Como funciona por dentro

```text
  Google Antigravity 2.0 (app/CLI) ou Antigravity IDE
          │  (proxy local na porta 1831 + shim do language_server)
          ▼
  🧲 Vero Hub
          │
          ├─ modelo externo (selo API)   → 🌐 traduz para /v1/chat/completions (OmniRoute, agregador, local...)
          │
          │  modelo Google: avalia o grupo de cota (Gemini | Claude e GPT) e o tipo da conta (PRO | Free)
          ├─ grupo ≥ 80% na conta        → 🔔 alerta no painel
          ├─ grupo ≥ 85% na conta        → 🔁 próximas chamadas vão para outra conta
          ├─ grupo esgotado na conta     → 🚫 bloqueia só aquele grupo até o reset real
          ├─ HTTP 429 inesperado         → 🔄 repete a mesma chamada em outra conta, sem trocar o modelo
          └─ Sonar sem capacidade (503)  → 🛡️ volta para o modelo pedido
          ▼
  ☁️ Google Cloud Code
```

### Camadas de Subagentes & Ponte OmniRoute

<p align="center">
  <img src="assets/brand/antigravity-bridge.webp" alt="Ponte Antigravity para Modelos Externos e Subagentes" width="100%">
</p>
<p align="center">
  <img src="assets/sims/subagent-layers.svg" alt="Roteamento das Camadas vero-rapido, vero-equilibrado, vero-profundo e vero-fallback" width="100%">
</p>

- **`vero-rapido`:** Leitura de múltiplos arquivos, busca textual, logs e triagem.
- **`vero-equilibrado`:** Testes, lint, build, automação e correções localizadas.
- **`vero-profundo`:** Arquitetura, auditoria crítica, segurança e bugs complexos.
- **`vero-fallback`:** Acionado automaticamente após erro, timeout ou `HTTP 429` de outra camada.

#### <img src="docs/assets/omniroute-logo.png" alt="" width="24" align="center"/> Integração com OmniRoute, OpenRouter, Groq, DeepSeek e Ollama
1. Instale e abra o **[OmniRoute](https://github.com/diegosouzapw/OmniRoute)** (`http://localhost:20128`) e gere uma API key.
2. No painel do Hub, clique em **+ OmniRoute** (nome e endpoint `http://localhost:20128/v1` já vêm preenchidos).
3. Cole a chave, clique em **Testar conexão**, **Salvar**, depois **Buscar modelos** e marque apenas os desejados.
4. Reinicie o Hub: os modelos aparecem no seletor do Antigravity com o selo **API**.

---

## 📦 Instalação no Windows (3 passos, sem admin)

<p align="center">
  <img src="assets/sims/install-flow.svg" alt="Fluxo de Instalação Windows em 3 Passos com DPAPI" width="100%">
</p>

1. **Baixe** o arquivo `Vero-Hub_..._windows_amd64.zip` (entre na [lista de espera](https://tutoria.br5.com.br/vero-hub/lista?origem=github)).
2. **Extraia** o zip e dê **dois cliques em `Instalar.bat`**. Ele instala na sua pasta de usuário (sem pedir administrador) e cria o atalho **"Vero Hub"** na Área de Trabalho e no Menu Iniciar.
3. O painel abre em `http://127.0.0.1:1831`. Clique em **Add Account** e conecte suas contas Google (Free e PRO).

> **Requisito:** Ter o **Google Antigravity 2.0** (app/CLI) ou a **Antigravity IDE** instalado. Para túneis Cloudflare (opcional): `winget install --id Cloudflare.cloudflared`.

### 🔑 Licença Grátis (365 dias) & Segurança Local
- **Teste de 14 dias:** Tudo liberado durante o período de teste.
- **Depois do teste:** Ative sua **licença grátis de 365 dias** (renovável gratuitamente) em [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar).
- **Modo básico (sem licença):** 1 conta ativa + 1 modelo externo.
- **Privacidade:** Login Google via OAuth2 + PKCE, chaves criptografadas com **DPAPI** no Windows e **zero telemetria**.

---

## 🖼️ Painel Real em Funcionamento

| Contas e Cotas (5h e Semanal) | Selo PRO Automático |
| :---: | :---: |
| ![Contas](docs/assets/screenshots/dashboard-contas.png) | ![PRO](docs/assets/screenshots/dashboard-pro.png) |

| Regras de Roteamento | Métricas e Eventos ao Vivo |
| :---: | :---: |
| ![Roteamento](docs/assets/screenshots/dashboard-roteamento.png) | ![Métricas](docs/assets/screenshots/dashboard-metricas.png) |

| Seleção de Modelos | Provedor OpenAI-Compatível | + OmniRoute em 1 Clique |
| :---: | :---: | :---: |
| ![Modelos](docs/assets/screenshots/dashboard-modelos.png) | ![Provedor](docs/assets/screenshots/dashboard-provedor-externo.png) | ![OmniRoute](docs/assets/screenshots/dashboard-omniroute.png) |

---

## 🧑‍💼 Instalação Profissional & Ecossistema

- 🛒 **Instalação Profissional (opcional — R$ 100,00):** Quer que nossa equipe instale e configure tudo para você? Acesse [tutoria.br5.com.br/produtos/vero-antigravity-hub](https://tutoria.br5.com.br/produtos/vero-antigravity-hub).
- ⚡ **VeroRoute Edge:** Trabalha em conjunto com o [VeroRoute Edge](https://github.com/samucamg/veroroute-edge) (AI Gateway serverless em Cloudflare Workers).
- 🌐 **Portal:** [tutoria.br5.com.br](https://tutoria.br5.com.br/) · 📺 **YouTube:** [@SamucaTutoriais](https://www.youtube.com/@SamucaTutoriais)

---

## 📄 Licença & Créditos

Uso gratuito (freeware), código fechado. Veja [LICENSE](LICENSE) e [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Copyright (c) 2026 **Samuel de Sousa Santos**.
Baseado originalmente no projeto MIT [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher) de Muriel Gasparini.

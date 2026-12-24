<div align="center">

# 🧲 Vero Hub — Cotas Unificadas Google Free & PRO + Modelos OpenAI no Antigravity

<p align="center">
  <img src="assets/brand/banner-hero.webp" alt="Vero Hub Banner" width="100%">
</p>

[![Download v0.5.0](https://img.shields.io/github/v/release/samucamg/Vero-Hub?style=for-the-badge&label=Baixar%20Windows%20%7C%20Linux%20%7C%20macOS&color=0ea5e9)](https://github.com/samucamg/Vero-Hub/releases)
[![Prévia Linux & macOS](https://img.shields.io/badge/Pr%C3%A9via_Linux_%26_macOS-v0.5.1--unix.1-f59e0b?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1)
[![Freeware](https://img.shields.io/badge/Licença-Freeware_365_Dias-00E5FF?style=for-the-badge&logo=shield&logoColor=00E5FF)](https://tutoria.br5.com.br/vero-hub/ativar)
[![Pool Free & PRO](https://img.shields.io/badge/Cotas-Pool_Free_%26_PRO-8B5CF6?style=for-the-badge&logo=google&logoColor=8B5CF6)](https://samucamg.github.io/Vero-Hub/)
[![Failover 85%](https://img.shields.io/badge/Failover-85%25_%26_HTTP_429-10B981?style=for-the-badge&logo=fastapi&logoColor=10B981)](https://samucamg.github.io/Vero-Hub/)
[![Segurança Local](https://img.shields.io/badge/Segurança-100%25_Local-E11D48?style=for-the-badge&logo=shield&logoColor=E11D48)](.github/SECURITY.md)

[🇧🇷 Português (Brasil)](#-por-que-isso-muda-o-jogo) · [🇺🇸 English](README-en.md) · [📋 Changelog](CHANGELOG.md)

[⬇️ **Baixar v0.5.0 (Windows)**](https://github.com/samucamg/Vero-Hub/releases/latest) &nbsp;·&nbsp; [🐧🍎 **Prévia Linux & macOS (v0.5.1-unix.1)**](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1) &nbsp;·&nbsp; [🌐 **Site Oficial & Trilha**](https://verohub.br5.com.br/) &nbsp;·&nbsp; [🚀 **Simulador Interativo**](https://samucamg.github.io/Vero-Hub/) &nbsp;·&nbsp; [🔑 **Ativar Licença Grátis**](https://tutoria.br5.com.br/vero-hub/ativar)

</div>

---

## 🎯 Por que isso muda o jogo

Sabe aquele momento em que o agente está no meio da tarefa e aparece:

```text
HTTP 429 RESOURCE_EXHAUSTED
```

Você troca de conta na mão, reabre, perde o contexto. Com o **Vero Hub** isso deixa de existir:

- 🔁 **Troca de conta automática aos 85%:** Quando uma conta chega a **85% de uso** num grupo de cota (Gemini ou Claude e GPT), as próximas chamadas vão para outra conta com folga. Se mesmo assim vier um `HTTP 429`, a chamada é repetida em outra conta, sem perder o contexto.
- 💰 **Cotas unificadas (5h e semanal):** Lê a cota real de cada conta nas janelas de **5 horas** e **semanal**, com contagem regressiva até o reset no painel, usando primeiro a que vai renovar antes.
- 👑 **Reconhece contas PRO automaticamente:** Contas pagas ganham o selo **PRO** no painel e recebem os modelos exclusivos (Claude 5.5, Gemini 4 Neon, Argon, Carbon). Com a opção *"Preferir Contas Free"*, modelos Flash, Hydrogen e as 6 variantes do **Gemini Helium** vão primeiro para as contas grátis.
- 🧠 **Modelos externos no mesmo chat e painel PT/EN/ES:** Qualquer API compatível com OpenAI (Google AI Studio, OpenRouter, Groq, DeepSeek, Ollama, LM Studio) aparece no seletor do Antigravity com o selo **API**, com suporte a **múltiplas chaves** e **cooldown isolado por modelo**, podendo rodar nas camadas `vero-rapido`, `vero-equilibrado`, `vero-profundo` e `vero-fallback`.
- 🧩 **Claude Code (`/v1/messages`) e Codex (`/v1/responses`):** O Hub também atua como gateway local para o Claude Code (extensão da IDE) e para o Codex (incluindo perfil `vero` e `/v1/codex/models`), além de expor o **Esquadrão Vero** via MCP.
- 🛡️ **Política por camada (`modelpolicy`) e Privacy Mode:** Regras configuráveis por camada com telemetria local de decisões, **Privacy Mode (tecla `P`)** para ocultar dados sensíveis antes de gravar a tela e **Túnel Cloudflare** opcional (Quick Tunnel ou Zero Trust).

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
| Contas, tokens e chaves só no seu computador (DPAPI no Windows · 0600 no Linux/macOS) | varia | ✅ sem servidor no meio |

---

## Por que usar o Vero Hub se já tenho OmniRoute ou 9Router?

Se você quer reunir provedores e definir qual modelo assume quando outro falha, o [OmniRoute](https://github.com/cheaper-inference/OmniRoute) ou o [9Router](https://github.com/decolua/9router) já podem resolver. O ganho do Vero Hub aparece quando você quer **escolher quem responde no chat e quem trabalha em paralelo**.

Imagine que o Gemini propôs uma correção e você quer uma segunda opinião. No **Antigravity**, você pode continuar a conversa com um dos modelos externos que marcou no painel. Eles aparecem no próprio seletor, ao lado dos modelos nativos, com a sigla do provedor e o selo **API**. Para as chamadas do Google, o Hub acompanha as cotas Free e PRO e pode trocar para outra conta disponível antes de atingir o limite.

Quer **manter o Gemini no comando**? Com o **Esquadrão Vero** conectado via MCP, experimente este pedido no mesmo chat.

> Peça a um agente que investigue a causa do erro e a outro que confira se os testes cobrem esse caso. Traga um único relatório, sem alterar os arquivos.

No painel, você escolhe quais modelos vão trabalhar nas camadas **Vero Rápido** e **Vero Profundo**, por exemplo. Assim, pode trocar o modelo que revisa o código sem mudar o pedido que faz no chat. O Esquadrão usa ferramentas próprias na pasta autorizada e pode reunir até seis subagentes em paralelo durante o teste ou com licença ativa. Você controla separadamente a edição de arquivos e a execução de comandos.

No **Codex**, o perfil `vero` leva os modelos externos e as camadas ao seletor e preserva seu login do ChatGPT. Na **extensão Claude Code da Antigravity IDE no Windows**, use **Configurar Claude Code** no painel, recarregue a janela e abra uma nova sessão. As opções do Vero Hub aparecem em `/model`. Nos dois clientes, você também pode conectar o Esquadrão via MCP e pedir uma revisão sem trocar o modelo principal.

### Posso usar algum agregador com o Vero Hub?

**Sim. Você pode manter seus provedores, chaves e regras no OmniRoute.** Imagine um combo chamado `revisao` que tenta primeiro o seu modelo preferido e usa outro como reserva. Se o combo aparecer no catálogo do OmniRoute e aceitar a API de chat, você pode selecioná-lo no Vero Hub. Mantendo o mesmo identificador, você pode mudar a reserva no OmniRoute sem reconfigurar o editor.

Com o OmniRoute em execução, clique em **+ Novo provedor** no Vero Hub e informe a URL da API (por exemplo, `http://localhost:20128/v1`) e a chave do agregador, se exigida. Em **Modelos no seletor**, clique em **Buscar modelos**, marque `revisao` e salve. Para delegar tarefas ao combo, habilite-o também no **Esquadrão Vero**.

Você continua usando o painel e o MCP do OmniRoute para administrar as rotas e o MCP do Esquadrão para delegar o trabalho no projeto. O Hub envia as chamadas externas por `/v1/chat/completions`, e o OmniRoute aplica as regras compatíveis com essa rota. Para usar subagentes, escolha modelos que aceitem chamadas de ferramentas. Os custos e limites dos provedores continuam valendo.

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
          ├─ gateway local (entrada)       → 🔌 /v1/messages (Claude Code) e /v1/responses (Codex)
          ├─ modelo externo (selo API)     → 🌐 na saída, traduz para /v1/chat/completions (Google AI Studio, local...)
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

### Camadas de Subagentes & Modelos Externos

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

As regras de roteamento por camada (`modelpolicy`) ficam configuráveis no painel, com telemetria local de decisões (`policytelemetry`) e rotação automática de múltiplas chaves com cooldown isolado por modelo.

### 🤖 Esquadrão Vero (MCP), Claude Code e Codex

- **Esquadrão Vero (MCP):** Dispara até **6 subagentes em paralelo** usando seus modelos externos. Começa em modo **somente leitura** por padrão (escrita em arquivos e execução de comandos ficam atrás de chaves separadas no painel e na chamada). Requer licença ativa ou período de teste.
- **Claude Code (`/v1/messages`):** Use o botão **"Configurar Claude Code"** no painel ou `vero-hub claude-setup --agents` para conectar a extensão da IDE ao Hub usando suas camadas virtuais.
- **Codex (`/v1/responses`):** Use o botão **"Configurar Codex"** no painel ou `vero-hub codex-setup --agents --instructions` para registrar o Hub no `config.toml` (mantendo seu login ChatGPT), criar o perfil `vero`, configurar o Esquadrão Vero via MCP e adicionar os subagentes por camada.

> **Nota sobre rotas:** o gateway local expõe `/v1/messages` (Anthropic) e `/v1/responses` (Codex) na **entrada**. O endpoint `/v1/chat/completions` é usado apenas na **saída**, ao traduzir chamadas para provedores externos compatíveis com OpenAI.

#### Google AI Studio (API direta)
1. Gere uma chave em [aistudio.google.com](https://aistudio.google.com/apikey) e clique em **+ Google AI Studio** no painel (`GAI` e `https://generativelanguage.googleapis.com/v1beta/openai` vêm preenchidos).
2. Cole uma ou mais chaves (uma por linha para rodízio automático e failover 429), clique em **Testar conexão**, **Salvar** e depois **Buscar modelos**.
3. As assinaturas de pensamento (`thought_signature`) em chamadas de ferramenta do Gemini 3 são encaminhadas automaticamente.

---

## 📦 Instalação (Windows, Linux e macOS)

### 🪟 Windows — versão estável v0.5.0 (3 passos, sem admin)

<p align="center">
  <img src="assets/sims/install-flow.svg" alt="Fluxo de Instalação Windows em 3 Passos com DPAPI" width="100%">
</p>

1. **Baixe** o arquivo `Vero-Hub_v0.5.0_windows_amd64.zip` na página de [Releases](https://github.com/samucamg/Vero-Hub/releases/latest) (confira opcionalmente o SHA-256 com `checksums.txt`).
2. **Extraia** o zip e dê **dois cliques em `Instalar.bat`**. Ele instala na sua pasta de usuário (sem pedir administrador) e cria o atalho **"Vero Hub"** na Área de Trabalho e no Menu Iniciar.
3. O painel (em **PT**, **EN** ou **ES**) abre em `http://127.0.0.1:1831`. Clique em **Add Account** e conecte suas contas Google (Free e PRO).

> **Requisito:** Ter o **Google Antigravity 2.0** (app/CLI) ou a **Antigravity IDE** instalado. Para túneis Cloudflare opcionais (Quick Tunnel em 1 clique ou Zero Trust): `winget install --id Cloudflare.cloudflared`.

### 🐧🍎 Linux e macOS — prévia da CLI e do gateway (v0.5.1-unix.1)

| Sistema | Arquivo em Assets ([Prévia `v0.5.1-unix.1`](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1)) |
| :--- | :--- |
| Linux x64 (Intel ou AMD) | `vero-hub-v0.5.1-unix.1-linux-amd64.tar.gz` |
| macOS Apple Silicon (M1–M4) | `vero-hub-v0.5.1-unix.1-darwin-arm64.tar.gz` |
| macOS Intel | `vero-hub-v0.5.1-unix.1-darwin-amd64.tar.gz` |

1. **Baixe** o pacote do seu sistema e `SHA256SUMS` na página da [Prévia Linux & macOS (`v0.5.1-unix.1`)](https://github.com/samucamg/Vero-Hub/releases/tag/v0.5.1-unix.1). Confira o SHA-256 com `sha256sum NOME_DO_ARQUIVO` (Linux) ou `shasum -a 256 NOME_DO_ARQUIVO` (macOS).
2. **Extraia** o pacote, abra o terminal na pasta extraída e instale sem `sudo`:

```sh
sh install.sh
~/.local/bin/vero-hub serve --no-auto-import --port 1831
```

3. Abra o painel em `http://127.0.0.1:1831`. Para encerrar, pressione `Ctrl+C`. Para remover o executável (preservando contas e dados), rode `sh uninstall.sh` na pasta extraída.

> **Limites da prévia:** Esta prévia inclui a CLI, o painel web local e o gateway, **sem o shim do Antigravity**. A integração gráfica, o login Google completo e o failover com provedores reais ainda precisam de validação. As chaves de provedores externos ficam em texto simples em arquivo com permissão `0600`. No macOS, os binários ainda não têm assinatura Developer ID nem notarização (o Gatekeeper pode bloquear até liberação manual).

### 🔑 Licença Grátis (14d → 365d → básico) & Segurança Local
- **14 dias iniciais de teste:** Todos os recursos liberados automaticamente na instalação.
- **Depois do teste:** Ative sua **licença grátis de 365 dias** (renovação também gratuita) em [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar).
- **Modo básico (sem licença):** 1 conta ativa, sem troca automática, 1 modelo externo e **Esquadrão Vero desligado**.
- **Privacidade & Privacy Mode:** Login Google via OAuth2 + PKCE, chaves protegidas localmente (**DPAPI** no Windows; arquivo com permissão `0600` no Linux e macOS), **zero telemetria** e **Privacy Mode (tecla `P`)** para ocultar dados sensíveis no painel antes de gravar a tela.

---

## 🖼️ Painel Real em Funcionamento

| Contas e Cotas (5h e Semanal) | Selo PRO Automático |
| :---: | :---: |
| ![Contas](docs/assets/screenshots/dashboard-contas.png) | ![PRO](docs/assets/screenshots/dashboard-pro.png) |

| Regras de Roteamento | Métricas e Eventos ao Vivo |
| :---: | :---: |
| ![Roteamento](docs/assets/screenshots/dashboard-roteamento.png) | ![Métricas](docs/assets/screenshots/dashboard-metricas.png) |

| Seleção de Modelos | Provedor OpenAI-Compatível |
| :---: | :---: |
| ![Modelos](docs/assets/screenshots/dashboard-modelos.png) | ![Provedor](docs/assets/screenshots/dashboard-provedor-externo.png) |

---

## 🧑‍💼 Instalação Profissional & Ecossistema

- 🌐 **Site Oficial & Trilha de Aulas:** [verohub.br5.com.br](https://verohub.br5.com.br/) · **Portal:** [tutoria.br5.com.br](https://tutoria.br5.com.br/) · **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- 🛒 **Instalação Profissional (opcional — R$ 100,00):** Quer que nossa equipe instale e configure tudo para você? Acesse [tutoria.br5.com.br/produtos/vero-antigravity-hub](https://tutoria.br5.com.br/produtos/vero-antigravity-hub).
- ⚡ **VeroRoute Edge:** Trabalha em conjunto com o [VeroRoute Edge](https://github.com/samucamg/veroroute-edge) (AI Gateway serverless em Cloudflare Workers).
- 📺 **YouTube:** [@SamucaTutoriais](https://www.youtube.com/@SamucaTutoriais) · 💬 **Lista de Avisos:** [tutoria.br5.com.br/vero-hub/lista](https://tutoria.br5.com.br/vero-hub/lista?origem=github)

---

## 📄 Licença & Créditos

Uso gratuito (freeware), código fechado. Veja [LICENSE](LICENSE) e [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Copyright (c) 2026 **Samuel de Sousa Santos**.
Baseado originalmente no projeto MIT [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher) de Muriel Gasparini.

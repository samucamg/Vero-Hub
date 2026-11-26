<p align="center"><sub>Primeira versão pública em preparação</sub></p>

<p align="center">
  <img src="docs/assets/hero.png" alt="Vero Hub: várias contas Free e PRO alimentando um único hub que entrega cota contínua ao editor" width="100%"/>
</p>

<p align="center">
  <img src="docs/assets/logo.png" alt="Logo do Vero Hub" width="96"/>
</p>

<h1 align="center">Vero Hub</h1>

<p align="center"><b>Todas as cotas das suas contas Google, Free e PRO, somadas num só lugar.<br/>E qualquer modelo compatível com OpenAI dentro do mesmo chat do Antigravity.</b></p>

<p align="center">
  🇧🇷 Português (Brasil) · <a href="docs/README.en.md">🇺🇸 English</a>
</p>

<!-- REATIVAR NA v0.4.0 -->
<!--
<p align="center">
  <a href="https://github.com/samucamg/Vero-Hub/releases/latest"><img src="https://img.shields.io/github/v/release/samucamg/Vero-Hub?style=for-the-badge&label=Baixar%20para%20Windows&color=0ea5e9" alt="Baixar para Windows"/></a>
  <a href="https://github.com/samucamg/Vero-Hub/releases"><img src="https://img.shields.io/github/downloads/samucamg/Vero-Hub/total?style=for-the-badge&label=Downloads&color=0ea5e9" alt="Downloads"/></a>
</p>
-->

---

## 🎯 Por que isso muda o jogo

Sabe aquele momento em que o agente está no meio da tarefa e aparece:

```text
HTTP 429 RESOURCE_EXHAUSTED
```

Você troca de conta na mão, reabre, perde o contexto. Com o **Vero Hub** isso deixa de existir:

- 🔁 **Ele troca de conta sozinho, antes de acabar.** Quando uma conta chega a **85% de uso** num grupo de cota (Gemini ou Claude e GPT), as próximas chamadas vão para outra conta com folga. Se mesmo assim vier um 429, a chamada é repetida em outra conta, sem você perceber.
- 💰 **Nenhuma cota fica parada.** Ele lê a cota real de cada conta, nas janelas de **5 horas** e **semanal**, e usa primeiro a que vai renovar antes (que seria perdida).
- 👑 **Reconhece contas PRO sozinho.** Contas pagas ganham o selo **PRO** no painel e recebem os modelos que só elas têm (Claude 5.5, Gemini 4 Neon, Argon). Os modelos que as contas grátis também servem vão primeiro para as grátis, e a cota paga fica guardada para o que importa.
- 🧠 **Modelos externos no mesmo chat.** Qualquer API compatível com OpenAI (OmniRoute, agregadores, OpenRouter, Ollama, LM Studio...) aparece no seletor de modelos do Antigravity com o selo **API**. Dá para usar esses modelos como **subagentes ou executores dentro da mesma conversa**, junto com Gemini e Claude.

<p align="center">
  <img src="docs/assets/cotas.png" alt="Ilustração: contas Free e PRO somam cota no Hub, que troca de conta aos 85% de uso" width="90%"/>
</p>

### Hub ou extensão de IDE?

| | Extensão de IDE comum | **Vero Hub** |
|:---|:---:|:---:|
| Usa a cota de **todas** as contas, grátis e pagas | ❌ uma conta por vez | ✅ todas, somadas |
| Troca de conta **antes** de esgotar (85%) | ❌ | ✅ |
| Separa grupos de cota (Gemini × Claude e GPT) | ❌ | ✅ esgotar um não bloqueia o outro |
| Detecta conta **PRO** e direciona os modelos certos | ❌ | ✅ |
| Modelos externos (OpenAI-compatível) **no mesmo chat**, como subagentes | ❌ | ✅ |
| Funciona com o Antigravity 2.0 (app e CLI) **e** com a Antigravity IDE | depende | ✅ |
| Contas, tokens e chaves só no seu computador | varia | ✅ sem servidor no meio |

---

## 🖼️ Veja funcionando

> Prints reais do painel em `http://127.0.0.1:1831`. Os e-mails foram trocados por endereços fictícios.

**Todas as contas e suas cotas ao vivo** (5h e semanal, por grupo; contas esgotadas mostram o tempo até liberar):

<p align="center"><img src="docs/assets/screenshots/dashboard-contas.png" alt="Painel com o pool de contas e as cotas Claude e GPT e Gemini de cada uma" width="100%"/></p>

**Contas PRO reconhecidas automaticamente** (selo verde **PRO**: elas têm Neon, Argon e Carbon no grupo Gemini):

<p align="center"><img src="docs/assets/screenshots/dashboard-pro.png" alt="Cartões de contas com o selo PRO ao lado do e-mail" width="100%"/></p>

**Regras de roteamento em botões, sem editar arquivo:**

<p align="center"><img src="docs/assets/screenshots/dashboard-roteamento.png" alt="Opções de fallback e roteamento: modelo primário e secundário, Sonar, preferir contas Free" width="100%"/></p>

**Consumo de tokens e eventos em tempo real** (cada troca de conta aparece aqui):

<p align="center"><img src="docs/assets/screenshots/dashboard-metricas.png" alt="Gráfico de consumo de tokens dos últimos 14 dias e fluxo de eventos ao vivo" width="100%"/></p>

---

## 🧠 Modelos externos (OpenAI-compatível) dentro do Antigravity

O Antigravity continua no modo Google normal. O Hub **acrescenta** ao seletor os modelos de qualquer endereço compatível com OpenAI. Quando você escolhe um deles, o Hub traduz a conversa (inclusive chamadas de ferramenta) para `/v1/chat/completions` e devolve a resposta no formato que o Antigravity entende.

Isso permite, **no mesmo chat**:
- o agente principal rodar em Gemini ou Claude (cota das suas contas Google);
- subagentes ou executores rodarem num modelo externo (DeepSeek, Kimi, GLM, Qwen, modelos locais...).

<p align="center">
  <img src="docs/assets/subagentes.png" alt="Ilustração: agente principal delega tarefas a subagente e executor de modelos externos no mesmo chat" width="90%"/>
</p>

### Configurar pelo painel (sem arquivo)

No painel, no cartão **"Provedor OpenAI-compatível"**:
1. Clique em **+ Novo provedor** (ou **+ OmniRoute**, veja abaixo).
2. Preencha o **Endpoint (URL base)** e a **Chave / senha da API**.
3. Clique em **Testar conexão**: ele mostra quantos modelos o endereço oferece, ou o erro (por exemplo, chave errada = `http 401`).
4. Clique em **Salvar**.
5. Em **Modelos no seletor**, clique em **Buscar modelos** e **marque só os que você quer** no Antigravity. **Nenhum modelo entra sem você marcar**: os novos chegam desmarcados. Dá para filtrar, marcar ou desmarcar todos. Clique em **Salvar seleção de modelos**.
6. Reinicie o Hub ("Encerrar Tudo" e abrir o atalho de novo).

<p align="center"><img src="docs/assets/screenshots/dashboard-modelos.png" alt="Lista de modelos do provedor com caixas de marcar: só os marcados entram no seletor" width="100%"/></p>

A chave é gravada **criptografada** neste computador (DPAPI no Windows) e nunca aparece de volta na tela.

<p align="center"><img src="docs/assets/screenshots/dashboard-provedor-externo.png" alt="Cartão Provedor OpenAI-compatível com endpoint, chave, provedor ativo e botões Testar conexão e Salvar" width="100%"/></p>

### <img src="docs/assets/omniroute-logo.png" alt="" width="28" align="center"/> Usar com o OmniRoute

O **[OmniRoute](https://github.com/diegosouzapw/OmniRoute)** é um gateway de IA gratuito e de código aberto (MIT) que junta centenas de provedores, muitos com plano grátis, em um único endpoint `/v1`. Os dois se completam: o OmniRoute junta os provedores externos, e o Hub coloca todos eles dentro do Antigravity, ao lado das suas contas Google.

1. Instale e abra o OmniRoute (ele roda em `http://localhost:20128`) e crie uma **API key** no painel dele.
2. No painel do Hub, clique em **+ OmniRoute**: nome e endpoint (`http://localhost:20128/v1`) já vêm preenchidos.
3. Cole a API key do OmniRoute, clique em **Testar conexão** e depois em **Salvar**. Em seguida, **Buscar modelos** e marque os que quer (o OmniRoute oferece centenas).
4. Reinicie o Hub. Os modelos do OmniRoute aparecem no seletor com o selo **API**.

<p align="center"><img src="docs/assets/screenshots/dashboard-omniroute.png" alt="Botão + OmniRoute preenchendo nome e endpoint local do OmniRoute" width="100%"/></p>

> Funciona do mesmo jeito com qualquer outro endereço compatível com OpenAI: OpenRouter, Groq, DeepSeek, o seu próprio agregador, Ollama (`http://localhost:11434/v1`) ou LM Studio.

---

## 📦 Instalação no Windows (3 passos, sem programação)

<p align="center">
  <img src="docs/assets/instalar-3-passos.png" alt="Três passos: baixe o zip, dê dois cliques em Instalar.bat, use o atalho e adicione sua conta" width="90%"/>
</p>

<!-- REATIVAR NA v0.4.0 -->
A primeira versão pública sai em breve: acompanhe em Releases (https://github.com/samucamg/Vero-Hub/releases).

Passo a passo, quando a versão estiver disponível:

1. **Baixe** o arquivo `Vero-Hub_..._windows_amd64.zip`.
2. **Extraia** o zip e dê **dois cliques em `Instalar.bat`**. Ele instala na sua pasta de usuário (sem pedir administrador) e cria o atalho **"Vero Hub"** na **Área de Trabalho** e no **Menu Iniciar**.
3. O painel abre sozinho. Clique em **Add Account** e entre com suas contas Google (grátis e pagas). Pronto.

No dia a dia, é só abrir pelo atalho **Vero Hub**: ele liga o Hub, abre o painel e abre o Antigravity já conectado.

> **Já usa o Antigravity logado?** Na primeira vez o Hub importa a conta ativa automaticamente.
>
> **Atualizar:** baixe o zip novo e rode o `Instalar.bat` de novo. Contas, configurações e provedores ficam preservados.
>
> **O Windows avisou "o Windows protegeu o computador"?** É o aviso padrão para programas sem assinatura paga. Clique em **Mais informações → Executar assim mesmo**.

**Requisito:** ter o **Google Antigravity 2.0** (app/CLI) ou a **Antigravity IDE** instalado. Para túneis Cloudflare (opcional): `winget install --id Cloudflare.cloudflared`.

---

## 🛠️ Como funciona por dentro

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

Detalhes que fazem diferença:
- **Grupos de cota reais:** esgotar o Claude numa conta não bloqueia o Gemini dela, e vice-versa.
- **PRO × Free:** Claude 5.5, Neon, Argon e Carbon vão para contas PRO. Flash, Sonar, Hydrogen e Claude 4.6 vão primeiro para as Free (opção "Preferir Contas Free", ligada por padrão).
- **Catálogo unido:** o seletor mostra os modelos PRO mesmo quando a conta da vez é Free, e os modelos externos com o selo **API**.

---

## 🔑 Licença grátis

- **Teste de 14 dias:** o Hub funciona com tudo liberado durante o período de teste.
- **Depois do teste:** você ativa uma **licença grátis de 365 dias**, com renovação grátis.
- **Como ativar:** acesse [tutoria.br5.com.br/vero-hub/ativar](https://tutoria.br5.com.br/vero-hub/ativar), ou clique em **Ativar licença grátis** no painel do Hub.

### Modo básico (sem licença)

Sem licença, o Hub segue funcionando em **modo básico**:
- só a conta ativa (sem troca automática entre contas);
- 1 modelo externo.

---

## 🔒 Segurança e privacidade

- **Tudo local:** contas e tokens ficam só no seu computador.
- **Login Google seguro:** OAuth2 com PKCE (RFC 7636 / RFC 8252).
- **Chaves de API criptografadas** (DPAPI no Windows) e nunca exibidas pelo painel.
- **Sem telemetria:** o Hub não envia dados de uso a ninguém.
- **Para onde vão as chamadas:** as chamadas aos modelos vão para o Google (contas Google) e, quando você usa um modelo externo com selo **API**, para o endpoint que **você** configurou.
- **Licença:** ao ativar, o portal abre no seu navegador, você entra com sua conta do portal e a licença volta para o Hub no seu computador. O Hub verifica a licença offline (assinatura), sem consultar servidor depois disso.

Para relatar uma vulnerabilidade, veja [SECURITY.md](.github/SECURITY.md).

---

## 🧑‍💼 Instalação profissional (opcional)

Prefere que a equipe instale e configure tudo para você? Há **instalação profissional opcional por R$ 100,00** em **[tutoria.br5.com.br/produtos/vero-antigravity-hub](https://tutoria.br5.com.br/produtos/vero-antigravity-hub)**.

O Vero Hub continua **100% grátis**. A instalação profissional é só um serviço de ajuda.

---

## ⚡ Junto com o VeroRoute Edge

O Hub também trabalha em conjunto com o **[VeroRoute Edge](https://github.com/samucamg/veroroute-edge)**, nosso AI Gateway serverless em Cloudflare Workers (compatível com OpenAI e Anthropic). Pelo cartão **Túneis & Acesso Remoto** você expõe o Hub com Quick Tunnel em 1 clique ou Zero Trust com domínio próprio.

[![Como Instalar e Configurar o VeroRoute Edge Passo a Passo](https://i.ytimg.com/vi/Qv4iJX8XCD8/maxresdefault.jpg)](https://www.youtube.com/watch?v=Qv4iJX8XCD8)

---

## ⭐ Links

- 🌐 Portal: [tutoria.br5.com.br](https://tutoria.br5.com.br/)
- 📺 YouTube: [@SamucaTutoriais](https://www.youtube.com/@SamucaTutoriais)

Se o Hub poupou seu tempo (ou sua cota), deixe uma ⭐!

---

## 🌱 Créditos e origem

O Vero Hub nasceu a partir do projeto MIT [antigravity-account-switcher](https://github.com/Muriel-Gasparini/antigravity-account-switcher), de Muriel Gasparini. Obrigado, Muriel. Evoluiu bastante desde então (grupos de cota reais, PRO × Free, modelos externos, supervisor Windows).

Os avisos de software de terceiros estão em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## 📄 Licença

Uso gratuito (freeware), código fechado. Veja [LICENSE](LICENSE). Copyright (c) 2026 **Samuel de Sousa Santos**.

OmniRoute é um projeto independente de seus autores, usado aqui apenas como exemplo de integração; o logo pertence aos respectivos donos.

Vero Hub é um projeto independente, sem afiliação com Google, Anthropic ou OpenAI. Você é responsável por cumprir os termos de uso das contas e provedores que conectar.

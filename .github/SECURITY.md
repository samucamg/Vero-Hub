# Security Policy

## Resumo (pt-BR)

Para reportar uma falha de segurança, use o botão **"Report a vulnerability"** na aba **Security** deste repositório: ele abre um relato privado.
Não abra issue pública nem publique detalhes da falha em issues ou discussões antes da correção.
Respondemos o mais rápido possível (best effort).

---

## Reporting a Vulnerability

We take the security of Vero Hub seriously. If you believe you have found a security vulnerability, please report it privately:

- **Preferred:** open a private report with **"Report a vulnerability"** in the **Security** tab of this repository (GitHub Security Advisories): https://github.com/samucamg/Vero-Hub/security/advisories/new

Please do not disclose the issue in public issues or discussions before it is handled.

Please include:
1. Description of the vulnerability and potential impact.
2. Step-by-step reproduction steps or proof-of-concept.
3. Relevant environment details (Windows version, Vero Hub version, Antigravity version).

We will acknowledge your report as soon as possible (best effort) and work with you to patch and disclose the issue responsibly.

---

## Local Storage and Privacy

- **No telemetry:** Vero Hub does not send usage data to anyone.
- **Where model calls go:** model calls go to Google (your Google accounts). When you use an external model with the API tag, calls go to the endpoint you configured.
- **License activation:** activating opens the license portal in your browser. You sign in with your portal account, and the license is returned to Vero Hub on your computer. Vero Hub checks the license offline (signature) and does not contact a server after that.
- **Local storage:** accounts and tokens are stored only on your computer.
- **Encrypted API keys:** keys for external providers are encrypted on this computer (DPAPI on Windows) and are never displayed by the dashboard.
- **Google traffic:** model requests go from your computer, through the local Vero Hub proxy, to official Google endpoints. Google sign-in uses OAuth2 with PKCE (RFC 7636 / RFC 8252).

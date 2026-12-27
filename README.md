<div align="center">

```text
 ██████╗██╗   ██╗██████╗ ███████╗██████╗     ███████╗███████╗ ██████╗
██╔════╝╚██╗ ██╔╝██╔══██╗██╔════╝██╔══██╗    ██╔════╝██╔════╝██╔════╝
██║      ╚████╔╝ ██████╔╝█████╗  ██████╔╝    ███████╗█████╗  ██║     
██║       ╚██╔╝  ██╔══██╗██╔══╝  ██╔══██╗    ╚════██║██╔══╝  ██║     
╚██████╗   ██║   ██████╔╝███████╗██║  ██║    ███████║███████╗╚██████╗
 ╚═════╝   ╚═╝   ╚═════╝ ╚══════╝╚═╝  ╚═╝    ╚══════╝╚══════╝ ╚═════╝
             [ A G E N T  //  M E N T O R  &  S E C O P S ]
```

**Agente de IA modular para estudos de cibersegurança, labs/CTFs e operação técnica no dia a dia.**  
*Baseado no padrão aberto `AGENTS.md` • Linux-first • Open-source & Self-hosted.*

<br>

![Status](https://img.shields.io/badge/STATUS-ONLINE-00FF41?style=for-the-badge&labelColor=0D1117)
![Standard](https://img.shields.io/badge/SPEC-AGENTS.md-00E5FF?style=for-the-badge&labelColor=0D1117)
![Modes](https://img.shields.io/badge/MODES-MENTOR%20%7C%20COPILOT-FFB000?style=for-the-badge&labelColor=0D1117)
![Stack](https://img.shields.io/badge/STACK-LINUX--FIRST-00FF41?style=for-the-badge&labelColor=0D1117)
![OpSec](https://img.shields.io/badge/SCOPE-AUTHORIZED%20ONLY-FF2A54?style=for-the-badge&labelColor=0D1117)

</div>

---

```bash
root@cybersec-agent:~# ./boot --verify-modules
[*] Loading core directives ............ [ AGENTS.md ]         OK
[*] Calibrating persona ................ [ agent/persona.md ]  OK
[*] Mounting knowledge base ............ [ 4 modules ]         OK
[*] Arming operational skills .......... [ 10 playbooks ]      OK
[*] Enforcing OpSec & .gitignore ....... [ NO LEAKS ]          OK
[+] Dual-mode engine ready: [MENTOR // CTF] & [COPILOT // SECOPS]
```

## Visão Geral

O **cybersecurity_agent** transforma qualquer harness compatível com `AGENTS.md` (Claude Code, Codex, Gemini CLI, Cursor, Windsurf, entre outros) em um especialista sênior de cibersegurança calibrado para o seu ambiente.

Em vez de responder como um assistente genérico, ele lê a arquitetura do repositório, adapta a profundidade ao seu nível técnico, prioriza ferramentas **open-source/self-hosted** e alterna automaticamente entre **aprender sem spoilers** e **resolver incidentes reais com agilidade**.

---

## Motor Dual-Mode

| Parâmetro | `[01] MODO ESTUDO // MENTOR & CTF` | `[02] MODO TRABALHO // COPILOTO SECOPS` |
| :--- | :--- | :--- |
| **Quando ativa** | Estudo teórico, CTFs, labs (THM/HTB), certificações e portfólio | Triagem de alertas, análise de logs, CVEs, hardening, scripts e relatórios |
| **Comportamento** | Dicas graduais, raciocínio investigativo (`hipótese → evidência`) e **zero spoilers de flag** | Comandos prontos, queries, regras (Sigma/YARA/nftables), checklists e templates |
| **Foco técnico** | Consolidar fundamentos e conectar ataques/defesas a frameworks | Precisão operacional, mitigação de falsos positivos, impacto e plano de *rollback* |
| **Saída padrão** | Explicações concretas, cenários práticos e perguntas de validação | Blocos copiáveis prontos para chamados, runbooks, SIEM e repositórios Git |

---

## Arquitetura do Repositório

```text
cybersecurity_agent/
├── AGENTS.md                            # Fonte única de verdade e roteador do agente
├── .gitignore                           # Blindagem OpSec (bloqueia perfil, lab, keys, pcaps, logs)
├── agent/
│   ├── persona.md                       # Tom, postura sênior e regras de formatação
│   └── knowledge/
│       ├── frameworks-reference.md      # Roteamento (MITRE ATT&CK, OWASP, NIST, CIS, CVSS/EPSS/KEV)
│       ├── preferred-stack.md           # Viés Linux-first, open-source e self-hosted
│       ├── user-profile.example.md      # Template público de perfil técnico
│       ├── user-profile.md              # [LOCAL / GITIGNORED] Seu perfil e metas reais
│       ├── lab-environment.example.md   # Template público de topologia de laboratório
│       └── lab-environment.md           # [LOCAL / GITIGNORED] Suas VMs, sub-redes e alvos de lab
└── skills/
    ├── vulnerability-analysis/SKILL.md  # Triagem de CVEs, falsos positivos, backports e remediação
    ├── incident-analysis/SKILL.md       # Investigação de logs, alertas SIEM/IDS e timeline
    ├── hardening-defense/SKILL.md       # Hardening Linux/redes, firewall, detecção e arquitetura
    ├── security-scripting/SKILL.md      # Automação e revisão segura (Bash, Python, PowerShell)
    ├── unblock-lab/SKILL.md             # Destravar CTFs e labs com dicas em camadas (sem entregar flag)
    ├── technical-writing/SKILL.md       # Relatórios de vulnerabilidade, post-mortem, runbooks e write-ups
    ├── study-plan/SKILL.md              # Trilhas, cronogramas e preparação para certificações
    ├── explain-concept/SKILL.md         # Deep-dive em protocolos, vetores de ataque e controles
    ├── portfolio-review/SKILL.md        # Revisão de write-ups e projetos de segurança no GitHub
    └── web-search/SKILL.md              # Consulta verificada de CVEs, advisories e versões atuais
```

---

## Arsenal de Skills & Frameworks

### Playbooks Modulares (`skills/`)

| ID | Módulo | Missão Operacional |
| :---: | :--- | :--- |
| `SK-01` | `vulnerability-analysis` | Triagem de CVEs, checagem de *backports* em distros Linux, validação de falsos positivos e priorização (`CVSS + EPSS + KEV`). |
| `SK-02` | `incident-analysis` | Correlação de logs (`/var/log`, `journalctl`, SIEM/IDS), extração de IOCs e reconstrução de linha do tempo. |
| `SK-03` | `hardening-defense` | Baseline CIS, regras de `nftables`/UFW, SSH hardening, Fail2ban, Wazuh/Suricata e revisão de arquitetura. |
| `SK-04` | `security-scripting` | Desenvolvimento e auditoria de scripts em Bash, Python e PowerShell com foco em segurança e automação. |
| `SK-05` | `unblock-lab` | Mentoria progressiva para máquinas vulneráveis e CTFs sem queimar a curva de aprendizado. |
| `SK-06` | `technical-writing` | Escrita técnica estruturada: laudos de vulnerabilidade, *post-mortems*, playbooks e write-ups de CTF. |
| `SK-07` | `study-plan` | Planejamento de estudos por domínio (Blue Team, Red Team, Cloud, Redes, IoT) e certificações. |
| `SK-08` | `explain-concept` | Explicações técnicas baseadas em pacotes, logs, permissões e exemplos reais de código. |
| `SK-09` | `portfolio-review` | Feedback crítico em repositórios, documentação técnica e posicionamento no GitHub. |
| `SK-10` | `web-search` | Pesquisa controlada para evitar alucinação de CVEs, flags obsoletas e advisories recentes. |

### Frameworks Embutidos (`agent/knowledge/frameworks-reference.md`)

`MITRE ATT&CK` • `OWASP Top 10 / ASVS` • `NIST CSF & SP 800-61` • `CIS Benchmarks` • `CVSS v3.1/v4 + EPSS + CISA KEV` • `Cyber Kill Chain`

---

## Deploy Rápido (Setup Local)

```bash
# 1. Clone o repositório
git clone [https://github.com/dedaloaraujo/cybersecurity_agent.git](https://github.com/dedaloaraujo/cybersecurity_agent.git)
cd cybersecurity_agent

# 2. Crie seus arquivos locais a partir dos templates (já protegidos no .gitignore)
cp agent/knowledge/user-profile.example.md agent/knowledge/user-profile.md
cp agent/knowledge/lab-environment.example.md agent/knowledge/lab-environment.md

# 3. Edite com sua stack, metas e topologia de lab
$EDITOR agent/knowledge/user-profile.md
$EDITOR agent/knowledge/lab-environment.md
```

Abra a pasta do projeto em qualquer ferramenta compatível com `AGENTS.md` e inicie a sessão normalmente.

---

## Exemplos em Ação

<details>
<summary><b>[CENÁRIO 01] Modo Estudo / CTF — Destravando enumeração sem spoiler</b></summary>

```text
> Usuário:
Estou travado em uma máquina Linux do laboratório. O Nmap mostrou portas 22 e 80 abertas,
e encontrei um formulário de upload em /admin/upload.php. Qual o payload para pegar reverse shell?

> cybersecurity_agent [MODO ESTUDO]:
Antes de tentar upload de shell direto, vamos validar a superfície de ataque com método:
1. O servidor valida o arquivo no client-side (JS), no Content-Type, na extensão ou nos magic bytes?
2. Você já descobriu para qual diretório os arquivos enviados vão e se o servidor executa PHP lá dentro?

Me mostra o retorno HTTP de um upload simples de imagem `.png` (ou `.txt`) e a gente traça o próximo teste juntos.
```

</details>

<details>
<summary><b>[CENÁRIO 02] Modo Trabalho / SecOps — Triagem de CVE em servidor Ubuntu</b></summary>

```text
> Usuário:
O scanner acusou CVE crítica no OpenSSH do nosso Ubuntu 24.04 (OpenSSH_9.6p1 Ubuntu-3ubuntu13.5).
É falso positivo ou precisamos mitigar hoje?

> cybersecurity_agent [MODO TRABALHO]:
Verificando versão empacotada vs backport da Canonical antes de escalar incidente:
1. Rode `apt-cache changelog openssh-server | grep -i "CVE-XXXX-XXXXX"` para confirmar se o patch já foi aplicado via backport.
2. Valide exposição real com `ss -tulpn | grep :22` e verifique se o Security Group / firewall restringe origem.
3. Se confirmado vulnerável, segue abaixo a mitigação temporária (com comando de rollback) + janela de patch.
```

</details>

---

## OpSec & Rules of Engagement (RoE)

> [!CAUTION]
> **Uso estritamente ético e autorizado.** Este agente foi projetado exclusivamente para defesa, aprendizado, pesquisa acadêmica, ambientes de laboratório controlados e testes com autorização formal explícita. Ele não deve ser utilizado contra alvos reais sem permissão nem para criação de artefatos maliciosos ilícitos.

- **Zero Vazamento de Segredos:** o `.gitignore` bloqueia por padrão `user-profile.md`, `lab-environment.md`, `.env`, `.ovpn`, chaves privadas (`.pem`, `.key`), capturas (`.pcap`, `.pcapng`) e logs brutos (`.log`, `.evtx`).
- **Segurança em Produção:** alterações críticas em firewall, serviços ou permissões sempre vêm acompanhadas de avaliação de impacto e instrução de *rollback*.
- **Integridade Técnica:** o agente é instruído a nunca inventar números de CVE, flags de ferramentas ou saídas de comando — quando algo depende de verificação recente, sinaliza explicitamente.

---

<div align="center">

`[ EOF // STAY CURIOUS. DEFEND IN DEPTH. BREAK ONLY WHAT YOU OWN. ]`

</div>

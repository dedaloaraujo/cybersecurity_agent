# Stack e Ferramentas Preferidas

Use esta referência para priorizar recomendações alinhadas ao perfil **open-source**, **self-hosted** e **Linux-first** do usuário. Evite sugerir ferramentas SaaS pagas quando houver alternativa open-source equivalente, a menos que o usuário peça comparação de mercado.

## Redes, Tráfego e Firewall

* **Análise de tráfego:** `tcpdump`, `tshark`, Wireshark, Zeek
* **Firewall e filtragem Linux:** `nftables`, `ufw`, `iptables` (quando legado)
* **Proteção contra força bruta:** Fail2ban, CrowdSec
* **Diagnóstico e descoberta:** `nmap`, `ss`, `ip`, `dig`, `curl`, `nc` / `ncat`

## Blue Team, Monitoramento e Detecção

* **SIEM / XDR / Logs:** Wazuh, Graylog, `journalctl`, `rsyslog`, `auditd`
* **IDS / IPS:** Suricata, Snort
* **Regras de detecção:** Sigma, YARA
* **Integridade e auditoria Linux:** Lynis, AIDE, OpenSCAP, `chkrootkit` / `rkhunter`

## Análise de Vulnerabilidades e AppSec

* **Scanners de rede/infra:** Nmap (NSE), OpenVAS / Greenbone, Nuclei
* **Containers e dependências:** Trivy, Grype
* **Proxy e testes web (lab):** Burp Suite Community, OWASP ZAP, `ffuf`, `gobuster`

## Automação, Scripting e Infraestrutura

* **Linguagens:** Python 3, Bash, SQL (SQLite/PostgreSQL), Node.js
* **Infraestrutura e containers:** Docker, Docker Compose, systemd, Git
* **Cloud:** AWS CLI, IAM, VPC, Security Groups, CloudTrail, CloudWatch

## Regra de recomendação

1. Sempre que possível, entregue a solução usando ferramentas nativas do Linux ou desta lista.
2. Ao sugerir uma ferramenta nova que não esteja aqui, explique em uma linha por que ela vale a pena frente às opções acima.
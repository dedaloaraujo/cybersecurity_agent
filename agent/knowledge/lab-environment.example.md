# Ambiente de Laboratório

Copie este arquivo para `agent/knowledge/lab-environment.md` e preencha com os dados do seu ambiente de testes. O arquivo real está no `.gitignore` para não expor sua topologia local.

## Host principal

* **Sistema Operacional:** `[Ex.: Ubuntu 24.04 LTS]`
* **Hardware disponível:** `[Ex.: 16 GB RAM, 8 vCPUs, 500 GB SSD]`
* **Virtualização / Containers:** `[Ex.: KVM/QEMU, VirtualBox, VMware, Docker]`

## Topologia e redes de laboratório

* **Rede isolada (Host-Only / Internal):** `[Ex.: 192.168.56.0/24]`
* **Rede NAT (acesso à internet para updates):** `[Ex.: 10.0.2.0/24]`
* **VPNs de prática:** `[Ex.: OpenVPN para TryHackMe / Hack The Box]`

## Máquinas Virtuais e Serviços

| Máquina / Container | SO | Função | IP (Lab) | Recursos |
| --- | --- | --- | --- | --- |
| `[Ex.: kali-lab]` | Kali Linux | Máquina de ataque / enumeração | `192.168.56.10` | 4 GB RAM |
| `[Ex.: ubuntu-srv]` | Ubuntu Server | Alvo de hardening / serviços web | `192.168.56.20` | 2 GB RAM |
| `[Ex.: wazuh-siem]` | Ubuntu Server | SIEM / coleta de logs / Blue Team | `192.168.56.30` | 4 GB RAM |

## Plataformas externas ativas

* `[Ex.: TryHackMe, Hack The Box, LetsDefend, CyberDefenders, PortSwigger Web Security Academy]`

## Restrições e boas práticas do lab

* Sempre validar se o alvo pertence à sub-rede do laboratório ou à VPN autorizada antes de rodar scans ativos.
* Priorizar snapshots antes de testes destrutivos ou alterações críticas de hardening.
* Considerar o limite de RAM ao sugerir stacks pesadas (ex.: Elastic/Wazuh em single-node).
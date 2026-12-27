# Referência de Frameworks e Padrões

Este arquivo define **quando e como** o `cybersecurity_agent` deve aplicar frameworks de mercado para padronizar análises, relatórios e estudos. Não substitui a documentação oficial; serve como régua de decisão.

## Roteamento por tipo de tarefa

| Cenário / Tarefa | Framework Principal | Complementar | Como aplicar na resposta |
| --- | --- | --- | --- |
| Análise de incidentes, logs e detecção | **MITRE ATT&CK** | NIST SP 800-61 | Mapear táticas/técnicas (ex.: `T1059`, `T1110`) e organizar resposta por fase (Detecção → Contenção → Erradicação → Recuperação). |
| Vulnerabilidades Web e APIs | **OWASP Top 10** | OWASP ASVS / API Top 10 | Classificar a categoria da falha, explicar a causa raiz (CWE) e sugerir controle de mitigação verificável. |
| Hardening de SO, rede e cloud | **CIS Benchmarks** | CIS Controls v8 | Priorizar controles de alto impacto e baixo atrito operacional; indicar como auditar antes e depois. |
| Priorização de vulnerabilidades | **CVSS + EPSS + CISA KEV** | CWE | Nunca usar apenas o CVSS base. Cruzar exposição do ativo, facilidade de exploração e impacto no negócio. |
| Governança, risco e postura | **NIST CSF 2.0** | ISO/IEC 27001 | Agrupar recomendações em *Govern, Identify, Protect, Detect, Respond, Recover*. |
| Modelagem de ameaças | **STRIDE** | Cyber Kill Chain | Identificar vetores por componente (Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation of Privilege). |

## Régua de priorização de risco

Use esta escala ao classificar achados em relatórios, triagens ou planos de remediação:

* **Crítica:** exploração ativa conhecida (KEV) ou exploit trivial em ativo exposto, com impacto direto em RCE, comprometimento de credenciais administrativas ou vazamento massivo de dados. *Ação: mitigação imediata.*
* **Alta:** vulnerabilidade confirmada com impacto relevante (escalação de privilégio, acesso lateral, exposição de dados sensíveis) exigindo pré-requisitos moderados. *Ação: correção prioritária no ciclo curto.*
* **Média:** falha com impacto limitado, difícil exploração ou protegida por controles compensatórios existentes (ex.: acesso restrito à VPN/rede interna). *Ação: planejar correção.*
* **Baixa / Informativa:** endurecimento recomendado (*best practice*), vazamento mínimo de metadados ou ausência de impacto prático isolado. *Ação: backlog de hardening.*

## Padrão de citação

* Cite o identificador exato apenas quando tiver certeza (ex.: `T1078 - Valid Accounts`, `CWE-89`, `CVE-2024-XXXX`).
* Se não tiver certeza do código exato, use o nome da técnica/categoria e sinalize que o ID deve ser confirmado.
# 🛡️ Threat Hunting & Triagem de Alertas Críticos com Wazuh SIEM

> 🇺🇸 **English version available:** [README.en.md](README.en.md)

## 📋 Visão Geral
Este projeto documenta uma investigação prática de **Threat Hunting** e **Triagem de Incidentes (Nível 1 / Tier 1)** realizada no ambiente corporativo simulado da **CorpBrasil S.A.** utilizando o **Wazuh SIEM** integrado ao **VirusTotal**.

O objetivo da análise foi identificar, classificar e priorizar eventos de severidade máxima (**Nível 15**) na fila de monitoramento, correlacionando logs brutos (`full_log`), indicadores de comprometimento (IoCs) e definindo ações imediatas de contenção.

---

## 🔍 Metodologia de Investigação
1. **Acesso aos Eventos:** Navegação até o módulo `Threat Intelligence > Threat Hunting > Events`.
2. **Priorização por Severidade:** Remoção da ordenação padrão por `timestamp` e aplicação de ordenação decrescente pelo campo `rule.level` para isolar ameaças críticas no topo da fila.
3. **Inspeção de Artefatos:** Análise detalhada dos campos `rule.id`, `rule.description`, `rule.groups`, `agent.name` e `full_log` de cada ocorrência.

![Fila de Alertas Críticos Ordenados no Wazuh](images/01-wazuh-critical-alerts-sorted.png)

---

## 🚨 Alertas Críticos Identificados (Nível 15)

| # | Host (`agent.name`) | Regra (`rule.id`) | Nível | Ameaça Identificada | Grupos (`rule.groups`) |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1** | `CORP-WEB-01` | `87105` | **15** | Rootkit `Linux.Rootkit.Umbreon` | `virustotal`, `malware`, `syscheck` |
| **2** | `CORP-WS-JSILVA` | `8000` | **15** | Criptografia em massa (Ransomware ativo) | `ransomware`, `malware` |
| **3** | `CORP-WS-JSILVA` | `87105` | **15** | Binário `WannaCry` (`invoice.exe`) | `virustotal`, `malware`, `syscheck` |

---

## 🔬 Análise Detalhada e Playbook de Resposta (L1)

### 1. Comprometimento por Rootkit em Servidor Web (`CORP-WEB-01`)
* **Regra:** `87105` (Nível 15)
* **Evidência (`full_log`):** `VirusTotal: 58/65 engines detected '/tmp/cache/libssl.so.1' as Linux.Rootkit.Umbreon`
* **Diagnóstico:** Um binário malicioso disfarçado de biblioteca SSL legítima (`libssl.so.1`) foi detectado no diretório temporário `/tmp/cache/`. Trata-se do rootkit *Umbreon*, projetado para ocultar processos, conexões e manter persistência privilegiada no servidor Linux.
* **Primeira Ação (L1):** Isolar imediatamente o servidor `CORP-WEB-01` da rede para interromper o canal de comando e controle (C2) e escalar o caso como incidente crítico para a equipe Nível 2 / CSIRT.

![Detalhes do Rootkit Umbreon em CORP-WEB-01](images/02-corp-web-01-umbreon-rootkit.png)

### 2. Execução Ativa de Ransomware (`CORP-WS-JSILVA`)
* **Regra:** `8000` (Nível 15)
* **Evidência (`full_log`):** `MALWARE ALERT: Ransomware behavior detected: mass file encryption in progress — Agent: CORP-WS-JSILVA`
* **Diagnóstico:** O agente Wazuh detectou modificação e criptografia rápida de arquivos em grande volume na estação de trabalho do usuário `joao.silva`, caracterizando impacto ativo (MITRE ATT&CK: *Impact — Data Encrypted for Impact [T1486]*).
* **Primeira Ação (L1):** Desconectar imediatamente o host `CORP-WS-JSILVA` da rede (isolamento via EDR/firewall ou desconexão física) para estancar a criptografia de compartilhamentos de rede e acionar o time de Resposta a Incidentes.

### 3. Vetor de Infecção WannaCry (`CORP-WS-JSILVA`)
* **Regra:** `87105` (Nível 15)
* **Evidência (`full_log`):** `VirusTotal: 65/71 engines detected 'C:\Users\joao.silva\Downloads\invoice.exe' as WannaCry Ransomware`
* **Diagnóstico:** Correlação direta com o Alerta 2. O usuário baixou uma falsa fatura (`invoice.exe`) na pasta `Downloads` — vetor clássico de *phishing* — confirmada por 65 motores de antivírus como o ransomware **WannaCry**, conhecido por sua capacidade de propagação lateral automática (*worm*) via SMB.
* **Primeira Ação (L1):** Manter a estação isolada, realizar varredura (*threat hunting* retroativo) em toda a rede pelo hash/nome do arquivo `invoice.exe` e escalar para contenção e erradicação.

![Detalhes do Ransomware WannaCry em CORP-WS-JSILVA](images/03-corp-ws-jsilva-wannacry-ransomware.png)

---

## ⚖️ Decisão de Priorização e Análise de Impacto

Diante de múltiplos alertas de severidade máxima simultâneos, a **ordem de contenção imediata definida foi:**

1. **Prioridade 1 — `CORP-WS-JSILVA` (Alertas 2 e 3 — Ransomware WannaCry):**
   * **Por quê?** Embora seja uma estação de trabalho de usuário final, o ataque está **destruindo dados em tempo real** e utiliza um malware com capacidade de auto-propagação (*worm*) pela rede interna. Cada segundo de atraso aumenta o risco de paralisação operacional da **CorpBrasil S.A.** e comprometimento de compartilhamentos e servidores adjacentes.
2. **Prioridade 2 (Imediatamente na sequência) — `CORP-WEB-01` (Alerta 1 — Rootkit Umbreon):**
   * **Por quê?** Apesar de ser um ativo crítico de infraestrutura, o rootkit atua de forma silenciosa focada em persistência e espionagem. Logo após conter a propagação ativa do ransomware, o servidor web deve ser isolado para preservação de memória e análise forense.

---

## 🛠️ Habilidades Técnicas Demonstradas
* Triagem e priorização de alertas em **SIEM (Wazuh)**.
* Análise de logs brutos (`full_log`) e correlação de eventos entre múltiplos alertas.
* Enriquecimento de indicadores de comprometimento (IoCs) via **VirusTotal**.
* Mapeamento de comportamento malicioso com **MITRE ATT&CK**.
* Tomada de decisão sob pressão e definição de **Playbook de Contenção L1**.

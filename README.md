# Olá! Eu sou o Matheus Raul 👋

### Analista de Dados & Automação (RPA)
**Python · Playwright · Bitrix24 · IA Generativa · SQL · Power BI · UiPath**

Eu automatizo processos que tomam tempo e transformo dados em decisão.
Construo robôs (RPA) em Python de ponta a ponta — da coleta à entrega — e
venho aplicando **IA Generativa** dentro das automações.

🎓 Cursando **Data Science** na FIAP (previsão 2027)
🔭 Aberto a oportunidades em **RPA / Automação / Dados**
🌱 Estudando: agentes de IA aplicados a automação de processos
📍 Osasco, São Paulo — Brasil

---

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![UiPath](https://img.shields.io/badge/UiPath-FA4616?style=flat&logo=uipath&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Bitrix24](https://img.shields.io/badge/Bitrix24-2FC7F7?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🧩 Bitrix24 — CRM, integração e automação

Administro um portal **Bitrix24** em produção e construo as automações que rodam
em cima dele — do webhook que dispara o robô até o dado do CRM virando indicador.

**API REST & integração**
Uso intensivo da API (`crm.item.*`, `crm.deal.*`, `crm.lead.*`, `tasks.*`):
`batch` de 50 comandos por chamada, paginação rápida `start=-1`, rate limit com
retry/backoff e escrita idempotente. Essa camada virou um SDK próprio.

**RPAs disparados pelo CRM**
O card entra na etapa → webhook → fila → um worker em Python + Playwright executa
o processo em portais externos e escreve o resultado de volta no card (status,
protocolo, anexo, observação). Robôs em produção nesse desenho.

**Modelagem e administração do portal**
Funis, etapas, campos personalizados, **SPAs (Smart Process Automation)**, regras
de automação e business process. Do lado de admin: usuários e permissões,
inventário de integrações/webhooks com seus escopos e o mapa de quem dispara o
quê — incluindo auditoria de risco (integração sem responsável, escopo amplo
demais, SPA sem lixeira).

**Dados do CRM**
Extração em massa para análise (exports validados em +170 mil registros), KPIs de
funil — conversão por etapa, tempo em cada estágio, gargalos — e ingestão
incremental para data lake / BigQuery em camadas (bronze → silver → gold).

**IA aplicada ao CRM**
Qualificação automática de lead com LLM (score, intenção e urgência), movendo a
etapa do funil e mandando o caso duvidoso para uma fila de revisão humana.

### Repositórios Bitrix24

🔍 **[bitrix24-portal-audit](https://github.com/matheusraull99/bitrix24-portal-audit)**
Linter de portal: 14 regras sobre campos personalizados que ninguém preenche,
funil sem etapa de fechamento (o que zera a conversão em todo relatório),
handlers concorrendo no mesmo evento e escopo de webhook excedente. Somente
leitura, com portão de CI. *Python · governança*

📐 **[bitrix24-config-as-code](https://github.com/matheusraull99/bitrix24-config-as-code)**
Funis, etapas e campos em YAML versionado, com `plan` antes de escrever, `apply`
sob aprovação, detecção de drift e overlay para promover dev → produção. *Python · IaC*

🧰 **[bitrix24-python-sdk](https://github.com/matheusraull99/bitrix24-python-sdk)**
SDK Python para a API REST: batch de 50 comandos, paginação `start=-1`, rate limit
com retry e CLI — com portal mock para testar offline. *Python · REST*

⚡ **[rpa-bitrix24-webhook-engine](https://github.com/matheusraull99/rpa-bitrix24-webhook-engine)**
Webhook FastAPI + Redis Streams + workers Playwright: o CRM dispara, a fila segura
o pico e o robô devolve o resultado no card. *FastAPI · Redis · Playwright*

📈 **[bitrix24-funnel-analytics](https://github.com/matheusraull99/bitrix24-funnel-analytics)**
Analytics de funil: extração em massa, conversão por etapa, tempo por estágio e
gargalos — relatório Excel + dashboard Streamlit. *pandas · Streamlit*

🧠 **[bitrix24-lead-scoring-ia](https://github.com/matheusraull99/bitrix24-lead-scoring-ia)**
Lead scoring com LLM: score, intenção e urgência, movimentação de etapa no funil e
fila de revisão humana. *IA · API REST*

---

## 🚀 Projetos em destaque

🤖 **[RPA de Triagem com IA](https://github.com/matheusraull99/rpa-triagem-ia)**
Lê reclamações de clientes e classifica categoria, sentimento e urgência usando
IA Generativa (Gemini), gerando um relatório priorizado. *Python · API REST · IA*

🏦 **[RPA de Conciliação Bancária](https://github.com/matheusraull99/rpa-conciliacao-bancaria)**
Cruza o extrato do banco com o sistema interno e aponta divergências num Excel
colorido, em segundos. *Python · pandas · openpyxl*

📄 **[DocPilot](https://github.com/matheusraull99/docpilot)**
Automação inteligente de documentos: extrai dados com LLM, valida regras de
negócio e expõe via CLI e API. *Python · IA · FastAPI*

🛰️ **[SkillRadar](https://github.com/matheusraull99/skillradar)**
Pipeline de dados que coleta vagas remotas, extrai as skills, grava em SQL e
ranqueia as tecnologias mais pedidas. *Python · SQL · Streamlit*

📊 **[Bank Risk Analytics](https://github.com/matheusraull99/bank-risk-analytics)**
Análise de risco de crédito e detecção de fraude (IFRS 9), com testes
automatizados rodando em CI. *Python · CI ✅*

🔧 **[RPA UiPath — Web Scraping](https://github.com/matheusraull99/rpa-uipath-web-scraping)**
Robô em UiPath que faz data scraping de catálogo com paginação e gera relatório
em Excel. *UiPath · RPA*

---

## 📜 Certificações

🏅 **Santander Imersão Digital — Análise de Dados & IA** · FIAP / ALUN Business (2026) · 129h

**Alura**
- Python · Python para Dados · Estatística com Python *(2026)*
- Excel: Praticando Excel · Excel Avançado para RH *(2026)* · Excel *(2025)*
- Carreira: Engenharia de Dados *(2026)*
- Carreira: QA — Processos e Automação de Testes *(2025)*
- Iniciante em Programação *(2025)*

---

## 📫 Contato

- 💼 LinkedIn: [matheus-raul-silvestresan](https://www.linkedin.com/in/matheus-raul-silvestresan/)
- 📧 Email: matheusraulm1@gmail.com

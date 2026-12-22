# Olá, eu sou a Andreza! 👋

### 📊 Dados, Business Intelligence & Automação de Processos | Engenharia de Dados & Aplicações Internas

Transformo gargalos operacionais e controles manuais em **pipelines automatizados de dados (ETL)**, **modelagens analíticas em nuvem (Google BigQuery & Power BI)** e **aplicações web serverless** que capturam dados estruturados direto na operação.

Minha atuação combina **visão de negócio** (Supply Chain, Planejamento de Compras *Open-to-Buy*, Giro de Estoque e Operações Multicanal) com **execução técnica ponta a ponta** — da coleta do dado bruto na ponta até o painel executivo para tomada de decisão.

---

## 🛠️ Stack Tecnológica & Ferramentas

**Engenharia de Dados, Analytics & BI**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-BigQuery_%26_Analytics-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-DirectQuery_%26_KPIs-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![BeautifulSoup](https://img.shields.io/badge/Web_Scraping-BeautifulSoup4-4B8BBE?style=flat-square)
![Excel Automation](https://img.shields.io/badge/Automação_Excel-XlsxWriter_%26_OpenPyXL-217346?style=flat-square&logo=microsoft-excel&logoColor=white)

**Cloud, Automação & Ferramentas Internas (Low-Friction Data Capture)**  
![GCP](https://img.shields.io/badge/Google_Cloud-Compute_Engine_%26_IAM-EA4335?style=flat-square&logo=google-cloud&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Realtime_DB-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Apps Script](https://img.shields.io/badge/Google_Apps_Script-Webhooks_Serverless-4285F4?style=flat-square&logo=google&logoColor=white)

---

## 🏗️ Ecossistema de Projetos em Destaque

Os repositórios abaixo representam um ecossistema integrado de soluções construídas para resolver dores reais de **abastecimento, governança de estoque, planejamento financeiro e inteligência comercial**:

```mermaid
flowchart LR
    subgraph Coleta["1. Captura de Dados na Operação"]
        BOT["Bot-de-rupturas (WhatsApp -> GCP)"]
        AJU["ajuste-estoque-app (React + Firestore RBAC)"]
    end

    subgraph Processamento["2. ETL & Planejamento Financeiro"]
        API["api-rastreio (Python API + Web Scraping)"]
        ORC["orcamento-app (Motor Open-to-Buy)"]
    end

    subgraph Inteligencia["3. Data Warehouse & Decisão Executiva"]
        BQ[("Google BigQuery")]
        PBI["Power BI (DirectQuery)"]
        REP["Dashboards Executivos & Conciliação ERP"]
    end

    BOT -->|"Streaming Insert"| BQ --> PBI
    AJU -->|"Auditoria & Export CSV"| REP
    API -->|"Transformação Pandas"| REP
    ORC -->|"Rollover & Amortização 20/80"| REP
```

| Projeto | Foco Principal | Tecnologias | Destaques de Engenharia & Negócio |
| :--- | :--- | :--- | :--- |
| **[📦 api-rastreio](https://github.com/andreza-germanotta/api-rastreio)** | **Engenharia de Dados & Automação ETL** | `Python` `Pandas` `Requests` `BeautifulSoup4` `XlsxWriter` | Extração paginada via API REST + Web Scraping logístico, saneamento relacional de PDVs com Regex, corte temporal e geração programática de Dashboard Executivo multi-abas em Excel (inclui modo `--demo`). |
| **[🤖 Bot-de-rupturas](https://github.com/andreza-germanotta/Bot-de-rupturas)** | **Ingestão Cloud, Data Warehouse & BI** | `Node.js` `Google BigQuery` `SQL` `GCP Compute Engine` `Power BI` | Captura conversacional de vendas perdidas no balcão em < 20s com cache em memória RAM, autenticação segura via GCP IAM Service Account, tabela particionada/clusterizada no BigQuery e Views SQL de **Curva ABC (Pareto)** para Power BI DirectQuery. |
| **[🛡️ ajuste-estoque-app](https://github.com/andreza-germanotta/ajuste-estoque-app)** | **Aplicação Interna & Governança de Dados** | `React 19` `Vite` `Firebase Auth & Firestore` `Apps Script` | Fluxo auditável entre unidades e Suprimentos com controle de acesso por perfil (RBAC), upload serverless de evidências fotográficas ao Google Drive, painel analítico por canal/mês e exportação CSV para conciliação no ERP. |
| **[💰 orcamento-app](https://github.com/andreza-germanotta/orcamento-app)** | **Analytics Financeiro & Open-to-Buy** | `JavaScript ES6+` `Firebase Realtime DB` `CSS Glassmorphism` | Motor de planejamento de compras multicanal com cálculo automático de *Rollover* semanal (Previsão vs. Real Faturado), amortização `20/80` de pedidos sazonais, calendário fiscal de 4/5 semanas e consolidado anual. |

---

## 💡 O que eu agrego ao time

- **Mentalidade Orientada a Impacto:** Automatizo rotinas manuais repetitivas para devolver horas produtivas às equipes de negócios e eliminar erros humanos de consolidação.
- **Ponte entre Operação e Dados:** Quando o dado necessário para o BI ainda não existe no ERP (como rupturas de balcão ou divergências físicas), construo interfaces leves e intuitivas para capturá-lo estruturado na origem.
- **Modelagem Limpa & Escalável:** Preocupação constante com integridade relacional, performance de consultas analíticas (particionamento, cache em memória) e segurança de credenciais.

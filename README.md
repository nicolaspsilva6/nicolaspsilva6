<div align="center">

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=25&duration=3500&pause=1000&color=38BDF8&center=true&vCenter=true&width=820&lines=Ol%C3%A1%2C+eu+sou+Nicolas+Pinheiro+%F0%9F%91%8B;Engenheiro+de+Dados+%7C+Lakehouse+%26+Data+Warehouse;Databricks+%E2%80%A2+Snowflake+%E2%80%A2+PySpark+%E2%80%A2+SQL+%E2%80%A2+AWS;Pipelines+ETL%2FELT%2C+Medallion+%26+Automa%C3%A7%C3%A3o+End-to-End" alt="Typing SVG" />
  </a>

  <p>
    <strong>Engenheiro de Dados</strong> focado em arquiteturas <strong>Lakehouse (Databricks)</strong>, <strong>Cloud Data Warehouses</strong> e pipelines <strong>ETL/ELT</strong> escaláveis, governados e orientados a negócio.
  </p>

  <p>
    <a href="https://www.linkedin.com/in/nicolaspinheirodasilva" target="_blank">
      <img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:Nicolas.pinheiro7@gmail.com">
      <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
    </a>
  </p>

</div>

---

## 👨‍💻 Sobre mim

<img align="right" width="290" src="https://user-images.githubusercontent.com/74038190/250967443-f5384ba2-bf78-4be4-94be-4559c1827245.gif" alt="Data Engineering Animation" />

Sou **Nicolas Pinheiro**, **Engenheiro de Dados** atuando no desenho, desenvolvimento e sustentação de fluxos ponta a ponta — da **ingestão automatizada** em fontes operacionais até a entrega de **Data Warehouses** e camadas analíticas prontas para consumo em escala.

Trabalho aplicando práticas modernas de engenharia de dados sobre **Databricks (Lakehouse / Delta Lake)**, **Cloud Data Warehouses (Snowflake)**, **PySpark**, **Python**, **SQL** e **AWS**, com foco em **confiabilidade, governança, performance e redução de esforço manual**.

- 🏗️ **Especialidade:** Arquitetura Lakehouse, Data Warehousing, Pipelines ETL/ELT e Automação de Dados
- ⚙️ **Ecossistema Principal:** Databricks, PySpark, Delta Lake, Snowflake, Python, SQL e AWS
- 🛡️ **Boas Práticas:** Arquitetura Medallion (*Bronze → Silver → Gold*), Idempotência, *Data Quality* e Modelagem Dimensional
- 🎓 **Formação:** Análise e Desenvolvimento de Sistemas — **UNISA**

<br clear="right"/>

---

## 🧱 Pilares de Engenharia de Dados

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔥 Lakehouse & Processamento Distribuído</h3>
      <p>
        Construção de pipelines em <strong>Databricks</strong> com <strong>PySpark</strong> e <strong>Delta Lake</strong>, estruturando dados na <strong>Arquitetura Medallion (Bronze, Silver e Gold)</strong> com transações <strong>ACID</strong>, operações <code>MERGE</code> (upsert), <em>Schema Enforcement/Evolution</em> e otimização de leitura (particionamento e compactação).
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🏛️ Data Warehouse & Modelagem Dimensional</h3>
      <p>
        Estruturação de <strong>Data Warehouses</strong> em nuvem (<strong>Snowflake</strong> e bancos relacionais) utilizando <strong>Modelagem Dimensional (Star Schema / Kimball)</strong>, tabelas Fato e Dimensão, controle histórico (<em>SCD — Slowly Changing Dimensions</em>) e tuning de queries SQL analíticas.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 Ingestão, ETL/ELT & Automação</h3>
      <p>
        Integração com <strong>APIs REST, ERPs, bancos relacionais e Web Scraping</strong> via <strong>Python, Selenium e Power Automate</strong>, projetando rotinas com cargas incrementais, <strong>idempotência</strong>, tratamento de exceções, logging estruturado e orquestração automatizada de jobs.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Data Quality, Governança & Data Serving</h3>
      <p>
        Validação de integridade, deduplicação e padronização entre camadas, entregando <strong>Data Marts</strong> e camadas semânticas confiáveis para consumo em <strong>Power BI (DAX & Modelagem Estrela)</strong>, <strong>Streamlit</strong> e análises estratégicas de negócio.
      </p>
    </td>
  </tr>
</table>

---

## 📐 Arquitetura de Referência (Lakehouse & Data Warehouse)

```mermaid
flowchart LR
    A["Fontes (APIs, ERPs, Bancos, Web)"] --> B["Ingestão (Python, ETL/ELT, Incremental)"]
    B --> C["Bronze — Raw (Delta Lake / Staging)"]
    C --> D["Silver — Curated (Databricks, PySpark, Data Quality)"]
    D --> E["Gold — DW & Data Marts (Snowflake, Star Schema)"]
    E --> F["Data Serving (Power BI, Streamlit, Analytics)"]
```

### ⚙️ Padrões & Conceitos Aplicados no Dia a Dia
- **Arquitetura & Armazenamento:** Lakehouse (*Databricks + Delta Lake*), Cloud Data Warehouse (*Snowflake*), *Medallion Architecture* (`Bronze / Silver / Gold`).
- **Modelagem de Dados:** Modelagem Dimensional (*Star Schema*), Fatos & Dimensões, *Slowly Changing Dimensions (SCD Tipo 1/2)* e Data Marts orientados a domínio.
- **Engenharia de Pipelines:** Processos *Batch* e Cargas Incrementais, `MERGE` (Upsert), Idempotência, Deduplicação, *Schema Enforcement* e validações de *Data Quality*.
- **Performance & Otimização:** Tuning de SQL (CTEs, *Window Functions*, *Partition Pruning*), compactação de tabelas Delta e boas práticas de custo/performance em nuvem.

---

## 🛠️ Tech Stack

| Camada | Tecnologias & Ferramentas |
| :--- | :--- |
| **Lakehouse & Big Data** | ![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white) ![Apache Spark](https://img.shields.io/badge/PySpark%20%2F%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8?style=for-the-badge&logoColor=white) |
| **Data Warehouse & Bancos** | ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![SQL](https://img.shields.io/badge/SQL%20Anal%C3%ADtico-025E8C?style=for-the-badge&logoColor=white) |
| **Linguagens & Core** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://custom-icon-badges.demolab.com/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white) |
| **Processamento & Automação** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST%20APIs-005571?style=for-the-badge&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=for-the-badge&logoColor=white) ![Excel / VBA](https://img.shields.io/badge/Excel%20%2F%20VBA-217346?style=for-the-badge&logoColor=white) |
| **Cloud & Engenharia** | ![AWS](https://custom-icon-badges.demolab.com/badge/AWS-232F3E?style=for-the-badge&logo=aws&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![VS Code](https://custom-icon-badges.demolab.com/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white) |
| **Data Serving & BI** | ![Power BI](https://custom-icon-badges.demolab.com/badge/Power%20BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logoColor=white) |

---

## 📊 Estatísticas & Contribuições

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=nicolaspsilva6&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8&include_all_commits=true" alt="GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nicolaspsilva6&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&langs_count=6" alt="Top Languages" />
</div>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicolaspsilva6/nicolaspsilva6/output/github-contribution-grid-snake-dark.svg" />
    <img alt="github contribution snake animation" src="https://raw.githubusercontent.com/nicolaspsilva6/nicolaspsilva6/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

---

## 📫 Vamos conversar?

<div align="center">

[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=white)](https://www.linkedin.com/in/nicolaspinheirodasilva)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Nicolas.pinheiro7@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nicolaspsilva6)

</div>

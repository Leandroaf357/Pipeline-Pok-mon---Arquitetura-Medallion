# Pipeline-Pok-mon---Arquitetura-Medallion
objetivo foi construir um pipeline completo para processamento de dados de Pokémon, estruturado sob a Arquitetura Medallion (Bronze, Silver e Gold) e totalmente integrado via Databricks Asset Bundles (DAB) para práticas de DevOps/CI/CD.

pipeline_pokemon_bundle/
├── README.md
├── databricks.yml
├── resources/
│   └── pokemon_job.yml
└── src/
    ├── setup/
    │   └── 00_setup_infraconfig.sql
    ├── bronze/
    │   └── 01_ingestao_.py
    ├── silver/
    │   └── 02_limpeza_.py
    └── gold/
        └── 03_agregacao_.py

# ⚡ Pipeline Pokémon - Arquitetura Medallion no Databricks

Este projeto implementa uma pipeline de engenharia de dados ponta a ponta utilizando a **Arquitetura Medallion** (Bronze, Silver, Gold) no **Databricks**, orquestrada e gerenciada através de **Databricks Asset Bundles (DAB)**.

## 🏗️ Arquitetura do Projeto

* **Camada Bronze (`01_ingestao_.py`)**: Ingestão incremental automatizada de arquivos brutos utilizando **Databricks Auto Loader** (`cloudFiles`) com definição de esquema estático e normalização de colunas.
* **Camada Silver (`02_limpeza_.py`)**: Limpeza de dados, aplicação de regras de qualidade, filtragem de registros inválidos e direcionamento para tabelas de **Quarentena**, garantindo confiabilidade.
* **Camada Gold (`03_agregacao_.py`)**: Agregação analítica dos dados limpos, gerando métricas consolidadas por tipo de Pokémon prontas para consumo em ferramentas de BI (ex: Power BI).

---

## 🚀 Como Executar o Projeto com Databricks Asset Bundles (DAB)

Certifique-se de ter a CLI do Databricks configurada no seu ambiente. No terminal do Databricks, execute a seguinte sequência de comandos:

```bash
# 1. Navegue até a raiz do projeto
cd /Workspace/Users/seu-usuario@email.com/pipeline_pokemon_bundle

# 2. Valide a integridade do bundle
databricks bundle validate

# 3. Faça o deploy para o ambiente de desenvolvimento
databricks bundle deploy -t development

# 4. Execute o pipeline completo em formato de Job
databricks bundle run -t development pokemon_job

bundle:
  name: pipeline_pokemon_bundle

include:
  - resources/*.yml

targets:
  development:
    default: true
    workspace:
      host: [https://seu-workspace.cloud.databricks.com](https://seu-workspace.cloud.databricks.com)

  production:
    workspace:
      host: [https://seu-workspace.cloud.databricks.com](https://seu-workspace.cloud.databricks.com)
      root_path: /Workspace/Users/seu-usuario@email.com/.bundle/${bundle.name}/production
resources:
  jobs:
    pokemon_job:
      name: "Pipeline Pokémon - Arquitetura Medallion"
      tasks:
        - task_key: setup_infra
          notebook_task:
            notebook_path: /Workspace/Users/seu-usuario@email.com/pipeline_pokemon_bundle/src/setup/00_setup_infraconfig.sql
            
        - task_key: ingestao_bronze
          depends_on:
            - task_key: setup_infra
          notebook_task:
            notebook_path: /Workspace/Users/seu-usuario@email.com/pipeline_pokemon_bundle/src/bronze/01_ingestao_.py
            
        - task_key: limpeza_silver
          depends_on:
            - task_key: ingestao_bronze
          notebook_task:
            notebook_path: /Workspace/Users/seu-usuario@email.com/pipeline_pokemon_bundle/src/silver/02_limpeza_.py
            
        - task_key: agregacao_gold
          depends_on:
            - task_key: limpeza_silver
          notebook_task:
            notebook_path: /Workspace/Users/seu-usuario@email.com/pipeline_pokemon_bundle/src/gold/03_agregacao_.py

# Roadmap Open Source para Engenharia de Dados, DataOps e IA

Este repositório organiza uma matriz de conhecimentos para formação e evolução de um Engenheiro de Dados com foco em tecnologias open source.

A proposta é usar:

- **Markdown** para documentação conceitual e técnica.
- **Planilha** para acompanhamento de progresso.
- **Git** para histórico, portfólio e evolução contínua.

## Estrutura

```text
data-engineer-open-source-roadmap/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── progresso.xlsx
├── 01-fundamentos/
│   ├── linux.md
│   ├── redes.md
│   ├── git.md
│   └── docker.md
├── 02-dados/
│   ├── sql.md
│   ├── python.md
│   ├── postgresql.md
│   └── apis.md
├── 03-engenharia-dados/
│   ├── airflow.md
│   ├── dbt.md
│   ├── spark.md
│   └── lakehouse.md
├── 04-dataops/
│   ├── cicd.md
│   ├── testes-qualidade.md
│   ├── observabilidade.md
│   └── iac-secrets.md
├── 05-streaming-lakehouse/
│   ├── kafka.md
│   ├── debezium.md
│   └── flink.md
├── 06-governanca-seguranca/
│   ├── catalogo-lineage.md
│   └── seguranca-lgpd.md
├── 07-ia-mlops-llmops/
│   ├── mlops.md
│   └── llmops-rag.md
├── projetos-praticos/
│   ├── 01-api-postgres-docker.md
│   ├── 02-mini-lakehouse-local.md
│   └── 03-cdc-kafka-debezium.md
└── templates/
    └── template-tema.md
```

## Como usar

1. Leia o `README.md`.
2. Estude os arquivos Markdown por fase.
3. Use a planilha `progresso.xlsx` para registrar:
   - nível atual;
   - status;
   - prioridade;
   - evidência prática;
   - próximos passos.
4. Faça commits frequentes no Git para transformar sua jornada em portfólio.

## Níveis sugeridos

| Nível | Descrição |
|---|---|
| Essencial | Base mínima para atuar com segurança |
| Intermediário | Autonomia para construir pipelines e ambientes produtivos |
| Avançado | Capacidade de arquitetura, DataOps, confiabilidade e liderança técnica |

## Stack open source recomendada

| Camada | Ferramentas |
|---|---|
| Sistema operacional | Linux |
| Versionamento | Git |
| Containers | Docker e Docker Compose |
| Banco relacional | PostgreSQL |
| Storage tipo S3 | MinIO |
| Orquestração | Apache Airflow ou Dagster |
| Transformação | dbt Core |
| Processamento batch | Apache Spark |
| Streaming | Apache Kafka ou Redpanda |
| CDC | Debezium |
| Query engine | Trino |
| Lakehouse | Apache Iceberg |
| Qualidade de dados | Great Expectations, Soda Core, dbt tests |
| Catálogo | OpenMetadata ou DataHub |
| Lineage | OpenLineage e Marquez |
| Observabilidade | Prometheus, Grafana e Loki |
| CI/CD | GitHub Actions, GitLab CI ou Jenkins |
| IaC | Terraform ou OpenTofu |
| Secrets | HashiCorp Vault |
| Kubernetes local | Kind, Minikube ou K3s |

## Princípio central

Um bom engenheiro de dados não apenas faz pipelines rodarem. Ele constrói soluções confiáveis, rastreáveis, testáveis, seguras, versionadas, observáveis e sustentáveis.

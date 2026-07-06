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
├── 01-fundamentos/
├── 02-dados/
├── 03-engenharia-dados/
├── 04-dataops/
├── 05-streaming-lakehouse/
├── 06-governanca-seguranca/
├── 07-ia-mlops-llmops/
├── projetos-praticos/
├── templates/
└── progresso.xlsx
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

# Projeto 3 — CDC com PostgreSQL, Debezium e Kafka

## Objetivo
Capturar mudanças no PostgreSQL e publicá-las em Kafka para consumo analítico.

## Componentes
- PostgreSQL.
- Debezium.
- Kafka ou Redpanda.
- Kafka Connect.
- Consumer Python.
- Storage analítico.

## Entregáveis
- Docker Compose.
- Conector Debezium.
- Tópicos Kafka.
- Consumer.
- Documentação de eventos.

## Critérios de aceite
- Inserts, updates e deletes são capturados.
- Eventos são consumidos.
- Existe tratamento de erro.
- O schema dos eventos está documentado.

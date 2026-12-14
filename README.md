# DevOps & Infrastructure Labs

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)

Коллекция лабораторных стендов по контейнеризации сервисов и мониторингу инфраструктуры на базе **Docker Compose**.

## Содержание

| № | Папка | Описание | Стек |
|---|---|---|---|
| 01 | [`01-docker-spring-postgres`](./01-docker-spring-postgres/) | Mock-сервис банковских карт: контейнеризация PostgreSQL и подключение Spring Boot API (`db-api.jar`) | Docker Compose, PostgreSQL 15, Spring Boot |
| 02 | [`02-monitoring-stand`](./02-monitoring-stand/) | Лабораторный стенд мониторинга с двумя параллельными стеками сбора метрик (pull + push) и единой визуализацией | Docker Compose, Prometheus, Node Exporter, Telegraf, InfluxDB, Grafana |

## Быстрый запуск

В каждом подпроекте есть подробный собственный `README.md` с архитектурой и инструкциями:

```bash
cd <папка-стенда>
docker compose up -d
```

# Monitoring Stand 📊

Готовый лабораторный стенд для мониторинга инфраструктуры на базе Docker Compose. Проект включает два параллельных стека сбора и визуализации метрик:

* **Prometheus + Node Exporter** (push/pull модель с интервалом сбора 36с).
* **Telegraf + InfluxDB** (TICK-стек с интервалом сбора 60с).
* **Grafana** в качестве единой панели визуализации данных.

---

## 🏗 Архитектура стенда

```text
[ Хост / Сервер ]
       │
       ├─► Node Exporter (port 9100) ──pull──► Prometheus (port 9090) ──┐
       │                                                                ├─► Grafana (port 3000)
       └─► Telegraf (Agent) ──────────push───► InfluxDB (port 8086) ────┘
```

### Компоненты системы

| Сервис | Образ | Порт | Назначение |
| :--- | :--- | :--- | :--- |
| **Grafana** | `grafana/grafana:latest` | `3000` | Веб-интерфейс и дашборды |
| **Prometheus** | `prom/prometheus:latest` | `9090` | База данных временных рядов (TSDB) |
| **Node Exporter** | `prom/node-exporter:latest` | `9100` | Экспортер системных метрик Linux/Unix |
| **InfluxDB** | `influxdb:1.8` | `8086` | Time-Series DB для Telegraf |
| **Telegraf** | `telegraf:latest` | — | Агент сбора метрик CPU, RAM, Disk, Net, Swap |

---

## 📁 Структура проекта

```text
monitoring-stand/
├── docker-compose.yml       # Манифест развертывания всех сервисов
├── prometheus/
│   └── prometheus.yml       # Конфигурация сбора метрик Prometheus
├── telegraf/
│   └── telegraf.conf        # Конфигурация плагинов Telegraf
└── screenshots/             # Примеры дашбордов Grafana
    ├── node exporter full.jpg
    └── telegrag.jpg
```

---

## 🚀 Быстрый старт

### Требования
* Установленный Docker и Docker Compose.

### Запуск стенда

1. Клонируйте репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd monitoring-stand
   ```

2. Запустите контейнеры в фоновом режиме:
   ```bash
   docker-compose up -d
   ```

3. Проверьте статус запущенных контейнеров:
   ```bash
   docker-compose ps
   ```

---

## 🌐 Доступ к сервисам

* **Grafana:** `http://localhost:3000`  
  * **Логин:** `admin`  
  * **Пароль:** `admin`  
* **Prometheus UI:** `http://localhost:9090`  
* **Node Exporter Metrics:** `http://localhost:9100/metrics`  
* **InfluxDB API:** `http://localhost:8086`  

---

## 📊 Настройка Grafana и Дашборды

После первого входа в Grafana добавьте источники данных (Data Sources) и импортируйте дашборды:

1. **Prometheus Data Source:**
   * **Type:** Prometheus
   * **URL:** `http://prometheus:9090`
   * **Дашборд:** Импортируйте *Node Exporter Full* (ID: `1860`).

2. **InfluxDB Data Source:**
   * **Type:** InfluxDB
   * **URL:** `http://influxdb:8086`
   * **Database:** `telegraf`
   * **Дашборд:** Импортируйте дашборд для *Telegraf System / Linux*.

---

## 📸 Скриншоты дашбордов

* Node Exporter Full (Prometheus Stack)
* Telegraf System Dashboard (InfluxDB Stack)

---

## 🛠 Остановка и очистка

* Остановка стенда с сохранением данных:
  ```bash
  docker-compose down
  ```

* Остановка с удалением всех контейнеров и сетей:
  ```bash
  docker-compose down --volumes
  ```

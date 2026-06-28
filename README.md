# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

## Задание 1
Поднять в Docker и связать между собой: elasticsearch, logstash, kibana, filebeat.
Logstash сконфигурирован для приёма JSON-сообщений по TCP. Filebeat отправляет логи Docker-контейнеров в Logstash.

**Результат:**
Все 5 контейнеров успешно запущены и работают стабильно.
![Docker PS](screenshots/task1_docker_ps.png)

## Задание 2
Создать index-patterns в Kibana и изучить отображение логов в Discover.

**Index Pattern:**
Создан паттерн `logstash-*` для индексации логов от dummy-app и системных контейнеров.
![Kibana Index Pattern](screenshots/task2_kibana_index.png)

**Просмотр логов (Discover):**
Логи успешно собираются Filebeat, обрабатываются Logstash и отображаются в Kibana. Видны сообщения от тестового приложения.
![Kibana Discover](screenshots/task2_kibana_discover.png)

## Конфигурация
- **docker-compose.yml**: Манифест для запуска стека (single-node Elasticsearch).
- **logstash/pipeline/logstash.conf**: Конфигурация pipelines (input: beats/tcp, output: elasticsearch).
- **filebeat/filebeat.yml**: Конфигурация сбора Docker-логов и отправки в Logstash.

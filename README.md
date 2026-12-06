# Nginx Proxy Chain

Демонстрационный стенд последовательного HTTP-проксирования через три узла NGINX с allowlist-маршрутизацией, обнаружением повторного прохождения узла, Prometheus, Loki, Promtail и Grafana.

> Это стартовая лабораторная реализация, а не готовый публичный edge-proxy для production. Внутренний порт 8080 не публикуется на хост, но все контейнеры находятся в одной Docker-сети. Перед production-развёртыванием необходимы отдельные сети/ACL, TLS, аутентификация и нагрузочные/безопасностные тесты.

## Быстрый запуск

Требуются Docker Engine с Compose Plugin (Linux) или Docker Desktop (Windows/macOS).

```bash
git clone https://github.com/xxNedStreXxx/nginx-proxy-chain.git
cd nginx-proxy-chain
cp .env.example .env
# Откройте .env и задайте длинный уникальный пароль Grafana
docker compose config
docker compose pull
docker compose up -d --wait
docker compose ps
```

Windows PowerShell вместо `cp`: `Copy-Item .env.example .env`. Файл `.env` исключён из Git и не должен попадать в коммиты.

Входной NGINX доступен только на loopback хоста: `http://127.0.0.1:8080` (также `http://localhost:8080`). Grafana — `http://localhost:3000`, Prometheus — `http://localhost:9090`, Loki readiness — `http://localhost:3100/ready`. Интерфейсы мониторинга привязаны к localhost.

## Архитектура стенда

```mermaid
flowchart TB
    Client([Клиент / curl]) -->|127.0.0.1:8080| N1

    subgraph ProxyChain [Прокси-цепочка и приложение]
        direction LR
        N1[nginx1<br/>Входной узел] -->|X-Next-Hop| N2[nginx2]
        N2 -->|X-Next-Hop| N3[nginx3]
        N3 --> App[app<br/>Backend]
        N1 -.->|Прямой маршрут| App
    end

    subgraph Observability [Мониторинг и логирование]
        direction LR
        Exp[NGINX Exporter] -->|Сбор метрик| Prom[Prometheus<br/>127.0.0.1:9090]
        Promtail[Promtail] -->|Отправка логов| Loki[Loki<br/>127.0.0.1:3100]
        Prom & Loki --> Grafana[Grafana<br/>127.0.0.1:3000]
    end

    Exp -.->|stub_status :8090| N1 & N2 & N3
    Promtail -.->|Docker socket :ro| N1 & N2 & N3 & App
```

## Маршрутизация

Заголовок `X-Next-Hop` содержит последовательность имён узлов через пробел. Допустимые значения: `nginx1`, `nginx2`, `nginx3`, `app`. На каждом узле используется только allowlist; произвольные адреса назначения не принимаются.

Пример прямого запроса к приложению:

```bash
curl -i http://localhost:8080/
```

Пример цепочки `nginx2 -> nginx3 -> app`:

```bash
curl -i -H 'X-Next-Hop: nginx2 nginx3 app' http://localhost:8080/
```

На внешнем listener заголовок X-Forwarded-For от клиента перезаписывается. На внутренних переходах адрес текущего прокси добавляется к цепочке. X-Request-ID генерируется на входе и передаётся по внутренним переходам.

## Мониторинг и безопасность

- NGINX exporter получает данные со служебного listener `8090`; доступ ограничен Docker-подсетью стенда.
- Prometheus, Loki и Grafana хранят состояние в именованных volumes.
- Grafana anonymous access выключен. Пароль задаётся через `GRAFANA_ADMIN_PASSWORD` в `.env`.
- Promtail читает Docker logs через Docker socket. Даже при `:ro` Docker API socket остаётся чувствительным интерфейсом с широкими полномочиями. Не используйте такую схему на недоверенном хосте; для production предпочтительнее агент/лог-драйвер с минимальными правами.
- Grafana/Prometheus/Loki опубликованы только на loopback хоста.

## Ansible

Роль `ansible/roles/nginx_proxy` разворачивает простой однозвенный reverse proxy на Debian/Ubuntu. `next_proxy_host` и `next_proxy_port` обязательны и должны быть заданы в inventory/group_vars; роль завершится ошибкой, если они не заданы или порт вне диапазона. `proxy_port` по умолчанию равен 80. Конфигурация проверяется NGINX до установки; reload выполняется handler-ом при изменении.

```ini
[proxy_nodes]
proxy1 ansible_host=192.0.2.10 proxy_port=8081 next_proxy_host=192.0.2.20 next_proxy_port=8082
```

```bash
ansible-playbook -i inventory.ini ansible/deploy.yml
```

## Проверки

GitHub Actions проверяет Compose-конфигурацию, `nginx -t`, `promtool check config` и синтаксис JSON dashboard. Затем запускает стенд и проверяет прямую маршрутизацию, цепочку `nginx2 -> nginx3 -> app`, обнаружение цикла (508), отклонение неизвестного узла (400), отказ при остановке `nginx2` (ожидается 502) и восстановление маршрута после запуска узла (ожидается 200).

Те же проверки отказа можно выполнить вручную из корня проекта (Linux/macOS/Git Bash):

```bash
docker compose stop nginx2
curl -i -H 'X-Next-Hop: nginx2 nginx3 app' http://127.0.0.1:8080/
# Пока nginx2 остановлен, ожидается HTTP 502
docker compose start nginx2
# Повторять запрос, пока не вернётся HTTP 200
curl -i -H 'X-Next-Hop: nginx2 nginx3 app' http://127.0.0.1:8080/
```

Эти smoke-тесты подтверждают базовое поведение в CI, но не заменяют нагрузочные, security- и disaster-recovery испытания.

## License

MIT. См. [LICENSE](LICENSE).

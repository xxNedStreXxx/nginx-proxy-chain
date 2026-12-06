# Nginx Proxy Chain

Демонстрационный стенд последовательного HTTP-проксирования через три узла NGINX с allowlist-маршрутизацией, обнаружением повторного прохождения узла, Prometheus, Loki, Promtail и Grafana.

> Это стартовая лабораторная реализация, а не готовый публичный edge-proxy для production. Внутренний порт 8080 не публикуется на хост, но все контейнеры находятся в одной Docker-сети. Перед production-развёртыванием необходимы отдельные сети/ACL, TLS, аутентификация и нагрузочные/безопасностные тесты.

## Быстрый запуск

```bash
git clone https://github.com/xxNedStreXxx/nginx-proxy-chain.git
cd nginx-proxy-chain
cp .env.example .env
# Измените GRAFANA_ADMIN_PASSWORD в .env
docker compose config
docker compose up -d
```

Входной NGINX доступен на `http://localhost:8080`. Grafana — `http://localhost:3000`, Prometheus — `http://localhost:9090`, Loki readiness — `http://localhost:3100/ready`. Интерфейсы мониторинга привязаны к localhost.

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

Роль `ansible/roles/nginx_proxy` разворачивает простой однозвенный reverse proxy на Debian/Ubuntu. Параметры `proxy_port`, `next_proxy_host`, `next_proxy_port` задаются в inventory. Конфигурация проверяется `nginx -t` до замены файла; reload выполняется handler-ом только при изменении.

```ini
[proxy_nodes]
proxy1 ansible_host=192.0.2.10 proxy_port=8081 next_proxy_host=192.0.2.20 next_proxy_port=8082
```

```bash
ansible-playbook -i inventory.ini ansible/deploy.yml
```

## Проверки

GitHub Actions проверяет Compose-конфигурацию, `nginx -t`, `promtool check config` и синтаксис JSON dashboard. Интеграционные тесты цепочки и отказов следует добавить отдельно перед production-использованием.

## License

MIT. См. [LICENSE](LICENSE).

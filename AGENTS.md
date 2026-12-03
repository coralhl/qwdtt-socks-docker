# qwdtt-socks

SOCKS5-прокси на клиенте qWDTT (`code2fingers/qwdtt-openwrt`) в Docker, со страницей
статуса и уведомлениями. Клиент собирается из архива релизного тега GitHub, `statusd` —
локальный код, его в upstream нет.

## Структура

| Файл | Назначение |
| --- | --- |
| `Dockerfile` | `golang:1.26-alpine` → `alpine` (нужен `sh` + `curl` для `notify.sh`) |
| `statusd/main.go` | supervisor: запускает клиент, парсит лог, страница статуса, JSON-API, control, вызов уведомлялки |
| `notify.sh` | уведомлялка, кладётся в образ как `/usr/local/bin/notify` |
| `docker-compose.yml` | запуск готового образа с GHCR, без `build` |
| `.github/workflows/build.yml` | сборка и публикация на GHCR |

## Сборка

- Клиент собирается без `-tags=openwrt`: полный билд сохраняет userspace WireGuard и
  SOCKS5-сервер. Источник — `https://github.com/code2fingers/qwdtt-openwrt/archive/refs/tags/<tag>.tar.gz`,
  версия фиксируется через `ARG QWDTT_VERSION`.
- Локальный Go (1.19.8) не подходит для `go.mod` клиента (Go 1.26): сборка идёт только
  внутри builder-стадии Docker. `statusd` проверяется отдельно, временным `go.mod` на `go 1.19`:
  `go vet ./...` в отдельной копии `statusd/main.go`.
- В workflow шаг «Determine client version» обязан делать `git add Dockerfile` перед
  `git commit`: без staging `git commit` выходит с кодом 1 и сборка не запускается.

## Порты и запуск

- SOCKS5: `1080`.
- Страница статуса: `8080` в контейнере (`STATUS_PORT`), на хосте `8081`, потому что 8080
  занят другим сервисом.
- HTTP-прокси (слой statusd, в клиенте HTTP-режима нет): порт берётся из `.env`
  (`HTTP_PROXY_PORT`) и тем же числом публикуется на хосте; пустое значение отключает слой.
- `TZ: Europe/Moscow` обязателен в compose: tzdata в образе, время в логах и на странице
  статуса берётся из `TZ`.
- Рабочий каталог контейнера `/work` принадлежит 65534 (`scratch`/`alpine`, USER 65534).

## Секреты

- `config.json` (peer, password, hashes) и `.env` не коммитятся; в репозитории только
  `config.example.json`. В README и compose — плейсхолдеры `host:56000`, не реальный peer.
- Секреты репозитория для уведомлений workflow: `NTFY_URL`, `NTFY_TOKEN`. Без них шаг
  уведомления пропускается, сборка выполняется всегда.
- Токен в `~/.git-credentials` имеет scopes `read:user, repo, user:email, workflow`, но не
  admin на репозитории: логи job'ов Actions и удаление репозитория через API недоступны.

## Уведомления

`statusd` вызывает скрипт `NOTIFY_CMD` (по умолчанию `/usr/local/bin/notify`) с текстом
сообщения при переходе proxy up и при выходе клиента. Скрипт выбирает первый настроенный
бэкенд: ntfy, затем Telegram, затем Gotify. Новый сервис добавляется блоком в `notify.sh`,
`statusd` к бэкенду не привязан. `NOTIFY_CMD=none` отключает уведомления.

## Проверка перед завершением

```sh
curl -s -x http://127.0.0.1:8082 https://api.ipify.org        # HTTP-слой
curl -s --socks5-hostname 127.0.0.1:1080 https://api.ipify.org # SOCKS5
curl -s http://127.0.0.1:8081/api/status                       # JSON-API
```

Ответом должен быть IP сервера qWDTT, а не локальный. Полная проверка статуса — по
скиллу `self-hosted-service-checks`, ответы о системе — по `verification-before-completion`.

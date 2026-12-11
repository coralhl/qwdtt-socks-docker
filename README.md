# qwdtt-socks — SOCKS5-прокси через qWDTT в Docker

Клиент [qwdtt-openwrt](https://github.com/code2fingers/qwdtt-openwrt) (Go), собранный
без тега `openwrt` — этот билд включает userspace WireGuard и SOCKS5-сервер.
SOCKS-режим работает через userspace netstack, поэтому контейнеру не нужны
`NET_ADMIN` и `/dev/net/tun`.

## Файлы

| Файл | Назначение |
| --- | --- |
| `Dockerfile` | Multi-stage сборка: клиент берётся из **релизного тега** GitHub (`ARG QWDTT_VERSION=v1.3.0`) → `scratch` (~18 МБ, статические бинарники) |
| `statusd/` | Мини-супервайзер: запускает клиент, собирает логи, отдаёт страницу статуса |
| `config.json` | Конфигурация подключения (монтируется в контейнер) |
| `docker-compose.yml` | Пример запуска |

Сборка требует доступа к GitHub (скачивается архив тега). Другую версию релиза:

```sh
docker compose build --build-arg QWDTT_VERSION=v1.3.0
```

## Отслеживание релизов и автоматическая сборка

GitHub Actions (`.github/workflows/build.yml`) собирает образ и публикует на GHCR
(`ghcr.io/coralhl/qwdtt-socks`, теги `latest` и `<версия клиента>`) при пушах,
ежедневно по cron, вручную (`workflow_dispatch`) и по событию `repository_dispatch`.
Имя пакета на GHCR не совпадает с именем репозитория (`qwdtt-socks-docker`) — это допустимо,
права и видимость пакета наследуются от репозитория.
При новой версии `code2fingers/qwdtt-openwrt` workflow обновляет `ARG QWDTT_VERSION`
в Dockerfile (коммит), собирает образ с этой версией и уведомляет в ntfy, если в
репозитории заданы секреты `NTFY_URL` и `NTFY_TOKEN`.

Версия клиента и ссылка на исходники показываются на странице статуса
(`/api/status` — поле `client_version`).

## Страница статуса

`statusd` — входная точка контейнера: он запускает клиент, читает его вывод и
показывает страницу на порту 8080 (в compose пробросена на хосте как 8081,
если 8080 занят — порт настраивается в `docker-compose.yml` или через
`STATUS_PORT`). Страница обновляется сама; есть JSON-API:

- `/` — HTML-страница: состояние, режим, peer, число активных worker'ов, время
  подключения, последняя ошибка, живой лог;
- `/api/status` — то же в JSON;
- `/api/log` — последние 500 строк лога.

`docker logs` продолжает работать как раньше — statusd печатает вывод клиента
в stdout контейнера. PAUSE/RESUME/STOP в stdin тоже пробрасываются клиенту.

## Уведомления

При падении и подъёме прокси statusd вызывает скрипт `/usr/local/bin/notify`
(в образе — `notify.sh`) с текстом сообщения как аргументом. Скрипт выбирает
первый настроенный бэкенд:

- ntfy: `NTFY_URL` (+ `NTFY_TOKEN`)
- Telegram: `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`
- Gotify: `GOTIFY_URL` + `GOTIFY_TOKEN`

Значения берутся из `.env` (файл не коммитится). Чтобы использовать другой сервис,
достаточно добавить блок в `notify.sh` или подменить сам скрипт — statusd к нему не
привязан. `NOTIFY_CMD=none` отключает уведомления; без настроенного бэкенда
контейнер работает как раньше, только без алертов.

## HTTP-прокси

Клиент умеет только `vpn|socks|rawtun`, поэтому HTTP-прокси добавлен в statusd:
он слушает отдельный порт и проксирует через SOCKS5-сервер клиента. Работают обычные
запросы с абсолютным URI (`http://...`) и `CONNECT` (туннель для HTTPS); разрешение
имён — на стороне SOCKS. Если заданы `QWDTT_SOCKS_USER`/`QWDTT_SOCKS_PASS`, они
используются и здесь.

`HTTP_PROXY_PORT` — порт, на котором statusd слушает внутри контейнера; тем же числом
он публикуется на хосте. Значение берётся из `.env` (в compose — `${HTTP_PROXY_PORT:-8082}`),
пустое значение отключает слой. `SOCKS_UPSTREAM` меняет адрес SOCKS (по умолчанию
`127.0.0.1:1080`).

```sh
curl -s -x http://127.0.0.1:8082 https://api.ipify.org        # через HTTP-прокси
curl -s --socks5-hostname 127.0.0.1:1080 https://api.ipify.org # через SOCKS5
```

Порт прокси виден на странице статуса и в `/api/status` (поле `http_proxy`).

## Сборка и запуск

```sh
docker pull ghcr.io/coralhl/qwdtt-socks:latest
docker compose up -d
```

Локальная сборка нужна только если меняешь код:

```sh
docker compose build
docker compose up -d
```

Проверка (трафик должен выйти с IP сервера qWDTT, а не локального):

```sh
curl -s https://api.ipify.org                          # напрямую
curl -s --socks5-hostname 127.0.0.1:1080 https://api.ipify.org   # через прокси
```

## Конфигурация (`config.json`)

Поля соответствуют JSON-конфигу клиента (см. `client/client_config.go`):

| Поле | Обязательное | Описание |
| --- | --- | --- |
| `peer` | да | Адрес сервера qWDTT: `host:port` (RAW-слушатель, обычно 56003; для WireGuard-сервера — DTLS-порт, обычно 56000) |
| `hashes` | да | Список хешей звонков VK |
| `password` | да | Пароль подключения (можно через `QWDTT_PASSWORD` в окружении) |
| `dns` | — | DNS для VK. **Важно:** дефолтный `yandex` (UDP 53) часто не работает в контейнере — используйте `doh-google` или `doh-cloudflare` |
| `device_id` | — | ID устройства. **Важно:** сервер привязывает пароль к device ID при первом подключении; ID должен всегда совпадать. Без config-файла клиент использует `unknown`, с config-файлом по умолчанию — `openwrt`. Привязку можно сбросить на сервере |
| `workers` | — | Число сессий (по умолчанию 9) |
| `obfs`, `captcha_mode`, `vk_auth`, `vk_anon_path`, `turn_tcp`, `no_dtls` | — | Необязательные, см. `--help` клиента |

Параметры можно взять из ссылки `wdtt://` или `qwdtt://`:

```sh
echo 'qwdtt://?peer=host:56000&pass=secret&hashes=hash1,hash2' | docker compose run --rm qwdtt-socks -parse-link
```

(Формат `wdtt://connect?v=1&host=...` клиент не разбирает — параметры из такой ссылки переносятся в `config.json` вручную.)

## Часовой пояс

В образе есть tzdata, время в логах и на странице статуса берётся из переменной `TZ`:

```yaml
    environment:
      TZ: Europe/Moscow
```

## Настройки через переменные окружения

Если файл `config.json` не указан или отсутствует, `statusd` формирует конфиг из переменных окружения
(`QWDTT_PEER`, `QWDTT_HASHES` — через запятую, `QWDTT_PASSWORD`, `QWDTT_DEVICE_ID`, `QWDTT_DNS`, `QWDTT_WORKERS`).
Существующий config-файл всегда имеет приоритет. Без `QWDTT_DEVICE_ID` используется `unknown` —
та же привязка, что и в режиме флагов (в config-файле по умолчанию был бы `openwrt`).

Пример запуска без config-файла:

```sh
docker run -d --name qwdtt-socks -p 1080:1080 -p 8081:8080 \
  -e TZ=Europe/Moscow \
  -e QWDTT_PEER=host:56000 \
  -e QWDTT_HASHES='hash1,hash2' \
  -e QWDTT_PASSWORD=secret \
  -e QWDTT_DNS=doh-google \
  qwdtt-socks -mode socks -socks 0.0.0.0:1080
```

## VK session cookie (`QWDTT_VK_COOKIE`)

С v1.4.0 VK не пускает в звонки анонимно: оба пути входа отвечают
`Call requires auth: anonymous calls are disabled` (`error_code` 960 на VK Calls,
9005 на legacy-пути), новые хеши не помогают. С cookie клиент входит в call как
залогиненный аккаунт, и без cookie tunnel не стартует — клиент завершается с
`QWDTT_CALL_LOGIN_REQUIRED`.

Значение — строка заголовка `Cookie`, как браузер отправляет её на `login.vk.ru`:

```
QWDTT_VK_COOKIE="remixsid=<значение>; p=<значение>"
```

Нужны оба cookie: `remixsid` (домен `.vk.ru`) и `p`, который ставит именно
`login.vk.ru`. Только `remixsid` VK отвергает. Переменная читается только из
окружения — на командную строку cookie не передаётся. В teams-режиме клиент cookie
игнорирует (вход не нужен), поэтому обязателен он только для режима `account`; в
`anonymous` cookie используется, если задан.

**Как получить**

1. залогиниться в браузере на VK;
2. открыть `https://login.vk.ru/?act=web_token` в адресной строке нельзя: GET без
   `Origin`/`Referer` отвечает `{"error_info":"wrong origin"}`. Запрос нужно отправлять
   с страницы vk.ru, где `Origin` уже `https://vk.ru`. Из DevTools → Console на
   залогиненной странице:

   ```js
   fetch('https://login.vk.ru/?act=web_token', {
     method: 'POST',
     credentials: 'include',
     body: 'version=1&app_id=6287487'
   }).then(r => r.json()).then(console.log)
   ```

   Ответ с `access_token` означает, что сессия живая, и заодно ставит cookie `p`;
3. DevTools → Network → этот запрос → Request Headers → строка `Cookie:` → копировать
   целиком. Альтернатива: DevTools → Application → Cookies → домены `vk.ru`
   (`remixsid`) и `login.vk.ru` (`p`), затем собрать `remixsid=<X>; p=<Y>`. Оба HttpOnly,
   через `document.cookie` их не видно; `p` появляется только после обращения к
   `login.vk.ru`.

**Где хранить**

В `.env` (файл не коммитится), одной строкой. Значение содержит `; ` — в `.env` его
лучше писать в кавычках. В `docker-compose.yml` проброс уже есть:
`QWDTT_VK_COOKIE: ${QWDTT_VK_COOKIE:-}`. Это живая сессия аккаунта: не коммитить, не
светить в логах и уведомлениях.

**Проверка**

```sh
printf '%s' "$QWDTT_VK_COOKIE" | docker exec -i qwdtt-socks /qwdtt-client -vk-session check
```

`-vk-session check` читает cookie из stdin, поэтому передавать нужно только значение,
без префикса `QWDTT_VK_COOKIE=`. Ответ — `{"active":true}`. Cookie, который VK
отвергает (`"error_info":"unauthorized"`), останавливает tunnel с
`QWDTT_VK_LOGIN_REJECTED` вместо бесконечных повторов.

С cookie число worker'ов на hash может быть любым до 18 — каждый worker это сессия
одного аккаунта, VK даёт около 20 на call; правило «кратно 9» не действует, дефолт
остаётся 9.

## Режим авторизации VK (`QWDTT_VK_AUTH`)

`statusd` выбирает режим и проверяет, какие опции для него нужны:

| Режим | Обязательные опции | Что происходит |
| --- | --- | --- |
| `teams` | `QWDTT_TEAMS_CACHE` | гость VK Teams, вход в VK не нужен; hashes и cookie не используются — клиент создаёт call сам |
| `account` (`auth`) | `QWDTT_HASHES`, `QWDTT_VK_COOKIE` | вход как аккаунт по call-ссылке |
| `anonymous` | `QWDTT_HASHES` | анонимный вход; с v1.4.0 VK его отвергает (`error_code` 960/9005) |

Общие для всех режимов: `QWDTT_PEER`, `QWDTT_PASSWORD`.

Порядок приоритетов: `QWDTT_VK_AUTH` задаёт режим и перебивает `vk_auth` из `config.json` —
иначе переключать режим пришлось бы правкой файла. Значения, которые config-файл может нести
(`peer`, `hashes`, `password`), берутся из config-файла, если он существует. Cookie и путь кэша
читаются только из окружения: в config-файле их полей нет.

Если опции выбранного режима нет, статус не запускает клиент с пустым значением, а сообщает,
каких именно опций не хватает: в контейнерный лог, в `/api/log`, в `/api/status` (`vk_auth`,
`vk_options`, `vk_missing`) и на странице. `POST /api/control` с `action: "start"` тоже
отказывается запускать, пока опции не заполнены. Секретные значения (`password`, cookie)
показываются как `set`, их значения не печатаются.

Для teams кэш TURN-кред — файл (`-teams-cache`): он пишется в тот же каталог через temp +
rename, каталог должен существовать. Без монтирования кэш теряется при пересоздании контейнера.

### Примеры комбинаций

Плейсхолдеры во всех примерах: peer `host:56000`, hashes `hash1,hash2`, password `secret`,
cookie `remixsid=<X>; p=<Y>`. Реальные значения держатся в `.env`, он не коммитится.
Строки `ARGS` ниже — аргументы, которые statusd передаёт клиенту.

Каталог под кэш нужен для teams; в compose он монтируется, путь в `.env` — внутренний путь
контейнера:

```yaml
volumes:
  - ./config.json:/config/qwdtt.json:ro
  - ./teams-cache:/work/cache      # должен существовать и быть writable для 65534
environment:
  QWDTT_VK_AUTH: ${QWDTT_VK_AUTH:-}
  QWDTT_TEAMS_CACHE: ${QWDTT_TEAMS_CACHE:-}
  QWDTT_VK_COOKIE: ${QWDTT_VK_COOKIE:-}
```

**teams** (кэш, вход в VK не нужен)

```
# .env
QWDTT_PEER=host:56000
QWDTT_PASSWORD=secret
QWDTT_VK_AUTH=teams
QWDTT_TEAMS_CACHE=/work/cache/teams.json
```

Эквивалент через `config.json` (hashes в этом режиме не участвуют; полей для cookie и
пути кэша в config-файле нет):

```json
{
  "peer": "host:56000",
  "password": "secret"
}
```

Что статус выводит при полной комбинации:

```
statusd: vk auth mode: teams
statusd: mode teams uses: QWDTT_PASSWORD=set QWDTT_PEER=host:56000 QWDTT_TEAMS_CACHE=/work/cache/teams.json
ARGS: -config /config/qwdtt.json -vk-auth teams -teams-cache /work/cache/teams.json
```

`vk_missing` пустой. Неполная комбинация: без `QWDTT_TEAMS_CACHE` →
`vk_missing: ["QWDTT_TEAMS_CACHE"]`; если путь задан, но каталога нет →
`vk_missing: ["QWDTT_TEAMS_CACHE (directory /work/cache does not exist)"]`. Клиент в обоих
случаях не запускается. Если в teams-режиме задан `QWDTT_HASHES`, в логе пишется
`QWDTT_HASHES is ignored in teams mode`.

**account** (alias `auth`; нужен cookie)

```
# .env
QWDTT_PEER=host:56000
QWDTT_HASHES=hash1,hash2
QWDTT_PASSWORD=secret
QWDTT_VK_AUTH=account
QWDTT_VK_COOKIE="remixsid=<X>; p=<Y>"
```

Эквивалент через `config.json`, cookie остаётся в окружении:

```json
{
  "peer": "host:56000",
  "hashes": ["hash1", "hash2"],
  "password": "secret",
  "vk_auth": "account"
}
```

Полная комбинация:

```
statusd: mode account uses: QWDTT_HASHES=hash1,hash2 QWDTT_PASSWORD=set QWDTT_PEER=host:56000 QWDTT_VK_COOKIE=set
ARGS: -config /config/qwdtt.json -vk-auth account
```

Неполная: без cookie → `vk_missing: ["QWDTT_VK_COOKIE"]`; без hashes и без cookie →
`vk_missing: ["QWDTT_HASHES", "QWDTT_VK_COOKIE"]`. Значения секретов не печатаются,
`password` и cookie показываются как `set`.

**anonymous** (только hashes)

```
# .env
QWDTT_PEER=host:56000
QWDTT_HASHES=hash1,hash2
QWDTT_PASSWORD=secret
QWDTT_VK_AUTH=anonymous
```

Эквивалент через `config.json`:

```json
{
  "peer": "host:56000",
  "hashes": ["hash1", "hash2"],
  "password": "secret",
  "vk_auth": "anonymous"
}
```

Полная комбинация:

```
statusd: mode anonymous uses: QWDTT_HASHES=hash1,hash2 QWDTT_PASSWORD=set QWDTT_PEER=host:56000
ARGS: -config /config/qwdtt.json -vk-auth anonymous
```

Неполная: без hashes → `vk_missing: ["QWDTT_HASHES"]`. Здесь проверка опций проходит, но
с v1.4.0 VK отвергает анонимный вход (`error_code` 960/9005), и это не повторная попытка:
группа завершается с `QWDTT_CALL_LOGIN_REQUIRED`. Практический выбор — `teams` или `account`
с cookie.

**config.json существует и режим задан в окружении**

```json
// config.json
{
  "peer": "host:56000",
  "hashes": ["hash1", "hash2"],
  "password": "secret",
  "vk_auth": "account"
}
```

```
# .env
QWDTT_VK_AUTH=teams
QWDTT_TEAMS_CACHE=/work/cache/teams.json
```

Применяется режим `teams` (окружение перебивает `vk_auth` из файла), значения `peer` и
`password` берутся из config-файла:

```
statusd: mode teams uses: QWDTT_PASSWORD=set QWDTT_PEER=host:56000 QWDTT_TEAMS_CACHE=/work/cache/teams.json
ARGS: -config /config/qwdtt.json -vk-auth teams -teams-cache /work/cache/teams.json
```

hashes в списке нет, потому что teams их не использует. Если `QWDTT_VK_AUTH` не задавать,
режим берётся из config-файла (`account`), и тогда статус сообщает недостающий cookie:
`vk_missing: ["QWDTT_VK_COOKIE"]`. С cookie в окружении клиент стартует без флага `-vk-auth`
(режим пришёл из файла), а страница показывает `logged-in session`, то есть строку, которую
печатает клиент.

## Авторизация SOCKS5

Если заданы `QWDTT_SOCKS_USER` и `QWDTT_SOCKS_PASS`, statusd включает клиентский флаг
`-socks-auth` (SOCKS5 username/password, RFC 1961). Без авторизации соединения отклоняются.

Использование:

```sh
curl --socks5-hostname 127.0.0.1:1080 --proxy-user proxyuser:secretpass https://api.ipify.org
```

В браузере — SOCKS5 с логином/паролем (в Firefox задаётся в настройках прокси; в Chrome
расширения типа SwitchyOmega). Без пароля запрос не пройдёт.

## Тестирование без сервера

```sh
# разбор ссылки
echo 'qwdtt://?peer=host:56000&pass=secret&hashes=hash' | docker compose run --rm qwdtt-socks -parse-link

# проверка живости хешей (нужен доступ к VK)
docker compose run --rm qwdtt-socks -check-hashes -go-dns doh-google
```

## Известные нюансы

- Привязка пароля к device ID — см. выше, это самая частая причина `FATAL_AUTH`.
- VK API недоступен без рабочего DNS из контейнера — фиксируйте `dns: "doh-google"`.
- SOCKS5 слушает `0.0.0.0:1080` внутри контейнера; наружу публикуется через `ports`.
- Управление без перезапуска: в контейнер можно писать в stdin `PAUSE` / `RESUME` / `STOP`.

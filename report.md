# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

Сервер запущен из `starter/` на macOS:

```
macbook@Macbooks-MacBook-Air starter % python3 -m venv .venv
macbook@Macbooks-MacBook-Air starter % .venv/bin/python -m pip install -r requirements.txt
macbook@Macbooks-MacBook-Air starter % .venv/bin/python server.py --host 127.0.0.1 --port 8000
INFO:     Started server process [30858]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

Во всех запросах передаю `Content-Type: application/json` (тело — JSON-RPC 2.0) и `Accept: application/json, text/event-stream` (по спецификации Streamable HTTP клиент указывает оба типа). После `initialize` добавляю заголовок `MCP-Protocol-Version` с согласованной версией.

- `initialize`: моя команда и ответ

```
macbook@Macbooks-MacBook-Air ~ % curl -s --include http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:14:57 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Я предложил версию `2025-11-25`, сервер вернул ту же `protocolVersion: 2025-11-25` — версия согласована. В `capabilities` есть `tools`, значит сервер умеет отдавать инструменты.

- `notifications/initialized`: моя команда и HTTP-статус

```
macbook@Macbooks-MacBook-Air ~ % curl -s --include http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:16:06 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Это уведомление, поэтому в нем нет `id`. Сервер подтвердил прием статусом **HTTP 202** с пустым телом (`content-length: 0`), JSON-ответа нет.

- `tools/list`: моя команда и ответ

```
macbook@Macbooks-MacBook-Air ~ % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

Сервер предоставляет один инструмент — `ping`.

- `tools/call`: моя команда и ответ

```
macbook@Macbooks-MacBook-Air ~ % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В результате `content[0].text` = `pong`, `isError: false`.

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

У `ping` схема `{"properties": {}, "type": "object"}`: аргументы передаются объектом, но свойств в нем нет и нет списка `required`. Значит, аргументы не нужны, поэтому в `tools/call` я передал пустой объект `"arguments": {}`. Имя `ping` для поля `name` взял из ответа `tools/list`.

## 6. Поиск аудитории на localhost

Реализация в `starter/tools.py`:

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

Сравнение `==` точное, поэтому `ORBIT` не совпадает с `orbit`. Если клуба нет, функция возвращает строку, а не исключение, поэтому у вызова `isError: false`.

Регистрация в `starter/server.py`:

```python
from tools import lookup_club_room, ping
...
    mcp.tool()(ping)
    mcp.tool()(lookup_club_room)
```

- Вывод тестов:

```
macbook@Macbooks-MacBook-Air starter % .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:

```
macbook@Macbooks-MacBook-Air ~ % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

В списке оба инструмента: `ping` и `lookup_club_room`. У `lookup_club_room` в `inputSchema` обязательное (`required`) поле `club_id` типа `string`, поэтому в вызове передаю `"arguments": {"club_id": "..."}`.

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

```
macbook@Macbooks-MacBook-Air ~ % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```
macbook@Macbooks-MacBook-Air ~ % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

`orbit` → `Б-204`, `ORBIT` → `Клуб не найден`, в обоих случаях `isError: false` (ошибки инструмента нет).

## 8. Контейнер на ВМ

Запускал на своем ноутбуке (macOS, Docker Desktop) — по условию вместо учебной ВМ подходит локальный ПК/ноутбук.

`starter/Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Зависимости ставятся отдельным слоем до копирования кода, чтобы при правке кода не переустанавливать их. Копирую `schedule.json`, потому что `tools.py` читает его при импорте. Внутри контейнера сервер слушает `0.0.0.0:8000`, иначе он был бы недоступен извне контейнера.

- Мои команды сборки и запуска:

```
cd starter
docker build -t club-mcp .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

`-p 127.0.0.1:8000:8000` публикует порт контейнера только на `127.0.0.1` хоста, наружу порт MCP не открыт.

Результат сборки:

```
[+] Building 76.4s (10/10) FINISHED                        docker:desktop-linux
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:f184ac0582d6fbb  36.1s
 => [2/5] WORKDIR /app                                                     0.2s
 => [3/5] COPY requirements.txt .                                          0.1s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt              27.9s
 => [5/5] COPY server.py tools.py schedule.json ./                         0.0s
 => => naming to docker.io/library/club-mcp:latest                         0.0s
```

- Вывод одного сеанса: `docker ps`, список инструментов и вызов поиска с результатом:

```
macbook@Macbooks-MacBook-Air starter % docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
16aadf6bb9b2d32c7876cef252371177938c9cf7bf0f620f590eb9e0e8953bcd
macbook@Macbooks-MacBook-Air starter % docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED        STATUS                  PORTS                      NAMES
16aadf6bb9b2   club-mcp   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   club-mcp
macbook@Macbooks-MacBook-Air starter % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
macbook@Macbooks-MacBook-Air starter % curl -s http://127.0.0.1:8000/mcp \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
macbook@Macbooks-MacBook-Air starter % docker logs club-mcp
INFO:     Started server process [1]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

В контейнере оба инструмента, поиск `orbit` вернул `Б-204` без ошибки. `docker logs` показывает, что ответил сервер внутри контейнера (слушает `0.0.0.0:8000`, PID 1).

# Отчет по ДЗ 5

Я нарешала на **8**

## 4. Готовый инструмент на localhost

- `initialize`:
моя команда
```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "my-test-client",
        "version": "1.0.0"
      }
    }
  }'
```
ответ
```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:41:09 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`: 
моя команда
```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
```
HTTP-статус
```bash
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 17:43:03 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: 
моя команда
```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }'
```
ответ
```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:43:44 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: 
моя команда
```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
```
ответ
```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 17:44:48 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

В ответе tools/list у инструмента ping поле inputSchema содержит "type": "object" и пустой объект "properties": {}. Это означает, что инструмент принимает объект аргументов, но не требует никаких параметров. Поэтому при вызове tools/call я передала "arguments": {}

## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
`ping` и `lookup_club_room`
```bash
{"jsonrpc":"2.0","id":4,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

-`orbit` call

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 5,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'
```

answer

```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:07:16 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

-`ORBIT` call

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 6,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    }
  }'
```

answer

```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:07:47 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":6,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

### Мои команды сборки и запуска

Сначала собрала образ на ноуте и чекнула, что работает:

```bash
sudo docker build -t mcp-club-server:latest .
```

Потом сохранила образ в архив и передала на вм:

```bash
sudo docker save mcp-club-server:latest -o mcp-club-server.tar

scp -i ~/.ssh/yandex_cloud_hw4 -o IdentitiesOnly=yes \
  mcp-club-server.tar nastya@51.250.13.115:~/
```

На вм установила Docker и загрузила образ:

```bash
sudo apt update
sudo apt install -y docker.io

sudo docker load -i ~/mcp-club-server.tar
```

Запуск MCP-сервера в Docker на ВМ:

```bash
sudo docker run -d \
  --name mcp-club-server \
  -p 127.0.0.1:8000:8000 \
  --restart unless-stopped \
  mcp-club-server:latest
```

### Вывод одного сеанса на ВМ

Проверка запущенного контейнера:

```bash
sudo docker ps
```

результат:
```bash
CONTAINER ID   IMAGE                    COMMAND                  CREATED          STATUS          PORTS                      NAMES
7fa6f3f10f93   mcp-club-server:latest   "python server.py --…"   11 seconds ago   Up 10 seconds   127.0.0.1:8000->8000/tcp   mcp-club-server
```

Список инструментов MCP-сервера:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 9,
    "method": "tools/list",
    "params": {}
  }'
```

Результат:

```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:01:37 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":9,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Вызов инструмента поиска аудитории:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 10,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'
```

Ответ сервера:

```bash
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:01:56 GMT
server: uvicorn
content-type: application/json
content-length: 136

{"jsonrpc":"2.0","id":10,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

на всякий случай пруфы

![Список инструментов](screenshots/first.png)
![Список инструментов](screenshots/second.png)

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

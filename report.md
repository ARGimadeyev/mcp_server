# Отчет по ДЗ 5

Я нарешал на 10.

## 4. Готовый инструмент на localhost

### initialize

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":42,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"GuessWho","version":"8"}}}'
```

```text
{"jsonrpc":"2.0","id":42,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' --include
```

```text
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 18:33:53 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### tools/list

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":43}'
```

```text
{"jsonrpc":"2.0","id":43,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":44,"params":{"name":"ping","arguments":{}}}'
```

```text
{"jsonrpc":"2.0","id":44,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

У `ping` в `inputSchema` нет входных полей, поэтому передаю `{}`.

## 6. Поиск аудитории на localhost

### Вывод тестов

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

Ran 4 tests in 0.001s

OK
```

### Список инструментов после регистрации поиска

```bash
curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":43}'
```

```text
{"jsonrpc":"2.0","id":43,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызовы для orbit и ORBIT

```bash
curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":45,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```text
{"jsonrpc":"2.0","id":45,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":46,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```text
{"jsonrpc":"2.0","id":46,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

Dockerfile: `starter/Dockerfile`. Команды на ВМ `ipr5-mcp`:

```bash
cd ~/ipr5
sudo docker build -t ipr5 .
sudo docker run -d --name ipr5 -p 127.0.0.1:8000:8000 ipr5
sudo docker ps
```

Из вывода `docker ps`:

```text
CONTAINER ID    IMAGE   STATUS            PORTS                      NAMES
0e32418bc8ea    ipr5    Up 3 seconds      127.0.0.1:8000->8000/tcp   ipr5
```

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":43}'
```

```text
{"jsonrpc":"2.0","id":43,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

```bash
curl http://127.0.0.1:8000/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --header 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":44,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```text
{"jsonrpc":"2.0","id":44,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

Codex, отдельный профиль. Сервер на ВМ доступен через SSH-туннель по `http://127.0.0.1:18000/mcp`.

В чате попросил проверить, где встречается клуб `orbit`. Вызов: `lookup_club_room({"club_id":"orbit"})`.

Ответ MCP:

```text
{'content': [{'type': 'text', 'text': 'Б-204'}], 'structuredContent': {'result': 'Б-204'}, 'isError': False}
```

Ответ в чате: «Клуб `orbit` встречается в аудитории **Б-204**. Проверил через встроенный MCP-клиент Codex, без `curl`.»

![Настройка MCP в Codex](photos/mcp-setup.png)

![Ответ в чате Codex](photos/mcp-check.png)

![Шаги проверки подключения MCP](photos/mcp-details.png)

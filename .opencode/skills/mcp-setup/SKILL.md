---
name: mcp-setup
description: Configure Model Context Protocol (MCP) servers for Revit + 3D + Cloud.ru. Use when adding, enabling, or debugging MCP servers (browse, evo/Cloud.ru, roslyn-graph, ast-grep, storage, dwgparser) in OpenCode.
---

# MCP Server Setup

Настройка MCP-серверов для Revit + 3D и Cloud.ru (OpenCode).

## Основные MCP-серверы (контекст этого репозитория)

| Сервер | Назначение | Команда/источник (пример) |
|--------|------------|---------------------------|
| `browse` | Управление Chrome/Edge через расширение browse (используется в Code Mode как `tools.browse.*`) | `browse.exe mcp` (например `C:\Users\<user>\.local\bin\browse.exe mcp`) |
| `evo` | Cloud.ru Evolution: VM, VPC, диски, deploy | `evo --profile agent mcp --toolsets deploy,vm,vpc,disk,image,auth` |
| `roslyn-graph` | Граф кода C# (референсы/вызовы) | `roslyn-codelens-mcp.exe <solution.sln>` |
| `ast-grep` | Структурный поиск по C# | `node <path>\ast-grep-mcp\dist\index.js` + `AST_GREP_BIN` |
| `storage` | Локальное хранилище артефактов/состояния | `node <repo>\.opencode\storage-mcp.mjs` |
| `dwgparser` | Парсинг DWG | `python <repo>\mcp_server.py` |

Подробно по Cloud.ru: скилл **`evo-cloud-mcp`**.

Работа с браузером в сценариях (Alice/Qwen и т.п.): скиллы `alice-browser-bridge`, `qwen-browser-bridge`, `pipeline-browser-bridge` (использование через Code Mode), установка самого MCP `browse` — ниже.

## Где хранится конфигурация

- **Глобально**: `~/.config/opencode/opencode.json` (Windows: `C:\Users\<user>\.config\opencode\opencode.json`) — общая настройка для всех проектов.
- **В проекте**: `{project}/.opencode/opencode.json` или `{project}/opencode.json`.

В конфиге используется секция **`mcp.servers`** (внутри объекта `mcp`):

```json
{
  "mcp": {
    "servers": {
      "server-name": {
        "type": "local",
        "command": ["executable", "arg1", "arg2"],
        "cwd": "D:\\optional\\working-dir",
        "timeout": {
          "startup": 60000,
          "catalog": 60000,
          "execution": 3600000
        },
        "environment": {
          "KEY": "value"
        }
      }
    }
  }
}
```

Для HTTP MCP: `"type": "remote"`, поля `url`, `headers`.

После правок конфигурации перезапустите OpenCode (или перезагрузите MCP), чтобы сервер поднялся заново.

## browse (MCP сервер `browse.exe mcp`)

Назначение: браузерная автоматизация через установленное расширение/relay (Chrome/Edge). В агенте обычно вызывается через **Code Mode** как инструменты `tools.browse.*` (см. системные подсказки и скиллы выше), а не как прямые MCP tool calls вне execute.

**Установка (ориентир):**
- Нужен исполняемый файл `browse.exe` с подкомандой `mcp` (путь зависит от дистрибутива; часто `C:\Users\<user>\.local\bin\browse.exe` или каталог, добавленный в PATH).
- Требуется настроенное расширение/relay по инструкции поставщика `browse` (pairing в браузере). Без подключённого расширения/relay сервер может запускаться, но операции будут недоступны.

**Пример конфигурации OpenCode:**

```json
"browse": {
  "type": "local",
  "command": ["C:\\Users\\<user>\\.local\\bin\\browse.exe", "mcp"],
  "timeout": {
    "startup": 60000,
    "catalog": 60000,
    "execution": 3600000
  }
}
```

**Проверка:** в Code Mode вызвать `tools.browse.status({})` (если MCP подключён и каталог загружен). Если “no browser connected” / не пейрится — следуйте `nextStep` из ответа `status` и инструкциям расширения.

**Использование (ссылки на скиллы):** `alice-browser-bridge`, `qwen-browser-bridge`, `pipeline-browser-bridge`, `cloud-ai-bridge` (контекстные сценарии). Общие принципы — одна вкладка/контекст, снапшоты перед действиями, ожидания через `wait_for`/проверки.

## Evo (Cloud.ru)

Подробная инструкция: скилл **`evo-cloud-mcp`** (установка, `login --for agent`, `whoami`, типовые ошибки 401/403/404, план deploy). Кратко:

**Установка (Windows, пример):**

```powershell
$v = (Invoke-RestMethod https://api.github.com/repos/cloud-ru/evo-cmcp/releases/latest).tag_name.TrimStart("v")
$arch = "amd64"
$dir = "$env:LOCALAPPDATA\Programs\evo"
$base = "https://github.com/cloud-ru/evo-cmcp/releases/download/v$v"
$zip = "evo_${v}_windows_$arch.zip"
$tmp = New-Item -ItemType Directory -Force "$env:TEMP\evo-$v"
Invoke-WebRequest "$base/$zip" -OutFile "$tmp\$zip"
Invoke-WebRequest "$base/checksums.txt" -OutFile "$tmp\checksums.txt"
$want = ((Select-String -Path "$tmp\checksums.txt" -Pattern ([regex]::Escape($zip) + '$')).Line -split '\s+')[0]
if ($want -ne (Get-FileHash "$tmp\$zip" -Algorithm SHA256).Hash.ToLower()) { throw "sha256 mismatch" }
Expand-Archive "$tmp\$zip" -DestinationPath $dir -Force
```

**Авторизация (в браузере, профиль агента):**

```powershell
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" login --for agent
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" --profile agent whoami
```

**Конфиг OpenCode (пример):**

```json
"evo": {
  "type": "local",
  "command": [
    "C:\\Users\\<user>\\AppData\\Local\\Programs\\evo\\evo.exe",
    "--profile",
    "agent",
    "mcp",
    "--toolsets",
    "deploy,vm,vpc,disk,image,auth"
  ],
  "timeout": { "startup": 60000, "catalog": 60000, "execution": 3600000 }
}
```

В Code Mode инструменты доступны как `tools.evo.*`.

## roslyn-graph (C# Code Graph)

Назначение: анализ решений/кода C# (референсы, вызовы, метрики). MCP-сервер: `RoslynCodeLens.Mcp` (dotnet tool).

**Установка:**

```powershell
$env:Path = 'D:\Tools\dotnet;' + $env:Path  # при необходимости
dotnet tool install -g RoslynCodeLens.Mcp
# Обычно: C:\Users\<user>\.dotnet\tools\roslyn-codelens-mcp.exe
```

Проверка: `roslyn-codelens-mcp.exe --help` (или запуск с путём к `.sln`).

**Пример конфига OpenCode (под свой путь к решению и каталог):**

```json
"roslyn-graph": {
  "type": "local",
  "command": [
    "C:\\Users\\<user>\\.dotnet\\tools\\roslyn-codelens-mcp.exe",
    "D:\\path\\to\\YourSolution.sln"
  ],
  "cwd": "D:\\path\\to\\repo-root",
  "timeout": { "startup": 180000, "catalog": 60000, "execution": 3600000 },
  "environment": {
    "ROSLYN_CODELENS_OPEN_PROJECT_TIMEOUT_SECONDS": "600"
  }
}
```

**Замечания:**
- Первый анализ решения может занимать десятки секунд (особенно большие .sln); увеличивайте `startup`/timeout при необходимости.
- Путь к `.sln` и `cwd` должны существовать на машине, где запускается OpenCode.
- Подробнее по возможностям и осторожности (что считать сигналом, а что шумом): см. скилл `code-audit-graph` и wiki `mcp-code-graph.md` в этом репозитории (если присутствуют в рабочем дереве).

## ast-grep (структурный поиск)

Назначение: структурный поиск/правила по коду (в т.ч. C# при корректной настройке языка в запросах).

**Установка:**

```powershell
npm install -g ast-grep-mcp
```

В пакете может идти bundled `ast-grep` CLI; чтобы избежать проблем запуска на Windows (например `spawn EINVAL`), задавайте `AST_GREP_BIN` явно.

**Пример конфига OpenCode:**

```json
"ast-grep": {
  "type": "local",
  "command": [
    "C:\\Program Files\\nodejs\\node.exe",
    "C:\\Users\\<user>\\AppData\\Roaming\\npm\\node_modules\\ast-grep-mcp\\dist\\index.js"
  ],
  "cwd": "D:\\path\\to\\repo-or-solution-root",
  "timeout": { "startup": 60000 },
  "environment": {
    "AST_GREP_BIN": "C:\\Users\\<user>\\AppData\\Roaming\\npm\\node_modules\\ast-grep-mcp\\node_modules\\@ast-grep\\cli\\ast-grep.exe"
  }
}
```

Пути зависят от установки Node/npm; уточняйте реальные расположения (`npm root -g`, содержимое каталога пакета).

## storage (локальный MCP)

Пример из этого репозитория (`agent-skills`): сервер на Node, скрипт в репозитории.

**Пример конфига:**

```json
"storage": {
  "type": "local",
  "command": [
    "C:\\Program Files\\nodejs\\node.exe",
    "D:\\path\\to\\agent-skills\\.opencode\\storage-mcp.mjs"
  ]
}
```

Уточняйте путь под вашу рабочую копию репозитория.

## dwgparser (DWG)

Пример: Python-скрипт MCP-сервера.

**Пример конфига:**

```json
"dwgparser": {
  "type": "local",
  "command": [
    "python",
    "-X",
    "utf8",
    "D:\\path\\to\\DwgParser\\mcp_server.py"
  ]
}
```

Зависимости Python и окружение должны быть установлены в системе/venv так, чтобы `python` запускал нужную среду (или укажите полный путь к интерпретатору).

## Проверка работы

- После запуска OpenCode MCP-серверы должны появиться в списке инструментов/каталоге (в зависимости от клиента). Для Code Mode доступны инструменты в пространстве `tools.<namespace>.*` по схеме, описанной в системных инструкциях OpenCode.
- Для локальных серверов типичная причина отказа — неверный путь к `command`/скрипту или отсутствующий `cwd`.
- Для `evo`: `evo --profile agent whoami`, затем проверка в OpenCode/Code Mode (`tools.evo.*`).

## Частые ошибки

- **Сервер не стартует**: проверьте пути к исполняемым файлам и что они существуют; проверьте `PATH` или задайте абсолютные пути.
- **MCP не подключён / нет tools**: перезапустите OpenCode, убедитесь, что в активном конфиге указан нужный блок `mcp.servers`.
- **browse: нет браузера / не параится**: смотрите вывод/сообщения `tools.browse.status()` и инструкции расширения (см. скиллы по браузерным сценариям).
- **Evo: `AUTH_REQUIRED`** — выполнить `evo login --for agent` (см. `evo-cloud-mcp`).
- **Evo: `vm_list` 404 / `vpc_list` 403** — чаще всего права/проект/договор в Cloud.ru; см. `evo-cloud-mcp`.
- **roslyn-graph долго грузится / timeout** — увеличьте `startup`/`ROSLYN_CODELENS_OPEN_PROJECT_TIMEOUT_SECONDS`, убедитесь в корректности пути к `.sln`.
- **ast-grep: ошибки spawn / не найден CLI** — задайте `AST_GREP_BIN` на реальный `ast-grep.exe`, проверьте пути npm.
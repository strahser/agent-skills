---
name: mcp-setup
description: Configure Model Context Protocol (MCP) servers for Revit + 3D + Cloud.ru. Use when adding, enabling, or debugging MCP servers (browse, evo/Cloud.ru, roslyn-graph, ast-grep, storage, dwgparser) in OpenCode.
---

# MCP Server Setup

Настройка Model Context Protocol (MCP) серверов для Revit + 3D и Cloud.ru.

## Активные MCP серверы

| Сервер | Назначение | Команда |
|--------|------------|---------|
| `browse` | Реальный Chrome/Edge через расширение browse (Code Mode) | `C:\Users\<user>\.local\bin\browse.exe mcp` |
| `evo` | Cloud.ru Evolution: VM, VPC, диски, deploy | `evo --profile agent mcp --toolsets deploy,vm,vpc,disk,image,auth` |
| `roslyn-graph` | Граф C#-кода (аудит/навигация) | `roslyn-codelens-mcp.exe <solution>` |
| `ast-grep` | Структурные правки C# | `node ast-grep-mcp` |
| `storage` | Локальное хранилище задач/знаний | `node storage-mcp.mjs` |
| `dwgparser` | Разбор DWG | `python mcp_server.py` |

Подробно про Cloud.ru: скилл **`evo-cloud-mcp`**.

## Где конфиг

- **Глобальный**: `~/.config/opencode/opencode.json`
  (Windows: `C:\Users\<user>\.config\opencode\opencode.json`) — автостарт
  при любой сессии.
- **Проектный**: `{project}/.opencode/opencode.json` или `{project}/opencode.json`.

Серверы лежат внутри **`mcp.servers`** (не `mcp` напрямую и не `mcpServers`):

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

`type: "remote"` — для HTTP MCP (`url`, `headers`).

## Evo (Cloud.ru)

Установка (Windows):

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

Вход — **только человек в браузере**, кнопка «Выдать доступ»:

```powershell
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" login --for agent
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" --profile agent whoami
```

OpenCode-конфиг:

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
  "timeout": {
    "startup": 60000,
    "catalog": 60000,
    "execution": 3600000
  }
}
```

После изменения конфига — перезапуск OpenCode, если инструменты не появились.
В Code Mode — `tools.evo.*`.

## Принцип работы

- OpenCode запускает MCP-серверы при старте сессии (автостарт).
- Серверы предоставляют инструменты (tools), которые агент вызывает.
- Каждый local-сервер — отдельный процесс (stdio).
- Инструменты Code Mode вызываются как `tools.<namespace>.<tool>`.

## Устранение проблем

- **Навыки не подгружаются**: проверь `"skills"` (массив путей) в конфиге.
- **MCP не стартует**: проверь `"mcp"` → `"servers"`, `"type": "local"`,
  полный путь к executable.
- **Сервер стартовал, но tools нет**: перезапустить OpenCode.
- **`command not found`**: указать полный путь или добавить каталог в `PATH`.
- **Evo: `AUTH_REQUIRED`** — нет профиля/ключа: `evo login --for agent`.
- **Evo: `vm_list` 404 / `vpc_list` 403** — проект не виден ключу, роль или
  приостановленный договор Cloud.ru; см. скилл `evo-cloud-mcp`.
- **Evo: ключ истёк** — новый `evo login --for agent` (старый ключ не оживает).

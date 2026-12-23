---
name: revitbridge-gateway
description: Канонический MCP-доступ к живому Revit 2024 через RevitBridge gateway (compact 7 tools + каталог tools_search/describe/call, профили read/write, манифесты плагинов). Use when an agent must read or modify an open Revit model, compose sheets/specs, or call plugin commands (heatloss.*, nb.*, dwg_*) — instead of the legacy direct dwgparser MCP (123 tools) or TCP 8098. НЕ брать для headless-тестов (Revit закрыт, TUnit) и пакетных операций без Revit (CLI).
---

# RevitBridge gateway — живой Revit для агента

Канон группы: `ProjectsPalns\01-bim\INDEX.md`. Код: `D:\ПлагиныРевит\01-bim\RevitBridge`.
С 2026-12-23 глобальный MCP агента — `revit-bridge`, **не** прямой `dwgparser`
(старый сервер остался child-провайдером внутри gateway с префиксом `dwg_*`).

## Когда брать / когда НЕ брать

| Брать | Не брать |
|---|---|
| Нужна открытая у владельца модель Revit: читать комнаты/листы, строить лист, собирать спецификацию, звать команды плагинов | Проверки чисел/golden → headless TUnit.Revit при **закрытом** Revit (скиллы `revit-testing`, `revit-test-runner`) |
| Нужно вызвать любую команду каталога (Rev­it WS, dwgparser child, static) | Пакетная операция без Revit → CLI (`RevitBimCore.Cli`, `BimExtractor.Cli`; скилл `dwgparser-pipeline`) |
| | DWG-письмо без Revit → `acc-core-headless-write` |

## Подключение (один раз)

В `~/.config/opencode/opencode.json` сервер `revit-bridge`:
`python -X utf8 D:\ПлагиныРевит\01-bim\RevitBridge\mcp-server\server.py` — актуальный путь в `RevitBridge/opencode.json.example`.
После правки конфига — перезапуск OpenCode; в текущей сессии список инструментов не обновится.

## Compact-набор (по умолчанию `MCP_TOOLS_MODE=compact`)

Прямых инструментов ровно 7: `bridge_status`, `revit_doc_info`, `revit_open_document`,
`tools_search`, `tools_describe`, `tools_call`, `tools_health`.
`MCP_TOOLS_MODE=full` (~301) — только для отладки поверхности, не для рабочей сессии.

Рабочий цикл: `tools_search(query/domain/read_only)` → `tools_describe(name)` (схема + safety-аннотации)
→ `tools_call(name, args)`. Имя не угадывать: одно действие может иметь canonical-имя и deprecated-алиасы
(таблица миграции — `ProjectsPalns\01-bim\PLAN-MCP-REFACTOR-2026-11-22.md` §4; `pipeline.*` → `sheet.*/spec.*/model.*`).

## Профили записи (жёсткие правила)

- По умолчанию read-only. Запись требует **оба** условия: gateway `MCP_PROFILE=revit-write` + `MCP_ALLOW_WRITES=1`
  **и** в процессе Revit `REVIT_BRIDGE_ALLOW_WRITES=1`. Иначе C# вернёт `Write commands are disabled` / gateway — `write_blocked`.
- Destructive-команды (`model.clear`, purge, close без сохранения) — только `confirmed=true`.
- `legacy_write_disabled` на static/write без WS-команды — это норма: легаси-HTTP в мост закрыт (403), новую логику туда не писать.
- `bridge_status`/`tools_health` — первый шаг диагностики: `revit-ws ok=false` = Revit закрыт или аддин не задеплоен;
  `dwgparser ok=true toolCount=123` — child жив. Не чинить «вслепую» рестартами Revit по кругу: сначала health.

## Манифесты плагинов (путь Q2)

Плагин подключается файлом `*.bridge.manifest.json`: `{provider, assembly, commands:[{name, type, kind:"externalCommand", transaction, description}]}`.
Аргументы команда получает из env `REVIT_BRIDGE_ARGS_JSON`, результат возвращает в `message`/`Result`
(`ExternalCommandInvoker.cs`). Корни поиска манифестов: env `REVIT_BRIDGE_MANIFESTS`, иначе
`D:\ПлагиныРевит\01-bim;04-network;03-heating` (дефолт в коде с 2026-12-23; применяется после пересборки аддина).
Свой MCP-сервер на плагин **не писать** — манифест + `IExternalCommand`.

## Гейты (перед сдачей правок RevitBridge)

```powershell
dotnet build RevitBridge.Revit\RevitBridge.Revit.csproj -c Release.R24   # 0 ошибок (dotNET run для Core-тестов, НЕ dotnet test — TUnit)
python -X utf8 -m unittest discover -s mcp-server\tests -p "test_*.py"   # gateway/catalog/policy
python tools\tool_surface_audit.py                                       # counts/дубли поверхности
python tools\dwg_policy_audit.py                                         # dwg_* = манифесту политики
python mcp-server\catalog_build.py --db <temp>\tool_catalog.db --verify  # каталог == провайдеры, дублей canonical = 0
```

Живой smoke — только при открытом Revit у владельца и отдельном подтверждении записи; демо-проект не сохранять.

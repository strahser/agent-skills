# Revit Skills Wiki — хаб знаний

Общий хаб: навигация по локальным вики **проектов** и общие темы. Каждый проект ведёт
свою локальную вики в `<проект>\.opencode\wiki\`, здесь — ссылки на них и общий справочник.

## Проекты (локальные вики)

| Проект | Локальная вики | Что внутри |
|--------|----------------|------------|
| HeatLossRevit2 | [`E:\ПлагиныРевит\HeatLossRevit2\.opencode\wiki\index.md`](../../../HeatLossRevit2/.opencode/wiki/index.md) | Clean Architecture V10, ExternalEvent, баги создания стен, UI теплопотерь, флаг наружности проёмов, настройки + JSON-хранение; ������ ������� WPF (2026-08-14); TUnit-тесты |
| MepBimServer | [`E:\ПлагиныРевит\MepBimServer\.opencode\wiki\index.md`](../../../MepBimServer/.opencode/wiki/index.md) | JSON-экспорт Revit, архитектура Three.js вьювера |
| MepTaggingSolution | [`E:\ПлагиныРевит\MepTaggingSolution\.opencode\wiki\index.md`](../../../MepTaggingSolution/.opencode/wiki/index.md) | Разделение ядра (Ядро 1/Ядро 2), баги размещения марок, задачи 2026-08-13 (ExternalEvent, немодальное окно, пофазовые логи, таблица-виджеты правил) и 2026-08-13_1 (ОВ/ВК + локальные стратегии, трубные мосты) |
| dev-pipeline | [`E:\ПлагиныРевит\dev-pipeline\.opencode\wiki\index.md`](../../../dev-pipeline/.opencode/wiki/index.md) | Конвейер задач: protocol/architecture/runbook, скилы конвейера |
| AHUCalculator | [`E:\ПлагиныРевит\AHUCalculator\.opencode\wiki\index.md`](../../../AHUCalculator/.opencode/wiki/index.md) | Расчёт приточных установок (конвейерный проект) |
| DwgParser | [`E:\ПлагиныРевит\DwgParser\.opencode\wiki\index.md`](../../../DwgParser/.opencode/wiki/index.md) | Парсинг DWG/DXF/PDF (BimExtractor, C#): таблицы спецификаций, PDF-блоки (table/text), кодировка cp1251, HTML-отчёты (АР/КЖ/КМ/ВК) |
| DesignBase | [`D:\ПлагиныРевит\DesignBase\.opencode\wiki\index.md`](../../../DesignBase/.opencode/wiki/index.md) | RAG по проектной документации ВВ-17+М1: SQLite+FTS5 (**45 869 chunks**, 2 675 доков, 1 582 листа, 129 объектов — 68 К1 + 61 М1), DOCX/PDF/DWG→реестр листов/объектов, DWG title block detection, PDF text extraction, LLM-ответ с цитатами, golden-eval 8/8. ВЗУ ТСГ, Делаваль, Родин, **РД** (дедупликация). 2026-09-25: инжест LLM-разборов АПС/ЭМ 5.17 (сырые md `data/raw/llm_parsed`, чанки kind=llm_parse/llm_spec, L1 check-rd их исключает). 2026-10-14: добор парсинга К1/М1 без OCR (`pdf_spec` 300, `vor` 29/1810 строк, `spec` 40, ТХП К1 100/23/15). **2026-10-22: аудит 5 областей → ВОЗВРАТ (12 🔴: pytest красный, CLI-гейты без exit-code, `--pages` стирает страницы, delete+commit в k1_thp, PASS на пустом, 846 висячих refs, сверка ведомости 16/78, ТХП без source_ref, `spec` смешан, K1-S5 на М1, 455 МБ снапшотов в git)** — отчёты `ProjectsPalns\01-bim\DesignBase\_audit-2026-10-22\` 2026-11-11: конвейер проверки документации (`check-docs` 10 правил: R3 source_missing 2→0, R8 регуляторика 71→0, R6 экспертиза 58→0, R5 109→70, R2 74→72; `requirement_map` 367→24 368, 506 норм; спеки 2 082/32 543 позиции, 146 `not_a_spec`; **66 836 чанков**, FTS == БД, Chroma пересобирается), pytest **487 passed / 16 skipped**. **2026-11-13: фундаментальная развилка M1** — I этап проектировал АО «ДеЛаваль» (заключение 50-1-1-2-1092-17 от 31.10.2017), II–III этапы — ООО «ИСЕТ ГРУПП» (заключение 50-1-1-3-019824-2025 от 11.04.2025). В БД: `projects` + `documents.project_id` (4 815 док.), `objects.project_id` (116/132), `construction_stage` из папок РД; ложная атрибуция заключения 2025 г. на 1 871 док. ДеЛаваль/К1 снята. Подробно: `DesignBase/.opencode/wiki/projects-m1-fork.md`. |

## Общие темы (здесь, в agent-skills)

- [MCP Servers](mcp-servers.md) — документация MCP-серверов (opencode-browser, playwright, storage, …)
- [MCP графа кода (C#)](mcp-code-graph.md) — `roslyn_graph` (67 инструментов) + `astgrep`:
  установка в DSH, read/write-аудит настроек и полей-сирот, отброшенные кандидаты (Docker/Neo4j), грабли
- [DeepSeek Harness](dsh-harness.md) — запуск харнесса (start-harness.ps1), общение через API, модели, скилы
- [Agent Workflow](agent-workflow.md) — самоуправление: добавление скилов, обновление wiki, git push
- [Project Structure](project-structure.md) — структура репозиториев и рабочего пространства
- [Dashboard и OpenContext](dashboard-opencontext.md) — локальный веб-дашборд, глобальная база знаний
- [Django Task App](django-task-app.md) — планировщик задач (проект вне E:\ПлагиныРевит)
- [Revit Installer (WixSharp)](revit-installer.md) — MSI perUser/perMachine, WixSharp, MajorUpgrade, чистая установка, WPF pack URI
- [Инспекция PDF без GUI](pdf-inspect.md) — PyMuPDF рендер страниц в PNG → Read картинкой;
  счётчик встроенных изображений (проверка «иконки попали в PDF»)

## Скилы

Все скилы (Revit + конвейер dev-pipeline + парсинг РД) — в `agent-skills\.opencode\skills\`:
- Revit: revit-api, revit-testing, revit-test-fixtures, revit-test-runner, revit-3d-export,
  revit-json-serialization, threejs-viewer, mcp-setup, revit-wiki, cloud-ai-bridge,
  **alice-browser-bridge** (Алиса через MCP `browse`, не namespace `browser`), revit-installer
- Конвейер: pipeline-controller, pipeline-executor, pipeline-reviewer, pipeline-planner,
  pipeline-browser-bridge, pipeline-qwen-worker, pipeline-placement-expert, **pipeline-grill**
  (вопросы владельцу до работы: explore-first, Q-файлы + wait_answer, ASSUMPTION),
  planning-with-files, architect-review, software-architecture, solid-principles, knowledge-base
- Парсинг РД: **pdf-spec-parsing** (PDF: текстовый слой → anchor-спеки → find_tables → vision;
  проверка ВОР; слепые тесты моделей 2026-09-08), **dwg-text-parsing** (DWG/BimExtractor:
  тексты да, spec-таблицы нет; СПДС/zombie)
- Аудит/рефакторинг: **code-audit-graph** (поиск «ненужных цепочек» — живого, но вредного кода:
  фолбэки вместо валидации, проглоченные отказы, мёртвые настройки, поля-сироты; метод —
  матрица «решение владельца → код» + шаблонный grep + read/write-аудит графом + измерения;
  read-only: отчёт + вопросы владельцу A/B/C)

## Быстрые ссылки

| Что | Где |
|-----|-----|
| Вьювер | `MepBimServer\ui\demo3D\Index.html` |
| Revit плагин | `MepBimServer\` (C#) |
| Тестовый экспорт | `demo3D\ProjectExport_*.json` |
| Навигация шапка | `ui\partials\site-header.html` |
| Плагины opencode | `.opencode\plugins\` (html-tools, threejs-tools, revit-tools) |

## Общие инструменты

- [Алиса для бизнеса через browse](alice-browser-bridge.md) — подключение к Edge, отправка сообщений **в чат (не в «Задачи»)**, разрешения плагина Диска, забор файлов, инжест в DesignBase. С 02.12.2026 функция ограничена, приоритет использования существенно снижен.
- [Яндекс Диск: API, аккаунты и загрузчик](yandex-disk-api.md) — два аккаунта и их права, OAuth-токены, конфиги/ключи YaDiskDownloader, граница между личным API и бизнес-сессией Алисы, локальный инвентарь секретов (18.11) и ссылка на безопасную структуру без значений.

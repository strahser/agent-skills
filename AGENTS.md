# AGENTS.md — agent-skills (база знаний по Revit)

**Роль репозитория:** общий хаб знаний и справочник скилов по Revit-разработке и
конвейеру dev-pipeline. Это НЕ конвейер задач (dev-pipeline) и НЕ рабочий проект
(HeatLossRevit2 и др.). Здесь живут **знания**: общая wiki (навигация по проектам) +
общие скилы.

## Структура

- Скилы: `.opencode/skills/` — revit-api, revit-testing, revit-test-quality,
  revit-test-fixtures,
  **revit-test-navigation** (блоки-фичи, `[Trait("block"/"canon")]`, GOLDENS-реестр пинов,
  карта `Tools/test_map.ps1`, безопасный перенос тестов),
  revit-test-runner, **project-hygiene** (после блока: удалить сессии/state, worktree/копии,
  TestResults/TestOutput/артефакты; закрытые PROMPT/REPORT — в `_archive/`; чек-лист «конец блока»),
  revit-3d-export, revit-json-serialization, threejs-viewer,
  **revit-background-screenshots** (PNG модели фоновым Revit через `Document.ExportImage`:
  3D-вид из `NewProjectDocument` создаётся в памяти, `up ⟂ forward`, `ExportRange.SetOfViews`;
  визуальная приёмка ОМ без человека в UI),
  mcp-setup, **evo-cloud-mcp** (Cloud.ru Evolution: `evo` CLI/MCP, вход через браузер,
  профиль `agent`, VM/VPC/disk/deploy, `deploy_plan`→`deploy_apply`, диагностика
  403/404 и приостановленного договора), revit-wiki, cloud-ai-bridge,
  **alice-browser-bridge** (Алиса AI для бизнеса через
  MCP `browse` в Code Mode; НЕ путать с namespace `browser` и с LocalAssitent/Qwen)
  + legacy-скилы конвейера (перенесены из dev-pipeline; с 23.12.2026 в `.opencode/_legacy-skills/`, вне активного `skills.paths` — решение Q4, см. `ProjectsPalns\01-bim\INDEX.md`):
  pipeline-controller, pipeline-executor, pipeline-reviewer, pipeline-planner,
  pipeline-browser-bridge, pipeline-qwen-worker,
  pipeline-grill (grill-фаза: вопросы владельцу через Tasks\Вопросы + wait_answer);
  технический скилл маркировки — **meptagging-algorithm** (бывш. pipeline-placement-expert),
  planning-with-files, architect-review, software-architecture, solid-principles, knowledge-base,
  **cad-agent-*** (6 скилов из cad-agent-mcp: getting-started, safe-write-workflow, check-drawing-health,
  inspect-multilayout-dwg, extract-pipe-spec-sheet, bridge-write-ops-autocad) + **acc-core-headless-write**
  (headless DWG-запись через AccCore),
  **code-audit-graph** (аудит «ненужных цепочек»: фолбэки вместо валидации, проглоченные отказы,
  мёртвые настройки, поля-сироты; метод — матрица «решение владельца → код» + шаблонный grep +
  read/write-аудит через MCP-граф; read-only: отчёт + вопросы владельцу A/B/C).
- Wiki (общая): `.opencode/wiki/index.md` — навигация: общие темы (MCP, workflow,
  структура, дашборд) + **ссылки на локальные вики проектов**. Отдельно —
  `yandex-disk-api.md` (аккаунты, OAuth, локальный инвентарь секретов) и
  `alice-browser-bridge.md` (бизнес-Диск через browse). Секреты — только локально
  (`D:\ПлагиныРевит\YaDiskDownloader\Yandex API.txt`, в `.gitignore`); в git —
  только безопасная структура `YaDiskDownloader\docs\SECRETS-INVENTORY.md`.
- Локальные вики проектов (в каждом проекте): `<project>\.opencode\wiki\index.md` —
  HeatLossRevit2, MepBimServer, MepTaggingSolution, dev-pipeline, AHUCalculator.
- Git: `main`, remote `https://github.com/strahser/agent-skills.git`. Перед работой: `git pull`.

## Как пополняется база знаний

1. Агенты конвейера dev-pipeline (executor/controller/reviewer/qwen-worker) получают новое
   стабильное знание при выполнении задач — и записывают его в **локальную вику проекта**
   или общую wiki (см. скилл `knowledge-base`).
2. Общее знание (паттерны, форматы, MCP) → agent-skills; знание конкретного проекта →
   `<проект>\.opencode\wiki\`.
3. Формат: markdown; заголовок H1; ссылки относительные; commit message на английском, краткий
   (до 80 символов). Коммиты делает контролёр (Агент-1): `docs:` или `agent/A-NN: wiki: ...`.
4. Новую страницу — добавить ссылку в `wiki/index.md` соответствующей вики.
5. Не удалять существующие страницы и скилы без явной необходимости.

## Что НЕ делать

- Не вести здесь статусы задач/отчёты/вердикты — это dev-pipeline (TDL-задачи).
- Не коммитить: `.idea\`, `.opencode\` (runtime-состояние оркестратора устарело — не использовать),
  `node_modules`, `project.db`, логи.
- Устаревшая конфигурация оркестратора (opencode-orchestrator, /task, Commander/Planner/Worker)
  в `opencode.json` НЕ используется — конвейер живёт в dev-pipeline.

## Синхронизация

После изменений: commit + push (контролёр). Уведомление пользователю: «обновлено в revit-skills».

---
name: dwgparser-pipeline
description: Конвейер DwgParser без живого Revit: DWG/DXF → BimExtractor.Cli → структурированный JSON (оси/стены/проёмы/спеки) → revit_calls/контракт RevitBimCore → gateway или headless; чистые Core-операции через RevitBimCore.Cli list/call; golden capture/compare. Use when parsing DWG drawings headlessly, building a Revit model from DWG data, or validating BIM contracts. НЕ брать для живой модели (скилл revitbridge-gateway), для записи в DWG (acc-core-headless-write) и для чтения текстов DWG (dwg-text-parsing).
---

# DwgParser pipeline — DWG → JSON → модель (headless)

Код: `D:\ПлагиныРевит\01-bim\DwgParser` (BimExtractor / RevitBimCore / RevitHeadless / tools).
Методология группы: `ProjectsPalns\01-bim\INDEX.md`. DwgParser — god-repo из пяти продуктов;
новых подпродуктов сверху не заводить (Q3), входы фиксируются здесь.

## Когда брать / когда НЕ брать

| Брать | Не брать |
|---|---|
| Нужны данные из DWG/DXF без открытия чертежа (оси, стены, проёмы, спеки, аннотации) | Живая модель у владельца → `revitbridge-gateway` |
| Строится Revit-модель из контрактa (K1-памятка, Korpus4, коровник M1) проверяемо и повторно | Запись/правка DWG → `acc-core-headless-write` (обратное направление) |
| Чистые валидации/расчёты Core без RevitAPI | Тексты/таблицы ради текста → `dwg-text-parsing` |

## Направления и входы

1. **Чтение DWG:** `BimExtractor/BimExtractor.Cli` — `bimextract <file.dwg|file.json> [--dump] [--dump-json] [-o out.json] [--config config.json] [--units-check]`.
   Выход — структурированный JSON (оси/стены/проёмы/спеки; единицы проверяются `--units-check`, масштаб планов подозрителен по умолчанию).
2. **JSON → вызовы Revit:** `tools/json_to_revit_calls.py` (+ `execute_revit_calls.py` для легаси-TCP контура)
   либо контракт-путь: `RevitBimCore/Projects/<Проект>/contract.json` → Core-операции → Infrastructure-адаптер.
   Живое применение — только через gateway (`revitbridge-gateway`), headless-проверка — RevitHeadless-тестом.
3. **Чистый Core по CLI:** `RevitBimCore.Cli.exe list` / `call <operation> <payload.json|->`
   (операции: ValidatePdePackage, ValidateStamp, CheckPackageCompleteness, GostSpecTables, GostSheetLayout, PlanCeilingGrid, ComputeHvacAero…).
   JSON в stdout, exit 0/2 — образец CLI-фасада для новых алгоритмов.
4. **Обратно в DWG:** AccCore (`run.bat`, команды в скилле `acc-core-headless-write`) — генерация/правка чертежей без GUI AutoCAD.

## Жёсткие правила (norm_rules)

- **Существование входа проверяй до работы:** `data/Кор-17-*.dwg`, `output/revit_calls.json` и т.п. в текущей
  рабочей копии могут отсутствовать (исторические пути `d:\Projects\...`). Нет источника — зафиксируй отсутствующий путь
  и задай вопрос владельцу; проёмы/стены не выдумывать.
- **Числа, а не «построилось»:** после прогона фиксируй counts (стены/уровни/проёмы), `managed_total` до/после,
  дубли ExternalId и сирот (проём без хост-стены). Повторный прогон — без дублей (идемпотентность).
- **Golden:** `tools/capture_golden.py` + `tools/golden_compare.py --fail-on-diff`; расхождение golden — сигнал бага, ожидания не подгонять.
- Слои: RevitAPI только в Infrastructure/Plugin; Core/Domain — чистый C# без RevitAPI. Транзакции — через хелпер, FailFast.
- Headless-тесты RevitHeadless запускаются при **закрытом** Revit (`DeployAddin=false`); живые MCP-вызовы — наоборот, только при открытом.

## Гейты

```powershell
# BimExtractor: сборка + тесты проекта (exe напрямую, не dotnet test для TUnit-сборок)
dotnet build BimExtractor\BimExtractor.sln
# RevitBimCore: verify скрипт репо
powershell -File RevitBimCore\verify.ps1
# Прогон headless (Revit закрыт):
RevitHeadless\bin\Debug.R24\RevitHeadless.exe --treenode-filter "/*/*/RevitBimCoreIntegrationTests/<TestName>"
```

Отчёт по задаче: входные пути (факт существования), counts до/после, exit-коды, `managed_total`, путь `.rvt` вне git.

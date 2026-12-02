---
name: evo-cloud-mcp
description: Cloud.ru Evolution (Evo) MCP — установка, вход через браузер, профиль agent, подключение к OpenCode, инструменты vm/vpc/disk/deploy, deploy_plan→deploy_apply, диагностика 403/404 и приостановленного договора. Use when deploying or managing Cloud.ru VMs from an agent.
---

# Evo Cloud MCP (Cloud.ru Evolution)

`evo` — CLI + MCP-сервер Cloud.ru Evolution. Даёт агенту управление
виртуальными машинами, VPC, дисками, образами и деплоем compose-проектов.
Работает от имени сервисного аккаунта Cloud.ru; ключ и проект хранятся в
профиле `agent`.

Официальная инструкция: <https://github.com/cloud-ru/evo-cmcp/blob/main/docs/agent-setup.md>
Документация по доступу: <https://github.com/cloud-ru/evo-cmcp/blob/main/docs/auth.md>

## 1. Установка и проверка

Windows-установщик кладёт бинарь в:

```text
C:\Users\<user>\AppData\Local\Programs\evo\evo.exe
```

Проверка:

```powershell
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" version
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" doctor --profile agent
```

Ожидаемо: `evo CMCP 1.9.2+`, IAM/Compute API доступны, профиль `agent`,
ключ принят, роль на проекте видна.

## 2. Вход — только человек в браузере

```powershell
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" login --for agent
```

- Команда открывает браузер на `127.0.0.1`.
- Человек выбирает **проект** и нажимает **«Выдать доступ»**.
- Ссылку входа не пересказывать, не открывать агентом, не отправлять в чат.
- Секрет ключа не показывается и не должен запрашиваться.
- Безопаснее запускать вход в браузере, которым не управляет агент
  (`--no-browser` печатает ссылку только в терминале человека).

После входа:

```powershell
& "$env:LOCALAPPDATA\Programs\evo\evo.exe" --profile agent whoami
```

Проверить: профиль, Key ID (маскированный), project_id, роли и срок ключа.

## 3. Подключение к OpenCode

OpenCode не входит в список клиентов `evo agent setup`, поэтому запись
добавляется вручную в глобальный конфиг:

```text
C:\Users\<user>\.config\opencode\opencode.json
```

Блок — внутри `mcp.servers` (не `mcp` напрямую):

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

После изменения конфига перезапустить OpenCode, если инструменты не
появились. В Code Mode инструменты вызываются как `tools.evo.*`.

Посмотреть запись для другого клиента:

```powershell
evo agent setup --client cursor --profile agent --print json
```

## 4. Основные MCP-инструменты

| Инструмент | Назначение |
|---|---|
| `whoami` | профиль, проект, роли, срок токена/ключа |
| `doctor` | конфиг, API, ключ, роли |
| `vm_list` | все VM проекта |
| `vm_get` | IP, интерфейсы, security groups |
| `vpc_list` / `list_subnets` | сети и подсети |
| `list_zones` / `list_flavors` / `image_list` | каталоги |
| `deploy_plan` | **read-only** план VM: flavor, образ, зона, диск, цена, `plan_id` |
| `deploy_apply` | создаёт VM по плану; **billable**, нужен `confirmed=true` |
| `deploy` | деплой compose-проекта на VM |
| `provision` | голая VM без приложения |
| `status` / `list` | локальное состояние деплоя |
| `logs` | `docker compose logs` с VM |
| `destroy` | удалить VM и данные; нужен `confirmed=true` |
| `open_ports` / `close_ports` | правила security group |
| `vm_start` / `vm_stop` / `vm_reboot` | питание VM |
| `vm_resize` | сменить flavor |

Полный список групп:

```powershell
evo tools list
evo agent_skill --group vm
```

## 5. Безопасный порядок деплоя

1. `whoami` — убедиться, что проект тот.
2. `vm_list` / `vpc_list` — проверить доступ.
3. `deploy_plan` — **только чтение**, показывает цену и `plan_id`.
4. Показать человеку план и стоимость.
5. Только после явного согласия — `deploy_apply({ plan_id, confirmed: true })`.
6. `vm_get`/`status` — проверить IP и состояние.
7. `destroy({ confirmed: true })` — только по команде человека.

`confirmed=true` — это согласие человека на платный ресурс. Агент не ставит
его сам и не обходит вопрос о цене.

## 6. Диагностика

### `AUTH_REQUIRED` / ключ не задан

```powershell
evo whoami --profile agent
```

Если профиля нет или ключ отозван — только повторный `evo login --for agent`
(нужен человек в браузере).

### `vm_list: 404 project ... is not visible to this key`

Проект не виден ключу. Проверить:

1. `whoami` — project_id и роль;
2. консоль Cloud.ru → проект → реквизиты: тот ли project_id;
3. сервисный аккаунт `evo-agent` добавлен именно в этот проект;
4. **баланс/договор** — при приостановленном договоре ресурсы проекта
   недоступны, даже с ролью администратора.

### `vpc_list: 403 PermissionDenied`

Ключ принят, но роли на VPC/проект нет. Выдать роль в Cloud.ru:
«Пользователи → Сервисные аккаунты → evo-agent → роли». Роль
`platform.project.admin` должна покрывать ресурсы проекта; если нет —
проверить, что ключ и проект из одной организации.

### Договор приостановлен

В консоли Cloud.ru может быть баннер:

> Договор приостановлен. Все ресурсы будут удалены через 30 дней.
> Пополните баланс или обратитесь в поддержку.

При балансе `0 ₽` создание VM невозможно. Это не ошибка evo и не проблема
ключа: сначала активировать договор/пополнить баланс.

## 7. Текущий контекст проекта (2026-12-02)

- Домен: `mep-bim-sollutions.ru`.
- Кабинет: `cabinet.mep-bim-sollutions.ru`.
- A-записи: `@`, `www`, `cabinet` → `95.163.244.138` (Reg.ru, ns1/ns2.reg.ru).
- Cloud.ru project_id: `1b269d6e-3139-44f1-bb82-e5b0b6420dcd`.
- Профиль: `agent`, роль `platform.project.admin` до 01.01.2027.
- Целевая VM: вариант 2 — 1 vCPU / 2 ГБ / 10 ГБ SSD.
- На 02.12.2026 договор Cloud.ru приостановлен, баланс `0 ₽`; `vm_list`
  отвечает 404, `vpc_list` — 403. До пополнения баланса деплой не выполнять.

## 8. Ресурсы для Django + Three.js

- Django 5.2 + gunicorn, 1 worker: ~80–120 МБ RSS; 2 worker: ~160–240 МБ.
- SQLite: почти ничего; PostgreSQL для десятков просмотров не нужен.
- Статика `ui` (Three.js): ~13,6 МБ; WhiteNoise отдаёт её без nginx.
- Caddy/Nginx: ~20–40 МБ.
- ASP.NET Cabinet.Web: ~100–150 МБ.
- ОС + запас: ~200–300 МБ.

Итог: 1 ГБ — впритык; **2 ГБ — рекомендуется**; 4 ГБ — запас. Если сайт
фактически только Three.js, статику можно отдавать напрямую Caddy/Nginx,
а Django оставить для лендинга/API — экономия ~100 МБ, но не критично.

## 9. Безопасность

- Не печатать Key Secret, IAM-токен и ссылку `evo login`.
- Не коммитить `%AppData%\evo`, `%LocalAppData%\evo`, `.evo/`, `.evo.yaml`
  с секретами.
- Не удалять `%LocalAppData%\evo\token-<profile>.json` вручную без причины:
  это кэш токена; при проблемах — `evo whoami`/повторный `login`.
- `deploy_apply`, `provision`, `destroy`, `vm_resize`, `open_ports` —
  платные/разрушающие операции: только после явного согласия человека.

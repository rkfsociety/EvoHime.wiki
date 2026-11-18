# API и инструменты

EvoHime не открывает HTTP- или WebSocket-порт для пользовательского интерфейса. Взаимодействие с ядром идёт через бинарный IPC-протокол `desktop-ipc-v1` (named pipe на Windows / Unix socket на Linux) либо через headless CLI `eva`.

## IPC-протокол `desktop-ipc-v1`

Каноническая схема: [`crates/desktop-ipc/proto/evohime.desktop.proto`](https://github.com/rkfsociety/EvoHime/blob/main/crates/desktop-ipc/proto/evohime.desktop.proto).

Основные группы команд и событий:
- **Сессия и replay:** `Ready` (включая `CoreInfo`), `ReplayGap`, `FullSnapshot`, переключение модели без перезапуска (`SelectModelRequest`), каталог моделей (`ModelCatalogRequest`).
- **Задачи и approvals:** запуск/остановка (`StopTask`), события прогресса и завершения (`task.completed` и др.), подтверждение опасных операций (`ResolveApproval`).
- **Планы и ревью:** `StartPlanReview`, `ClearPlanReviewHistory`, `RevisePlan`, `StopRevision`, `SaveRevisedPlan`.
- **Workflow:** `ListWorkflowTemplates`, `GetWorkflowDefinition`, `StartWorkflow` (с ключом идемпотентности), `GetWorkflowRun`, `CancelWorkflow`, `ListWorkflowEvents`.
- **Память:** `GetMemory`, `ListMemoryPending`, `GetMemoryConflicts`, `ConfirmMemory`, `RejectMemory`, `SupersedeMemory`, `ReviseMemoryCandidate`.
- **База данных:** кооперативная отмена бэкапа/восстановления (`CancelDatabaseOperation`).

## Headless CLI (`eva`)

Официальный консольный клиент `evohime-cli`:

- `eva doctor --json` — диагностика окружения и состояния Core;
- `eva run --json "<задача>"` — запуск разовой задачи с интерактивным подтверждением разрешений в TTY;
- `eva status <run-id> --json` — проверка статуса выполнения.

## Встроенные инструменты Core

Все инструменты выполняются внутри `evohime-core` с проверкой sandbox, permission policy, таймаутов, отмены и записи в durable journal / receipts. Канонические имена инструментов используют `snake_case`:

- **Файловая система (workspace-relative пути):**
  - `filesystem_list` — листинг каталога;
  - `filesystem_read` — чтение файла (возвращает `content_hash`, поддерживает `limit`/`offset`);
  - `filesystem_search` — поиск по содержимому (`query`, `path`, `glob`, `limit`, опционально `regex` при наличии `ripgrep`);
  - `filesystem_write` — запись файла (с `expected_hash` при перезаписи);
  - `filesystem_patch` — точечный патч существующего файла с проверкой `expected_hash`;
  - `filesystem_mkdir` — создание каталога;
  - `filesystem_stat` — метаданные пути.
- **Git:**
  - `git_status` — состояние рабочего дерева (`{}`);
  - `git_diff` — diff по указанному `path`;
  - `git_commit` — коммит изменений (`message`).
- **Процессы и shell:**
  - `process_run` / `shell_execute` — запуск команд в `cwd` внутри workspace с проверками egress/безопасности, таймаутом и ограничениями вывода.
- **Дополнительные контуры:** MCP-инструменты (`mcp_tool` в workflow/registry), память, исследование и дочерние задачи (`TypedChildTaskRequest`).

Подробные форматы вызовов и правила работы инструментов описаны в [`docs/agent-tool-playbook.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/agent-tool-playbook.md).

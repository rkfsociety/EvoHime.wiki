# Текущий статус и roadmap

По состоянию на **2026-11-18** EvoHime поставляется как локальный Windows desktop-клиент (`EvoHime-Setup.exe`) на базе Electron, Rust Core, SQLite и Windows supervisor. Подтверждённое состояние checkout фиксируется в [`docs/current-state.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/current-state.md).

## Реализовано в текущем продукте

- **Desktop-оболочка и транспорт:** Electron UI (`EvoHime.exe`), аутентифицированный named pipe `desktop-ipc-v1`, supervisor с Windows Job Object и recovery.
- **Ядро и хранение:** Rust Core (`evohime-core`), durable `EventJournal` на SQLite (доменные фасады и миграции `evohime-local-storage`), Context Budget Manager, receipts и execution ledger.
- **Модели и провайдеры:** LiteRouter, OpenAI-compatible API, OpenAI Responses API, Ollama (включая каталог и установку) и локальный Codex CLI; переключение модели без перезапуска Core.
- **Инструменты и workflow:** sandboxed файловые, Git и process/shell-инструменты, дедупликация мутаций, typed workflow runtime с идемпотентностью и общими approvals, планирование и ревью планов (`StartPlanReview`, `RevisePlan`, `SaveRevisedPlan`).
- **Модульное обновление и CLI:** `evohime-updater` / `evohime-transaction` с покомпонентными релизами и откатом, голосовой контур `evohime-listener`, официальный headless CLI `eva` (Windows и Linux).
- **Интеграции и расширения:** публичная read-only интеграция GitHub в настройках, триггеры событий (journal и `ReadDirectoryChangesW`), Hive / Queen интерфейс, контракты генерации/редактирования изображений, A2A remote-agent bridge (stage 1) и полный rustdoc gate для всех 22 пакетов workspace.

## Активная очередь и roadmap

Планы `01–179` закрыты и перенесены в каноническую документацию. В активном каталоге [`docs/plans/`](https://github.com/rkfsociety/EvoHime/tree/main/docs/plans) остаются направления `180–181`, `184–188` и `191–196`, включая:

- **План 180–181:** развитие outbound A2A-интеграции и полная Core-owned egress boundary;
- **План 193:** Agent Coordination, Loop Guards и Session Recall;
- **План 194:** Background Jobs Control Center как UI-проекция durable execution plane;
- **План 195:** Capability Extensions и Workflow Composition поверх существующих реестров и updater.

## Принцип обновления

Эта страница — обзорная выжимка. Детальный статус проверяется по [`docs/current-state.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/current-state.md), ближайший порядок работ — по [`docs/development-plan.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/development-plan.md), долгосрочные направления — по [`docs/roadmap.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/roadmap.md), а статус CI и релизов — по [`docs/release-evidence.md`](https://github.com/rkfsociety/EvoHime/blob/main/docs/release-evidence.md).

# EvoHime

**EvoHime** (короткое имя агента — **Ева**) — локальный Windows AI-агент. Приложение построено как Electron desktop-клиент с Rust Core, локальной базой SQLite и Windows supervisor. Для headless-сценариев и Linux также доступен CLI-клиент `eva` (`evohime-cli`).

## Быстрый старт

### Для пользователей (Windows 10 2004+ / Windows 11, x64)

1. Скачайте web-установщик [`EvoHime-Setup.exe`](https://github.com/rkfsociety/EvoHime/releases/download/installer/EvoHime-Setup.exe).
2. Установите приложение и запустите **EvoHime** с рабочего стола.
3. Выберите рабочую папку проекта, источник моделей (провайдера) и модель в настройках.

### Для разработчиков

```powershell
pwsh -File .\start-dev.ps1
```

Требуется **PowerShell 7+**, Rust MSVC toolchain и Node.js 22 LTS. Подробнее — на странице [[Быстрый старт и конфигурация]].

## Разделы Wiki

- [[Быстрый старт и конфигурация]] — установка, запуск из исходников, `eva` CLI, провайдеры и расположение данных.
- [[Архитектура]] — процессы (`EvoHime.exe`, `evohime-core.exe`, `evohime-supervisor.exe`), `desktop-ipc-v1`, SQLite и updater.
- [[API и инструменты]] — IPC-контракт `desktop-ipc-v1`, команды `eva` CLI и встроенные инструменты Core.
- [[Разработка]] — структура репозитория, команды проверки, rustdoc и правила изменения кода и протокола.
- [[Текущий статус и roadmap]] — подтверждённое состояние продукта, активные планы и направления развития.
- [[Безопасность]] — границы доверия, аутентификация pipe, DPAPI, approvals и модель угроз.

## Исходные документы в репозитории

- [README](https://github.com/rkfsociety/EvoHime/blob/main/README.md) — пользовательское описание и установка
- [AGENTS.md](https://github.com/rkfsociety/EvoHime/blob/main/AGENTS.md) — команды сборки, тестирования и инженерные правила
- [docs/README.md](https://github.com/rkfsociety/EvoHime/blob/main/docs/README.md) — карта документации
- [docs/current-state.md](https://github.com/rkfsociety/EvoHime/blob/main/docs/current-state.md) — подтверждённое состояние checkout
- [docs/architecture.md](https://github.com/rkfsociety/EvoHime/blob/main/docs/architecture.md) — канонический остов архитектуры
- [docs/development-plan.md](https://github.com/rkfsociety/EvoHime/blob/main/docs/development-plan.md) — исполняемый план работ
- [docs/roadmap.md](https://github.com/rkfsociety/EvoHime/blob/main/docs/roadmap.md) — долгосрочные направления

# EvoHime

EvoHime — браузерная платформа для AI-агентов. Пользователь работает через веб-интерфейс, сервер написан на Rust, данные хранятся в PostgreSQL.

## Быстрый старт

1. Установить локальные зависимости и применить миграции:

   ```powershell
   .\scripts\setup-local.ps1 -InstallPostgres -ApplyMigrations
   ```

2. Запустить локальный стек:

   ```powershell
   .\start-dev.ps1
   ```

3. Открыть [веб-интерфейс](http://localhost:5173) и проверить API по адресу `http://localhost:3000/health`.

## Разделы

- [[Быстрый старт и конфигурация]] — Windows, переменные окружения и LiteRouter.
- [[Архитектура]] — компоненты, поток задачи и WebSocket-протокол.
- [[API и инструменты]] — основные HTTP-маршруты и встроенные инструменты агента.
- [[Разработка]] — структура репозитория, команды и правила изменения протокола.
- [[Текущий статус и roadmap]] — реализованные этапы и оставшиеся задачи.
- [[Безопасность]] — границы доверия, permissions и локальная модель запуска.

## Исходные документы

- [README](https://github.com/rkfsociety/EvoHime/blob/main/README.md)
- [Current State](https://github.com/rkfsociety/EvoHime/blob/main/docs/current-state.md)
- [Architecture](https://github.com/rkfsociety/EvoHime/blob/main/docs/architecture.md)
- [Development Plan](https://github.com/rkfsociety/EvoHime/blob/main/docs/development-plan.md)
- [Roadmap](https://github.com/rkfsociety/EvoHime/blob/main/docs/roadmap.md)

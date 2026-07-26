# API и инструменты

Полный контракт доступен в работающем сервере по `/openapi.json` и в [репозитории](https://github.com/rkfsociety/EvoHime/blob/main/docs/openapi.json).

## Основные маршруты

| Группа | Маршруты |
| --- | --- |
| Система | `GET /health`, `GET /api/features`, `GET /openapi.json` |
| Сессии | `POST /api/sessions`, `GET /api/sessions/:id/history` |
| Workspace | `GET/PUT/POST /api/files/content`, `GET /api/files` |
| GitHub | `GET /api/github/pull-requests`, `GET /api/github/pull-requests/:number`, `POST /api/github/pull-requests` |
| Git | `GET /api/git/status`, `GET /api/git/diff`, `POST /api/git/commit`, `/pull`, `/push` |
| Permissions | `GET /api/permissions`, `/audit`, `/scopes`, `PUT /api/permissions/:permission` |
| Plugins и MCP | `GET /api/plugins`, `/catalog`, `POST /api/plugins/install`, `GET/PUT /api/mcp/servers` |
| Workers | `GET /api/worker/status`, `/jobs`, `POST /api/worker/jobs`, retry-маршрут для job |
| Memory | `GET /api/memory`, `/export`, `POST /api/memory/import`, `GET/PATCH/DELETE /api/memory/:id` |
| Metrics | `GET /api/metrics`, `/api/metrics/history`, `/metrics` |

## Встроенные инструменты

- `filesystem.read`, `filesystem.write`, `filesystem.patch`, `filesystem.search`;
- `shell.execute`;
- `git.status`, `git.diff`, `git.commit`, `git.pull`, `git.push`;
- `browser.open`, `browser.extract`;
- `browser.session.navigate`, `read`, `click`, `type`, `screenshot`, `close`;
- `mcp.call`, `memory.search`.

Каждый инструмент имеет JSON Schema, permission scope, timeout, cancellation, structured result и execution log.

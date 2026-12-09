# strigov-cc-plugins

Маркетплейс плагинов для **Claude Code** (cc — Claude Code edition).

## Установка маркетплейса

В Claude Code:

```
/plugin marketplace add strigov/strigov-cc-plugins
```

После добавления — просмотр и установка плагинов:

```
/plugin
```

## Обновление

Когда в маркетплейсе или плагине вышла новая версия:

```
/plugin marketplace update strigov-cc-plugins
/plugin update <plugin-name>@strigov-cc-plugins
```

Первая команда тянет свежий `marketplace.json` (актуализирует список и заявленные версии). Вторая — переустанавливает сам плагин из его репо.

Обновить всё установленное из всех маркетплейсов сразу:

```
/plugin marketplace update --all
/plugin update --all
```

## Плагины

### vassal-litigator-cc

[strigov/vassal-litigator-cc](https://github.com/strigov/vassal-litigator-cc) — Вассал-Литигатор, плагин для ведения судебных дел: intake материалов клиента, хронология, правовой анализ с Codex CLI.

```
/plugin install vassal-litigator-cc@strigov-cc-plugins
```

Форк [vassal-litigator](https://github.com/strigov/vassal-litigator) v0.5.4 (Cowork edition), адаптированный под нативную установку в Claude Code.

### superpowers-strigov-ver

[strigov/superpowers-strigov-ver](https://github.com/strigov/superpowers-strigov-ver) — multi-model dev-оркестратор для Claude Code с закреплённой моделью и effort на каждую роль. Sonnet оркестрирует, Opus пишет план и ревьюит код, Codex GPT-6 Astra ревьюит план и делает control review, GLM-5.3-Flash через ZCode CLI реализует фазы (fallback на Codex Luna, Sol для SECURITY/DATA_LOSS). Пайплайн запускается только вручную (`/dev`), discipline-скиллы остаются автоматическими.

```
/plugin install superpowers-strigov-ver@strigov-cc-plugins
```

Текущая опубликованная версия в marketplace: `0.16.1`.

### sudact

[strigov/sudact-mcp-rs](https://github.com/strigov/sudact-mcp-rs) — поиск судебной практики нижестоящих судов РФ на sudact.ru: поиск и чтение актов с открытыми ссылками, акты по номеру дела, выгрузка, честные выборки для подсчётов и поиск редких решений; скилл `sudact-stats`. MCP-сервер работает локально на вашем компьютере.

```
/plugin install sudact@strigov-cc-plugins
```

Текущая опубликованная версия в marketplace: `0.2.1`.

# NashDom Sync

NashDom Sync — ETL-приложение для переноса сведений о строительстве с портала наш.дом.рф в Битрикс24. Один запуск строит план и, если включена запись, добавляет отсутствующие группы компаний, компании с реквизитами и адресами, а также лиды по строительным объектам.

## Порядок работы

| Стадия в `run.json` | Что делает приложение | Артефакт |
| --- | --- | --- |
| `INITIALIZATION` | Создаёт каталог прогона, загружает настройки и настраивает журнал. | `run.json`, `nashdom_sync.log` после настройки логирования |
| `CRM_CONTEXT` | Получает коды полей и типы сущностей, справочники, существующие записи и менеджеров через шлюз либо загружает кеш в режиме без записи. | `crm_context.json` |
| `EXTRACT` | Через Selenium собирает объекты по регионам, сведения о застройщиках и группах компаний. Использует данные страницы (SSR), ответы XHR и запросы из контекста браузера. Нормализует и проверяет результат. | `extract_result.json` |
| `TRANSFORM` | Сопоставляет лиды и группы по ID источника, застройщиков по ИНН из реквизитов. Строит и проверяет план создания недостающих записей и связей. | `sync_plan.json` |
| `LOAD` | Последовательно выполняет план через шлюз. Подставляет CRM ID из предыдущих операций и блокирует зависимые операции при их сбое. | `load_result.json`, если стадия вернула результат |

[main.py](src/nashdom_sync/main.py) находит пути через `RuntimePaths`. [orchestrator.py](src/nashdom_sync/orchestrator.py) управляет стадиями, повторным созданием потерянной сессии браузера и сохранением результата. Контракты живут в [contracts/](src/nashdom_sync/contracts/). Разбор источника описан в [заметках по Extract](../../docs/nashdom-sync-data-extraction.md).

[ClientBitrixCRM](src/nashdom_sync/bitrix_crm/client.py) использует локальный HTTP API [шлюза](../../services/bitrix_gateway/README.md). Клиент передаёт `safe` для чтения и `never` для создания. Для списков он передаёт курсор Bitrix `next` как `start` следующего запроса до конца выдачи.

## Конфигурация

[`config/sync.toml`](../../config/sync.toml) задаёт `[logging]` и `[bitrix]` с адресом и тайм-аутом шлюза. [`config/sync.region_slugs.toml`](../../config/sync.region_slugs.toml) хранит коды, названия и slug регионов. Четыре обязательных файла прогона хранятся в `%PROGRAMDATA%\Universal\IntegrationPlatform`.

| Файл в ProgramData | Содержимое |
| --- | --- |
| `sync.browser.toml` | Браузер, драйвер, тайм-ауты и попытки запуска и восстановления сессии. |
| `sync.extract.toml` | Лимит объектов на регион, ожидание элементов и повторы навигации. |
| `sync.manager-region.toml` | Менеджер по умолчанию и назначения по кодам регионов. |
| `sync.execution.toml` | Флаг записи в Битрикс24. |

[SettingsProvider](src/nashdom_sync/providers/settings_provider/provider.py) объединяет настройки и отклоняет повторное определение одного ключа. Итог проверяется по [`SyncSettings`](src/nashdom_sync/contracts/settings.py). Список `extract.nashdom.regions` вычисляется из `region.assignment` и каталога slug. Назначение кода вне каталога вызывает ошибку, регионы без slug пропускаются.

Пример `sync.browser.toml` с путями относительно каталога платформы в ProgramData. Подставьте пути к совместимой паре Chrome и ChromeDriver. Если пути ещё находятся в `sync.paths.toml`, перенесите их в `sync.browser.toml`.

```toml
[browser]
headless = false
browser_path = "browser/chrome.exe"
driver_path = "browser/chromedriver.exe"
page_load_timeout_seconds = 120.0
script_timeout_seconds = 60.0
page_load_strategy = "eager"
disable_images = true
window_width = 1280
window_height = 720
launch_max_attempts = 3
launch_retry_delay_seconds = 10.0
extract_session_max_attempts = 2
extract_session_retry_delay_seconds = 10.0
```

Пример `sync.extract.toml`.

```toml
[extract.nashdom]
objects_to_parse_count = 20
element_wait_timeout_seconds = 60.0
navigation_max_attempts = 3
navigation_retry_delay_seconds = 10.0
```

Пример `sync.manager-region.toml`. Замените условные имена на ФИО сотрудников CRM и добавьте нужные коды из каталога.

```toml
[region]
default_assigned_by_name = "Фамилия Имя Отчество"

[region.assignment]
54 = "Фамилия Имя Отчество"
```

Пример `sync.execution.toml` для подготовки плана.

```toml
[execution]
load_enabled = false
```

## Запуск и диагностика

После [установки окружения](../../README.md#развёртывание) запустите `deploy\run-sync.cmd` из корня checkout. Этот же скрипт вызывается Планировщиком заданий Windows. Точка входа в dev-окружении — `uv run --no-sync nashdom-sync`.

- При `load_enabled = false` приложение завершает прогон после `TRANSFORM`. Для CRM-контекста оно читает `crm_context.json` из корня ProgramData, если файл присутствует. В качестве кеша можно использовать одноимённый артефакт совместимого прогона. Повреждённый или несовместимый кеш останавливает запуск. При отсутствии кеша контекст читается через шлюз. Extract в обоих случаях обращается к наш.дом.рф.
- При `load_enabled = true` приложение получает свежий CRM-контекст через шлюз и выполняет Load. При результате `FAILED` или `UNKNOWN` зависимые операции получают `BLOCKED`, независимые продолжаются. Если есть операции со статусом, отличным от `SUCCESS`, оркестратор сохраняет результат и завершает запуск ошибкой `LoadIncompleteError`. Успешные записи остаются в CRM. Перед повторным прогоном после частичного сбоя проверьте CRM, особенно операции с `UNKNOWN` и компании, у которых могло не создаться реквизитов с ИНН.

Каталог прогона находится в `%PROGRAMDATA%\Universal\IntegrationPlatform\nashdom_sync\<timestamp>[_N]`. Для диагностики начните с `run.json`, который содержит статус, последнюю стадию и тип ошибки. Затем откройте журнал и соответствующий артефакт. Снимки могут содержать данные CRM, поэтому передавайте их только по разрешённым каналам. Формат снимков описан в [run_artifacts](src/nashdom_sync/run_artifacts/README.md).

## Проверки

Из корня workspace в [dev-окружении](../../README.md#разработка).

```powershell
uv run --no-sync pytest apps/nashdom_sync -m "not bitrix_live and not nashdom_live and not browser"
uv run --no-sync pytest apps/nashdom_sync -m gateway_integration
```

`gateway_integration` поднимает локальный HTTP-шлюз с подменённым транспортом Bitrix. `browser` и `nashdom_live` проверяют реальный браузер и сайт. `bitrix_live` читает реальную CRM через явно заданный адрес шлюза. В эту группу входит опциональный экспорт лидов и компаний, который сохраняет данные локально. Эти проверки включаются отдельно.

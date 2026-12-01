# Bitrix Gateway

Bitrix Gateway — локальный FastAPI-сервис для вызова REST API Битрикс24. [NashDom Sync](../../apps/nashdom_sync/README.md) передаёт шлюзу метод, данные и политику повторов. Шлюз добавляет адрес webhook, ограничивает частоту запросов и возвращает нормализованный результат.

## Запуск и настройки

Подготовьте [серверное окружение](../../README.md#развёртывание) и настройки. [`config/gateway.toml`](../../config/gateway.toml) хранит параметры прослушивания, очереди, тайм-аутов, лимитов, повторов и логирования. Схема задана в [GatewaySettings и GatewaySecrets](src/bitrix_gateway/settings/models.py). Для подключения администратор предоставляет файл `%PROGRAMDATA%\Universal\IntegrationPlatform\bitrix.secrets.toml` с ключом `[bitrix].webhook_url`. Храните файл вне Git и ограничьте доступ к нему учётной записью службы и администраторами.

- `deploy\gateway-start.cmd` устанавливает и запускает службу `BitrixGateway` через WinSW, затем проверяет `/health`. `deploy\gateway-stop.cmd` останавливает службу. `deploy\gateway-uninstall.cmd` удаляет её. Для управления службой нужна консоль администратора.
- `deploy\run-gateway.cmd` запускает тот же сервис в консоли. Используйте один экземпляр на настроенном порту.
- Штатный адрес — `127.0.0.1:8765`. Локальный API принимает вызовы без собственной аутентификации. Сохраняйте привязку к loopback. При согласованном изменении порта обновите `[bitrix].gateway_url` в `config/sync.toml` и адрес проверки в `gateway-start.cmd`.

## HTTP API

| Маршрут | Поведение |
| --- | --- |
| `GET /health` | Возвращает `{"status":"ok","queue_size":0}`, где `queue_size` — текущий размер очереди. Проверка выполняется внутри шлюза без запроса в CRM. |
| `POST /call` | Принимает `method`, объект `payload` и обязательный `retry_policy` со значением `safe` или `never`. |

Пример тела `POST /call` для операции чтения.

```json
{"method":"profile","payload":{},"retry_policy":"safe"}
```

Ответ обработки имеет HTTP 200 и содержит `status`, `data`, `http_status`, `error_code`, `error_message` и `attempt_count`. `http_status` относится к ответу Битрикс24, а `data` при успехе содержит его JSON-объект целиком.

| Статус результата | Что означает |
| --- | --- |
| `success` | Битрикс24 вернул успешный HTTP-статус без ошибки API. |
| `failed` | Получена ошибка API либо попытки завершились без успеха и шлюз классифицировал исход как ошибку. |
| `unknown` | Для вызова с `never` исход не установлен. Это возможно после неоднозначного сбоя транспорта или ответа 5xx без известной ошибки лимита. |

HTTP 422 означает ошибку валидации запроса шлюзом, 503 — что очередь переполнена, 504 — что истекло время ожидания обработки, включая очередь. Задание, которое ещё ждёт в очереди после тайм-аута, worker пропустит. Уже начатый вызов может завершиться после HTTP 504. При `unknown` или потере ответа на запись сначала выясните, появилась ли запись в CRM. Схемы запроса и ответа находятся в [http_api/models.py](src/bitrix_gateway/http_api/models.py).

## Очередь, лимиты и тайм-ауты

[RequestDispatcher](src/bitrix_gateway/dispatch/dispatcher.py) принимает задания в очередь в памяти. Один worker последовательно передаёт их [RequestExecutor](src/bitrix_gateway/execution/executor.py), который управляет лимитами и вызывает HTTP-транспорт. Ожидающие задания при перезапуске теряются.

- `limits.min_interval` задаёт минимальный глобальный интервал между попытками. Ошибка `OPERATION_TIME_LIMIT` завершает текущий вызов и вводит паузу для метода, если известен будущий `operating_reset_at`.
- `safe` допускает повторы при `QUERY_LIMIT_EXCEEDED`, HTTP 5xx и ошибках транспорта до `execution.max_attempts` с задержкой `execution.retry_delay`. `never` ограничивает запрос одной попыткой.
- `bitrix.request_timeout` относится к запросу транспорта в Битрикс24, `http.request_timeout` — ко всему ожиданию результата в шлюзе. Клиент ETL отдельно задаёт свой тайм-аут в `config/sync.toml`.

## Журналы и проверки

Журнал процесса находится в `%PROGRAMDATA%\Universal\IntegrationPlatform\bitrix_gateway\<timestamp>[_N]\bitrix_gateway.log`. Вывод службы WinSW сохраняется в `deploy\logs`. В [репозиторном конфиге](../../config/gateway.toml) включён `logging.log_payloads`. Журнал при этом может содержать тела запросов и успешных ответов CRM. Учитывайте это при настройке доступа и передаче журналов.

Из корня workspace в [dev-окружении](../../README.md#разработка).

```powershell
uv run --no-sync pytest services/bitrix_gateway
uv run --no-sync pytest -m gateway_integration
```

Тесты шлюза проверяют HTTP API, очередь, лимиты, повторы и жизненный цикл. `gateway_integration` использует настоящий локальный HTTP-сервер с подменённым транспортом Битрикс24 и тестовыми настройками.

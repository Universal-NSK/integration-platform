# Integration Platform

Integration Platform переносит сведения о строящихся объектах, застройщиках и группах компаний с портала наш.дом.рф в Битрикс24. Синхронизация сверяет источник с CRM и создаёт отсутствующие записи. Существующие записи остаются без изменений.

## Компоненты

| Компонент | Назначение |
| --- | --- |
| [NashDom Sync](apps/nashdom_sync/README.md) | Разовый запуск ETL. Читает контекст CRM, собирает данные через Selenium, формирует и выполняет план загрузки. |
| [Bitrix Gateway](services/bitrix_gateway/README.md) | Постоянно работающий локальный HTTP-сервис. Передаёт запросы в REST API Битрикс24, управляет очередью, частотой и повторами. |
| [runtime_files](packages/runtime_files/) | Находит checkout по `.projectroot`, разрешает пути к настройкам и создаёт каталоги запусков. |
| [platform_logging](packages/platform_logging/README.md) | Настраивает структурированные журналы, ротацию и запись payload по настройке компонента. |

NashDom Sync получает данные наш.дом.рф через Chrome и обращается к Битрикс24 через Bitrix Gateway по адресу `http://127.0.0.1:8765`. Компоненты запускаются на одной машине и связаны HTTP-контрактом. Описание CRM-методов и схемы системы лежат в [docs](docs/). При изменении поведения сверяйте схемы с кодом и тестами.

## Конфигурация и данные

- [config/](config/) содержит общие настройки `gateway.toml`, `sync.toml` и каталог регионов `sync.region_slugs.toml`.
- `%PROGRAMDATA%\Universal\IntegrationPlatform` содержит эксплуатационные настройки обоих компонентов. На типовой машине это `C:\ProgramData\Universal\IntegrationPlatform`. Схемы файлов и режимы запуска описаны в README компонентов.
- В ProgramData сохраняются журналы шлюза и журналы с диагностическими JSON каждого прогона ETL. Эти файлы могут содержать данные CRM. Храните их вместе с эксплуатационными настройками вне Git.

## Развёртывание

Целевая среда проекта — Windows Server 2008 R2 SP1 и Python 3.8.x. Сервисы запускаются напрямую на сервере. Установка и запуск выполняются из checkout скриптами `.cmd` в `cmd.exe`. Шлюз работает как служба Windows под WinSW, а ETL запускает внешняя задача Планировщика заданий Windows. Установщику нужны Python и источник совместимых wheels. Для запуска также нужны настройки, WinSW из checkout и совместимая с сервером пара Chrome и ChromeDriver.

1. Из корня checkout выполните `deploy\install-runtime.cmd "C:\path\to\Python38\python.exe"`. Скрипт создаёт `.venv` и подключает исходники проекта из checkout.
2. Подготовьте конфигурацию обоих компонентов в ProgramData. Для первого прогона установите `execution.load_enabled = false` в `sync.execution.toml`.
3. Из консоли администратора выполните `deploy\gateway-start.cmd`. Скрипт устанавливает службу при необходимости, запускает её и проверяет `/health`.
4. Выполните `deploy\run-sync.cmd` и проверьте `run.json` и `sync_plan.json` в каталоге прогона. Для штатной записи в CRM включите `execution.load_enabled` и настройте внешнее задание на запуск этого же скрипта.

Учётная запись службы должна иметь доступ к конфигурации шлюза и его журналам. Учётной записи задачи нужны доступ к настройкам и браузеру, а также право записи в каталог запусков ETL. Подготовка окружений, требования к wheels и повторная установка описаны в [deploy/README.md](deploy/README.md). Актуальный полный пример браузерных настроек находится в [README NashDom Sync](apps/nashdom_sync/README.md#конфигурация).

## Разработка

На машине разработки используйте uv из корня workspace. Версия Python указана в [.python-version](.python-version), разрешённые зависимости закреплены в [uv.lock](uv.lock).

```powershell
uv sync --locked --all-packages --group dev
uv run --no-sync pytest -m "not bitrix_live and not nashdom_live and not browser"
uv run --no-sync ruff check .
uv run --no-sync pyright apps services packages
```

Этот набор pytest включает unit-тесты и интеграцию по локальному HTTP с подменой транспорта Битрикс24. На сервере используются `deploy\install-test.cmd` и `deploy\run-tests.cmd`. При изменении зависимостей обновите `uv.lock` и экспортируйте оба серверных requirements через `deploy\export-requirements.cmd`. Правила работы агента в репозитории описаны в [AGENTS.md](AGENTS.md).

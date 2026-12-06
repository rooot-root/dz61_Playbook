# Домашнее задание к занятию 2 «Работа с Playbook» Кошелев Дмитрий

## Подготовка к выполнению

1. * Необязательно. Изучите, что такое [ClickHouse](https://www.youtube.com/watch?v=fjTNS2zkeBs) и [Vector](https://www.youtube.com/watch?v=CgEhyffisLY).
2. Создайте свой публичный репозиторий на GitHub с произвольным именем или используйте старый.
3. Скачайте [Playbook](./playbook/) из репозитория с домашним заданием и перенесите его в свой репозиторий.
4. Подготовьте хосты в соответствии с группами из предподготовленного playbook.

## Основная часть

1. Подготовьте свой inventory-файл `prod.yml`.
2. Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает [vector](https://vector.dev). Конфигурация vector должна деплоиться через template файл jinja2. От вас не требуется использовать все возможности шаблонизатора, просто вставьте стандартный конфиг в template файл. Информация по шаблонам по [ссылке](https://www.dmosk.ru/instruktions.php?object=ansible-nginx-install). не забудьте сделать handler на перезапуск vector в случае изменения конфигурации!
3. При создании tasks рекомендую использовать модули: `get_url`, `template`, `unarchive`, `file`.
4. Tasks должны: скачать дистрибутив нужной версии, выполнить распаковку в выбранную директорию, установить vector.
5. Запустите `ansible-lint site.yml` и исправьте ошибки, если они есть.
6. Попробуйте запустить playbook на этом окружении с флагом `--check`.
7. Запустите playbook на `prod.yml` окружении с флагом `--diff`. Убедитесь, что изменения на системе произведены.
8. Повторно запустите playbook с флагом `--diff` и убедитесь, что playbook идемпотентен.
9. Подготовьте README.md-файл по своему playbook. В нём должно быть описано: что делает playbook, какие у него есть параметры и теги. Пример качественной документации ansible playbook по [ссылке](https://github.com/opensearch-project/ansible-playbook). Так же приложите скриншоты выполнения заданий №5-8
10. Готовый playbook выложите в свой репозиторий, поставьте тег `08-ansible-02-playbook` на фиксирующий коммит, в ответ предоставьте ссылку на него.

### РЕШЕНИЕ:

1. **Play 1 — ClickHouse:**
   - Добавляет официальный APT-репозиторий ClickHouse (`packages.clickhouse.com/deb`).
   - Устанавливает `clickhouse-client`, `clickhouse-server`, `clickhouse-common-static`.
   - Запускает сервис `clickhouse-server`.
   - Создаёт базу данных `logs`.

2. **Play 2 — Vector:**
   - Создаёт системного пользователя и группу `vector`.
   - Добавляет пользователя в группу `adm` (для чтения `/var/log/syslog`).
   - Скачивает архив Vector нужной версии (`get_url`).
   - Распаковывает в `/opt/vector` (`unarchive`, идемпотентно через `creates`).
   - Разворачивает конфиг из шаблона Jinja2 (`template`).
   - Создаёт systemd-юнит и запускает сервис.
   - Handler `Restart vector` перезапускает сервис при изменении конфига или юнита.

## Параметры

Все переменные — в `playbook/group_vars/clickhouse/vars.yml`:

| Переменная | Описание | Значение по умолчанию |
|---|---|---|
| `clickhouse_packages` | Список пакетов ClickHouse | `clickhouse-client`, `clickhouse-server`, `clickhouse-common-static` |
| `vector_version` | Версия Vector | `0.62.0` |
| `vector_archive_url` | URL архива Vector | `https://install.datadoghq.com/vector/...` |
| `vector_install_dir` | Директория установки Vector | `/opt/vector` |
| `vector_data_dir` | Директория данных Vector | `/var/lib/vector` |

## Запуск

```bash
ansible-playbook -i playbook/inventory/prod.yml playbook/site.yml
```

![Задание 1](./img/1.png);
![Задание 1](./img/2.png);
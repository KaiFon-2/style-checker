# Style Checker

Учебный модуль автоматической проверки стиля кода и форматирования проектов.

## Возможности

- рекурсивный поиск файлов Python, JavaScript, HTML и CSS;
- проверка синтаксиса Python;
- поиск длинных строк, табуляций, пробелов в конце строк и отсутствующего перевода строки;
- конфигурация через `.stylecheck.toml`;
- TXT- и JSON-отчёты;
- безопасный режим проверки без изменения исходников;
- ограниченный автофикс форматирования через `--fix`;
- интеграция с pre-commit и GitHub Actions.

## Быстрый запуск

```bash
python -m pip install -e .
python -m style_checker check demo_project --output report.txt
python -m style_checker check demo_project --format json --output report.json
python -m style_checker check demo_project --fix
```

Для запуска без установки из корня репозитория:

```bash
PYTHONPATH=src python -m style_checker check demo_project
```

Код завершения команды `check`: `0` — нарушений нет, `1` — найдены нарушения, `2` — ошибка параметров или пути.

## Конфигурация

Файл `.stylecheck.toml` позволяет задать максимальную длину строки, расширения и исключаемые каталоги. Пример находится в корне проекта.

## Структура

`src/style_checker` — переносимый модуль; `demo_project` — проект для демонстрации; `tests` — автоматические тесты; `docs` — материалы учебной практики.

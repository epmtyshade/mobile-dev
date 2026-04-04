# dartpedia

Учебный проект по Dart: консольное приложение для работы с Wikipedia.
Включает собственный парсер аргументов командной строки, клиент к MediaWiki API
и файловый логгер.

![Скриншот](image.png)

## Что внутри

Проект собран как монорепозиторий из трёх пакетов:

| Пакет | Назначение |
|---|---|
| `command_runner` | Разбор аргументов, команды, флаги, обработка ошибок |
| `wikipedia` | Модели и запросы к MediaWiki API |
| `cli` | Точка входа, команды `search` и `article`, логирование |

## Команды

```
dart bin/cli.dart search <термин>
dart bin/cli.dart search <термин> --im-feeling-lucky
dart bin/cli.dart article [заголовок]
dart bin/cli.dart help
```

- `search` — выводит список ссылок на статьи Wikipedia по поисковому запросу.
- `--im-feeling-lucky` — вместо списка печатает краткое содержание первой статьи.
- `article` — выводит текст статьи по точному заголовку (по умолчанию `cat`).
- `help` — справка по доступным командам.

## Запуск

Нужен Dart SDK 3.11 или новее.

```bash
cd dartpedia
dart pub get
dart run cli:cli search dart
```

Если нужна сборка в исполняемый файл:

```bash
dart compile exe cli/bin/cli.dart -o bin/cli.exe
```

## Структура

```
dartpedia/
├── pubspec.yaml              корневой workspace
├── cli/
│   ├── bin/cli.dart          точка входа
│   └── lib/src/
│       ├── commands/         search и article
│       └── logger.dart       запись логов в файл
├── command_runner/
│   └── lib/src/
│       ├── arguments.dart    Option, Flag, ArgResults
│       ├── command_runner_base.dart
│       ├── console.dart      ввод/вывод
│       └── help_command.dart
└── wikipedia/
    ├── lib/src/api/          запросы к MediaWiki
    └── lib/src/model/        Article, Summary, SearchResults
```

## Как устроено

**Разбор аргументов.** `CommandRunner.parse` проходит по списку аргументов,
отделяя команду от позиционного аргумента и опций. Флаги получают значение
`true`, у опций значение берётся следующим токеном. Ошибки разбора —
`ArgumentException` с указанием команды и проблемного токена.

**Работа с API.** Функции в `wikipedia/lib/src/api` делают запросы к
`en.wikipedia.org/w/api.php` через пакет `http` и разбирают JSON в модели.
Модели поддерживают `fromJson` и покрыты тестами на реальных ответах
API, которые лежат в `wikipedia/test/test_data`.

**Логирование.** `initFileLogger` создаёт `logs/<дата>_<имя>.txt` рядом с
проектом и пишет туда все записи уровня `Level.ALL`. Ошибки сети и разбора
JSON попадают в лог, пользователю выводится текст ошибки.

## Тесты

```bash
cd dartpedia
dart test
```

Тесты разбора моделей работают на сохранённых ответах API, поэтому сеть
для них не нужна.

## Материалы

Проект написан по книге **«Dart Apprentice»** (Kodeco) — главы про
асинхронность, работу с HTTP и построение CLI.

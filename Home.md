# Финансы — личный бюджет для macOS

Нативное приложение для учёта выплат и регулярных расходов: зарплата, аванс, отпускные и премии; квартира, гараж и коммуналка с правилами округления; подписки на сервисы; графики, средние значения и итоги по месяцам, кварталам и годам.

Данные хранятся локально в SwiftData. Сетевых запросов, аккаунтов и телеметрии нет.

![Обзор](https://raw.githubusercontent.com/fso13/household-finances-apple/main/Screenshots/dashboard.png)

## Быстрый старт

```bash
git clone https://github.com/fso13/household-finances-apple.git
cd household-finances-apple
./Scripts/package_app.sh
open "dist/Финансы.app"
```

Подробнее: [Установка и запуск](Getting-Started).

## Разделы

| Раздел | Что внутри |
|---|---|
| [Установка и запуск](Getting-Started) | Требования, сборка, первый запуск, Gatekeeper |
| [Архитектура](Architecture) | Модели, слои, данные, точки расширения |
| [Данные и бэкапы](Data-and-Backup) | Где лежит store, экспорт, восстановление |
| [Тестирование и CI](Testing-and-CI) | Тесты, линт, пайплайны, критерии качества |
| [Релизы](Releases) | Версионирование, чек-лист, подпись |
| [Roadmap](Roadmap) | Релизы, бэклог фич и техдолг |
| [FAQ и приватность](FAQ) | Частые вопросы, ограничения, данные |
| [Участие](Contributing) | Issues, коммиты, pull request |

## Статус

- **v1.0** — базовое приложение собрано и опубликовано.
- **v1.0.1** — в работе: тесты, обработка ошибок, CI, доступность.
- **v1.1** — следующий этап: бэкапы, импорт CSV, миграции и копейки.

Планы и приоритеты: [ROADMAP.md](https://github.com/fso13/household-finances-apple/blob/main/ROADMAP.md). Задачи: [Issues](https://github.com/fso13/household-finances-apple/issues). Сайт: [fso13.github.io/household-finances-apple](https://fso13.github.io/household-finances-apple/).

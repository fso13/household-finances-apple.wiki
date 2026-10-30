# Финансы — личный бюджет для macOS

Нативное приложение для учёта выплат и регулярных расходов: зарплата, аванс, отпускные и премии; квартира, гараж и коммуналка с правилами округления; подписки на сервисы; графики, средние значения и итоги по месяцам, кварталам и годам.

Данные хранятся локально в SwiftData. Сетевых запросов, аккаунтов и телеметрии нет.

![Обзор](https://raw.githubusercontent.com/fso13/household-finances-apple/main/Screenshots/dashboard.png)

## Быстрый старт

```bash
git clone https://github.com/fso13/household-finances-apple.git
cd household-finances-apple
swift test
./Scripts/package_app.sh
open "dist/Финансы.app"
```

Подробнее: [Установка и запуск](Getting-Started).

## Статус

- **v1.0.0** — базовое приложение.
- **v1.0.1** — ✅ модули, 57 тестов, ошибки, восстановление, undo, accessibility, CI.
- **v1.1** — ✅ JSON-бэкапы, автобэкапы, импорт CSV, валидация, копейки и миграция V1 → V2.
- **v1.2** — ✅ бюджеты, прогнозы, цели, уведомления и свои категории. Релиз 1.2.0.
- **v1.3** — ✅ статусы, частичная оплата, календарь, напоминания, окончание и история сумм. Релиз 1.3.0.
- **v1.4** — ✅ сравнение, диапазон, PDF, печать, дашборд и теги. Релиз 1.4.0.
- **v1.5** — ✅ правила, импорт CSV/OFX, menu bar, quick input и Shortcuts. Релиз 1.5.0.
- **v2.0** — ✅ desktop 2.0: CSV, категории, отчёты, DMG. iCloud исключён.
- **v2.1** — ✅ раздел «Квартира», XLSX и перенос запаса. Релиз 2.1.0.

Планы: [ROADMAP.md](https://github.com/fso13/household-finances-apple/blob/main/ROADMAP.md). Задачи: [Issues](https://github.com/fso13/household-finances-apple/issues). Сайт: [fso13.github.io/household-finances-apple](https://fso13.github.io/household-finances-apple/).

## Разделы

| Раздел | Что внутри |
|---|---|
| [Установка и запуск](Getting-Started) | Требования, сборка, первый запуск, Gatekeeper |
| [Архитектура](Architecture) | Модули, модели, данные, точки расширения |
| [Данные и бэкапы](Data-and-Backup) | Store, JSON-бэкапы, импорт CSV, восстановление |
| [Бюджеты](Budgets) | Лимиты по категориям и прогресс |
| [Цели](Goals) | Накопления, сроки и месячный взнос |
| [Свои категории](Custom-Categories) | Пользовательские категории расходов |
| [Тестирование и CI](Testing-and-CI) | 57 тестов, линт, пайплайны |
| [Релизы](Releases) | Версионирование, чек-лист, подпись |
| [Roadmap](Roadmap) | Релизы, бэклог фич и техдолг |
| [FAQ и приватность](FAQ) | Частые вопросы, ограничения, данные |
| [Участие](Contributing) | Issues, коммиты, pull request |

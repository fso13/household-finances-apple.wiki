# Архитектура

## Текущее состояние (v1.1)

Модульная структура реализована:

```
Sources/FinancesCore/
  Models/        модели, Budget, SavingsGoal, PaymentPeriod, ExpenseCategory + каталог
  Core/          деньги, статистика, бюджеты, цели, категории, платежи, ошибки, undo, сохранение
  Backup/        JSON-бэкап и автобэкапы
  ImportExport/  CSV-кодек и импорт
  Persistence/   SchemaV1 и план миграций

Sources/FinancesUI/
  App/           RootView, AppState, ErrorCenter, RecoveryView
  Navigation/    AppRoute
  Design/        цвета/иконки моделей
  Data/          срезы для бубликов
  Export/        CSV/JSON-панели
  Debug/         snapshot-раннер (#if DEBUG)
  Views/         экраны, бюджеты, цели, категории, компоненты

Sources/FinancesLegacy/
  LegacyModels (V1, деньги в Double)
  LegacyMigration (одноразовый перенос в V2)

Sources/FinancesApp/
  FinancesApp, AppBootstrap (composition root)
```

## Целевая архитектура (v1.1+)

```
FinancesCore
  Models/            SwiftData-модели, версии схемы, миграции
  Money/             копейки/Decimal, валюта, форматирование
  Rules/             округления, периодичность, расписание
  Stats/             агрегаты, средние, прогнозы
  ImportExport/      CSV, JSON, выписки
  Persistence/       ModelContainer, бэкапы, восстановление

FinancesUI
  DesignSystem/      карточки, KPI, бейджи, графики, легенды
  Screens/           обзор, доходы, расходы, платежи, подписки, аналитика
  ViewModels/        подготовка данных и фильтров
  Accessibility/     labels, descriptors, фокус

FinancesApp
  composition root, команды меню, deep links, сцены

FinancesUI/Debug
  snapshot-раннер (DEBUG-only)
```

Правила:

- Core не импортирует SwiftUI/AppKit.
- UI не считает бизнес-метрики в `body`.
- Даты и деньги передаются через инъекцию, а не берутся из `Date()` внутри моделей.
- Тестовые и dev-инструменты не попадают в release.
- Любая миграция схемы имеет тест «было → стало → данные совпадают».

## Модели

- `IncomeEntry` — выплата: сумма, дата, тип, работодатель, комментарий.
- `ExpenseEntry` — фактический расход: сумма, дата, категория, комментарий.
- `RecurringPayment` — шаблон регулярного платежа: база, округление, периодичность, день платежа.
- `Subscription` — подписка: название, сумма, цикл, дата старта, иконка, цвет.

Перечисления: `IncomeType`, `ExpenseCategory`, `RoundingRule`, `PaymentFrequency`, `SubscriptionCycle`, `TintColor`.

## Поток данных

```
SwiftData store → @Query → View → фильтры/агрегаты → Charts/Table
                                      ↑
                              Stats / правила
```

В v1.0 агрегаты считаются во вью. В v1.2 появятся ViewModels и предикаты `FetchDescriptor`, в v1.4 — кэш агрегатов.

## Ключевые решения

- **Локальность:** без сети и аккаунтов; синхронизация — только opt-in в v2.0.
- **SwiftData:** минимум кода, но нужна дисциплина миграций.
- **Swift Charts:** нативные графики, `SectorMark` для бубликов.
- **Рубли:** валюта зафиксирована до перехода на копейки и мультивалютность.
- **Ad-hoc:** нет Developer ID, нотация отложена.

## Точки расширения

- `Clock` для тестируемого времени.
- `CSVCodec`/`BackupCodec` для импорта-экспорта.
- `RecurringRule` для единого расписания платежей и подписок.
- `AnalyticsService` для кэшируемых агрегатов.

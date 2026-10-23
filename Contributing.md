# Участие в проекте

## Issues

- Один issue — одна проверяемая задача.
- Указывайте сценарий, ожидаемое поведение и критерии готовности.
- Используйте labels `type:*`, `area:*`, `priority:*`.
- Привязывайте issue к milestone релиза.

## Ветки

```
feat/short-description
fix/short-description
chore/short-description
docs/short-description
```

## Коммиты

Conventional Commits:

```
feat: add CSV import wizard
fix: prevent duplicate recurring payments
chore: split FinancesCore target
docs: update roadmap
```

В теле коммита указывайте issue: `Refs #16`, `Closes #16`.

## Pull request

- [ ] `swift build` проходит.
- [ ] `swift test` проходит (после появления тестов).
- [ ] `Scripts/lint.sh` проходит (после появления).
- [ ] Обновлены README/ROADMAP/CHANGELOG при необходимости.
- [ ] Проверены светлая и тёмная темы.
- [ ] Нет новых внешних зависимостей без обсуждения.

## Стиль кода

- Swift 6, язык проекта — Swift 5 mode для совместимости.
- Бизнес-логика — в `FinancesCore`, без SwiftUI/AppKit.
- Деньги — целые копейки/Decimal, не `Double`.
- Даты — через `Clock`/`Calendar`, не `Date()` внутри моделей.
- Ошибки — через `AppError`, не `try?` в пользовательских сценариях.

## Тесты

- Новый расчёт — unit-тест.
- Новый экран — snapshot или smoke-сценарий.
- Миграция — тест на копии store.

## Документация

- README — пользовательский обзор.
- ROADMAP — планы и техдолг.
- Wiki — детали архитектуры, данных и процессов.

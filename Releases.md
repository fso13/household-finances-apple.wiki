# Релизы

## Версионирование

SemVer: `MAJOR.MINOR.PATCH`, build-номер увеличивается отдельно.

- `1.0.0` — первый публичный релиз;
- `1.0.1` — модули, тесты, ошибки, recovery, undo, CI;
- `1.2.0` — бюджеты, прогнозы, цели, уведомления и пользовательские категории.
- `2.0.0-beta.1` (pre-release) — CSV-маппинг, автосоздание категорий, запоминание настроек, отчёты по расписанию.
- `1.5.0` — правила категоризации, импорт CSV/OFX, menu bar, quick input и Shortcuts.
- `1.4.0` — сравнение периодов, диапазон, PDF, печать, дашборд и теги.
- `1.3.0` — статусы, частичная оплата, календарь, напоминания, окончание и история сумм.
- `1.1.0` — JSON-бэкапы, автобэкапы, импорт CSV, валидация, копейки и миграция V2.

Версия попадает в `Info.plist` при упаковке. До автоматизации (issue #10) значения задаются в `Scripts/Info.plist`.

## Локальная сборка

```bash
./Scripts/package_app.sh
ditto -c -k --norsrc --noextattr --keepParent   "dist/Финансы.app" "dist/Финансы.zip"
```

## Чек-лист релиза

- [ ] `swift build` и `swift test` проходят.
- [ ] Обновлён `CHANGELOG.md`.
- [ ] Проверены все экраны в светлой и тёмной теме.
- [ ] Проверен первый запуск (онбординг).
- [ ] Проверен демо-набор.
- [ ] Собран `.app` и zip.
- [ ] Создан git-тег и GitHub Release.
- [ ] В релизном тексте перечислены изменения и ограничения.

## Подпись

Сейчас используется **ad-hoc** подпись:

```bash
codesign --force --deep --sign - "dist/Финансы.app"
```

У проекта нет Developer ID. Нотаризация и hardened runtime отложены до появления Apple Developer Account (issue #19). Gatekeeper может требовать «Открыть» через контекстное меню.

## Будущий пайплайн

`release.yml` по тегу `v*`:

1. собирает release;
2. упаковывает `.app` и zip;
3. создаёт GitHub Release;
4. прикладывает артефакты;
5. (позже) подписывает и нотаризует.

## Ссылки

- [GitHub Releases](https://github.com/fso13/household-finances-apple/releases)
- [CHANGELOG](https://github.com/fso13/household-finances-apple/blob/main/CHANGELOG.md)

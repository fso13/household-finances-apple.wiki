# Установка и запуск

## Требования

- macOS 14 или новее;
- Xcode 16+ / Swift 6 (проверено на macOS 27, Xcode 27, Swift 6.4);
- интернет не нужен: зависимостей нет.

## Сборка из исходников

```bash
git clone https://github.com/fso13/household-finances-apple.git
cd household-finances-apple

# debug-сборка
swift build

# release + .app с иконкой и Info.plist
./Scripts/package_app.sh
open "dist/Финансы.app"
```

Скрипт `Scripts/package_app.sh` собирает release, копирует бинарь в `dist/Финансы.app`, добавляет `Info.plist` и `AppIcon.icns`, затем подписывает бандл ad-hoc.

## Запуск из Xcode

1. Открыть `Package.swift`.
2. Выбрать схему `Finances`.
3. Запустить на «My Mac».

## Первый запуск

Приложение предложит:

- **Загрузить демо-данные** — 24 месяца выплат, платежей и подписок;
- **Начать с нуля** — пустая база.

Демо-данные можно перезагрузить или удалить в «Настройках».

## Демо-режим для разработки

В debug-сборке доступны служебные аргументы:

```bash
open "dist/Финансы.app" --args --demo --route=analytics
```

В release-сборке эти аргументы отключены (см. задачу #3).

## Gatekeeper и подпись

У проекта пока нет Apple Developer ID, поэтому бандл подписан **ad-hoc**. При переносе на другой Mac macOS может показать предупреждение:

- правый клик по приложению → «Открыть»;
- либо `xattr -dr com.apple.quarantine "Финансы.app"` для локально собранной копии.

Нотаризация и Developer ID запланированы, но заблокированы отсутствием аккаунта (issue #19).

## Где данные

```
~/Library/Application Support/Finances/Finances.store
```

Подробнее: [Данные и бэкапы](Data-and-Backup).

## Если что-то не запускается

- Проверить `swift build` без `open`: ошибка компиляции будет видна в терминале.
- Проверить, что Xcode command line tools указывают на нужный Xcode: `xcode-select -p`.
- Удалить `dist/Финансы.app` и пересобрать.
- Если повреждён store — см. [Data-and-Backup](Data-and-Backup), раздел «Восстановление».

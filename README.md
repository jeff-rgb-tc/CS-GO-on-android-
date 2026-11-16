# CS:GO Mobile — Android launcher prototype

Первый этап проекта: Android-приложение для выбора существующей папки CS:GO через Storage Access Framework (SAF) и безопасной проверки структуры установки.

## Что уже реализовано

- Выбор папки через системный Android-пикер (`ACTION_OPEN_DOCUMENT_TREE`).
- Сохранение постоянного разрешения на чтение выбранной папки.
- Повторное открытие ранее выбранной папки после перезапуска.
- Проверка `csgo.exe`, `csgo/gameinfo.txt`, VPK-архивов, `bin/engine.dll`, `csgo_gc/csgo_gc.dll`.
- Приложение только читает игровые файлы: не копирует, не перемещает и не изменяет их.
- Экран диагностики с найденными и отсутствующими компонентами.
- GitHub Actions workflow для сборки Debug APK.

## Важно

Это пока не порт Source Engine и не запускает CS:GO. Это рабочая основа Android-лаунчера и проверки файлов. Запуск x86 Windows-версии на ARM64, графический слой, управление и интеграция GC — отдельные последующие задачи.

Приложение не включает файлы игры Valve, Steam API или сторонние игровые библиотеки.

## Сборка локально

Требуется Android Studio с JDK 17 и Android SDK.

Открой проект в Android Studio и дождись синхронизации Gradle. Затем выбери **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Или из корня проекта, если Gradle установлен:

```bash
gradle assembleDebug
```

Результат:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Сборка через GitHub

1. Создай пустой GitHub repository, например `CSGOMobile`.
2. Распакуй архив и загрузи всё содержимое в корень репозитория.
3. Открой вкладку **Actions** и разреши запуск GitHub Actions, если GitHub попросит.
4. Запусти workflow **Android Debug APK** (или отправь commit в `main`).
5. После успешной сборки открой завершённый запуск workflow и скачай artifact `CSGOMobile-debug-apk`.

Workflow использует GitHub-hosted runner и собирает только наш APK. Игровые файлы для сборки не нужны.

## Структура

```text
CSGOMobile/
├── .github/workflows/android.yml
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/csgomobile/MainActivity.kt
│       └── res/values/strings.xml
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts
```

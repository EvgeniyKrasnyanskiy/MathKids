# План настройки релизов для MathKids

Добавление системы контроля релизов (CHANGELOG.md, Git-теги) и публикация первого стабильного релиза `v1.0.0` с бинарным ассетом (APK) на GitHub.

## Предлагаемые изменения

### 1. Создание CHANGELOG.md [NEW]
- Создать [CHANGELOG.md](file:///h:/MathKids/CHANGELOG.md) в корне проекта с описанием изменений версии `v1.0.0`.

### 2. Подготовка установочного файла
- Скопировать файл `Umnoshayka.apk` из `h:\Tele2_Maxi_Plus` в `h:\MathKids`.

### 3. Публикация релиза на GitHub
- Создать локальный тег `v1.0.0` и отправить его на GitHub.
- Создать релиз на GitHub с помощью `gh release create v1.0.0 .\Umnoshayka.apk --title "v1.0.0" --notes-file CHANGELOG.md` (или с указанием описания).

## Верификация
- Проверить наличие релиза и прикрепленного APK-файла на странице GitHub: https://github.com/EvgeniyKrasnyanskiy/MathKids/releases.

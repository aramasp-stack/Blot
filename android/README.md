# Բլոտ — счётчик для базар блота (Android)

## Как собрать и установить
1. Распакуйте архив. В Android Studio выберите File → Open → папку `BazarBlot` и подождите, пока закончится Gradle Sync (внизу справа). При первом запуске это может занять несколько минут.
2. Если Studio предложит обновить Gradle/AGP (Upgrade Assistant), можно согласиться.
3. Подключите телефон кабелем (на телефоне должна быть включена «Отладка по USB») и нажмите зелёную кнопку ▶ Run.
   Или соберите файл: Build → Build App Bundle(s) / APK(s) → Build APK(s). Готовый APK лежит в `app/build/outputs/apk/debug/app-debug.apk`, его можно отправить на любой телефон.

Работает на Android 5.0 и новее, интернет не нужен.

## Где что менять
- Лист, клавиатура и логика: `app/src/main/assets/index.html`
- Рукописный шрифт: `app/src/main/assets/Caveat.ttf`
- Название под иконкой: `app/src/main/res/values/strings.xml`
- Иконка: `app/src/main/res/mipmap-*/ic_launcher.png`
- Версия: `versionCode` / `versionName` в `app/build.gradle`

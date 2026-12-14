# TG WS Proxy для Android

<img src="app/src/main/res/drawable-nodpi/tg_launcher_logo.png" width="72" align="right" alt="Иконка TG WS Proxy" />

**LImpaR Fork** — пересборка [Android-версии TG WS Proxy от amurcanov](https://github.com/amurcanov/tg-ws-proxy-android), которая была отправлена в архив. Это локальный MTProto-прокси для Telegram. В этой сборке исправлены проблемы с подключением на некоторых мобильных сетях и добавлен автоматический перезапуск прокси при смене сети.

[Скачать APK](../../releases/latest) · [Инструкция по сборке](BUILD.md) · [Сообщить об ошибке](../../issues/new)

## Установка

1. Скачайте универсальный APK для ARM64 и ARMv7 со [страницы релизов](../../releases). Там же будут выходить новые версии.
2. Установите приложение и запустите прокси на вкладке **«Прокси»**.
3. Нажмите **«Применить в Telegram»** и подтвердите подключение в Telegram.

Если защищённое соединение с Cloudflare не устанавливается на мобильной сети, остановите прокси, включите **Cloudflare CDN** и **«Cloudflare через HTTP (порт 80)»**, затем запустите его снова. В этом режиме соединение с Cloudflare идёт без TLS.

Справка и отчёт об ошибках доступны во вкладке **«Информация»**. Также есть [видео по исходной Android-версии](https://youtu.be/RP4RwyEHpwc).

## Лицензия

[GNU GPL v3](LICENSE). В основе Android-версии [TG WS Proxy от Flowseal](https://github.com/Flowseal/tg-ws-proxy), распространяемый по [MIT](LICENSE-FLOWSEAL).

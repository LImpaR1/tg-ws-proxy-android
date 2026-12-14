# Сборка TG WS Proxy для Android

Для версии 0.1 использовались JDK 21, Gradle 9.6.0, Android SDK Platform 35, Android NDK 29.0.14206865 и Rust 1.94.1. Установите Android SDK и задайте `JAVA_HOME` и `ANDROID_HOME`.

## APK

Репозиторий содержит исходники Kotlin и Rust, а также собранные библиотеки ARM64 и ARMv7. Если меняли только интерфейс, можно сразу собрать APK.

На Windows из корня проекта:

```powershell
.\gradlew.bat :app:assembleUniversalDebug
.\gradlew.bat :app:assembleUniversalRelease
```

Для других систем можно запустить те же задачи через установленный Gradle 9.6.0. APK находится в `app/build/outputs/apk/universal/`. Для распространения подпишите release APK своим ключом через Android Studio или `apksigner`. Для следующих версий того же приложения используется тот же ключ подписи.

## Нативный движок

На Windows с установленными Rust и NDK можно использовать `build_so.bat`. Для ручной сборки задайте `ANDROID_NDK_HOME` с путём к NDK и запустите команды из корня проекта:

```bash
rustup target add aarch64-linux-android armv7-linux-androideabi
cargo install cargo-ndk --locked
export RUSTFLAGS="-Clink-arg=-Wl,-z,max-page-size=16384"
cargo ndk -t arm64-v8a -p 24 -o app/src/main/jniLibs build --locked --release
cargo ndk -t armeabi-v7a -p 21 -o app/src/main/jniLibs build --locked --release
```

## Настройки сборки

Для закрытого репозитория кнопка **«Релизы на GitHub»** открывает страницу релизов в браузере. Если репозиторий станет публичным, автоматическую проверку можно включить параметром Gradle `-PpublicUpdateChecks=true`.

Кнопка **«Поддержать развитие»** скрыта по умолчанию. Её можно включить параметром Gradle `-PshowSupportButton=true`.

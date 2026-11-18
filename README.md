# Koluva Book para Android

App Android para dueños de negocios. Se conecta a `https://koluva.com/book/dashboard`; la reserva pública sigue disponible desde la web, sin cuenta y sin instalar nada. El contenido de la app se actualiza desde Koluva.com y requiere conexión. Por ahora no se desarrolla app nativa para iOS.

## Compilar

Requiere Node.js 24, Java 21 y Android SDK 36. Ejecuta `npm ci`, luego `npm run android:add` una vez para generar el proyecto nativo. Usa `npm run android:sync` para sincronizar y `npm run android:debug` para compilar un APK local de depuración.

El APK debug queda en `android/app/build/outputs/apk/debug/app-debug.apk`. No es el instalador oficial de distribución.

## Releases oficiales

El workflow `.github/workflows/android-release.yml` compila y publica `KoluvaBook-Android.apk` al crear una etiqueta `book-v*`. Antes de crear la primera etiqueta, configura en GitHub Actions los secretos `BOOK_ANDROID_KEYSTORE_BASE64`, `BOOK_ANDROID_STORE_PASSWORD`, `BOOK_ANDROID_KEY_ALIAS` y `BOOK_ANDROID_KEY_PASSWORD`. La clave de firma debe ser única, estar respaldada fuera del repositorio y conservarse para todas las actualizaciones. Nunca subas el `.jks` al repo.

Después de publicar una release, la descarga estable es `https://github.com/koluvacorp/koluva-book-releases/releases/latest/download/KoluvaBook-Android.apk`.

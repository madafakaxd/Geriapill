# GeriaPill — cómo obtener el APK

La app está en `www/index.html` (todas las pantallas). La carpeta `android/` es el proyecto Android listo.

## Opción A: Android Studio (en tu computadora)
1. Instala Node.js y Android Studio.
2. En esta carpeta: `npm install` y luego `npx cap sync android`
3. Abre la carpeta `android/` en Android Studio.
4. Menú **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`. Pásalo al celular e instálalo.

## Opción B: sin instalar nada (GitHub)
1. Crea un repositorio en github.com y sube todo el contenido de esta carpeta.
2. Ve a la pestaña **Actions**: se ejecuta "Construir APK" solo.
3. Al terminar (~5 min), descarga **GeriaPill-apk** desde la ejecución.

## Si cambias el diseño
Edita `www/index.html` y vuelve a ejecutar `npx cap sync android`.

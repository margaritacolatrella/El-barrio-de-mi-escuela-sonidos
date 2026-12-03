# El barrio de mi escuela — versión con sonidos

Juego web HTML5 ambientado en Villa Celina. Esta versión se conserva en un repositorio independiente de la versión Godot.

## Archivo fuente necesario

El repositorio necesita el ZIP original con el juego. En GitHub, elegí **Add file → Upload files**, subí el ZIP original y cambiale el nombre a:

`game-source.zip`

Dejá el archivo en la raíz del repositorio y confirmá el cambio con **Commit changes**.

## Publicación web

Una vez subido `game-source.zip`, GitHub Actions lo descomprime y publica el juego con GitHub Pages. En **Settings → Pages → Build and deployment**, elegí **GitHub Actions** como Source.

## Generar APK para Android

Al subir o actualizar `game-source.zip`, se inicia automáticamente **Build Android APK**. También se puede iniciar manualmente desde **Actions → Build Android APK → Run workflow**.

Cuando termine correctamente:
1. Abrí la ejecución de **Build Android APK**.
2. Bajá el artefacto `El-barrio-de-mi-escuela-Sonidos-Android-APK`.
3. Descomprimí el ZIP del artefacto: dentro estará `app-debug.apk`.

La APK es una compilación de depuración para instalar y probar en Android.

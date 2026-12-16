# Preparación Pruebas Saber

Aplicación web para simulacros táctiles de Ciencias Naturales de grado 11 y contenedor Android WebView. Autor: **Cristian David Ayazo**.

## Estado del proyecto

Este repositorio reúne la versión web actual y el proyecto Android que la carga desde `app/src/main/assets/index.html`.

- Simulacro seleccionable: Biología (29), Química (29) o combinado (58).
- Respuesta táctil por equipos; respuestas y equipos se guardan en el almacenamiento local del navegador/dispositivo.
- Paletas Océano, Bosque y Coral; modo claro/oscuro; retroalimentación visual para respuesta correcta/incorrecta.
- El lector de tarjetas no está implementado.
- **Contenido en revisión:** preguntas y visualizaciones son material de prototipo. No se debe presentar como examen oficial ni banco curricular validado. Las visualizaciones marcadas como ilustrativas no son datos experimentales.
- No hay sincronización en red entre dispositivos.

## Estructura

```text
app/                       Proyecto Android WebView
  src/main/AndroidManifest.xml
  src/main/java/co/edu/preparacionsaber/MainActivity.java
  src/main/assets/index.html  Web app incluida en Android
web/index.html              Copia autónoma de la web
.github/workflows/android.yml  Compilación automática de APK debug
```

## Probar la versión web

Abre `web/index.html` en un navegador moderno. Para una prueba local más estable, sirve la carpeta `web` desde un servidor HTTP. Los datos quedan en el almacenamiento local de ese navegador.

## Generar APK en GitHub Actions

El workflow `.github/workflows/android.yml` compila un APK de depuración al hacer `push`, abrir un `pull request` o ejecutar manualmente `Build Android APK` desde la pestaña **Actions**. Al finalizar, descarga el artefacto `preparacion-pruebas-saber-debug-apk`.

El APK `debug` sirve para pruebas e instalación controlada. Para publicar o distribuir formalmente, genera una compilación **release firmada** desde Android Studio y protege la clave de firma; nunca subas keystores, contraseñas ni secretos al repositorio.

### Requisitos para compilar localmente

- Android Studio con Android SDK Platform 35 y Build Tools 35.0.0.
- JDK 17.
- Android Gradle Plugin 8.7.3 y Gradle 8.9.

En Android Studio: **Open** esta carpeta → sincroniza Gradle → **Build > Build Bundle(s) / APK(s) > Build APK(s)**. El resultado debug queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Subirlo a GitHub

1. Crea un repositorio vacío en GitHub.
2. Sube el contenido de esta carpeta (incluida `.github/workflows`) usando la interfaz web o Git.
3. Abre **Actions** y espera la ejecución del workflow; luego descarga el APK desde **Artifacts**.

## Atribución y licencia

Autoría indicada por solicitud del usuario: Cristian David Ayazo. No se incluye una licencia de reutilización; agrega una solo si el titular de derechos decide los términos.

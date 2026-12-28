# MODO GUARDIA

Autor y propietario: **CarlosPB**. Esta identificación es permanente: no eliminar
(`BuildConfig.AUTHOR`, Ajustes → Acerca de, este archivo y el README).

## Identidad del proyecto

Autor y propietario: **CarlosPB**. El repositorio público pertenece a `carloospb`.
La configuración local de Git, las credenciales de despliegue y los identificadores del proveedor
se mantienen fuera del repositorio. Antes de publicar una APK o enviar cambios, pedir confirmación.
El identificador Android es `es.carlospb.modoguardia`.

## Qué es

App Android para personas de guardia: mientras **Modo Guardia** está activo, una notificación
que cumpla una regla (app, WhatsApp, grupo de WhatsApp, palabras clave) o una llamada entrante
dispara una alarma potente y persistente que suena hasta que el usuario pulsa **DETENER ALARMA**.

Prioridad: **FIABILIDAD > SIMPLICIDAD > DISEÑO**.

## Reglas para Claude Code

1. Solo APIs públicas de Android. Nada de `@hide`, reflexión, bases de datos de WhatsApp ni
   accesibilidad para leer contenido.
2. Ninguna funcionalidad falsa: cada botón y cada estado visible tiene implementación real y
   comprueba el estado real del sistema.
3. Si Android limita algo, se dice en la interfaz (ver `docs/LIMITACIONES.md`), no se disimula.
4. `INTERNET` solo para el actualizador (`update/Updater.kt`): leer `modoguardia-version.json` y
   descargar la APK de carlospb.es. Ningún dato del usuario sale del teléfono, la alarma no depende
   de la red y no se añade analítica ni ninguna otra conexión.
5. La lógica vive en `domain/` (pura, con pruebas JVM) y en servicios; nunca en Composables.
6. Cualquier cambio en la cadena de alarma se valida con `./gradlew testDebugUnitTest
   assembleDebug` y con la prueba manual de `docs/PRUEBA-MANUAL.md`.

## Stack

Kotlin 2.0.21 · AGP 8.7.3 · Gradle 8.9 · JDK 17 · compileSdk/targetSdk 35 · minSdk 29
(Android 10) · Compose + Material 3 · DataStore · Room (historial) · KSP.

El SDK se configura localmente en `local.properties`, no versionado.

Pruebas: JUnit en la JVM para `domain/` y la persistencia, y Robolectric para la interfaz
(`UiTourTest` abre todas las pantallas con la app real). Con la variable de entorno
`MG_SCREENSHOTS_DIR=<carpeta>` ese recorrido guarda una captura PNG de cada pantalla. Las pruebas manuales en un dispositivo real siguen siendo necesarias.

## Firma

Desde la 1.3.1 la release se firma con la clave propia de CarlosPB y rotación desde la clave debug
(`~/.modoguardia/`, fuera del repo). **Nunca** firmar una release con la clave debug: no se
instalaría encima. Ver `docs/FIRMA.md`.

## Arquitectura

Ver `docs/ARQUITECTURA.md`.

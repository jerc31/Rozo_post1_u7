# NotifyMe – Permisos y Notificaciones Push en Android

## Autor

**Nombre:** Jhoseth Esneider Rozo Carrillo  
**Código:** 02230131027  
**Programa:** Ingeniería de Sistemas  
**Unidad:** Unidad 7 – Notificaciones, Permisos y Funcionalidades del Dispositivo  
**Actividad:** Post-Contenido 1  
**Fecha:** 24/04/2026

## Descripción del Proyecto

Este proyecto consiste en el desarrollo de una aplicación Android en Kotlin llamada NotifyMe, enfocada en la implementación de permisos en tiempo de ejecución y notificaciones push.

La aplicación integra Firebase Cloud Messaging para recibir notificaciones desde Firebase Console, configura canales de notificación compatibles con Android 8 o superior y maneja el permiso `POST_NOTIFICATIONS` requerido desde Android 13.

El proyecto también implementa un flujo adecuado de experiencia de usuario para permisos denegados, usando Activity Result API y mostrando un diálogo explicativo cuando el usuario ya ha negado previamente el permiso de notificaciones.

La actividad permite demostrar el manejo correcto de permisos modernos en Android, la configuración de canales de notificación por importancia y la recepción de mensajes push enviados desde Firebase.

## Objetivo del Proyecto

El objetivo principal es implementar un flujo completo de permisos de notificación en Android, configurar canales de notificación y recibir notificaciones push mediante Firebase Cloud Messaging.

La aplicación permite:

- Declarar el permiso `POST_NOTIFICATIONS`.
- Solicitar el permiso de notificaciones en tiempo de ejecución.
- Usar Activity Result API para manejar la respuesta del usuario.
- Mostrar un diálogo de rationale si el permiso fue negado previamente.
- Deshabilitar la funcionalidad de notificaciones si el permiso no fue concedido.
- Crear canales de notificación compatibles con Android 8 o superior.
- Configurar canales con diferentes niveles de importancia.
- Recibir y mostrar notificaciones push desde Firebase Cloud Messaging.
- Imprimir el token FCM en Logcat.
- Enviar notificaciones de prueba desde Firebase Console.
- Usar datos personalizados para clasificar notificaciones por tipo.
- Abrir la pantalla principal al tocar una notificación.

## Nombre del Repositorio

El repositorio público de GitHub debe tener el siguiente nombre:

**rozo-post1-u7**

## Prerrequisitos

Para ejecutar correctamente este proyecto se debe contar con el siguiente entorno:

- Android Studio Hedgehog o superior.
- SDK mínimo API 26.
- Kotlin 1.9 o superior.
- Proyecto Firebase creado en Firebase Console.
- Archivo `google-services.json` descargado y copiado en la carpeta `app`.
- Gradle configurado correctamente.
- Firebase Cloud Messaging habilitado.
- Conocimiento básico de Kotlin.
- Conocimiento básico de Coroutines.
- Conocimiento básico de ViewModel y LiveData.
- Conocimiento básico de Jetpack Compose.
- Dispositivo físico o emulador con servicios de Google Play.

Se recomienda probar el proyecto en un dispositivo o emulador con Android 13 o superior para validar el permiso `POST_NOTIFICATIONS`.

## Tecnologías Utilizadas

- Kotlin
- Android Studio
- Firebase Cloud Messaging
- Firebase Console
- Google Services
- Activity Result API
- NotificationManager
- NotificationChannel
- NotificationCompat
- WorkManager
- ViewModel
- LiveData
- Jetpack Compose
- Logcat
- Gradle Kotlin DSL

## Arquitectura Implementada

El proyecto utiliza una estructura organizada por responsabilidades, separando el manejo de permisos, la configuración de canales y la recepción de mensajes push.

La arquitectura general de funcionamiento es la siguiente:

- La aplicación inicia y crea los canales de notificación.
- El flujo de permisos valida si `POST_NOTIFICATIONS` ya fue concedido.
- Si el permiso no fue concedido, se solicita usando Activity Result API.
- Si el usuario ya negó el permiso antes, se muestra un diálogo explicativo.
- Firebase Cloud Messaging genera o actualiza el token del dispositivo.
- El token se imprime en Logcat para realizar pruebas desde Firebase Console.
- Cuando llega una notificación push, el servicio FCM la procesa.
- Según el tipo de mensaje, se selecciona el canal correspondiente.
- La notificación se muestra en la bandeja del sistema.
- Al tocar la notificación, se abre la pantalla principal de la aplicación.

Esta arquitectura permite cumplir con el flujo moderno de permisos y notificaciones en Android.

## Estructura del Proyecto

La estructura principal del proyecto es la siguiente:

- app
  - src
    - main
      - java
        - com.example.notifyme
          - MainActivity
          - NotifyMeApp
          - PermissionManager
          - NotificationChannelManager
          - NotifyMeMessagingService
      - res
        - drawable
          - ic_notification
      - AndroidManifest.xml
  - google-services.json
- capturas
  - permiso_post_notifications.png
  - rationale_permiso_notificaciones.png
  - canales_notificacion_sistema.png
  - logcat_token_fcm.png
  - notificacion_fcm_recibida.png
  - notificacion_urgent_heads_up.png
  - permiso_denegado_app_estable.png
- build.gradle.kts
- README.md

La carpeta `capturas` contiene las evidencias solicitadas para los tres checkpoints de la actividad.

## Capas del Proyecto

### MainActivity

Contiene la pantalla principal de la aplicación y se encarga de iniciar el flujo de permisos desde la interfaz.

Desde esta actividad se solicita el permiso de notificaciones y se muestra el estado general de la funcionalidad.

### NotifyMeApp

Clase de aplicación encargada de inicializar los canales de notificación al arrancar la app.

Esta inicialización se realiza al inicio para garantizar que los canales existan antes de que llegue cualquier notificación push.

### PermissionManager

Clase encargada de manejar el flujo completo del permiso `POST_NOTIFICATIONS`.

Sus responsabilidades principales son:

- Verificar si el permiso ya fue concedido.
- Solicitar el permiso con Activity Result API.
- Detectar si se debe mostrar rationale.
- Mostrar un diálogo explicativo cuando corresponde.
- Ejecutar acciones cuando el permiso es concedido.
- Ejecutar acciones cuando el permiso es denegado.

### NotificationChannelManager

Clase encargada de crear y registrar los canales de notificación de la aplicación.

Centraliza los identificadores de canales y configura sus nombres, descripciones e importancia.

### NotifyMeMessagingService

Servicio encargado de recibir mensajes desde Firebase Cloud Messaging.

Sus responsabilidades principales son:

- Recibir actualizaciones del token FCM.
- Imprimir el token en Logcat.
- Recibir mensajes push.
- Leer el tipo de notificación desde los datos del mensaje.
- Seleccionar el canal correspondiente.
- Mostrar la notificación en la bandeja del sistema.
- Abrir MainActivity cuando el usuario toca la notificación.

### capturas

Esta carpeta contiene las evidencias visuales del funcionamiento de la aplicación.

Incluye capturas de permisos, canales del sistema, token FCM, notificaciones recibidas y manejo de permiso denegado.

## Configuración de Firebase

Para que Firebase Cloud Messaging funcione correctamente, se configuró un proyecto en Firebase Console.

El proceso de configuración incluye:

1. Crear un proyecto en Firebase Console.
2. Registrar una aplicación Android dentro del proyecto.
3. Usar el package name del proyecto Android.
4. Descargar el archivo `google-services.json`.
5. Copiar el archivo dentro de la carpeta `app`.
6. Agregar el plugin de Google Services en Gradle.
7. Agregar Firebase BOM.
8. Agregar Firebase Messaging.
9. Sincronizar el proyecto con Gradle.
10. Ejecutar la aplicación en un dispositivo o emulador con Google Play Services.

El archivo `google-services.json` es necesario para que la aplicación pueda conectarse al proyecto Firebase correspondiente.

## Configuración de Permisos

La aplicación declara el permiso `POST_NOTIFICATIONS`, obligatorio desde Android 13 para mostrar notificaciones al usuario.

También se declara el permiso de internet, necesario para la comunicación con Firebase Cloud Messaging.

El flujo de permisos se maneja en tiempo de ejecución. Si el usuario concede el permiso, la app mantiene activa la funcionalidad de notificaciones. Si el usuario lo niega, la app no falla y simplemente informa o deshabilita la funcionalidad relacionada.

Si el usuario negó el permiso previamente, la app muestra un mensaje explicativo antes de volver a solicitarlo. Esto mejora la experiencia de usuario y evita solicitar permisos sin contexto.

## Funcionamiento General de la Aplicación

Al iniciar la aplicación, se crean los canales de notificación. Luego, la app valida el estado del permiso de notificaciones.

Si el permiso ya fue concedido, la funcionalidad de notificaciones queda disponible. Si el permiso no ha sido concedido, se solicita al usuario mediante el flujo moderno de Activity Result API.

Firebase Cloud Messaging genera un token único para el dispositivo. Este token se muestra en Logcat y se usa para enviar notificaciones de prueba desde Firebase Console.

Cuando se envía una notificación desde Firebase Console, la aplicación la recibe mediante el servicio FCM. Si el mensaje incluye un dato personalizado llamado `type`, la app selecciona el canal correspondiente.

Por ejemplo, si el valor de `type` es `urgent`, la notificación se muestra usando el canal de alta importancia, permitiendo que aparezca como alerta destacada.

## Canales de Notificación Implementados

La aplicación configura tres canales de notificación para clasificar los mensajes según su importancia.

### Canal General

Este canal se utiliza para avisos del curso y recordatorios normales.

Características:

- Importancia predeterminada.
- Vibración habilitada.
- Uso para mensajes generales.
- Nombre visible en ajustes del sistema.

### Canal Urgente

Este canal se utiliza para alertas importantes, como entregas próximas o fechas límite.

Características:

- Importancia alta.
- Puede mostrarse como heads-up notification.
- Luces habilitadas.
- Uso para mensajes con prioridad urgente.
- Se activa cuando el mensaje contiene el tipo `urgent`.

### Canal Silencioso

Este canal se utiliza para sincronizaciones o actualizaciones en segundo plano.

Características:

- Importancia mínima.
- No muestra insignia.
- Uso para mensajes silenciosos.
- Diseñado para notificaciones de baja prioridad.

La creación de estos canales permite cumplir con las buenas prácticas de Android 8 o superior, donde todas las notificaciones deben pertenecer a un canal.

## Flujo de Permiso con Activity Result API

El permiso de notificaciones se solicita usando Activity Result API, que es la forma moderna recomendada para manejar permisos en Android.

El flujo contempla los siguientes escenarios:

- El permiso ya fue concedido.
- El permiso aún no ha sido solicitado.
- El usuario negó el permiso previamente.
- El sistema recomienda mostrar un rationale.
- El usuario concede el permiso.
- El usuario niega el permiso.
- La aplicación continúa funcionando aunque el permiso no sea concedido.

Este flujo evita el uso de métodos deprecados y permite manejar la respuesta del usuario de forma clara.

## Manejo de Permiso Denegado

Si el usuario niega el permiso de notificaciones, la aplicación no se cierra ni genera errores.

En ese caso, la funcionalidad de notificaciones queda deshabilitada o limitada, pero el resto de la aplicación continúa funcionando correctamente.

Si el usuario intenta solicitar nuevamente el permiso después de haberlo negado, la app muestra un diálogo de rationale explicando por qué necesita las notificaciones.

El botón de cancelar del diálogo cierra la ventana sin volver a lanzar la solicitud del permiso. Esto respeta la decisión del usuario y mejora la experiencia de uso.

## Recepción de Notificaciones Push

Firebase Cloud Messaging permite que la aplicación reciba mensajes push enviados desde Firebase Console.

Para realizar la prueba, se obtiene el token FCM del dispositivo desde Logcat. Luego, desde Firebase Console, se crea una notificación de prueba y se envía al dispositivo usando ese token.

La aplicación recibe el mensaje y lo muestra en la bandeja del sistema.

Si la notificación incluye datos personalizados, la app puede decidir el canal correspondiente. En este proyecto, el campo `type` permite seleccionar entre notificación general, urgente o silenciosa.

## Checkpoint 1: Permisos y Canales Configurados

En este checkpoint se verifica que el flujo de permisos y la configuración de canales estén implementados correctamente.

Condiciones verificadas:

- El permiso `POST_NOTIFICATIONS` está declarado en `AndroidManifest.xml`.
- La aplicación solicita el permiso en tiempo de ejecución.
- La app muestra el diálogo de rationale si el permiso fue negado previamente.
- Los tres canales aparecen en los ajustes del sistema.
- Cada canal tiene nombre configurado.
- Cada canal tiene descripción configurada.
- Cada canal tiene importancia correctamente asignada.
- La app usa Activity Result API y no un método deprecado.

Este checkpoint confirma que la aplicación cumple con la configuración base de permisos y canales.

## Evidencia de Solicitud de Permiso

La siguiente captura muestra la solicitud del permiso de notificaciones.

![Permiso POST_NOTIFICATIONS](capturas/permiso_post_notifications.png)

Esta evidencia demuestra que la aplicación solicita correctamente el permiso requerido para mostrar notificaciones en Android 13 o superior.

## Evidencia del Diálogo de Rationale

La siguiente captura muestra el diálogo explicativo cuando el permiso fue denegado previamente.

![Rationale permiso notificaciones](capturas/rationale_permiso_notificaciones.png)

Esta evidencia demuestra que la aplicación explica al usuario por qué necesita el permiso antes de volver a solicitarlo.

## Evidencia de Canales en Ajustes del Sistema

La siguiente captura muestra los canales de notificación configurados en los ajustes del sistema.

![Canales de notificación](capturas/canales_notificacion_sistema.png)

Esta evidencia permite verificar que los canales general, urgente y silencioso fueron creados correctamente.

## Checkpoint 2: Recepción de Notificaciones FCM

En este checkpoint se verifica que la aplicación reciba notificaciones push desde Firebase Cloud Messaging.

Condiciones verificadas:

- El token FCM se imprime en Logcat al iniciar la aplicación.
- El token puede usarse para enviar una notificación de prueba desde Firebase Console.
- La notificación aparece en la bandeja del sistema.
- La notificación con `type=urgent` usa el canal de alta importancia.
- La notificación urgente puede aparecer como heads-up notification.
- Al tocar la notificación, se abre MainActivity correctamente.

Este checkpoint confirma que Firebase Cloud Messaging está integrado y funcionando.

## Evidencia de Token FCM en Logcat

La siguiente captura muestra el token FCM impreso en Logcat.

![Token FCM en Logcat](capturas/logcat_token_fcm.png)

Esta evidencia demuestra que Firebase Cloud Messaging generó correctamente el token del dispositivo.

## Evidencia de Notificación Recibida

La siguiente captura muestra una notificación recibida desde Firebase Console.

![Notificación FCM recibida](capturas/notificacion_fcm_recibida.png)

Esta evidencia demuestra que la aplicación recibe y muestra notificaciones push correctamente.

## Evidencia de Notificación Urgente

La siguiente captura muestra una notificación enviada con el dato personalizado `type=urgent`.

![Notificación urgente heads-up](capturas/notificacion_urgent_heads_up.png)

Esta evidencia confirma que el mensaje urgente se muestra usando el canal de alta importancia.

## Checkpoint 3: Manejo de Permiso Denegado

En este checkpoint se verifica que la aplicación maneje correctamente el caso en el que el usuario niega el permiso de notificaciones.

Condiciones verificadas:

- Si se niega el permiso, la aplicación no falla.
- La funcionalidad de notificaciones se deshabilita o queda limitada.
- La app continúa funcionando normalmente.
- Al intentar solicitar el permiso nuevamente, se muestra el rationale.
- El botón cancelar del rationale cierra el diálogo sin solicitar el permiso.
- No se presentan errores ni cierres inesperados.

Este checkpoint confirma que la app aplica buenas prácticas de experiencia de usuario ante permisos denegados.

## Evidencia de Permiso Denegado

La siguiente captura muestra el comportamiento de la aplicación cuando el permiso es denegado.

![Permiso denegado app estable](capturas/permiso_denegado_app_estable.png)

Esta evidencia demuestra que la app se mantiene estable aunque el usuario no conceda el permiso de notificaciones.

## Capturas del Proyecto

Las evidencias solicitadas se encuentran en la carpeta `/capturas/`.

## Solicitud de Permiso POST_NOTIFICATIONS

![Permiso POST_NOTIFICATIONS](capturas/permiso_post_notifications.png)

## Diálogo de Rationale

![Rationale permiso notificaciones](capturas/rationale_permiso_notificaciones.png)

## Canales de Notificación en Ajustes del Sistema

![Canales de notificación](capturas/canales_notificacion_sistema.png)

## Token FCM en Logcat

![Token FCM en Logcat](capturas/logcat_token_fcm.png)

## Notificación FCM Recibida

![Notificación FCM recibida](capturas/notificacion_fcm_recibida.png)

## Notificación Urgente Heads-Up

![Notificación urgente heads-up](capturas/notificacion_urgent_heads_up.png)

## Permiso Denegado sin Fallos

![Permiso denegado app estable](capturas/permiso_denegado_app_estable.png)

## Instrucciones para Configurar Firebase

Para configurar Firebase Cloud Messaging se deben seguir estos pasos:

1. Ingresar a Firebase Console.
2. Crear un proyecto nuevo o seleccionar uno existente.
3. Agregar una aplicación Android al proyecto.
4. Escribir el package name del proyecto Android.
5. Descargar el archivo `google-services.json`.
6. Copiar el archivo dentro de la carpeta `app`.
7. Agregar el plugin de Google Services en Gradle.
8. Agregar Firebase BOM y Firebase Messaging.
9. Sincronizar el proyecto en Android Studio.
10. Ejecutar la aplicación.
11. Verificar en Logcat que se imprima el token FCM.

Si el token no aparece, se debe revisar que el archivo `google-services.json` esté en la ubicación correcta y que el dispositivo tenga conexión a internet.

## Instrucciones para Probar Notificaciones desde Firebase Console

Para enviar una notificación de prueba se deben seguir estos pasos:

1. Ejecutar la aplicación en un emulador o dispositivo físico.
2. Abrir Logcat en Android Studio.
3. Filtrar por el tag `FCM`.
4. Copiar el token del dispositivo.
5. Ingresar a Firebase Console.
6. Ir a la sección Messaging.
7. Crear una nueva campaña de notificación.
8. Escribir el título y el cuerpo del mensaje.
9. Seleccionar la aplicación Android como destino.
10. Enviar una prueba al token del dispositivo.
11. Verificar que la notificación aparezca en la bandeja del sistema.

Para probar el canal urgente, se debe enviar un dato personalizado con la clave `type` y el valor `urgent`.

## Instrucciones para Verificar los Canales

Para revisar que los canales estén creados correctamente se deben seguir estos pasos:

1. Ejecutar la aplicación al menos una vez.
2. Abrir los ajustes del dispositivo.
3. Entrar en Aplicaciones.
4. Seleccionar NotifyMe.
5. Entrar en Notificaciones.
6. Revisar que aparezcan los canales creados.
7. Confirmar que cada canal tenga nombre e importancia correspondiente.
8. Guardar la captura como evidencia.

Los canales deben aparecer porque se crean al iniciar la aplicación desde la clase de aplicación.

## Buenas Prácticas Implementadas

El proyecto aplica buenas prácticas en el manejo de permisos y notificaciones.

Entre las prácticas implementadas se encuentran:

- Uso de Activity Result API para solicitar permisos.
- Evitar métodos deprecados para permisos.
- Mostrar rationale cuando el usuario ya negó el permiso previamente.
- Respetar la decisión del usuario si cancela el diálogo explicativo.
- No bloquear el funcionamiento de la app si el permiso no fue concedido.
- Crear canales de notificación antes de recibir mensajes.
- Usar constantes para los identificadores de canales.
- Separar responsabilidades en clases específicas.
- Usar canales con importancia adecuada según el tipo de mensaje.
- Mostrar el token FCM solo en Logcat para pruebas.
- Abrir la actividad principal al tocar la notificación.

## Análisis de Funcionamiento

La aplicación cumple con el flujo completo de permisos y notificaciones push en Android.

El permiso `POST_NOTIFICATIONS` se maneja correctamente en tiempo de ejecución. Si el usuario concede el permiso, la app queda lista para mostrar notificaciones. Si lo niega, la app se mantiene estable y muestra un diálogo explicativo cuando corresponde.

Los canales de notificación permiten clasificar los mensajes por importancia. Esto es fundamental en Android 8 o superior, ya que el sistema requiere que toda notificación pertenezca a un canal.

Firebase Cloud Messaging permite recibir mensajes desde Firebase Console. La aplicación procesa esos mensajes y selecciona el canal correcto según el tipo enviado en los datos personalizados.

# Capturas de pantalla

Las siguientes evidencias se encuentran en la carpeta `/evidencias/`:

## Permisos y canales configurado

![Captura permisos](evidencias/captura%201.png)

## Notificaciones FCM

![Captura notificaciones](evidencias/captura%202.png)

## Manejo de Permiso denegado

![Captura sensores](evidencias/captura%203.png)

![Captura sensores](evidencias/captura%204.png)

# P03 — Viabilidad de notificaciones Android

Estado: investigación documental, 2026-12-10. No existe evidencia de ejecución de PagoVoz en un teléfono en este parche. Relación: RF-01–RF-10, RF-15; RNF-01–RNF-07, RNF-11, RNF-14–RNF-15 del P02.

## 1. Contrato de la plataforma

Android ofrece `NotificationListenerService` (API 18), enlazado por el sistema, no un lector de cuentas bancarias. En una etapa posterior se declarará el componente service con la acción `android.service.notification.NotificationListenerService` y la protección `android.permission.BIND_NOTIFICATION_LISTENER_SERVICE`. El atributo exported deberá definirse explícitamente según la configuración y documentación de la plataforma. No se solicitará esa protección como permiso runtime de la aplicación. No se implementa ningún componente en P03.

- `onListenerConnected`: marca disponibilidad del servicio; no reproducir automáticamente notificaciones activas anteriores.
- `onNotificationPosted`: recibe publicaciones y actualizaciones; no significa que exista una nueva transferencia.
- `onNotificationRemoved`: indica retirada de una notificación; no significa que se haya revertido o rechazado un pago.
- `onListenerDisconnected`: interrumpir procesamiento y avisar de estado degradado; el sistema no entrega eventos mientras está desconectado. `requestRebind` solo si sigue autorizado y procede, nunca para eludir revocación.
- `getActiveNotifications`: fotografía de notificaciones activas, no un historial bancario ni mecanismo garantizado de recuperación. No anunciar retrospectivamente eventos ambiguos.
- Desde API 24 los callbacks se invocan en el hilo principal; evitar trabajo pesado, colas ilimitadas y bloqueos. El procesamiento posterior deberá serializar admisión y deduplicación, y separar la cola de audio.

## 2. Información disponible y límites

| Campo | Uso previsto | Límite |
|---|---|---|
| `StatusBarNotification.packageName` | Filtrar origen antes de abrir contenido | Identidad de paquete, no prueba de liquidación bancaria |
| `getOpPkg()` (API 29+) | Considerar delegación si corresponde | Puede diferir del propietario; identidad inesperada se rechaza hasta evaluar |
| `key`, `id`, `tag`, `user` | Contexto de identidad de la notificación | No son ID únicos de transferencia; pueden repetirse o actualizarse; no registrar valores crudos |
| `postTime` | Tiempo de publicación | No es hora certificada del pago |
| `groupKey`, `FLAG_GROUP_SUMMARY` | Distinguir resumen de grupo | No contar resumen como pago; no garantiza que cada hijo sea un pago |
| `Notification.extras`: `EXTRA_TITLE`, `EXTRA_TEXT`, `EXTRA_BIG_TEXT`, `EXTRA_TEXT_LINES` | Campos candidatos, si presentes y autorizados | Opcionales; tipos y formatos variables, contenido truncado, omitido o redactado |
| `channelId` (API 26+) | Señal auxiliar para clasificación | No autentica un pago ni su estado |

Nunca asumir que el número visible es el monto: puede ser saldo, referencia, fecha o código. No abrir PendingIntents, URIs, RemoteViews ni pantallas bancarias para completar datos faltantes. No recorrer indiscriminadamente todos los extras. No capturar SMS, OTP, portapapeles ni accesibilidad. Para notificaciones de fuentes no permitidas no inspeccionar extras. El sistema puede entregar metadatos de otras aplicaciones: el filtro propio no reduce el alcance del permiso del sistema.

## 3. Consentimiento y estados

Explicar al propietario que Android puede conceder acceso amplio a notificaciones; PagoVoz limita su tratamiento a fuentes habilitadas. El acceso se concede manualmente en ajustes (`Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS`, API 22+). En API 27+ `NotificationManager.isNotificationListenerAccessGranted(ComponentName)` consulta la autorización propia; evaluar compatibilidad para API anteriores cuando se defina minSdk. No confundir con `POST_NOTIFICATIONS` (API 33+, permite publicar notificaciones propias) ni acceso No molestar. El acceso concedido no garantiza conexión activa.

Estados conceptuales: SIN_ACCESO, AUTORIZADO_DESCONECTADO, ACTIVO, PAUSADO. Solo ACTIVO puede admitir eventos nuevos. Volver a consultar autorización al regresar de ajustes, al conectar y antes de acciones sensibles. Al revocar: bloquear nuevas admisiones, invalidar trabajos en vuelo, descartar pendientes, detener audio en curso en lo posible y limpiar buffers temporales; no es posible deshacer audio ya escuchado. No reactivar automáticamente contra la decisión del usuario. Al reconectar no dar por recuperados los pagos perdidos. El propietario recibe un aviso de que debe comprobar movimientos oficiales si hubo interrupción.

## 4. Bloqueo, segundo plano y compatibilidad

| Condición | Hecho o riesgo | Política de PagoVoz / prueba pendiente |
|---|---|---|
| Pantalla apagada o bloqueada | No equivale necesariamente a servicio desconectado; visibilidad en pantalla y datos entregados al listener son cuestiones distintas | Voz bloqueada desactivada por defecto (P02); probar recepción y audio por separado, con autorización explícita |
| Lockdown / reinicio antes del primer desbloqueo | Restricciones y cambios de disponibilidad de datos | No asumir recepción; verificar en teléfono, no anunciar historial ambiguo al desbloquear |
| Doze / App Standby | Android limita red y trabajo de fondo | Medir entrega desde app bancaria y procesamiento desde callback por separado |
| Cierre de interfaz / muerte de proceso / detención forzada | No son equivalentes; interrupción posible | Probar separadamente; no prometer ejecución perpetua o reinicio automático |
| Android 10 o anterior, dispositivos low-RAM | Android documenta que no pueden conceder/bindear listeners | Marcar no compatible cuando se confirme |
| Perfil de trabajo | Listener dentro del perfil no funciona; políticas pueden bloquear visibilidad de notificaciones laborales | MVP en perfil personal; no eludir políticas empresariales |
| Android 13+ | Permiso de publicación propio separado; configuraciones del dispositivo pueden restringir acceso especial | Verificar ajustes, instalación legítima y consentimiento; no eludir protecciones |
| Android 15+ | Protección de contenido OTP para listeners no confiables | No intentar recuperar texto redactado; si falta evidencia, descartar |
| Fabricante / ahorro de batería / actualizaciones | Comportamiento puede variar | Matriz por fabricante, Android, versión app y configuración; no pedir exenciones indiscriminadas |
| Sin internet | Procesar un evento ya disponible puede ser local; el banco puede requerir red para publicarlo | Probar estímulo sintético offline y voz instalada offline; no prometer pagos reales sin internet |

No se añade foreground service, WorkManager, alarmas, FCM, servicios cloud ni dependencias para P03. minSdk, targetSdk y estrategia de audio se decidirán tras evidencia de compatibilidad. No se promete entrega en tiempo real ni captura de todos los pagos.

## 5. Identidad, análisis y concurrencia (diseño, no código)

1. Verificar autorización y estado de escucha.
2. Filtrar paquete/perfil permitido; verificar firma contra referencia de confianza independiente obtenida de distribución oficial. `PackageManager.hasSigningCertificate` existe desde API 28; evaluar rotación/firmantes múltiples y visibilidad limitada de paquetes. No habilitar fuente si identidad no puede establecerse. No pedir QUERY_ALL_PACKAGES por defecto.
3. Excluir resumen de grupo y categorías no soportadas. Leer solo campos requeridos de formato autorizado, en memoria temporal. Si hay OTP o contenido sensible no necesario, descartar; no registrar ni extraer esos datos.
4. Clasificar con estrategia específica de entidad y versión. Requerir ingreso completado, importe positivo inequívoco y moneda conocida con evidencia; nunca inferir solo por símbolo ambiguo. Usar decimal exacto/unidades menores en implementación, no Float/Double para dinero. Rechazar envíos, pendientes, rechazados, revertidos y desconocidos.
5. Resolver identidad y transición con evidencia disponible; si el mismo evento cambia de pendiente a completado, admitir solo una vez al completarse. Si identidad o transición es incierta, no confirmar por voz y mostrar estado genérico.
6. Encolar de manera atómica respecto de deduplicación. Dos eventos distintos de igual importe no se fusionan por monto. Actualizaciones, resúmenes y replay no se cuentan como eventos nuevos. No afirmar exactamente una vez ante caída durante audio: resultado incierto no se reproduce automáticamente.
7. Descartar texto original y entregar únicamente evento mínimo; no exportar texto, cuenta, nombre, saldo, OTP o referencias bancarias. El TTL de deduplicación de 24 h de P02 continúa provisional y no es garantía antireplay.

No se propone un regex universal. No se incluyen formatos reales ni fixtures bancarios inventados. En P04 los estímulos serán sintéticos etiquetados y distintos de evidencia real. El evento de voz es un aviso de notificación, no confirmación independiente del banco.

## 6. Referencias oficiales (consultadas 2026-12-10)

- [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [StatusBarNotification](https://developer.android.com/reference/android/service/notification/StatusBarNotification)
- [Notification](https://developer.android.com/reference/android/app/Notification)
- [Settings](https://developer.android.com/reference/android/provider/Settings)
- [NotificationManager](https://developer.android.com/reference/android/app/NotificationManager)
- [PackageManager](https://developer.android.com/reference/android/content/pm/PackageManager)
- [Doze y App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby)
- [Android 15: protección de contenido sensible](https://developer.android.com/about/versions/15/behavior-changes-all)
- [Permiso de publicación Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Límites de ejecución en segundo plano](https://developer.android.com/about/versions/oreo/background)

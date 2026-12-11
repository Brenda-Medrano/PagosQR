# PagoVoz | E1-P02 — Requisitos no funcionales y restricciones

Los umbrales siguientes son objetivos iniciales propuestos, no mediciones. P04 define el protocolo físico; P05 desarrolla el modelo de amenazas. No se fijan aún versiones mínimas de SDK, Kotlin, Gradle o AGP.

| ID | Categoría | Requisito / objetivo | Verificación futura |
|---|---|---|---|
| RNF-01 | Privacidad | No solicitar credenciales, OTP, números de cuenta, nombres de pagadores, capturas ni acceso a saldo. No conservar ni enviar texto original. Filtrar metadatos antes de interpretar. | Inspección de permisos, persistencia, logs, red y fixtures sintéticos. |
| RNF-02 | Seguridad | Lista explícita de fuentes soportadas con identidad del emisor y firma verificable cuando sea viable; rechazar identidad no confiable. | Prueba de app imitadora, firma distinta y fuente retirada. |
| RNF-03 | Fiabilidad | Cero anuncios de ingreso ante casos negativos/ambiguos de la batería aprobada; ningún duplicado en escenarios reproducibles con identidad fiable. | Pruebas negativas, actualización, ráfaga, reinicio y reconexión. No garantiza cero errores en el mundo real. |
| RNF-04 | Concurrencia | Procesar al menos 10 eventos sintéticos válidos en ráfaga con identidades distintas, sin pérdida ni solapamiento en condiciones normales. | Test de cola y reproducción; fallo de proceso se evalúa por separado. |
| RNF-05 | Rendimiento | Objetivo inicial p95 de inicio de voz ≤ 2 s desde callback para cola vacía, TTS listo y dispositivo de prueba estable; no incluye transporte bancario. | 30 muestras mínimo por configuración; reportar p95, fallos y condiciones. Ráfagas se evalúan aparte. |
| RNF-06 | Disponibilidad | Funciones locales sin red propia tras recibir evento; voz offline previamente comprobada. | Modo avión + estímulo sintético local; no equivale a pago real recibido offline. |
| RNF-07 | Minimización | Sin historial de texto, backup de datos de pagos, telemetría ni anuncios publicitarios. Persistencia solo si necesaria: ID opaco de dedup, estado y expiración; historial de monto opcional, desactivado por defecto. | Inspección de almacenamiento, backup y tráfico. Ventana provisional de dedup 24 h, sujeta a P04/P05; evitar hashes simples de datos sensibles. |
| RNF-08 | Usabilidad | Explicar permisos, estado activo/pausado, voz de prueba y limitación bancaria en español comprensible. | Propietario ejecuta flujo de configuración y revocación sin soporte. |
| RNF-09 | Accesibilidad | Controles etiquetados para TalkBack, contraste, escalado de texto y estado no indicado solo por color; respetar volumen, no molestar y preferencias de privacidad. | Prueba manual con TalkBack, tamaño de fuente y audio desactivado. |
| RNF-10 | Mantenibilidad | Separar adaptadores de fuente, validación, identidad, cola y salida; Kotlin, MVVM/Clean Architecture y TDD en etapas de implementación. | Unit tests independientes de Android para reglas; revisión de dependencias. |
| RNF-11 | Compatibilidad | Matriz por app/versión, Android, fabricante y condiciones; no habilitar entidad sin evidencia autorizada. | P03/P04; registrar limitaciones. |
| RNF-12 | Costos | No servicios de pago, facturación ni API comercial obligatoria. Considerar software libre/gratuito; hardware, datos móviles y electricidad pueden costar. | Inventario de dependencias/licencias y servicios; revisar cuotas gratuitas antes de remoto. |
| RNF-13 | Seguridad remota (R) | Cifrado autenticado en tránsito, autorización por destino, protección antirreplay, revocación, expiración y gestión segura de claves. | Pruebas futuras de manipulación, robo, caducidad, pérdida de red y revocación. |
| RNF-14 | Recuperación | Detectar fallos y comunicar estado sin prometer recuperación de eventos no recibidos. No repetir automáticamente un audio cuyo resultado es incierto. | Simulación de muerte de proceso antes/durante/después del anuncio; pruebas físicas. |
| RNF-15 | Observabilidad | Diagnóstico mediante códigos de razón y conteos no sensibles; no registrar payloads, IDs bancarios, montos reales en logs ni trazas de excepción. | Revisión de logs, crash reports y exportación; no usar servicios externos de diagnóstico. |

## Restricciones Android verificadas documentalmente

- El sistema ofrece `NotificationListenerService` y exige habilitación del usuario en ajustes. El servicio recibe eventos de publicación/actualización y retiro cuando está conectado; el permiso no garantiza todos los contenidos ni recepción permanente.
- `StatusBarNotification` expone metadatos como paquete, clave y tiempo de publicación. No es un comprobante de transacción ni prueba de liquidación.
- Android 15 limita el contenido sensible, incluyendo OTP, accesible a listeners no confiables; respetar estas protecciones, nunca intentar evadirlas.
- `TextToSpeech` necesita inicialización y voz compatible; comprobar soporte local y errores. No asumir que toda voz funciona offline.
- Bloqueo de pantalla, restricciones de fabricante, perfiles administrados, ahorro de energía, reinicios y revocación se evalúan físicamente. No pedir accesibilidad, root, SMS, credenciales ni permisos para saltar límites del sistema.

Referencias oficiales consultadas el 10/12/2026:
- [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [StatusBarNotification](https://developer.android.com/reference/android/service/notification/StatusBarNotification)
- [Android 15: cambios para todas las aplicaciones](https://developer.android.com/about/versions/15/behavior-changes-all?hl=en)
- [TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech)

La revisión detallada de API y las pruebas bancarias quedan para P03/P04. No se han observado notificaciones reales de Yape, BNB, BISA o Banco Unión.

# PagoVoz | E1-P04 — Plan de pruebas de viabilidad

Estado: protocolo diseñado; ninguna prueba Android o bancaria ejecutada. Fecha: 2026-12-10.
Referencias internas: [RF](../requirements/functional-requirements.md), [RNF](../requirements/non-functional-requirements.md), [P03](../feasibility/notification-analysis-decision.md). Ver [matriz](feasibility-test-matrix.md) y [plantilla de sesión](feasibility-run-template.md).

## Alcance y niveles de evidencia

- O (observación): el titular observa notificaciones y movimientos en sus aplicaciones oficiales. Puede hacerse ahora; no demuestra acceso programático.
- L (listener): requiere un APK mínimo autorizado y revisado, sin red propia, con filtro de origen, diagnóstico categórico y sin captura de texto. No se entrega en P04. Comparar observación del titular con presencia de campos realmente accesibles; no inferirlos de la pantalla.
- S (sintético): requiere fixtures ficticios y componentes bajo prueba (parser, identidad, filtro o cola). No ejecutar transferencias reales para generar errores, OTP, fraude o ráfagas.
- F (futuro): requiere aplicación local integrada (TTS, estado, recuperación, UX). El ESP32 y cualquier transporte remoto quedan fuera de P04.
- Una prueba O aprobada no aprueba una L, S o F. La documentación no sustituye resultados. Ningún banco se habilita por compartir formato con otro.

## Preparación del celular y consentimiento

1. Elegir un Android real de uso autorizado, preferentemente dedicado al ensayo; registrar fabricante/modelo, Android/API, parche de seguridad, versión de la app bancaria, idioma, configuración de batería y notificaciones. No anotar IMEI, serial, número telefónico ni cuenta.
2. El titular instala/actualiza las apps desde canales oficiales y activa las notificaciones de operaciones si la entidad ofrece esa opción. Contrastar identidad de la app y, para L, su firma con referencia confiable independiente. Si falta referencia, registrar BLOQUEADO; no confiar en icono/nombre ni en primera firma vista sin contraste.
3. Explicar alcance del permiso de acceso: Android puede entregar notificaciones de muchas apps. Consentimiento explícito y revocable; no conceder acceso a herramientas de terceros no auditadas. Mantener cerrado el entorno de prueba y no compartir pantalla.
4. Para O no instalar listener ni conceder permisos. Para L, revisar primero el código de la herramienta: sin almacenamiento de payload, sin Logcat de mensajes, sin red, sin exportación automática ni accesibilidad, SMS, root o captura de pantalla. Habilitar acceso en Ajustes y esperar estado conectado. Filtrar antes de leer extras; no inspeccionar fuentes ajenas u OTP. Solo exponer presencia/ausencia de campos y coincidencias categóricas.
5. Operaciones reales exclusivamente voluntarias, de bajo importe elegido por el titular y dentro de presupuesto autorizado; revisar posibles costos bancarios. No pedir credenciales, claves ni comprobantes. Para positivos, el titular verifica el movimiento directamente en canal oficial. Si no hay operación segura disponible, marcar BLOQUEADO o PENDIENTE. No repetir a ciegas una transferencia que parece demorada.

## Protocolo reproducible por entidad y versión

Ejecutar para Yape Bolivia, BNB Móvil, e-BISA Móvil+, UNImóvil Plus y Yasta si se selecciona; otras entidades se incorporan separadamente. La unidad de evidencia es entidad + versión + Android/API + modelo + configuración. No generalizar entre variantes.

A. Observar al menos tres ingresos controlados por configuración (si el titular autoriza y el costo lo permite). Primero con pantalla desbloqueada y condiciones normales. Verificar movimiento oficial, si aparece notificación y si visualmente comunica monto, moneda, dirección y estado. No copiar el mensaje. Registrar solo coincidencia sí/no/indeterminada, conteo y demora relativa aproximada. Si no llega en la ventana acordada de 120 s, anotar no observado; una entrega tardía es un resultado separado, no prueba de ausencia definitiva.

B. Con herramienta L revisada, repetir estímulos consentidos. Verificar autorización, conexión, paquete y firma; observar presencia de título/texto/texto ampliado sin registrar valores. El titular compara localmente los atributos con el movimiento oficial, sin capturas ni logs. Si contenido redactado, incompleto, moneda ambigua o dirección/estado indeterminados, no aceptar evento. No intentar evitar restricciones Android. Registrar únicamente categorías. Identidad de notificación no equivale a identidad de transacción.

C. Evaluar pantalla bloqueada/apagada, segundo plano, ahorro de batería, revocación, reconexión, reinicio y detención forzada. Cambiar una condición por ensayo y restaurarla después. No modificar configuración de seguridad bancaria ni provocar pérdida de conexión durante operaciones financieras. Para Doze usar estímulo sintético con equipo dedicado; la prueba oficial Android es opcional y se ejecutará solo cuando haya APK. No usar dumpsys notification, bugreport ni volcado indiscriminado de logs. Para revocación, esperar estado sin acceso y emitir estímulo sintético; el producto futuro deberá cancelar cola y audio en curso cuando sea posible, sin recuperación retroactiva.

D. Usar fixtures totalmente inventados para casos negativos y concurrencia. Ejemplos semánticos, NO formatos bancarios: evento A ingreso completado BOB 20.00; evento B ingreso completado BOB 20.00; repetición A; A pendiente → completado; monto ausente; moneda desconocida. Un fixture confiable entra por seam de pruebas, no por suplantación de paquete oficial. La prueba de fuente falsa usa una app propia con paquete/firma distintos, nunca clona ni modifica una app financiera.

E. En F medir anuncios solo con voz lista y datos ficticios. Diferenciar aceptación, comienzo y fin de audio. Para offline activar modo avión después de preparar voz y estímulos locales; comprobar que Wi-Fi/datos permanecen apagados. No interpretar la prueba como entrega bancaria offline. Respetar volumen, DND y decisión explícita de audio bloqueado (desactivado por defecto). Para fallo durante audio, no reanunciar si es incierto; informar interrupción. Dos cuentas de la misma app: no deducir cuenta si falta identidad suficiente.

## Mediciones y aprobación

- O: demora relativa desde confirmación observada por titular hasta notificación visible, separada de las mediciones L/F. No persistir horas exactas de transacciones. Ventana 120 s es un límite operativo propuesto, no SLA bancario. Tres intentos positivos son evidencia inicial, no certificación estadística.
- L: contar callbacks, actualizaciones, grupos, campos disponibles y casos no observados. No prometer que todos los callbacks representan transacciones. Ausencia de callback durante interrupción se reporta como limitación, no como pago no realizado.
- F: medir con reloj monotónico desde callback hasta inicio de audio (cola vacía, voz lista); al menos 30 ensayos sintéticos por configuración. Objetivo RNF-05 p95 ≤ 2 s; ordenar n resultados exitosos y tomar posición ceil(0.95*n), reportar n, fallos y tiempos fuera de límite. Cualquier pérdida/fallo se informa y bloquea aprobación del conjunto; no ocultar fallos excluyéndolos del percentil. Medir ráfagas aparte: 10 identidades distintas, 10 anuncios completos no superpuestos en condiciones normales.
- Negativos: cero anuncios de ingreso para fuentes no confiables, enviados, pendientes, rechazados, revertidos, ambiguos, OTP y duplicados con identidad conocida. En positivos inequívocos se espera un anuncio por evento, sin garantía de exactamente una vez ante caída. Si no puede establecerse identidad, no anunciar confirmación.
- Estados: PENDIENTE (no ejecutado), BLOQUEADO (prerrequisito ausente), APROBADO (evidencia suficiente y resultado coincide), FALLIDO (difiere), NO_APLICA (justificación revisada). Resultados no observados no se marcan aprobados. Una fila con condiciones múltiples se ejecuta por variante; conservar el peor estado y detallar cada repetición. Registrar incidencias por ID de caso, nunca por datos financieros.

## Protección de evidencia y cierre

No guardar textos, capturas, nombres, números de cuenta, referencias de transferencia, códigos, montos reales, saldo, claves de notificación ni hashes de estos. Solo cantidades de eventos, duraciones relativas, versiones y categorías de coincidencia. Los ejemplos de montos del documento son ficticios. Usar plantilla fuera del repo para sesiones; incorporar únicamente resumen desidentificado revisado. El titular controla los movimientos en la app oficial. Revocar acceso del listener de prueba, restaurar batería/red/configuración, desinstalar APK de prueba cuando termine, eliminar diagnósticos temporales y desactivar depuración USB si se activó.

Cierre documental P04: matriz y plantilla completas, rastreables a requisitos, todos los resultados inicialmente pendientes. Cierre de viabilidad bancaria por configuración: evidencia O y L positiva con identidad fiable, monto/moneda/dirección/estado inequívocos, pruebas negativas relevantes y límites registrados. Si no se cumple, compatibilidad sigue condicionada/bloqueada. Para habilitar anuncios de producción se requieren además S/F, revisión P05 y aceptación del propietario. P06 deberá diferenciar estas puertas.

## Referencias oficiales

- [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [Doze y App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby)
- [TextToSpeech.Engine y voces locales](https://developer.android.com/reference/android/speech/tts/TextToSpeech.Engine)

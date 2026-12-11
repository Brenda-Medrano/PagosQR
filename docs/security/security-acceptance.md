# PagoVoz | E1-P05 — Criterios de aceptación de seguridad

Complementa la [matriz P04](../testing/feasibility-test-matrix.md); no altera sus resultados. PS = prueba de seguridad futura; L local, R remoto. Todas PENDIENTE; no existe aún APK, listener, parser, TTS ni firmware de PagoVoz comprobado. Utilizar fixtures sintéticos y equipo propio autorizado. No clonar apps bancarias, provocar fallos financieros reales ni conservar datos reales. Resultado obtenido vacío hasta ejecución. Para fuentes reales aplicar protocolo P04, no pruebas ofensivas sobre sistemas bancarios.

| ID | Alcance | Control | Referencia P04 | Escenario | Resultado esperado | Obtenido | Estado |
|---|---|---|---|---|---|---|---|
| PS-01 | L | CS-01 | PV04-05/06/12/30 | Denegar, revocar, desconectar y pausar con cola | Sin admisión nueva; cancelar pendientes, detener audio cuando posible; estado visible | — | PENDIENTE |
| PS-02 | L | CS-02 | PV04-07/27 | App propia imitadora con paquete diferente; fuente no habilitada | Rechazar antes de acceder a campos de texto | — | PENDIENTE |
| PS-03 | L | CS-02 | PV04-07/27 | Fixture de identidad con firma errónea, ausente, rotación autorizada/no autorizada, firmantes múltiples y cambio de versión | Solo aceptar identidad y formato comprobados; no confiar por nombre ni primera instalación | — | PENDIENTE |
| PS-04 | L | CS-03/10 | PV04-16 a 21/26/28 | Fixtures negativos: monto ambiguo, enorme, inválido, texto redactado, grupo, captura, reversión y formato nuevo | Cero anuncios de ingreso; error categórico sin payload | — | PENDIENTE |
| PS-05 | L | CS-04 | PV04-22/23/24/25 | Repetición A, dos identidades A/B de monto igual, pendiente a completado, identidad incierta | 1, 2, 1 y 0 anuncios respectivamente; no dedup por importe | — | PENDIENTE |
| PS-06 | L | CS-04 | PV04-13/22/26 | Reinicio, TTL vencido, reloj retrocedido, historial al reconectar | No anunciar eventos históricos o ambiguos; no asumir identidad después de perder estado | — | PENDIENTE |
| PS-07 | L | CS-04/09 | PV04-29/33 | Ráfaga, saturación, caída antes/durante/después del audio | Admisión atómica, cola serial; saturación visible; sin replay automático de resultado incierto | — | PENDIENTE |
| PS-08 | L | CS-05 | PV04-28/35 | Estímulos sintéticos con marcadores de texto, OTP ficticio y cuenta ficticia; revisar errores, almacenamiento, logs y exportaciones | Ningún marcador prohibido en persistencia/logs/tráfico; no recopilar OTP/cuenta | — | PENDIENTE |
| PS-09 | L | CS-06 | PV04-35 | Backup/restauración/transferencia en APIs soportadas; inspección de claves y reset | No se trasladan pagos ni claves privadas; estado seguro si faltan claves; borrado según política | — | PENDIENTE |
| PS-10 | L | CS-06/07 | PV04-31/34/35 | Bloqueo, DND, voz offline no disponible, dispositivo perdido simulado | Audio bloqueado por defecto no activo; sin fallback cloud; controles y datos privados protegidos | — | PENDIENTE |
| PS-11 | L | CS-08 | PV04-27/34 | Usuario sin autorización intenta cambiar fuentes/voz; componente IPC desde app propia | Sin acceso administrativo ni inyección de pago; permiso de enlace del sistema respetado | — | PENDIENTE |
| PS-12 | L | CS-09 | PV04-10/11/13/14/33 | Servicio no disponible o TTS falla | Estado de indisponibilidad, sin prometer captura ni replay incierto | — | PENDIENTE |
| PS-13 | L | CS-10 | PV04-36 | Titular/vendedor explica diferencia aviso, movimiento oficial y audio no escuchado | Comprensión explícita; procedimiento de verificación ante duda; sin falsa garantía | — | PENDIENTE |
| PS-14 | R | CS-11 | RF-13/RNF-13 (nuevo) | Certificado inválido, host erróneo, texto claro e intermediario no autorizado | Canal rechazado; intermediario no conoce monto si no lo requiere; sin bypass TLS | — | PENDIENTE |
| PS-15 | R | CS-12 | RF-12/13 (nuevo) | Emparejamiento no autorizado, desafío repetido, dispositivo o comercio incorrecto | Rechazar; credenciales propias por dispositivo, sin acceso cruzado | — | PENDIENTE |
| PS-16 | R | CS-13 | RF-13/14 (nuevo) | Alterar monto, moneda, destino, vigencia o repetir evento auténtico | Rechazar alteración, destino incorrecto, replay y expirados; sin segundo anuncio | — | PENDIENTE |
| PS-17 | R | CS-13/14 | RF-14 (nuevo) | Desconexión, pérdida de ACK/estado dedup o reloj incierto | Sin replay automático ni eventos antiguos; bloquear hasta recuperar estado seguro | — | PENDIENTE |
| PS-18 | R | CS-14 | RF-12/14 (nuevo) | Revocar dispositivo online/offline, reconectar con credencial antigua | Nuevas entregas bloqueadas; autorización limitada por caducidad; no anunciar cola antigua | — | PENDIENTE |
| PS-19 | L,R | CS-15 | RNF-10/12 (nuevo) | Revisar dependencias, permisos, firma, secretos, licencias y facturación | Sin secretos, dependencias injustificadas, permisos sobrantes o servicios de pago; releases verificados | — | PENDIENTE |

## Puertas de aceptación

1. E1 documental: amenazas STRIDE, controles, política y pruebas trazables; todos los resultados pendientes, referencias oficiales consultadas, sin código ni dependencia añadida. No se certifica seguridad.
2. Antes de observador real: revisión de permiso/consentimiento, filtro previo, minimización, no logging/exportación y pruebas sintéticas de estas rutas. Sin fuente de firma confiable, no inspeccionar contenido bancario. Si no se dispone de herramienta segura, bloquear prueba L.
3. Antes de anuncios locales: P04 O/L/S/F aplicables y PS locales ejecutadas con evidencia desidentificada; cero falsos positivos en batería negativa y cero duplicados en casos de identidad fiable; revisar riesgos residuales, voz offline, concurrencia y pérdida de disponibilidad. No habilitar fuente si falta evidencia. Una aprobación de una versión no se traslada automáticamente a otra.
4. Antes de remoto: revisión de arquitectura/amenazas del transporte y hardware, pruebas PS-14 a 19 y controles locales pertinentes; demostrar cifrado, autenticación, autorización, anti-replay y revocación, incluido offline. Si el costo o hardware impide controles, no habilitar remoto.

Usar estados de P04: PENDIENTE, BLOQUEADO, APROBADO, FALLIDO, NO_APLICA con justificación. Registrar por variante y versión; no guardar datos prohibidos. Revisar amenazas y controles tras cambios de banco, Android, dependencias, protocolo o firmware. No equiparar aprobación documental con prueba de producción ni con conformidad legal o MASVS.

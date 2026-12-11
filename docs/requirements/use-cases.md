# PagoVoz | E1-P02 — Casos de uso y errores

## CU-01 — Autorizar y configurar (HU-01, HU-02)
Actor: propietario. Precondición: app instalada y configuración inicial. Flujo: leer aviso de privacidad; elegir continuar; abrir ajustes de Android; conceder acceso; volver y comprobar conexión; habilitar fuentes cuya identidad y formato fueron validados. Alternativas: negar o revocar permiso, fuente no soportada, listener desconectado. Resultado: estado activo únicamente si se reúnen condiciones; nunca acceder a credenciales.

## CU-02 — Interpretar aviso de ingreso (HU-03)
Actor externo: app bancaria. Precondición: escucha autorizada y fuente admitida. Flujo: recibir callback; comprobar origen; omitir resúmenes/no elegibles; interpretar con adaptador específico; validar importe, moneda, dirección, estado e identidad; reservar evento deduplicado; encolar. Alternativas: contenido oculto/ambiguo, app imitadora, envío, rechazo, pendiente o reversión; no anunciar. Resultado: candidato de ingreso notificado, no confirmación bancaria independiente.

## CU-03 — Reproducir varios ingresos (HU-04)
Actor: vendedor; sistema Android. Precondición: voz activa, lista y política de privacidad satisfecha. Flujo: aceptar identidades A y B de manera atómica, incluso con igual monto; encolar en orden de aceptación local (no orden bancario garantizado); reproducir A; esperar callback de fin/error; continuar B. Alternativas: duplicado A, fallo de voz, cola saturada, revocación o pausa; marcar error/incertidumbre y no repetir automáticamente. Resultado: locuciones separadas para eventos distinguibles; nunca afirmar que fueron escuchadas.

## CU-04 — Gestionar estado y privacidad (HU-05, HU-06, HU-07)
Actor: propietario. Flujo: consultar estado, probar voz con dato ficticio, pausar/reanudar, retirar fuente o borrar datos. Alternativas: permiso revocado, voz offline inexistente, pantalla bloqueada, reinicio. Resultado: no queda cola de anuncios pendientes al pausar; recuperación sin historial incierto, error visible sin información bancaria.

## CU-05 — Vincular y retirar dispositivo (HU-08; futuro remoto)
Actor: propietario; ESP32. Precondición: modo remoto autorizado. Flujo: verificar posesión/identidad de dispositivo, asignar destino, emitir autorización revocable; consultar y retirar vinculación. Alternativas: dispositivo desconocido, pérdida o robo, intento de vinculación sin consentimiento. Resultado: solo destino autorizado recibe nuevos eventos; revocación no puede borrar audio ya reproducido.

## CU-06 — Entregar evento remoto (HU-09; futuro remoto)
Actores: Android, ESP32, vendedor. Precondición: evento aceptado, vínculo válido y conexión. Flujo: emitir ID opaco, monto, moneda, destino y expiración, con autenticación; receptor verifica identidad/destino/vigencia y reserva dedup; reproduce y registra estado mínimo; confirma estado de entrega. Alternativas: mensaje modificado/repetido, red caída, ACK perdido o audio incierto, revocación o expiración. Resultado: no reproducir eventos no autorizados; reintentar solo cuando no implica duplicación y dentro de vigencia. Protocolo y claves se diseñarán después.

## Catálogo de escenarios de error

| ID | Caso | Respuesta esperada | CA |
|---|---|---|---|
| ER-01 | Acceso denegado/revocado | Desactivar escucha y cancelar pendientes; indicar motivo. | CA-01, CA-02 |
| ER-02 | Emisor no habilitado, falso o no verificable | Descartar antes de interpretar contenido. | CA-03, CA-04 |
| ER-03 | Monto/moneda ambiguos, contenido oculto | No anunciar ni registrar texto. | CA-07 |
| ER-04 | Envío, pendiente, rechazo, reversión | No anunciar ingreso; cambio posterior válido se evalúa aparte. | CA-06, CA-10 |
| ER-05 | Duplicado, resumen agrupado o identidad incierta | No confirmar ingreso adicional; marcar razón. | CA-08, CA-11 |
| ER-06 | Ráfaga de pagos distintos | Cola serial; saturación explícita, nunca descarte silencioso ni anuncio mezclado. | CA-09, CA-14 |
| ER-07 | TTS no inicializado, error o audio deshabilitado | Estado visible, no afirmar reproducción. | CA-14 |
| ER-08 | Reinicio, desconexión o muerte de proceso | No reproducir historial incierto; informar posible pérdida. | CA-15 |
| ER-09 | Bloqueo de pantalla | Respetar opción y plataforma; probar físicamente. | CA-16 |
| ER-10 | Dos cuentas indistinguibles | No inferir ni exponer identidad; no enrutamiento por cuenta. | CA-21 |
| ER-11 | Dispositivo no autorizado, robado o revocado | Bloquear nuevos eventos, revocar credencial. | CA-18 |
| ER-12 | Manipulación, replay, caducidad o ACK perdido | Rechazar o marcar entrega incierta; no duplicar voz. | CA-19, CA-20 |
| ER-13 | Sin red propia | Operación local condicionada a aviso recibido y TTS offline. | CA-22 |

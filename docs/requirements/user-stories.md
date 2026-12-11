# PagoVoz | E1-P02 — Historias de usuario y aceptación

Escenarios sintéticos de dominio, no mensajes auténticos ni formatos de entidades. Las pruebas de producto todavía no se han ejecutado. L = local posterior, R = remoto posterior.

| ID | Historia | Alcance | Requisitos |
|---|---|---|---|
| HU-01 | Como propietario, quiero entender y conceder/revocar el acceso para controlar mi privacidad. | L | RF-01, RF-09, RF-15 |
| HU-02 | Como propietario, quiero elegir varias fuentes oficiales para escuchar ingresos de mis aplicaciones compatibles. | L | RF-02, RF-03 |
| HU-03 | Como vendedor, quiero escuchar monto y moneda solo de ingresos completados para saber qué notificación llegó. | L | RF-04, RF-05, RF-15 |
| HU-04 | Como vendedor, quiero escuchar cada pago distinto una vez, incluso si los importes coinciden. | L | RF-06, RF-07 |
| HU-05 | Como propietario, quiero pausar y probar voz sin generar pagos falsos. | L | RF-08, RF-09 |
| HU-06 | Como propietario, quiero conocer interrupciones y retomar la escucha sin anuncios históricos inciertos. | L | RF-09, RF-10 |
| HU-07 | Como propietario, quiero minimizar y borrar el historial para proteger la información del negocio. | L | RF-11, RF-15 |
| HU-08 | Como propietario, quiero vincular y revocar un altavoz remoto sin dejar mi teléfono en la tienda. | R | RF-12, RF-13 |
| HU-09 | Como vendedor, quiero recibir avisos remotos sin exponer datos bancarios y sin duplicados. | R | RF-13, RF-14, RF-15 |

## Criterios Given / When / Then (Dado / Cuando / Entonces)

| ID | HU | Dado | Cuando | Entonces |
|---|---|---|---|---|
| CA-01 | HU-01 | Acceso desactivado | Usuario no consiente | Sin captura/anuncio; estado desactivado y explicación. |
| CA-02 | HU-01 | Escucha activa con cola | Usuario revoca permiso | Detener lectura; cancelar pendientes; estado sin acceso cuando se detecta la revocación. |
| CA-03 | HU-02 | Dos fuentes oficialmente verificadas y habilitadas | Cada una emite un evento sintético válido | Ambos se procesan con su estrategia; fuente ajena descartada. |
| CA-04 | HU-02 | App imitadora con etiqueta igual | Publica texto similar | Sin anuncio: origen no confiable. |
| CA-05 | HU-03 | Ingreso sintético completado de 20,50 BOB | Se acepta | Voz dice monto y moneda correctos, sin nombre de pagador. |
| CA-06 | HU-03 | Evento enviado, pendiente, rechazado o revertido | Se interpreta | Sin anuncio de ingreso en cada variante. |
| CA-07 | HU-03 | Moneda ausente no inferible, monto múltiple ambiguo o texto oculto | Se interpreta | Sin anuncio; diagnóstico genérico. |
| CA-08 | HU-04 | Identidad A aceptada | A se repite/actualiza sin cambiar transacción | Un solo anuncio total. |
| CA-09 | HU-04 | A y B distintos, ambos 20 BOB | Llegan simultáneamente | Dos anuncios separados y completos, sin dedup por monto. |
| CA-10 | HU-04 | Pendiente con identidad fiable A | A pasa a completado | Un anuncio en completado; repetición posterior no anuncia. |
| CA-11 | HU-04 | Identidad insuficiente para distinguir eventos | Llegan dos avisos similares | No anunciar como ingresos independientes; indicar incertidumbre. |
| CA-12 | HU-05 | Voz pausada | Llega ingreso válido | No anuncia ni se reproduce luego automáticamente. |
| CA-13 | HU-05 | Voz disponible | Se pulsa prueba | Audio etiquetado como prueba, sin registro de pago ni envío remoto. |
| CA-14 | HU-06 | Listener desconectado / TTS fallido | Se detecta fallo | Estado de indisponibilidad; no afirmar que todos los pagos fueron capturados. |
| CA-15 | HU-06 | Se reinicia el proceso con audio de resultado incierto | Se recupera | No repetir automáticamente; avisar estado incierto sin datos privados. |
| CA-16 | HU-06 | Pantalla bloqueada y opción de voz bloqueada desactivada | Llega evento | Sin audio; si opción activada y plataforma lo permite, una sola locución tras validación. |
| CA-17 | HU-07 | Historial opcional y dedup mínimo | Usuario solicita borrado total | Eliminar ambos y advertir pérdida de protección previa; no reproducir historial antiguo. |
| CA-18 | HU-08 | Dispositivo no autorizado o revocado | Solicita evento nuevo | Acceso denegado; sin datos del pago. |
| CA-19 | HU-09 | Evento remoto válido | Se reenvía, modifica o llega expirado | Sin nuevo audio; rechazo o dedup según condición. |
| CA-20 | HU-09 | Dispositivo desconectado | Reconecta con eventos expirados o resultado de audio incierto | No anunciar automáticamente; estado remoto informa pérdida/incertidumbre. |
| CA-21 | HU-03 | Dos cuentas del mismo emisor no distinguibles | Se intenta atribuir pago a una cuenta | No atribuir ni dirigir por cuenta; si el ingreso en sí es inequívoco, solo monto global autorizado. |
| CA-22 | HU-06 | Evento válido de fuente admitida, voz offline lista | Se corta red propia tras recibir evento | Anuncio local disponible; no implica que el banco notifique offline. |

# PagoVoz | E1-P04 — Matriz de pruebas

Estado inicial: todos los casos PENDIENTE, ningún resultado obtenido. O = observación física sin PagoVoz; L = listener autorizado; S = sintético; F = integración futura. Ejecutar según [protocolo](feasibility-test-plan.md) y registrar cada repetición en la [plantilla](feasibility-run-template.md). Los casos L/S/F requieren herramientas no entregadas aquí. Datos monetarios de ejemplo completamente ficticios. En O/L los importes reales los elige el titular y no se registran. Los criterios son objetivos, no hallazgos.

| ID | Nivel | Trazabilidad | Descripción | Entrada / condición | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| PV04-01 | O | RF-03/RNF-11 | Recepción visible | Ingreso autorizado; 3 repeticiones | Notificación visible y movimiento oficial coincidente; registrar demora o ausencia | — | PENDIENTE |
| PV04-02 | O | RF-04 | Monto visible | Ingreso autorizado de monto elegido por titular | Titular clasifica monto como coincidente, ausente o ambiguo | — | PENDIENTE |
| PV04-03 | O | RF-04 | Moneda visible | Ingreso autorizado | Moneda visible inequívoca o no determinable; no inferir de idioma | — | PENDIENTE |
| PV04-04 | O | RF-05 | Dirección y estado visibles | Ingreso y envío autorizado opcional | Distinguir ambos y estado si visible; registrar ausencia sin inferir | — | PENDIENTE |
| PV04-05 | L | RF-01/RF-09 | Acceso denegado | Sin permiso, estímulo sintético | Sin procesamiento; estado no autorizado | — | PENDIENTE |
| PV04-06 | L | RF-01/RF-03 | Autorización y conexión | Conceder acceso en Ajustes; estímulo autorizado | Conectado antes de callbacks; nueva notificación recibida | — | PENDIENTE |
| PV04-07 | L | RF-02/RNF-02 | Origen y firma | App oficial instalada y referencia confiable | Paquete y firma contrastados; si falta referencia no habilitar | — | PENDIENTE |
| PV04-08 | L | RF-03/RNF-01 | Campos accesibles | Ingreso autorizado | Registrar presencia de campos permitidos, sin texto; detectar redacción | — | PENDIENTE |
| PV04-09 | L | RF-04/RF-05 | Semántica real accesible | Ingreso autorizado | Monto, moneda, recibido y completado inequívocos y concordantes con titular | — | PENDIENTE |
| PV04-10 | L | RF-10 | Pantalla bloqueada y apagada | Estímulo autorizado por variante | Recepción y demora observadas; ausencia es limitación; sin inferir audio | — | PENDIENTE |
| PV04-11 | L | RF-10 | Segundo plano | Minimizar observador; estímulo autorizado | Callback si conectado; registrar pérdida o desconexión | — | PENDIENTE |
| PV04-12 | L | RF-01/RF-09 | Revocación | Revocar en Ajustes; estímulo sintético posterior | No admitir eventos nuevos; estado sin acceso | — | PENDIENTE |
| PV04-13 | L | RF-10/RNF-14 | Reconexión y reinicio | Desconectar/reconectar o reiniciar; estímulo nuevo | Estado real y recepción nueva; no asumir recuperación histórica | — | PENDIENTE |
| PV04-14 | L | RF-10/RNF-14 | Ahorro y detención forzada | Variantes separadas con estímulo sintético | Registrar recepción/interrupción y recuperación; no declarar captura continua | — | PENDIENTE |
| PV04-15 | L | RF-03 | Notificaciones bancarias desactivadas | Solo si titular autoriza cambiar ajuste; observar sin provocar pagos | No atribuir ausencia a inexistencia de pago; restaurar ajuste | — | PENDIENTE |
| PV04-16 | S | RF-04 | Monto exacto y decimal | BOB 20.35 ficticio en formato de fixture validado | 2035 unidades menores; sin redondeo flotante | — | PENDIENTE |
| PV04-17 | S | RF-04 | Monto inválido o ambiguo | Ausente, cero, negativo, dos cifras candidatas, separador ambiguo | Rechazar cada variante | — | PENDIENTE |
| PV04-18 | S | RF-04 | Moneda inválida o no soportada | Sin moneda inequívoca; moneda distinta de BOB MVP | No aceptar ni convertir automáticamente | — | PENDIENTE |
| PV04-19 | S | RF-05 | Ingreso completado | A recibido completado BOB 20.00, origen de fixture confiable | Un evento candidato | — | PENDIENTE |
| PV04-20 | S | RF-05 | Enviado, pendiente, rechazado o revertido | Cuatro fixtures independientes | Cero eventos candidatos por variante | — | PENDIENTE |
| PV04-21 | S | RF-05 | Estado o dirección desconocidos | Dos fixtures con campo ambiguo | Cero eventos candidatos | — | PENDIENTE |
| PV04-22 | S | RF-06 | Duplicado y actualización | A completado dos veces; actualización sin cambio de identidad | Un solo evento admitido | — | PENDIENTE |
| PV04-23 | S | RF-06 | Dos ingresos simultáneos iguales | A y B BOB 20.00 con identidad distinta fiable | Dos eventos admitidos | — | PENDIENTE |
| PV04-24 | S | RF-06 | Transición pendiente a completado | A pendiente, A completado, A repetido | Un evento solo al completar | — | PENDIENTE |
| PV04-25 | S | RF-06 | Identidad ambigua y cuentas múltiples | Mismo monto y clave reutilizada; dos cuentas indistinguibles | No confirmar evento ambiguo ni inventar cuenta | — | PENDIENTE |
| PV04-26 | S | RF-03 | Grupo y notificación histórica | Resumen agrupado, detalle y evento previo a conexión | Solo detalle nuevo inequívoco; sin repetir historial | — | PENDIENTE |
| PV04-27 | S | RF-02/RNF-02 | Fuente imitadora o retirada | App de prueba con nombre parecido, firma/paquete distinto; fuente deshabilitada | Rechazar antes de leer contenido | — | PENDIENTE |
| PV04-28 | S | RNF-01/RF-15 | OTP, comprobante, chat y texto redactado | Fixtures no sensibles que representan cada categoría | No recoger datos ni aceptar pago | — | PENDIENTE |
| PV04-29 | F | RF-07/RNF-04 | Ráfaga de diez pagos | 10 eventos sintéticos distintos | 10 anuncios serializados completos; sin solapamiento | — | PENDIENTE |
| PV04-30 | F | RF-08/RF-09 | Pausa y revocación con cola | Dos eventos ficticios y cambio de autorización durante audio | Cancelar cola y detener audio cuando posible; sin nuevos anuncios | — | PENDIENTE |
| PV04-31 | F | RNF-06 | Modo local sin red | Modo avión, voz local lista, estímulo sintético | Anuncio local sin red propia; no prueba de entrega bancaria offline | — | PENDIENTE |
| PV04-32 | F | RNF-05 | Latencia de voz | 30 estímulos aislados con cola vacía | p95 ≤ 2 s, ningún fallo; informar muestras y condiciones | — | PENDIENTE |
| PV04-33 | F | RF-10/RNF-14 | Muerte de proceso y error TTS | Interrumpir antes/durante/después de audio; motor indisponible | Estado de fallo o incertidumbre; no reanunciar automáticamente | — | PENDIENTE |
| PV04-34 | F | RF-10/RNF-09 | Privacidad y accesibilidad de audio | Bloqueo por defecto/opt-in, volumen, DND, TalkBack | Respetar configuración; no audio bloqueado por defecto; controles accesibles | — | PENDIENTE |
| PV04-35 | F | RNF-01/RNF-07/RNF-15 | Inspección de datos y red | Fixtures ficticios y revisión de persistencia, backup, logs, red | Sin payload, datos sensibles, telemetría ni tráfico propio; mínimo dedup | — | PENDIENTE |
| PV04-36 | F | RF-15/RNF-08 | Comprensión del aviso | Titular lee onboarding y flujo de error | Distingue notificación de verificación bancaria independiente | — | PENDIENTE |

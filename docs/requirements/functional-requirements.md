# PagoVoz | E1-P02 — Requisitos funcionales

Estado: propuesta para aprobación; ningún requisito se declara implementado.
Ámbito: Bolivia, comercios pequeños. BOB es la moneda inicial propuesta. La compatibilidad de cada banco y versión queda pendiente de P03/P04. E1 entrega especificaciones; L = producto local posterior, R = remoto posterior. M = imprescindible; S = deseable.

## Actores y límites

| Actor | Responsabilidad y límite |
|---|---|
| Propietario | Configura aplicaciones autorizadas, consiente el acceso, activa/pausa voz y controla dispositivos y privacidad; no entrega credenciales bancarias a PagoVoz. |
| Vendedor | Escucha el monto o aviso de indisponibilidad; verifica el pago por el procedimiento del comercio si existe duda; no accede a la cuenta ni al contenido de mensajes. |
| Aplicación Android (sistema bajo estudio) | Recibe callbacks autorizados, filtra, interpreta, deduplica y coordina anuncios; no mueve dinero ni certifica depósitos. |
| Aplicaciones bancarias (sistemas externos) | Emiten notificaciones según sus propias políticas; no se presupone API, formato, cuenta identificable ni disponibilidad. |
| ESP32 (sistema externo futuro) | Recibe y reproduce únicamente eventos mínimos autenticados destinados al dispositivo; no lee cuentas ni mensajes originales. |
| Android (plataforma externa) | Gestiona acceso a notificaciones, ciclo del listener y audio; puede limitar disponibilidad del contenido. |

## Catálogo

| ID | Prioridad / alcance | Requisito verificable | Criterio de aceptación resumido |
|---|---|---|---|
| RF-01 | M/L | Mostrar aviso de alcance y consentimiento antes de solicitar acceso de notificaciones mediante ajustes del sistema. | Si no hay autorización, no hay lectura ni anuncio; estado visible. |
| RF-02 | M/L | Permitir al propietario seleccionar y retirar fuentes oficiales soportadas, verificar origen por metadatos del sistema y firma conocida cuando sea viable. | Nombre/icono/texto no son prueba de origen; identidad no comprobable o fuente no habilitada se rechaza. |
| RF-03 | M/L | Recibir nuevas notificaciones autorizadas, distinguir actualización, resumen agrupado y evento nuevo. | No anunciar resúmenes o historial ambiguo al iniciar; no leer fuentes ajenas más allá del filtro de origen. |
| RF-04 | M/L | Aplicar interpretación específica por entidad y versión; extraer monto positivo exacto y moneda explícita o inequívocamente definida por evidencia del formato. | Sin monto/moneda inequívocos o formato no soportado, no anunciar. |
| RF-05 | M/L | Clasificar dirección y estado: recibido, enviado, desconocido; completado, pendiente, rechazado, revertido, desconocido. | Solo recibido y completado inequívocos candidatos a anuncio; demás se descartan. |
| RF-06 | M/L | Distinguir eventos repetidos de pagos independientes usando evidencia de identidad y transiciones. | Reenvío/actualización del mismo evento no se anuncia otra vez; dos pagos de igual importe con identidad distinta sí; si no se distinguen, indicar incertidumbre sin confirmar. |
| RF-07 | M/L | Encolar eventos válidos de forma serializada y reproducir voz local en español. | Dos pagos válidos simultáneos generan dos anuncios completos sin superposición. |
| RF-08 | M/L | Activar, pausar y probar voz con datos ficticios y etiqueta de prueba. | Pausar impide nuevos anuncios y cancela cola pendiente; prueba no se registra como pago. |
| RF-09 | M/L | Mostrar estado de acceso, listener, fuente, voz y errores sin mostrar datos privados. | Revocación, desconexión o TTS indisponible se informan sin afirmar recepción exitosa. |
| RF-10 | M/L | Gestionar desconexión/reconexión, bloqueo de pantalla y reinicio con política conservadora. | No garantizar captura en interrupciones; reconciliación sin reproducir historial incierto; pantalla bloqueada según prueba y configuración explícita. |
| RF-11 | S/L | Permitir borrar datos mínimos de historial y desactivar fuentes. | Borrado explícito elimina historial seleccionado; conserva solo tombstones mínimos durante ventana documentada si se requiere evitar duplicados, con opción de borrar todo y advertencia. |
| RF-12 | M/R | Vincular dispositivo mediante autorización del propietario y permitir revocación individual. | Dispositivo no vinculado/revocado no puede acceder a eventos nuevos; no hay acceso a cuentas. |
| RF-13 | M/R | Enviar solamente evento mínimo, autenticado y destinado a establecimiento/dispositivo. | Rechazar manipulación, destino incorrecto, repetición, evento expirado o identidad no autorizada. |
| RF-14 | M/R | Gestionar entrega, expiración, confirmación y reconexión remota sin repetir anuncios automáticamente ante incertidumbre. | Estado de transporte no equivale a pago verificado ni audio escuchado; no repetir eventos caducados. |
| RF-15 | M/L,R | Comunicar que la fuente es una notificación y no una verificación bancaria independiente. | En onboarding y ayuda se explica; voz propuesta: «Notificación de pago recibido: veinte bolivianos». Si hay duda, comprobar en canal oficial. |

## Reglas de negocio

- RN-01: nunca interpretar una captura, comprobante adjunto, SMS, correo, mensaje de chat o texto reenviado como pago confirmado.
- RN-02: filtrar origen antes de examinar campos; no copiar extras completos. Los textos elegibles se procesan transitoriamente en memoria; no recopilar OTP ni números de cuenta.
- RN-03: representar importes con unidades menores enteras o decimal exacto; no usar coma flotante. Rechazar cero, negativos, moneda desconocida y separadores ambiguos; no elegir automáticamente el primer número.
- RN-04: no deduplicar solo por monto, banco o proximidad temporal. Una clave de notificación puede identificar actualizaciones y no necesariamente una transacción; nunca asumir equivalencia entre distintas fuentes o cuentas.
- RN-05: transición pendiente → completado puede anunciarse una vez si identidad y transición son fiables. Rechazo/reversión posterior no implica nuevo ingreso; presentar advertencia no monetaria si se implementa y valida.
- RN-06: ante fallo de identidad, texto redactado, resumen, dirección/estado ambiguo, o moneda no fiable, no anunciar; exponer solamente razón categórica.
- RN-07: si se reciben pagos mientras se encuentra activa la escucha y la voz falla, indicar fallo. No reanudar audio automáticamente si es incierto que ya se reprodujo. No prometer exactamente una vez ante caída de proceso o fallo del altavoz.
- RN-08: control de duplicados y cola deben ser atómicos frente a concurrencia. Aceptación, encolado, reproducción iniciada, finalizada e incierta son estados diferenciados; no confundir aceptación con escucha humana.
- RN-09: dos cuentas de una misma aplicación pueden no distinguirse. No inventar identificación de cuenta; si se necesitan destinos separados, queda bloqueado hasta demostrar diferenciación fiable sin recopilar datos sensibles.
- RN-10: modo local no requiere servidor ni internet propio una vez recibida la notificación y disponible voz sin red. La entidad puede requerir conexión. No habilitar modo remoto por defecto.
- RN-11: anuncios por pantalla bloqueada requieren decisión explícita del propietario y disponibilidad demostrada; desactivados por defecto en esta propuesta.
- RN-12: activar/pausar o retirar fuente no dispara reproducción retroactiva; al revocar acceso, cancelar anuncios pendientes y detener reproducción en curso cuando sea posible.

# PagoVoz | E1-P05 — Política de tratamiento de datos

Propuesta de ingeniería, no política legal definitiva. Aplica a implementación y pruebas futuras. Referencias: [RNF](../requirements/non-functional-requirements.md), [amenazas](threat-analysis.md) y [plantilla P04](../testing/feasibility-run-template.md).

## Minimización y ciclo de vida

| Dato | Finalidad | Tratamiento local | Retención propuesta | Remoto futuro |
|---|---|---|---|---|
| Paquete/perfil, versión, certificados públicos de referencia | Filtrar identidad | Configuración privada de fuentes autorizadas | Hasta retiro/reset; referencias públicas sin datos de usuario | No enviar por defecto |
| Campos elegibles de notificación | Interpretación específica | Solo memoria temporal después de filtro, liberar referencias al terminar; sin volcados | Duración del procesamiento, sin prometer borrado físico de memoria JVM | Prohibido |
| OTP, credenciales, cuenta, saldo, nombre, comprobante, referencia bancaria cruda | Ninguna | No solicitar, extraer, almacenar ni registrar; descartar campos innecesarios | Ninguna | Prohibido |
| Importe exacto y moneda | Anuncio | Evento y cola en memoria; frase generada al TTS local | Hasta finalizar/cancelar/expirar; sin historial por defecto | Solo con opt-in y destino autorizado |
| Evidencia de identidad de evento | Deduplicación | Preferir ID opaco; si se requiere derivación de identidad fiable, HMAC con clave privada y ámbito de fuente/perfil, solo entrada mínima justificada en memoria; no hash simple ni payload completo | Ventana provisional 24 h, revisar en P04/P06; sin identidad fiable no anunciar | ID opaco de PagoVoz, no referencia bancaria |
| Estado dedup, expiración | Evitar replay local y audio incierto | Almacenamiento privado protegido si necesario; transiciones atómicas | TTL provisional 24 h; purga al vencer, revisar reloj/reinicio | Estado por destino con vigencia antirreplay propia |
| Configuración y consentimiento | Control del titular | Preferencias privadas, estado y versión del aviso | Hasta cambio o reset | No transmitir salvo configuración imprescindible de vinculación |
| Historial opcional de monto | Consulta solicitada por titular | Desactivado por defecto y fuera del MVP hasta justificarlo | No se habilita sin plazo, cifrado y borrado definidos | No compartir |
| Códigos de diagnóstico y conteos agregados | Detectar fallos | Sin monto real, texto, ID de notificación o timestamp bancario exacto | Solo sesión por defecto; exportación desidentificada revisada por titular | No telemetría |
| Claves y autorización remota | Vincular dispositivos | Fuera de E1; claves separadas por finalidad y destino, protegidas | Hasta caducidad, rotación o revocación | Solo claves públicas o material de protocolo previsto; nunca clave privada del teléfono |

Montos son sensibles aunque no haya nombres. Identificadores opacos y HMAC son seudónimos, no garantía de anonimato. No retener identificadores bancarios crudos. Si el producto no puede generar identidad fiable sin acceder a datos prohibidos, la fuente se bloquea. No añadir identificadores de cuenta para resolver múltiples cuentas; separación de destinos queda pendiente si no se distingue de forma segura. Un TTL finito no garantiza deduplicación de notificaciones antiguas: rechazar historial/identidad incierta y probar reinicio y retroceso del reloj.

## Consentimiento, configuración y borrado

Aviso propuesto antes de abrir Ajustes: «Android permite que PagoVoz reciba notificaciones de otras aplicaciones mediante un acceso especial que puede incluir información personal. PagoVoz filtra las fuentes habilitadas antes de interpretar sus mensajes; no solicita credenciales ni guarda el texto. El monto puede escucharse en el entorno. El aviso no verifica el depósito directamente con el banco. Puedes pausar o revocar el acceso en cualquier momento». Mostrar opciones de continuar y cancelar sin bloquear acceso a la explicación. No activar fuentes, voz bloqueada ni modo remoto automáticamente; consentimiento separado para remoto/destino y para audio bloqueado.

Al pausar o revocar acceso, no admitir eventos; invalidar cola y audio en curso cuando posible, liberar texto temporal. Retirar fuente elimina autorización/configuración específica y cancela sus eventos; conservar solo marcas mínimas de dedup hasta TTL si el titular elige conservar protección, sin texto ni monto. Borrar historial opcional (si se implementa) no elimina marcas dedup salvo petición explícita de borrar todo. Reset elimina datos locales y claves propias cuando procede, advierte que se pierde estado de deduplicación; reiniciar en estado deshabilitado, sin reproducir historial ni aceptar eventos ambiguos. No prometer borrado de datos del banco, memoria física o dispositivo remoto offline. Revocar dispositivo corta entregas nuevas; no reactivar credenciales antiguas.

## Límites de permisos y salida

MVP local: no pedir INTERNET para PagoVoz mientras no sea necesario, ni contactos, cámara, micrófono, SMS, ubicación, almacenamiento general, accesibilidad o QUERY_ALL_PACKAGES por defecto. Revisar manifiesto fusionado y comportamiento de dependencias. El motor TTS puede ser otra app con sus propios permisos: elegir voz local sin requisito de red y comprobar comportamiento, sin enviar texto original ni usar fallback remoto. Pruebas offline no demuestran entrega bancaria offline. Respetar restricciones de Android 15+ sobre OTP; no buscar mecanismos alternativos de lectura. El audio en comercio revela importe a quienes estén cerca; propietario decide volumen y contexto.

Exclusión de backups y transferencia de dispositivo requiere revisar reglas según API y fabricante; no asumir que un único flag cubre todas las variantes. No guardar logs sensibles en debug ni release. Fixtures solo sintéticos, sin copiar notificaciones reales. Evidencia física fuera del repositorio: presencia/coincidencia de campos, versión, conteos y tiempos relativos, según P04; no capturas, dumpsys notification, bugreports o logs indiscriminados. No subir evidencia real a Git ni compartirla por chat.

## Evento remoto mínimo (contrato conceptual, sin implementación)

Campos candidatos: versión de esquema, ID opaco generado por PagoVoz, destino opaco autorizado, importe entero en unidades menores, moneda, instante de emisión y caducidad, metadatos criptográficos indispensables para autenticación/antirreplay. Tipo fijo de aviso de ingreso, no texto de notificación. Los metadatos de emisión no son hora bancaria. El receptor solo genera la frase local; no recibe nombre de pagador, cuenta, saldo, OTP, banco por defecto o historial. El intermediario no debe leer el monto si no es necesario; cifrado extremo a extremo por destino a definir. No almacenar cola indefinidamente; expiración corta y margen de reloj pendientes de pruebas. No se eligen broker, nube, API, base de datos, algoritmo de emparejamiento ni servicio facturable aquí.

## Respuesta a incidentes

Ante anuncio sospechoso, detener voz/escucha de la fuente afectada, contrastar movimiento en app oficial por titular, revisar versiones y evidencia no sensible. Ante pérdida del teléfono o ESP32, suspender modo remoto y revocar credenciales del dispositivo cuando exista esa función, bloquear acceso local con mecanismos de plataforma y contactar al banco si corresponde. Si se detecta filtración, detener la funcionalidad, contener/eliminar datos bajo control, rotar claves propias, informar al titular y revisar antes de reactivar; no solicitar credenciales bancarias. No exponer datos reales en tickets. Toda corrección de parser, política o fuente exige pruebas de regresión y nueva revisión.

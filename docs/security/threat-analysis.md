# PagoVoz | E1-P05 — Modelo de amenazas

Fecha: 2026-12-10. Estado: diseño documental, controles no implementados ni validados. Alcance L = MVP local posterior; R = remoto futuro. Complementa [requisitos](../requirements/functional-requirements.md), [restricciones](../requirements/non-functional-requirements.md), [decisión P03](../feasibility/notification-analysis-decision.md) y [plan P04](../testing/feasibility-test-plan.md). No constituye auditoría ni certificación MASVS.

## Activos, actores y fronteras de confianza

Activos: integridad de anuncios, disponibilidad de escucha, autorización del propietario, datos transitorios de notificaciones, estado de deduplicación y configuración; en R, credenciales propias del dispositivo y eventos mínimos. El propietario administra; el vendedor solo escucha avisos y sigue el procedimiento de verificación del comercio. El banco y Android son externos; no se confía en contenido textual por sí solo. Una app oficial también puede emitir notificaciones erróneas, ambiguas o retrasadas.

Flujo L: aplicación emisora → Android → listener autorizado → filtro de origen/perfil/firma → adaptación específica de fuente → identidad/deduplicación → cola → TTS local → entorno físico. La autorización del listener tiene alcance amplio a nivel del sistema: el filtro de PagoVoz reduce tratamiento, no restringe el permiso de Android. Los extras cruzan una frontera de entrada no confiable. La voz cruza una frontera física: personas cercanas pueden oír el monto. El almacenamiento local y su backup son otra frontera. R añade teléfono → red/posible intermediario → dispositivo autorizado → altavoz, con nuevas fronteras y riesgo de pérdida de conectividad. No se decide proveedor ni protocolo de aplicación aquí.

Supuestos: dispositivo con Android legítimo y actualizado, app bancaria instalada de fuente oficial y referencia de firma confiable obtenida independientemente. Root, malware privilegiado, compromiso bancario, manipulación física y coerción quedan como riesgos residuales; no se garantiza su detección. Nunca usar PagoVoz como única evidencia para entregar bienes ante dudas, valores relevantes o ausencia de aviso.

## Evaluación STRIDE

S = suplantación; T = manipulación; R = repudio; I = divulgación; D = denegación de servicio; E = elevación de privilegios. Probabilidad P (1 baja, 2 media, 3 alta) e impacto I (1 menor, 2 relevante, 3 grave) son estimaciones cualitativas de diseño, no frecuencias medidas. P×I: 1–2 bajo, 3–4 medio, 6 alto, 9 crítico. Todo riesgo alto/crítico sin control probado bloquea habilitar la funcionalidad afectada. Riesgo residual requiere revisión humana; no se da por mitigado en E1.

| ID | STRIDE / alcance | Amenaza y consecuencia | P | I | Riesgo | Control propuesto | Prueba futura |
|---|---|---|---|---|---|---|---|
| AM-01 | S/L | App imitadora o paquete reinstalado con otra firma; falso ingreso | 3 | 3 | 9 crítico | CS-02 | PS-02, PS-03 |
| AM-02 | T/L | Texto manipulado, formato nuevo o notificación agrupada; monto/estado incorrecto | 3 | 3 | 9 crítico | CS-03 | PS-04 |
| AM-03 | T/L | Repetición, reutilización de clave o carrera entre callbacks; doble anuncio o pérdida | 3 | 3 | 9 crítico | CS-04 | PS-05, PS-06, PS-07 |
| AM-04 | I/L | Lectura de fuentes ajenas u OTP; exposición de terceros | 3 | 3 | 9 crítico | CS-01, CS-03, CS-05 | PS-01, PS-08 |
| AM-05 | I/L | Texto, cuenta, monto o identificador filtrado por logs, backup o TTS externo | 3 | 3 | 9 crítico | CS-05, CS-06, CS-07 | PS-08, PS-09, PS-10 |
| AM-06 | I/E/L | Robo de celular, cambio de configuración o acceso no autorizado | 2 | 3 | 6 alto | CS-06, CS-07, CS-08 | PS-10, PS-11 |
| AM-07 | D/L | Revocación, desconexión, batería, fallo TTS o saturación; silencio engañoso | 3 | 3 | 9 crítico | CS-01, CS-09 | PS-01, PS-07, PS-12 |
| AM-08 | R/L | Incertidumbre tras caída durante audio; atribución incorrecta de entrega | 2 | 3 | 6 alto | CS-04, CS-09, CS-10 | PS-07, PS-12, PS-13 |
| AM-09 | I/L,R | Personas cercanas escuchan montos o deducen actividad comercial | 3 | 2 | 6 alto | CS-07, CS-10 | PS-10, PS-13 |
| AM-10 | E/L | Componente exportado o acceso de vendedor habilita fuente/configuración indebida | 2 | 3 | 6 alto | CS-08 | PS-11 |
| AM-11 | T/S/R | Intercepción, manipulación, destino incorrecto o dispositivo falso | 3 | 3 | 9 crítico | CS-11, CS-12 | PS-14, PS-15 |
| AM-12 | T/R | Reenvío, evento caducado o pérdida de estado antirreplay | 3 | 3 | 9 crítico | CS-13 | PS-16, PS-17 |
| AM-13 | E/I/R | Robo ESP32, credencial compartida o revocación no aplicada | 2 | 3 | 6 alto | CS-12, CS-14 | PS-15, PS-18 |
| AM-14 | D/R | Red interrumpida, intermediario indisponible o reloj no confiable | 3 | 3 | 9 crítico | CS-13, CS-14 | PS-17, PS-18 |
| AM-15 | T/E/L,R | Dependencia, APK o firmware comprometido; acceso indebido | 2 | 3 | 6 alto | CS-15 | PS-19 |
| AM-16 | S/R/L | Captura de comprobante, notificación auténtica errónea o reversión; falsa certeza bancaria | 3 | 3 | 9 crítico | CS-03, CS-10 | PS-04, PS-13 |

## Controles de seguridad (propuestos)

- CS-01 (RF-01/RF-09): consentimiento explícito previo a Ajustes, permiso y conexión comprobados; revalidar en admisión y antes de salida. Pausa, revocación y retiro de fuente invalidan trabajos pendientes; cancelar audio cuando posible. No pedir root, accesibilidad, SMS ni permisos para recuperar contenido restringido.
- CS-02 (RF-02/RNF-02): lista de paquete, perfil personal y certificado(s) de referencia obtenidos por canal oficial confiable, más versión/formato validado. Comprobar antes de examinar extras. No confiar en nombre, icono, texto ni certificado aprendido de la primera app encontrada. Considerar API 28+, rotación validada y conjunto completo de firmantes múltiples; si no se puede verificar identidad, bloquear fuente. No se inventan huellas, no solicitar visibilidad global de paquetes por defecto. Revalidar al actualizar/reinstalar o retirar una fuente. Identidad de app no es autenticidad de una transacción.
- CS-03 (RF-03/04/05): tratar entrada como no confiable, tamaño acotado y campos mínimos; formato validado por entidad/versión, monto positivo exacto en unidades menores, moneda inequívoca BOB MVP, ingreso completado y no ambiguo. Rechazar textos redactados, OTP, resúmenes, capturas, envíos, pendientes, rechazados, revertidos o desconocidos. No usar regex universal ni interpretar el primer número.
- CS-04 (RF-06/07): identidad respaldada por evidencia; clave Android no equivale a transacción, no deduplicar por monto. Admisión y estado de dedup atómicos frente a concurrencia; distinguir actualización de evento nuevo. No reanunciar historial al conectar ni audio incierto tras caída. La ventana de 24 h es provisional y no garantiza protección contra repeticiones tardías; si no se demuestra identidad, no anunciar. Consultar política de datos.
- CS-05 (RNF-01/15): procesar texto elegible solo transitoriamente, sin copiar extras completos ni conservar payloads; no extraer OTP ni cuentas. No registrar valores en logs, excepciones, crash reports, portapapeles, fixtures ni repositorio; diagnóstico solo por código de razón/conteo no sensible. No telemetría, publicidad ni servicios externos.
- CS-06 (RNF-07): almacenamiento privado mínimo; si persistencia necesaria, proteger claves con Android Keystore y datos con primitivas autenticadas estándar. Excluir datos de pagos y claves de backup/transferencia; verificar restauración real según Android. No usar hashes simples de montos/texto/IDs. Historial opcional apagado; política de borrado explícita. No asumir protección absoluta ante dispositivo comprometido.
- CS-07 (RNF-06/09): voz offline comprobada, enviar a TTS solo frase generada con monto/moneda, no texto bancario. Si motor local no disponible, no hacer fallback cloud; informar fallo. Audio bloqueado apagado por defecto, opt-in propietario, respetar volumen/DND. Nunca pronunciar nombres, saldo, cuenta u OTP.
- CS-08 (RF-08/12): limitar configuración sensible al propietario mediante autenticación del dispositivo o mecanismo local equivalente a validar; vendedor sin acceso administrativo. Componentes no exportados salvo necesidad de plataforma; listener protegido por permiso de enlace del sistema. Validar entradas IPC; no exponer endpoint de producción para inyectar fixtures.
- CS-09 (RNF-03/04/14): cola acotada y serializada, política de saturación explícita (rechazar nuevos con aviso de indisponibilidad, nunca perder silenciosamente); estados aceptado, iniciado, terminado, incierto. No prometer captura durante interrupciones ni exactamente una vez frente a fallos. No recuperar pagos históricos automáticamente.
- CS-10 (RF-15): indicar que es aviso de notificación, no consulta de saldo ni liquidación; frase propuesta «Notificación de pago recibido: veinte bolivianos». Procedimiento de verificación oficial por titular cuando hay duda. Un silencio, fallo o ACK no certifica nada; no crear comprobante ni mover dinero.
- CS-11 (RNF-13, R futuro): transporte cifrado y autenticado (TLS con validación de certificado y nombre de host, sin texto claro ni trust-all). Si intermediario no debe conocer monto, cifrado autenticado extremo a extremo con claves por destino; TLS por sí solo no lo oculta al intermediario. No criptografía casera.
- CS-12 (RF-12/13, R futuro): emparejamiento explícito con posesión/confirmación del propietario, desafío de un solo uso y vida corta, credenciales únicas por dispositivo; autorización de comercio y destino en emisor, intermediario y receptor según arquitectura. No secretos globales ni códigos permanentes. No confiar solo en ID visible del ESP32.
- CS-13 (RF-13/14, R futuro): autenticar versión, evento opaco, destino, importe/moneda, emisión y caducidad; verificar integridad y vigencia antes de actuar; dedup duradera por destino y credencial durante toda vigencia (incluido margen de reloj). No aceptar si reloj/estado antirreplay incierto; exigir resincronización segura, no reusar eventos caducados. Distinguir entrega, aceptación y audio; retransmisión conserva identidad y nunca es nuevo pago.
- CS-14 (RF-12/14, R futuro): revocación y rotación por dispositivo, invalidación de sesiones y purga de cola; credenciales/estado local protegidos en hardware cuando disponible y validado. Dispositivo offline no recibe revocación instantánea: limitar vigencia de autorización, bloquear nuevas entregas al revocar y no anunciar cola antigua tras reconectar. No prometer borrar datos de un equipo robado sin conexión.
- CS-15 (RNF-10/12): dependencias mínimas, origen/licencias verificados, revisar vulnerabilidades y actualizaciones antes de releases; firma de APK y firmware, secretos fuera de Git, pruebas sintéticas aisladas, sin facturación. Si no hay infraestructura gratuita que cumpla seguridad, posponer R en vez de desactivar controles.

## Riesgos residuales y decisión

La seguridad depende de evidencia física P04, versiones Android y apps, fuente de confianza de certificados, identidad suficiente y revisión posterior de código. No se promete eliminar falsos positivos/negativos, garantizar disponibilidad, impedir que terceros oigan el audio ni detectar un teléfono rooteado. No se habilitará fuente bancaria que no supere esas puertas. R sigue fuera de E1; decidir infraestructura, amenaza del intermediario, claves, revocación y política de expiración antes de implementarlo. El propietario acepta límites de uso, no sustituye validación técnica. Ver [política de datos](data-handling-policy.md) y [pruebas de seguridad](security-acceptance.md).

## Referencias de diseño consultadas (2026-12-10)

- [OWASP MASVS](https://mas.owasp.org/MASVS/03-Using_the_MASVS/) y [OWASP STRIDE en Cornucopia](https://cornucopia.owasp.org/edition/mobileapp/NS5).
- [Android PackageManager](https://developer.android.com/reference/android/content/pm/PackageManager) y [SigningInfo](https://developer.android.com/reference/android/content/pm/SigningInfo).
- [Android 15: cambios de seguridad](https://developer.android.com/about/versions/15/behavior-changes-all).
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore), [backup](https://developer.android.com/identity/data/autobackup), [logs](https://developer.android.com/privacy-and-security/risks/log-info-disclosure).
- [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config) y [MASVS-NETWORK](https://mas.owasp.org/MASVS/08-MASVS-NETWORK/).

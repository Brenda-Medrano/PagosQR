# P03 — Decisión de viabilidad documental

Fecha: 2026-12-10. Estado: VIABILIDAD CONDICIONAL, no validada en hardware. Complementa los requisitos P02 sin reemplazarlos. El informe final de etapa `feasibility-report.md` se reserva para P06.

## Hallazgos y límites

| Pregunta | Conclusión documental | Evidencia restante |
|---|---|---|
| ¿Android permite escuchar notificaciones? | Sí, con listener autorizado y conectado | Prueba real de autorización, recepción y revocación |
| ¿Se conoce el origen? | Android ofrece paquete y metadatos; hay APIs de firma | Contrastar app instalada y certificado confiable |
| ¿Se puede extraer el monto? | Potencialmente, si los extras contienen información inequívoca | Observar formatos por entidad, sin conservar datos reales |
| ¿Puede trabajar localmente? | El análisis de un evento entregado no requiere servidor propio | Verificar offline con estímulo sintético y, después, motor de voz local |
| ¿Funciona con pantalla bloqueada? | No hay garantía universal; política de privacidad configurable | Pruebas en Android real, bloqueado y desbloqueado |
| ¿Evita duplicados y pagos simultáneos? | Es diseñable con identidad y cola; no se garantiza identidad bancaria desde una notificación | Probar repetición, actualizaciones, mismo monto, ráfaga e interrupción |
| ¿Confirma depósitos? | No: una notificación no es consulta independiente al banco | El propietario contrasta movimientos oficiales |
| ¿Modo remoto ESP32? | Fuera del alcance de este parche | Requisitos ya documentados; transporte y seguridad en etapas posteriores |

## Decisiones propuestas

Procesar solo fuentes autorizadas con identidad contrastada y formatos validados. Rechazar de forma conservadora si falta información o hay duda. No leer otras fuentes, no registrar texto, no transmitir datos ni usar servicios externos. Separar adaptadores por banco de reglas de negocio y audio en futuras etapas. Mantener minSdk/targetSdk, dependencias, certificados de referencia y política definitiva de deduplicación abiertos hasta disponer de evidencia. Ningún código Android, parser, APK ni dependencia se añade aquí.

## Handoff a P04

Preparar matriz de pruebas con resultado obtenido vacío/PENDIENTE: recepción, paquete y firma, campos presentes, monto/moneda, dirección/estado, duplicados/actualizaciones, pagos distintos de igual importe, grupos, bloqueo, revocación, reinicio, desconexión, Doze, app bancaria sin notificaciones, contenido redactado, aislamiento de fuentes, privacidad y offline sintético. Medir demora del banco separada del callback y de reproducción futura. Usar dispositivo real y consentimiento, operaciones controladas del titular; no solicitar acceso a la cuenta ni provocar fallos financieros reales para probar negativos. Un caso imposible de reproducir queda pendiente, no aprobado.

La ejecución de pruebas que requieran un listener de PagoVoz queda condicionada a disponer de una herramienta mínima autorizada de observación en el momento que se acuerde su implementación; P03 no la construye. P04 diseña el protocolo, no presupone que ya exista la app. El cierre de P06 debe distinguir documentación completada de compatibilidad realmente demostrada.

## Criterios de cierre documental P03

- Documentos android-notifications.md, bank-compatibility.md y este registro revisados.
- Referencias oficiales y estados pendientes explícitos.
- Aplicación del parche comprobada sin tocar P01/P02 ni agregar dependencias.
- Ningún banco marcado como probado. Ningún secreto ni texto de notificación real incluido.

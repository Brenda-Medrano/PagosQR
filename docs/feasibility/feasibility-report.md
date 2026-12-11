# E1-P06 — Informe de viabilidad de PagoVoz

Estado: VIABILIDAD DOCUMENTAL CONDICIONAL. Propuesta de cierre documental, pendiente de aprobación del titular. Evidencia: P01–P05 reconstruidos desde los ZIP originales; no se inspeccionó el teléfono ni el clon del titular, ni se verificó nuevamente GitHub en P06. No se ejecutaron pruebas Android/bancarias. La investigación de plataforma y fuentes públicas está en P03 y no se amplía aquí.

## Alcance y hallazgos

| Dimensión | Resultado | Evidencia / límite |
|---|---|---|
| Android | Viable documentalmente | [P03](android-notifications.md): listener autorizado, callbacks y metadatos; disponibilidad no garantizada |
| Identidad de origen | Condicionada | Paquete y firma de referencia confiable; no confiar en icono o texto |
| Yape Bolivia | PENDIENTE | Observar app y versión reales, firma, contenido, dirección, estado, identidad |
| BNB Móvil | PENDIENTE | Mismos criterios, parser específico |
| e-BISA Móvil+ | PENDIENTE | Mismos criterios, parser específico |
| UNImóvil Plus / Yasta | PENDIENTE | Productos distintos, evaluar por separado |
| Voz offline | Condicionada | Voz local instalada, prueba sin red con datos sintéticos |
| Concurrencia y duplicados | Diseño propuesto | Identidad fiable, admisión atómica, cola serial, resultado incierto tras caída |
| Seguridad | Diseño propuesto | 16 amenazas, 15 controles, 19 pruebas PS pendientes; no conformidad certificada |
| Costos | Condicionada | No servicios facturables elegidos; hardware, datos y electricidad pueden tener costo |
| ESP32 remoto | Diferido | No se seleccionó transporte, firmware, intermediario ni alojamiento |

Consultar [matriz bancaria](bank-compatibility.md) para identificadores candidatos; no son una allowlist operativa. Ninguna entidad está habilitada. Dos cuentas de una app pueden no distinguirse; bloquear separación por cuenta sin evidencia no sensible.

## Evidencia y métricas

P02 define 15 RF y 15 RNF, 9 historias. P04 define 36 casos: 4 O (observación), 11 L (listener), 13 S (sintéticos) y 8 F (integración). P05 define 19 PS. Los 55 casos son diseños de prueba, pueden solaparse, no se han ejecutado en P06. La [trazabilidad](../testing/requirements-traceability.md) señala criterios complementarios donde faltan casos explícitos. No sustituye el resultado de ninguna matriz.

Objetivos locales: cero anuncios falsos y duplicados en baterías aplicables; 10 eventos distintos sin solapamiento; p95 de inicio de audio <= 2 s con cola vacía, voz lista, 30 muestras por configuración, registrar fallos. No son mediciones ni garantías universales. No conservar evidencia bancaria cruda. No realizar operaciones negativas reales para provocar rechazo, fraude o reversión.

## Puertas de decisión

| Puerta | Condición | Estado al entregar P06 |
|---|---|---|
| G0 — cierre documental | P01–P06 revisados, trazabilidad y riesgos explícitos, commit del titular | Pendiente de aceptación local |
| G1 — observador experimental | G0 y pruebas sintéticas de consentimiento, filtro de origen, firma, revocación, minimización; sin logs de payload ni red | BLOQUEADO: no existe observador |
| G2 — viabilidad bancaria por configuración | G1; O/L aplicables, resultados positivos y negativos relevantes, campos e identidad fiables y revisión de límites | BLOQUEADO: no hay evidencia física |
| G3 — anuncios locales | G2; S/F y PS locales aplicables, complementos de trazabilidad, privacidad, riesgos residuales aceptados | BLOQUEADO: no hay aplicación |
| G4 — remoto | G3; arquitectura y costo revisados, pruebas PS remotas, autenticación, cifrado, anti-replay y revocación | DIFERIDO |

Decisión recomendada: GO condicionado para prototipo local en E2 tras G0; NO-GO para uso comercial, anuncios reales automáticos o remoto hasta sus puertas. Una prueba aprobada en una versión no habilita otras. Si no hay semántica o identidad fiables, deshabilitar la fuente y revisar alcance; no recurrir a capturas, credenciales, SMS, accesibilidad o bypass de restricciones.

Referencias internas: [decisión P03](notification-analysis-decision.md), [plan P04](../testing/feasibility-test-plan.md), [aceptación P05](../security/security-acceptance.md), [acta](stage-1-closure.md).

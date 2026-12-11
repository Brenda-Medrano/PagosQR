# P03 — Compatibilidad bancaria: Bolivia

Fecha de revisión documental: 2026-12-10. No se han recibido notificaciones reales de prueba en PagoVoz. Ninguna entidad está habilitada ni certificada. No se almacenan mensajes reales, credenciales, OTP, números de cuenta, nombres ni capturas.

## 1. Inventario de evidencia pública

Los paquetes de Google Play se obtienen del parámetro `id` de la ficha del desarrollador. Son candidatos, no lista de confianza operativa: no se han contrastado en dispositivo ni verificado certificados. Una función QR o push anunciada no demuestra que la notificación de un ingreso incluya monto, moneda y estado.

| Fuente | Paquete publicado | Evidencia documental | Estado |
|---|---|---|---|
| Yape Bolivia | `com.bcp.bo.wallet` | [Google Play](https://play.google.com/store/apps/details?id=com.bcp.bo.wallet); [Yape: tipos de transacciones](https://www.yape.com.bo/centro_de_ayuda/enviar-y-recibir-yapeos/que-tipos-de-transacciones-puedes-hacer-con-yape/) | Sin probar |
| BNB Móvil | `bnb.com.bo.bnbmovil` | [Google Play](https://play.google.com/store/apps/details?id=bnb.com.bo.bnbmovil): anuncia push y funciones QR | Sin probar |
| e-BISA Móvil+ | `com.bisa.ebisaplus` | [Google Play](https://play.google.com/store/apps/details?id=com.bisa.ebisaplus); [Banco BISA](https://www.bisa.com/servicios): pagos/cobros QR | Sin probar |
| Banco Unión UNImóvil Plus | Pendiente | [Banco Unión](https://bancounion.com.bo/BancaDigital/UnimovilPlus): transferencias y pagos QR | Sin probar |
| Yasta (Banco Unión, producto distinto) | `com.busa.wallet` | [Google Play](https://play.google.com/store/apps/details?id=com.busa.wallet): ficha Banco Unión | Sin probar |
| Otras entidades | Pendiente | Requiere fuente oficial individual | Sin evaluar |

No extrapolar comportamiento de Yape Perú a Yape Bolivia, de Yasta a UNImóvil Plus ni de una app personal a una comercial. No inferir que dos cuentas bajo la misma aplicación se puedan distinguir. El usuario puede habilitar fuentes múltiples, pero la separación por cuenta requiere evidencia que no comprometa privacidad.

## 2. Matriz técnica pendiente de observación

| Fuente | Versión instalada | Firma contrastada | Push ingreso | Monto | Moneda | Dirección/estado | Identidad/actualización | Bloqueo | Resultado |
|---|---|---|---|---|---|---|---|---|---|
| Yape Bolivia | — | — | — | — | — | — | — | — | PENDIENTE |
| BNB Móvil | — | — | — | — | — | — | — | — | PENDIENTE |
| e-BISA Móvil+ | — | — | — | — | — | — | — | — | PENDIENTE |
| UNImóvil Plus | — | — | — | — | — | — | — | — | PENDIENTE |
| Yasta | — | — | — | — | — | — | — | — | PENDIENTE |

`—` significa no observado. El registro final indicará Android/API, fabricante/modelo sin serial, versión de aplicación, fecha, canal, permiso y condiciones, presencia/ausencia de campos y resultados por caso; no contenido bancario real. Guardar solo evidencias redactadas o resultados booleanos y códigos de razón. No compartir capturas, dumps de notificaciones ni logs crudos.

## 3. Estrategia por entidad

- Prioridad propuesta: Yape Bolivia, BNB Móvil, e-BISA, UNImóvil Plus; Yasta y otras fuentes como ampliación posterior. La prioridad es de trabajo, no evidencia de compatibilidad.
- Obtener app desde canal oficial; contrastar paquete y firma con referencia confiable independiente antes de autorizar. El valor observado en un teléfono no constituye por sí mismo una referencia de confianza.
- Verificar si un ingreso autorizado produce notificación del sistema o solamente alerta dentro de la app, correo/SMS. Solo notificaciones Android de la fuente habilitada forman parte del alcance.
- Observar de forma local y temporal si existen monto exacto, moneda, dirección, estado y evidencia de identidad, incluyendo actualizaciones y grupos; no conservar ni transmitir texto real. La cuenta se verifica manualmente en la aplicación oficial por su propietario, sin proporcionar credenciales a PagoVoz.
- Conservar fixtures sintéticos reconstruidos sin datos personales y explícitamente marcados como ficticios, después de entender el formato permitido. No publicar reglas inferidas sin observación.
- Comparar ingresos frente a envíos, pendientes, rechazos, reversiones, avisos de seguridad/promociones y eventos ambiguos. Si no se logra diferenciación, la fuente permanece deshabilitada para anuncios.
- Repetir en condiciones normales, pantalla bloqueada, interrupciones y distintas versiones. Revalidar al cambiar formatos, firma, versión o comportamiento; deshabilitar de forma conservadora cuando haya incertidumbre.

## 4. Criterios de decisión

- PENDIENTE: sin evidencia autorizada suficiente (estado actual de todas las fuentes).
- CANDIDATA: observación física documentada, pero aún faltan casos negativos o condiciones críticas.
- COMPATIBLE CON ALCANCE: identidad confiable y casos positivos/negativos de P04 aprobados para una configuración concreta, sin falsos anuncios ni exposición de datos en la batería acordada. No significa integración bancaria ni garantía universal.
- NO COMPATIBLE: ausencia de notificación de sistema, contenido insuficiente, identidad no verificable o incapacidad para distinguir ingresos de otros eventos. Mantener deshabilitada.

Una actualización puede invalidar la compatibilidad. No se consideran los resultados de aplicaciones de terceros como prueba de PagoVoz. No se usarán servicios de pago, credenciales, APIs bancarias privadas ni mecanismos para sortear protecciones de Android.

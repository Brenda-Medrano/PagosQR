# PagoVoz | E1-P02 — User Story Mapping

El mapa sigue el recorrido del propietario y vendedor de izquierda a derecha. Los cortes son incrementos propuestos del producto, no etapas ya implementadas. E1 solamente documenta y valida viabilidad.

| Corte | Preparar y autorizar | Elegir fuentes | Detectar y validar | Escuchar | Resolver problemas | Dispositivo remoto |
|---|---|---|---|---|---|---|
| Actividades | Comprender permiso | Configurar apps | Reconocer ingreso | Recibir aviso | Gestionar privacidad | Llevar avisos a tienda |
| MVP local (posterior a E1) | HU-01: consentimiento y revocación | HU-02: primera fuente probada; selección | HU-03: monto/moneda/estado, rechazo de ambigüedad | HU-04: cola y dedup; HU-05: pausa/prueba | HU-06: estado, interrupciones y bloqueo; HU-07: minimización básica | No incluido |
| Ampliación local | Mejoras accesibles | Más entidades/versiones con evidencia | Variantes de formato y transición | Ajustes de voz offline | Borrado de historial opcional, diagnóstico mínimo | No incluido |
| Remoto (futuro) | Consentimiento adicional | Destinos autorizados | Reutilizar validación local | HU-09: audio remoto | Expiración, fallos, revocación | HU-08: vinculación; HU-09: entrega autenticada |

## Criterios de corte

- MVP: al menos una combinación entidad/app/Android demostrada mediante notificaciones reales autorizadas, clasificación conservadora, prueba de duplicados y voz local. Si no se logra, no declarar MVP viable; revisar alcance.
- Una entidad nueva no entra por copiar un parser ajeno; requiere evidencia específica y casos positivos/negativos.
- Remoto no comienza antes de validar local y definir controles de P05; ninguna facturación o servicio de pago.
- Pendientes de decisión: primer dispositivo físico/versión Android, banco inicial, política de retención, voz en bloqueo, manejo de reversión y expiración remota. Validar con el propietario y ajustar P03/P04/P05.

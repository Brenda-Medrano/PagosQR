# E1-P06 — Registro de decisiones y transición

Decisiones propuestas para revisión; sin crear módulos, clases ni dependencias en E1.

| ID | Decisión | Motivo / consecuencia | Estado |
|---|---|---|---|
| ADR-01 | Local primero; remoto separado | Minimiza exposición y costos; la entrega original del banco puede requerir red | Propuesta |
| ADR-02 | Adaptador Android -> filtro de identidad -> estrategia por entidad/version -> reglas puras | Facilita TDD; formatos desconocidos se rechazan; no usar un parser universal | Propuesta |
| ADR-03 | Importe entero en unidades menores o decimal exacto; BOB inicial | Sin coma flotante; no convertir monedas ni inferir números ambiguos | Propuesta |
| ADR-04 | Identidad fiable, dedup atómica y cola serial | Dos pagos de igual monto pueden ser distintos; no prometer exactamente una vez ante caída | Propuesta |
| ADR-05 | Datos mínimos, sin historial por defecto ni texto/logs | Retención de marcas dedup provisional 24 h, sujeta a prueba y revisión; no confiar en TTL para historial | Provisional |
| ADR-06 | Voz local en español; audio bloqueado y remoto desactivados por defecto | Consentimiento independiente; sin fallback cloud automático; respetar DND | Propuesta |
| ADR-07 | Clean Architecture/MVVM, Strategy, repositorios e interfaces donde aporten valor | Dominio sin dependencias Android; ViewModel expone estado; adaptadores de plataforma y salida separados; no sobrearquitectura | Propuesta |
| ADR-08 | No seleccionar proveedor remoto todavía | Evaluar costo real, cuotas, revocación offline y cifrado extremo a extremo antes de G4 | Diferida |
| ADR-09 | No declarar un aviso como confirmación bancaria independiente | Mostrar indisponibilidad y pedir verificación oficial ante duda | Propuesta |

## Límites conceptuales

Presentación: consentimiento y estado, sin exponer contenido original. Dominio: clasificación, monto, moneda, identidad y decisión conservadora. Datos/plataforma: listener, origen/firma, persistencia mínima y salida de voz detrás de interfaces. El callback no debe realizar trabajo pesado; cola acotada y estados explícitos ante saturación. El observador experimental no genera anuncios de ingreso.

## Preguntas abiertas antes de habilitar fuentes

- Versiones de SDK/AGP/Kotlin/Gradle/JDK compatibles con el entorno real; minSdk y targetSdk se eligen en E2.
- Referencias de firma confiables, rotación, visibilidad de paquetes y versiones por fuente.
- Campos accesibles, identidad de transacción, agrupación y estados en cada banco.
- Voz offline, disponibilidad bloqueada, Doze, reinicio, políticas OEM y retención mínima.
- Separación por cuenta sin datos prohibidos; historial opcional excluido del MVP hasta justificación.
- Costos y límites de comunicación remota, autenticación y revocación. No activar facturación.

## Secuencia sugerida de E2 (no implementada)

1. Inspeccionar entorno y establecer rama nueva a partir de E1 aprobada; crear proyecto Android mínimo con versiones comprobadas y compilación base.
2. Definir contratos y pruebas RED/GREEN/REFACTOR para consentimiento, fuentes sintéticas, filtro y estados de acceso; sin datos reales.
3. Implementar observador mínimo de notificaciones con consentimiento explícito, filtro previo, sin persistencia de texto, sin red ni voz de ingresos. Probar revocación y privacidad con estímulos propios.
4. Tras G1, observar una fuente real autorizada (Yape Bolivia primero), registrar únicamente resultados categóricos según P04; ampliar a BNB después si viable.
5. Revisar G2 por configuración antes de diseñar parsers definitivos y habilitar anuncios. Voz, persistencia, integración y ESP32 requieren sus puertas; el orden definitivo se acordará en las etapas respectivas.

No se fijan versiones, librerías de inyección, almacenamiento o protocolos remotos sin comprobar necesidad y compatibilidad.

# E1-P06 — Trazabilidad de requisitos y pruebas

Mapa documental de 30 requisitos. Las referencias PV04 son las asignaciones explícitas en P04; PS son pruebas complementarias seleccionadas en P06. CT cubre criterios adicionales que no tienen una prueba completa explícita. Referencia no implica ejecución ni cobertura total. Todos PENDIENTE. RF-11 es deseable, no obliga a implementar historial en MVP. RF-12–14 y RNF-13 son remotos.

Fuentes: [RF](../requirements/functional-requirements.md), [RNF](../requirements/non-functional-requirements.md), [historias](../requirements/user-stories.md), [P04](feasibility-test-matrix.md), [P05](../security/security-acceptance.md).

| Requisito | Historias directas | PV04 directas | PS relacionadas | Complemento | Estado |
|---|---|---|---|---|---|
| RF-01 | HU-01 | PV04-05, PV04-06, PV04-12 | PS-01 | — | PENDIENTE |
| RF-02 | HU-02 | PV04-07, PV04-27 | PS-02, PS-03 | — | PENDIENTE |
| RF-03 | HU-02 | PV04-01, PV04-06, PV04-08, PV04-15, PV04-26 | PS-01, PS-04, PS-06 | — | PENDIENTE |
| RF-04 | HU-03 | PV04-02, PV04-03, PV04-09, PV04-16, PV04-17, PV04-18 | PS-04 | — | PENDIENTE |
| RF-05 | HU-03 | PV04-04, PV04-09, PV04-19, PV04-20, PV04-21 | PS-04 | — | PENDIENTE |
| RF-06 | HU-04 | PV04-22, PV04-23, PV04-24, PV04-25 | PS-05, PS-06, PS-07 | — | PENDIENTE |
| RF-07 | HU-04 | PV04-29 | PS-07, PS-10 | — | PENDIENTE |
| RF-08 | HU-05 | PV04-30 | PS-01, PS-11 | CT-01 | PENDIENTE |
| RF-09 | HU-01, HU-05, HU-06 | PV04-05, PV04-12, PV04-30 | PS-01, PS-12 | — | PENDIENTE |
| RF-10 | HU-06 | PV04-10, PV04-11, PV04-13, PV04-14, PV04-33, PV04-34 | PS-06, PS-10, PS-12 | — | PENDIENTE |
| RF-11 | HU-07 | — | PS-08, PS-09 | CT-02 | PENDIENTE |
| RF-12 | HU-08 | — | PS-15, PS-18 | — | PENDIENTE |
| RF-13 | HU-08, HU-09 | — | PS-14, PS-15, PS-16 | — | PENDIENTE |
| RF-14 | HU-09 | — | PS-16, PS-17, PS-18 | — | PENDIENTE |
| RF-15 | HU-01, HU-03, HU-07, HU-09 | PV04-28, PV04-36 | PS-13 | — | PENDIENTE |
| RNF-01 | — | PV04-08, PV04-28, PV04-35 | PS-08, PS-09 | — | PENDIENTE |
| RNF-02 | — | PV04-07, PV04-27 | PS-02, PS-03 | — | PENDIENTE |
| RNF-03 | — | — | PS-04, PS-05, PS-06 | — | PENDIENTE |
| RNF-04 | — | PV04-29 | PS-07 | — | PENDIENTE |
| RNF-05 | — | PV04-32 | — | — | PENDIENTE |
| RNF-06 | — | PV04-31 | PS-10 | — | PENDIENTE |
| RNF-07 | — | PV04-35 | PS-08, PS-09 | CT-02 | PENDIENTE |
| RNF-08 | — | PV04-36 | PS-13 | CT-03 | PENDIENTE |
| RNF-09 | — | PV04-34 | PS-10 | CT-04 | PENDIENTE |
| RNF-10 | — | — | PS-19 | CT-05 | PENDIENTE |
| RNF-11 | — | PV04-01 | PS-03, PS-12 | CT-06 | PENDIENTE |
| RNF-12 | — | — | PS-19 | CT-07 | PENDIENTE |
| RNF-13 | — | — | PS-14, PS-15, PS-16, PS-17, PS-18 | — | PENDIENTE |
| RNF-14 | — | PV04-13, PV04-14, PV04-33 | PS-06, PS-07, PS-12 | — | PENDIENTE |
| RNF-15 | — | PV04-35 | PS-08 | CT-02 | PENDIENTE |

## Criterios complementarios (nuevos, no ejecutados)

| ID | Escenario / resultado esperado | Estado |
|---|---|---|
| CT-01 | Voz de prueba etiquetada con fixture, no genera ingreso ni historial; activar/pausar respeta estado y autorización | PENDIENTE |
| CT-02 | Si existe persistencia: verificar TTL/purga, reset y borrado seleccionado, sin texto ni datos sensibles; historial desactivado, sin replay al reset; revisar diagnóstico sin payload | PENDIENTE |
| CT-03 | Titular completa onboarding, selección, pausa y revocación sin soporte; comprende diferencia entre aviso y depósito | PENDIENTE |
| CT-04 | TalkBack, escalado, contraste, estado no solo por color, volumen y DND | PENDIENTE |
| CT-05 | Revisar separación de responsabilidades, pruebas puras del dominio, dependencias justificadas y compilación reproducible cuando exista proyecto | PENDIENTE |
| CT-06 | Repetir por versión, fabricante/API y condiciones; fuente no comprobada o actualizada permanece deshabilitada hasta revisión | PENDIENTE |
| CT-07 | Inventario de herramientas, servicios y licencias: sin facturación, costos externos explícitos, revisar cuotas antes de remoto | PENDIENTE |

Aplicar estado y evidencia según P04. Los CT se incorporarán a la batería futura, no cambian los 36 PV04 ni los 19 PS. Para G3 ejecutar los CT locales aplicables; para G4 repetir CT-07 y los CT afectados. Si un criterio no aplica, registrar motivo y revisión del titular. No asumir que un caso relacionado cubre todos los criterios de un requisito.

# PagoVoz | E1-P01 — Diagnóstico inicial del repositorio

Fecha de consulta: 10 de diciembre de 2026.
Repositorio: https://github.com/Brenda-Medrano/PagosQR
Rama de trabajo prevista: `feature/stage-1-requirements-viability`.

## 1. Evidencia remota

La página del repositorio de GitHub mostró el aviso de que el repositorio está vacío.
Fuente: [GitHub — Brenda-Medrano/PagosQR](https://github.com/Brenda-Medrano/PagosQR).
La consulta REST no fue accesible desde el navegador de consulta. El intento adicional
de `git ls-remote` desde el entorno de generación del parche no pudo resolver el host.
No se dispone de un inventario remoto de referencias obtenido por Git.

| Elemento | Estado observado en GitHub | Pendiente |
|---|---|---|
| Repositorio | Existe; página vacía | Confirmar acceso desde el equipo local |
| Ramas y referencias | No aparecen ramas en la página consultada | `git ls-remote --symref origin HEAD`; `git ls-remote --heads origin` |
| Proyecto Android | No hay código publicado | Revisar archivos locales |
| Gradle / wrapper | No hay archivos publicados | Revisar si existen localmente |
| Kotlin / AGP | No se pueden determinar | Revisar catálogos y archivos de build, si existen |
| Dependencias | Ninguna publicada | Inventario local, si procede |
| Pruebas | Ninguna publicada | No aplica ejecutar Gradle sin proyecto |
| Archivos innecesarios o mala configuración | No evaluables en un repositorio vacío | Revisar árbol local sin borrar nada |

## 2. Inspección local pendiente

Ejecutar desde la raíz del repositorio, en PowerShell:

```powershell
git rev-parse --show-toplevel
git branch --show-current
git status --short --untracked-files=all
git remote -v
git ls-remote --symref origin HEAD
git ls-remote --heads origin
Get-ChildItem -Force | Select-Object Name, Mode
git ls-files
```

Una salida vacía de `ls-remote` solo es evidencia de ausencia de referencias visibles
si el comando termina con código 0. No confundir un error de conexión con un repositorio vacío.
En una rama sin commits, `git branch --list` puede estar vacío aunque HEAD tenga nombre.
No compartir credenciales que pudieran aparecer en URLs remotas o archivos.

Si existen archivos de Android, revisar antes de modificar: `settings.gradle(.kts)`,
`build.gradle(.kts)` de raíz y módulos, `gradle/libs.versions.toml`,
`gradle/wrapper/gradle-wrapper.properties`, `gradle.properties`,
`app/src/main/AndroidManifest.xml`, `.gitignore` y árbol de módulos.
Revisar AGP, Kotlin, Gradle, SDK y JDK como conjunto compatible; no asumir versiones.
`local.properties`, claves de firma, credenciales y salidas de compilación no deben publicarse.
Si existe un proyecto local, detener la inicialización y revisar el contenido antes de añadir archivos.

## 3. Decisiones de alcance

- Etapa 1: documentación, investigación y protocolo de viabilidad; sin implementar el producto.
- P01: agregar este diagnóstico únicamente. No crear proyecto Gradle ni instalar librerías.
- El primer commit puede hacerse sobre la rama de trabajo aunque todavía no exista `main`.
- La creación de una rama base y el flujo de PR requieren acordar un primer punto de referencia.
- No configurar servicios externos, facturación, credenciales, permisos Android ni ESP32 en P01.
- El prototipo de captura para pruebas físicas queda pendiente de autorización y de la etapa que lo habilite.
- No se afirma que Yape o ningún banco sea compatible. La detección se comprobará con notificaciones reales autorizadas.
- El anuncio de una notificación no constituye verificación bancaria independiente.

## 4. Siguientes entregables previstos

| Parche | Resultado |
|---|---|
| P02 | Actores, requisitos funcionales/no funcionales, historias, casos de uso y mapa de historias |
| P03 | Investigación oficial de Android y matriz de compatibilidad bancaria por verificar |
| P04 | Protocolo de pruebas físicas, datos ficticios y resultados inicialmente pendientes |
| P05 | Amenazas, controles de seguridad y minimización de información |
| P06 | Informe de viabilidad, trazabilidad y decisión de continuidad basada en evidencia |

## 5. Puerta de salida de P01

- [ ] Acceso al remoto comprobado desde el equipo local.
- [ ] Árbol local y estado Git revisados; cambios previos preservados.
- [ ] Rama de trabajo correcta.
- [ ] Parche aplicado y comprobado; solo este archivo añadido por P01.
- [ ] Diagnóstico revisado por la propietaria del repositorio.
- [ ] Commit manual realizado si se aprueba el cambio.

P01 no valida aún la captura ni la interpretación de notificaciones; el resultado técnico
de viabilidad sigue pendiente. Si no hay evidencia física suficiente, P06 deberá registrar
una conclusión provisional y no declarar la viabilidad bancaria demostrada.

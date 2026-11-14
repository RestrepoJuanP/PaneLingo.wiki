# Backlog y tablero

El backlog de PaneLingo se gestiona en GitHub: cada historia de usuario y cada bug es un issue del repositorio, y el tablero **PaneLingo Backlog** los organiza por estado.

## Enlaces

| Qué | Enlace |
|---|---|
| Tablero del proyecto | [PaneLingo Backlog](https://github.com/users/RestrepoJuanP/projects/3) |
| Todas las historias y bugs | [Issues del repositorio](https://github.com/RestrepoJuanP/PaneLingo/issues?q=is%3Aissue) |
| Sprint 1 cerrado | [Hito Sprint 1](https://github.com/RestrepoJuanP/PaneLingo/milestone/1?closed=1) |
| Sprint 2 cerrado | [Hito Sprint 2](https://github.com/RestrepoJuanP/PaneLingo/milestone/2?closed=1) |
| Sprint 3 cerrado | [Hito Sprint 3](https://github.com/RestrepoJuanP/PaneLingo/milestone/3?closed=1) |
| Bugs registrados | [Issues con la etiqueta `bug`](https://github.com/RestrepoJuanP/PaneLingo/issues?q=is%3Aissue+label%3Abug) |

## Capturas del tablero

**Al cierre del Sprint 3 (13/11/2026):** 55 ítems en *Done*; en *Todo* solo queda ADR-003, a la espera de la aprobación formal del PO. El hito del Sprint 3 quedó cerrado con sus 20 ítems.

![Tablero al cierre del Sprint 3](images/sprint-3/tablero-cierre-sprint-3.jpg)

![Hito Sprint 3 cerrado](images/sprint-3/hito-sprint-3-cerrado.jpg)

**Al cierre del Sprint 2 (28/10/2026):** las 14 historias del sprint en *Done*, el hito cerrado al 100 % y, en *Todo*, las historias del Sprint 3 y los bugs pendientes.

![Tablero al cierre del Sprint 2](images/sprint-2/tablero-cierre-sprint-2.jpg)

![Hito Sprint 2 cerrado](images/sprint-2/hito-sprint-2-cerrado.jpg)

**Al cierre del Sprint 1 (01/10/2026):**

<img alt="Screenshot 2026-10-01 173451" src="https://github.com/user-attachments/assets/bb71c691-cc02-41cc-964a-ab755e38b99e" />

<img alt="Screenshot 2026-10-01 173352" src="https://github.com/user-attachments/assets/4e465b8a-079b-4499-a939-f621be45dde2" />

## Cómo está organizado

- **Un issue por historia o bug.** El identificador es el número del issue: HU-09 es el issue #9 y BUG-043 es el issue #43. Los títulos empiezan por el identificador, por ejemplo "HU-01 — Crear cuenta de usuario".
- **Contenido de cada historia:** la historia de usuario, sus criterios de aceptación en formato Dado / cuando / entonces, sus casos de prueba, la definición de listo y la definición de terminado.
- **Campos del tablero:** estado (*Todo*, *In progress*, *Done*), talla (*Size*: S, M, L, XL) y responsable.
- **Etiquetas:** la épica (EP-01 a EP-08) y el sprint planificado (Sprint 1, 2 o 3). Los documentos de decisión, como el ADR-003, llevan además la etiqueta `documentation`.
- **Hitos:** cada sprint se cierra con su hito. El del Sprint 1 está cerrado con sus 10 historias y sus 2 bugs, el del Sprint 2 con sus 14 historias y el del Sprint 3 con sus 13 historias entregadas, la descartada (HU-91) y 6 bugs.

## Estado al cierre del Sprint 1

| Estado | Ítems | Detalle |
|---|---|---|
| *Done* | 12 | [HU-01](https://github.com/RestrepoJuanP/PaneLingo/issues/1) a [HU-10](https://github.com/RestrepoJuanP/PaneLingo/issues/10), [BUG-043](https://github.com/RestrepoJuanP/PaneLingo/issues/43) y [BUG-046](https://github.com/RestrepoJuanP/PaneLingo/issues/46) |
| *Todo* | 20 | [HU-11](https://github.com/RestrepoJuanP/PaneLingo/issues/11) a [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28), planificadas para los sprints 2 y 3, y [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49) y [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50), pedidas por el PO en la review y pendientes de planificar |

El issue [#29](https://github.com/RestrepoJuanP/PaneLingo/issues/29) se cerró como duplicado de [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28) y no forma parte del tablero.

## Estado al cierre del Sprint 2

| Estado | Ítems | Detalle |
|---|---|---|
| *Done* en el Sprint 2 | 14 | [HU-11](https://github.com/RestrepoJuanP/PaneLingo/issues/11) a [HU-19](https://github.com/RestrepoJuanP/PaneLingo/issues/19), [HU-21](https://github.com/RestrepoJuanP/PaneLingo/issues/21), [HU-26](https://github.com/RestrepoJuanP/PaneLingo/issues/26), [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49), [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50) y [HU-69](https://github.com/RestrepoJuanP/PaneLingo/issues/69) |
| *Todo* | 12 | [HU-20](https://github.com/RestrepoJuanP/PaneLingo/issues/20), [HU-22](https://github.com/RestrepoJuanP/PaneLingo/issues/22) a [HU-25](https://github.com/RestrepoJuanP/PaneLingo/issues/25), [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27) y [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28), planificadas para el Sprint 3, y los bugs [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) y [BUG-071](https://github.com/RestrepoJuanP/PaneLingo/issues/71) a [BUG-074](https://github.com/RestrepoJuanP/PaneLingo/issues/74), encontrados al ejecutar los CP del Sprint 2 |

HU-21 y HU-26 estaban planificadas para el Sprint 3 y se adelantaron; HU-49 y HU-50 salieron de la Review del Sprint 1, y HU-69 de una decisión del PO del 21 de octubre.

## Historias por épica

| Épica | Historias |
|---|---|
| EP-01 Gestión de acceso y cuenta | [HU-01](https://github.com/RestrepoJuanP/PaneLingo/issues/1) · [HU-02](https://github.com/RestrepoJuanP/PaneLingo/issues/2) · [HU-03](https://github.com/RestrepoJuanP/PaneLingo/issues/3) · [HU-04](https://github.com/RestrepoJuanP/PaneLingo/issues/4) |
| EP-02 Gestión de álbumes y proyectos | [HU-05](https://github.com/RestrepoJuanP/PaneLingo/issues/5) · [HU-06](https://github.com/RestrepoJuanP/PaneLingo/issues/6) · [HU-07](https://github.com/RestrepoJuanP/PaneLingo/issues/7) · [HU-08](https://github.com/RestrepoJuanP/PaneLingo/issues/8) · [HU-20](https://github.com/RestrepoJuanP/PaneLingo/issues/20) · [HU-21](https://github.com/RestrepoJuanP/PaneLingo/issues/21) · [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49) · [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50) · [HU-69](https://github.com/RestrepoJuanP/PaneLingo/issues/69) |
| EP-03 Gestión de páginas | [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) · [HU-10](https://github.com/RestrepoJuanP/PaneLingo/issues/10) · [HU-11](https://github.com/RestrepoJuanP/PaneLingo/issues/11) · [HU-22](https://github.com/RestrepoJuanP/PaneLingo/issues/22) |
| EP-04 Extracción y revisión mediante OCR | [HU-12](https://github.com/RestrepoJuanP/PaneLingo/issues/12) · [HU-13](https://github.com/RestrepoJuanP/PaneLingo/issues/13) · [HU-14](https://github.com/RestrepoJuanP/PaneLingo/issues/14) · [HU-15](https://github.com/RestrepoJuanP/PaneLingo/issues/15) |
| EP-05 Traducción asistida y revisión | [HU-16](https://github.com/RestrepoJuanP/PaneLingo/issues/16) · [HU-17](https://github.com/RestrepoJuanP/PaneLingo/issues/17) · [HU-18](https://github.com/RestrepoJuanP/PaneLingo/issues/18) · [HU-19](https://github.com/RestrepoJuanP/PaneLingo/issues/19) |
| EP-06 Gestión del progreso | [HU-23](https://github.com/RestrepoJuanP/PaneLingo/issues/23) · [HU-24](https://github.com/RestrepoJuanP/PaneLingo/issues/24) · [HU-25](https://github.com/RestrepoJuanP/PaneLingo/issues/25) · [HU-26](https://github.com/RestrepoJuanP/PaneLingo/issues/26) |
| EP-07 Finalización y exportación | [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27) · [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28) |
| EP-08 Edición de imagen | [HU-85](https://github.com/RestrepoJuanP/PaneLingo/issues/85) · [HU-86](https://github.com/RestrepoJuanP/PaneLingo/issues/86) · [HU-87](https://github.com/RestrepoJuanP/PaneLingo/issues/87) · [HU-88](https://github.com/RestrepoJuanP/PaneLingo/issues/88) · [HU-89](https://github.com/RestrepoJuanP/PaneLingo/issues/89) · [HU-90](https://github.com/RestrepoJuanP/PaneLingo/issues/90) · [HU-91](https://github.com/RestrepoJuanP/PaneLingo/issues/91) |

## Épica EP-08 Edición de imagen

> **Estado al cierre del Sprint 3.** HU-85 a HU-90 entregadas; HU-91 descartada tras el *spike* ([ADR-003, P4](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91)). Las decisiones de diseño están en [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md), autorizado para implementación y con la aprobación formal del PO todavía pendiente ([#84](https://github.com/RestrepoJuanP/PaneLingo/issues/84)). [Sprint 0 › Alcance](Sprint-0#alcance) y el requisito RF-15 se actualizaron con el cambio de alcance.

**Requisito:** RF-15. La épica añade al espacio de trabajo el flujo **Detección → Traducción → Maquetación → Exportar**: la página traducida se compone a partir de la imagen original, una imagen limpia sin el texto original y los textos traducidos con su caja y su estilo.

| # | Historia | Prioridad | Estado |
|---|---|---|---|
| 1 | [HU-85 — Añadir una región de texto a mano](https://github.com/RestrepoJuanP/PaneLingo/issues/85) | Must | Entregada |
| 2 | [HU-86 — Eliminar una región y marcarla «No traducir»](https://github.com/RestrepoJuanP/PaneLingo/issues/86) | Must | Entregada |
| 3 | [HU-87 — Vista previa de la página traducida](https://github.com/RestrepoJuanP/PaneLingo/issues/87) | Must | Entregada |
| 4 | [HU-88 — Limpiar el texto original de la página](https://github.com/RestrepoJuanP/PaneLingo/issues/88) | Must | Entregada |
| 5 | [HU-89 — Maquetar la traducción sobre la imagen](https://github.com/RestrepoJuanP/PaneLingo/issues/89) | Must | Entregada |
| 6 | [HU-90 — Exportar las páginas traducidas como PNG](https://github.com/RestrepoJuanP/PaneLingo/issues/90) | Should | Entregada |
| 7 | ~~[HU-91 — Limpiar con IA el texto que está sobre el dibujo](https://github.com/RestrepoJuanP/PaneLingo/issues/91)~~ | Could | **Descartada** tras el *spike* |

## Estado al cierre del Sprint 3

| Estado | Ítems | Detalle |
|---|---|---|
| *Done* en el Sprint 3 | 19 | [HU-20](https://github.com/RestrepoJuanP/PaneLingo/issues/20), [HU-22](https://github.com/RestrepoJuanP/PaneLingo/issues/22) a [HU-25](https://github.com/RestrepoJuanP/PaneLingo/issues/25), [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27), [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28), [HU-85](https://github.com/RestrepoJuanP/PaneLingo/issues/85) a [HU-90](https://github.com/RestrepoJuanP/PaneLingo/issues/90) y los bugs [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63), [BUG-071](https://github.com/RestrepoJuanP/PaneLingo/issues/71) a [BUG-074](https://github.com/RestrepoJuanP/PaneLingo/issues/74) y [BUG-096](https://github.com/RestrepoJuanP/PaneLingo/issues/96) |
| Descartada | 1 | [HU-91](https://github.com/RestrepoJuanP/PaneLingo/issues/91), cerrada como *Not planned* tras el *spike* |
| Abierta | 1 | [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/issues/84), a la espera de la aprobación formal del PO |
| *Todo* | 0 | — |

Todas las historias planificadas para el producto están cerradas. Las propuestas para un hipotético Sprint 4 están en [Sprint 3 › Pendientes](Sprint-3#pendientes-y-propuestas-para-un-sprint-4).

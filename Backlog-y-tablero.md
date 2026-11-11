# Backlog y tablero

El backlog de PaneLingo se gestiona en GitHub: cada historia de usuario y cada bug es un issue del repositorio, y el tablero **PaneLingo Backlog** los organiza por estado.

## Enlaces

| Qué | Enlace |
|---|---|
| Tablero del proyecto | [PaneLingo Backlog](https://github.com/users/RestrepoJuanP/projects/3) |
| Todas las historias y bugs | [Issues del repositorio](https://github.com/RestrepoJuanP/PaneLingo/issues?q=is%3Aissue) |
| Sprint 1 cerrado | [Hito Sprint 1](https://github.com/RestrepoJuanP/PaneLingo/milestone/1?closed=1) |
| Sprint 2 cerrado | [Hito Sprint 2](https://github.com/RestrepoJuanP/PaneLingo/milestone/2?closed=1) |
| Bugs registrados | [Issues con la etiqueta `bug`](https://github.com/RestrepoJuanP/PaneLingo/issues?q=is%3Aissue+label%3Abug) |

## Capturas del tablero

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
- **Hitos:** cada sprint se cierra con su hito. El del Sprint 1 está cerrado con sus 10 historias y sus 2 bugs, y el del Sprint 2 con sus 14 historias.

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

## 1. RF-15 en los requisitos funcionales del Sprint 0

**Destino:** página [Sprint 0](https://github.com/RestrepoJuanP/PaneLingo/wiki/Sprint-0),
sección «Requisitos funcionales», después del punto 14.

```markdown
15. RF-15 El usuario debe poder obtener las páginas traducidas como imágenes: el sistema limpia el texto original de cada región, permite maquetar la traducción sobre la página (posición, tamaño, fuente, alineación y color) y exporta las páginas resultantes en PNG con la resolución y el modo de color de la original. *(Añadido en el Sprint 3 con la épica EP-08 Edición de imagen; ver [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md).)*
```

---

## 2. Cambio en el Alcance del Sprint 0

**Destino:** página [Sprint 0](https://github.com/RestrepoJuanP/PaneLingo/wiki/Sprint-0),
sección «Alcance».

**a) Primer párrafo.** Sustituir «descrito en los requisitos RF-01 a RF-14»
por «descrito en los requisitos RF-01 a RF-15» y «y exportación de
resultados» por:

```markdown
y exportación de resultados, tanto en texto (DOCX) como en páginas traducidas (PNG).
```

**b) Lista de exclusiones.** Eliminar esta viñeta:

```markdown
- Reinserción automática del texto traducido dentro de la imagen. El MVP exporta el texto traducido asociado a cada región, no una imagen recompuesta.
```

**c) Nota al final de la sección**, después del párrafo del objetivo del MVP:

```markdown
> **Cambio de alcance (Sprint 3).** La reinserción del texto traducido en la imagen, que el MVP dejaba fuera, entró en el alcance con RF-15 y la épica EP-08 Edición de imagen, a pedido del PO (entrevista del 08/08/2026 y reunión del 04/08/2026) y como deuda acordada en la [Review del Sprint 2](Acta-Review-Sprint-2). La página se **compone por capas** (original, imagen limpia y textos maquetados) y no se genera con un modelo de imagen. La limpieza con IA del texto que está sobre el dibujo (HU-91) se evaluó con un *spike* y se descartó. Decisiones: [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md).
```

---

## 3. Entrada de EP-08 para la página del Sprint 3

**Destino:** página del Sprint 3, dentro del incremento de producto. El
borrador completo de esa página es
[`WIKI_SPRINT_3_CIERRE.md`](WIKI_SPRINT_3_CIERRE.md), que ya incluye EP-08;
este bloque sirve si se prefiere una sección propia de la épica.

```markdown
### EP-08 Edición de imagen

Los PR #98 a #103 se fusionaron por error en sus ramas base; su contenido se integró en main con el #104, que pasó la CI y la revisión de pares.

**Requisito:** RF-15. **Decisiones:** [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md) (aprobación formal del PO pendiente, issue [#84](https://github.com/RestrepoJuanP/PaneLingo/issues/84)).

La épica añade al espacio de trabajo el flujo **Detección → Traducción → Maquetación → Exportar**. La página traducida se compone a partir de tres capas: la imagen original, una imagen limpia sin el texto original y los textos traducidos con su caja y su estilo. Un único algoritmo de maquetación, en el servidor, alimenta la vista previa, el editor y la exportación, así que lo que se ve es lo que se exporta.

| Historia | Capacidad entregada | Casos de prueba | Estado |
|---|---|---|---|
| [HU-85](https://github.com/RestrepoJuanP/PaneLingo/issues/85) | Añadir a mano una región que el OCR no detectó | CP-85.1 a CP-85.7 | Entregada |
| [HU-86](https://github.com/RestrepoJuanP/PaneLingo/issues/86) | Eliminar falsos positivos con deshacer y marcar «No traducir» | CP-86.1 a CP-86.6 | Entregada |
| [HU-87](https://github.com/RestrepoJuanP/PaneLingo/issues/87) | Vista previa de la página traducida, con fuentes SIL OFL | CP-87.1 a CP-87.7 | Entregada |
| [HU-88](https://github.com/RestrepoJuanP/PaneLingo/issues/88) | Limpiar el texto original en una capa aparte | CP-88.1 a CP-88.8 | Entregada |
| [HU-89](https://github.com/RestrepoJuanP/PaneLingo/issues/89) | Maquetar cada traducción sobre la imagen y aprobar la página como «Maquetada» | CP-89.1 a CP-89.9 | Entregada; partes manuales de CP-89.2, 89.3, 89.6 y 89.8 verificadas el 11/11/2026 |
| [HU-90](https://github.com/RestrepoJuanP/PaneLingo/issues/90) | Exportar las páginas traducidas como PNG en un ZIP, junto al DOCX | CP-90.1 a CP-90.7 | Entregada |
| [HU-91](https://github.com/RestrepoJuanP/PaneLingo/issues/91) | Limpiar con IA el texto que está sobre el dibujo (*Could*) | — | **Descartada** tras el *spike* |

**HU-91, descartada.** El *spike* comparó Gemini con edición de imagen y el *inpainting* local con OpenCV. Gemini no tiene nivel gratuito para editar imágenes y el proyecto no tiene clave, así que no se envió ninguna imagen. OpenCV dejó aceptables 0 de 3 regiones reales frente a un criterio de 2 de 3 fijado de antemano: la máscara por umbral no separa el texto del dibujo. No se añadió ninguna dependencia. Las regiones que la limpieza deja en «Limpieza manual» se avisan antes de aprobar la maquetación y de exportar. Detalle en [ADR-003, P4](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91).

**Corrección BUG-096.** Las páginas en gris de 16 bits se veían casi blancas porque Pillow recorta esos modos en lugar de escalarlos; HU-90 lo corrigió en la miniatura, la limpieza, el recorte del OCR manual y el dibujo de la página, y BUG-096 en la clasificación globo/narración, donde todas las regiones de esas páginas salían como globo. Las regiones procesadas antes de la corrección siguen así hasta reprocesar la página, lo que borra su trabajo; la propuesta de cambiar el tipo sin reprocesar queda para el PO (ADR-003, P10).

**Pruebas.** 123 pruebas automáticas nuevas (678 en total), cobertura local del 97 % y Quality Gate 7/7. Casos y trazabilidad: [CP de HU-89](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/WIKI_SPRINT_3_CP_HU-89.md), [CP de HU-90](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/WIKI_SPRINT_3_CP_HU-90.md) y [reporte de pruebas del Sprint 3](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/WIKI_SPRINT_3_REPORTE_PRUEBAS.md).

**Pendiente de decisión del PO:** «Completado» exige páginas maquetadas (P1-bis), nombres del ZIP y carpeta `limpias/` (P3-bis) y cambiar el tipo de una región sin reprocesar (P10).
```

---

## 4. Nota de estado en Backlog y tablero

**Destino:** página [Backlog y tablero](https://github.com/RestrepoJuanP/PaneLingo/wiki/Backlog-y-tablero),
sección «Épica EP-08 Edición de imagen». Sustituir la nota «Propuesta
pendiente de aprobación del PO» por:

```markdown
> **Estado al cierre del Sprint 3.** HU-85 a HU-90 entregadas; HU-91 descartada tras el *spike* ([ADR-003, P4](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91)). Las decisiones de diseño están en [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md), autorizado para implementación y con la aprobación formal del PO todavía pendiente ([#84](https://github.com/RestrepoJuanP/PaneLingo/issues/84)). [Sprint 0 › Alcance](Sprint-0#alcance) y el requisito RF-15 se actualizaron con el cambio de alcance.
```

Y en la tabla de la épica, la fila 7 pasa a:

```markdown
| 7 | ~~[HU-91 — Limpiar con IA el texto que está sobre el dibujo](https://github.com/RestrepoJuanP/PaneLingo/issues/91)~~ **Descartada** tras el *spike* | Could | L | HU-88 |
```

---

## 5. Textos de cierre y comentarios de issues

### #89 — HU-89 (lo cierra su PR)

El PR de HU-89 lleva `Closes #89`. Comentario para dejar en el issue al
fusionarlo:

```markdown
Entregada en el PR de `feature/HU-89-typesetting-editor`.

- Pestaña **Maquetación** en el espacio de trabajo (`?paso=maquetacion`): caja, fuente, tamaño automático o fijo, alineación y color de cada texto, edición del texto sobre la imagen, deshacer (20 pasos), **Restablecer** y **Aprobar página** («Maquetada»).
- Un único algoritmo de maquetación en `albums/typesetting.py`; el navegador pinta lo que devuelve el servidor (ADR-003).
- CP-89.1 a CP-89.9 con prueba automática (52 pruebas nuevas, una de ellas de la verificación final). Las partes interactivas de CP-89.2, CP-89.3, CP-89.6 y CP-89.8 se verificaron a mano el 11/11/2026, con resultado correcto; el registro está en `docs/WIKI_SPRINT_3_CP_HU-89.md`.
- Supuestos de ADR-003 P1, P2, P7 y P8. El boceto del panel de propiedades sigue pendiente de revisión del equipo (DoR).
```

### #90 — HU-90 (lo cierra su PR)

El PR de HU-90 lleva `Closes #90`. Comentario para dejar en el issue al
fusionarlo:

```markdown
Entregada en el PR de `feature/HU-90-png-export`.

- **Revisión y exportación** ofrece «Documento de texto (DOCX)», que no cambia, y «Páginas traducidas (PNG en un ZIP)».
- Cada PNG tiene la resolución de la original, sale en `L` o `RGB` sin alfa y es idéntico a lo que muestra el editor (`render_page`).
- Precisión de CA-90.4 (ADR-003, P9): una página sin maquetar se exporta con su maquetación **guardada**, la que se ve en el editor.
- CP-90.1 a CP-90.7 con prueba automática (23 pruebas nuevas, una de ellas de la verificación final).
- Nombres de archivo y carpeta `limpias/` como supuesto, pendientes de confirmar por el PO (ADR-003, P3-bis).
- Las páginas grises de 16 bits se escalan a 8 bits; la clasificación de regiones se completó en BUG-096.
```

### #91 — HU-91 (cerrar como «Not planned»)

Cerrar el issue a mano con el motivo **Not planned** y este comentario:

```markdown
Se cierra como **no planificada** tras el *spike* del 10/11/2026 (ADR-003, P4).

- **Gemini:** ningún modelo que edite imágenes tiene nivel gratuito y el proyecto no tiene `GEMINI_API_KEY`; no se envió ninguna imagen.
- **OpenCV (`cv2.inpaint`):** 0 de 3 regiones reales de *Pepper & Carrot* (David Revoy, CC BY 4.0) aceptables con cualquiera de las 16 configuraciones, frente a un criterio de 2 de 3 fijado antes de ver resultados. La máscara por umbral no separa el texto del dibujo; las alternativas viables (segmentación por color o LaMa con PyTorch) cuestan semanas o varios GB de dependencias.
- No se añade ninguna dependencia. Las regiones en «Limpieza manual» se avisan antes de aprobar la maquetación y de exportar, y la caja del editor de HU-89 puede tapar el texto original.

Si se retoma, debe partir de un enfoque distinto al de la máscara por umbral y repetir el mismo criterio. Detalle: https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91
```

### #84 — ADR-003 (no procede cerrarlo)

**No se cierra:** el issue conserva la aprobación formal del PO, que sigue
pendiente. Comentario de estado para dejar en él:

```markdown
Estado al cierre del Sprint 3: el ADR está copiado en `docs/adr/ADR-003-edicion-de-imagen.md` y se implementó como línea técnica provisional.

- HU-85 a HU-90 entregadas; HU-91 descartada tras el *spike* (P4).
- Decisiones tomadas durante la implementación: P1 a P9.
- **Pendiente de decisión del PO:** aprobación de este ADR, P1-bis («Completado» exige páginas maquetadas), P3-bis (nombres del ZIP y carpeta `limpias/`) y P10 (cambiar el tipo de una región sin reprocesar).

Este issue se cerrará cuando el PO apruebe el ADR o pida cambios, que se anotarán en el propio ADR.
```

### #27 y #28 — HU-27 y HU-28 (segundo formato)

La definición de terminado de HU-90 pide actualizar HU-27 y HU-28 con el
nuevo formato. Los anexos del repositorio
([CP de HU-27](WIKI_SPRINT_3_CP_HU-27.md) y [CP de HU-28](WIKI_SPRINT_3_CP_HU-28.md))
ya lo recogen. Comentario para cada issue:

```markdown
**Actualización (HU-90):** la exportación tiene ahora un segundo formato, «Páginas traducidas (PNG en un ZIP)», además del DOCX, que no cambia. Ambos comparten la tarea en segundo plano, la instantánea inmutable, el historial y la descarga privada; el ZIP se llama `{álbum}_{idioma}_{fecha}_png.zip`. Casos del nuevo formato: CP-90.1 a CP-90.7.
```

HU-85, HU-86 y HU-87 se pueden desarrollar en paralelo. Cada historia trae sus criterios de aceptación, notas técnicas sobre el código actual, casos de prueba sugeridos, definición de listo y definición de terminado.


# Ceremonias

> Anexo de la sección [Sustentación](Sprint-1#sustentación) de la página [Sprint 1](Sprint-1).

Actas y evidencias de las ceremonias del equipo. Las actas completas están en el repositorio, en [`docs/ceremonias/`](https://github.com/RestrepoJuanP/PaneLingo/tree/main/docs/ceremonias). Las grabaciones, las transcripciones y las capturas de chat no se publican: contienen datos personales. Cada acta resume sus ideas principales.

| Ceremonia | Fecha | Formato | Acta | Evidencia |
|---|---|---|---|---|
| Validación del prototipo con el PO (Sprint 0) | 4 de agosto de 2026 | Videollamada con el PO | [`acta-reunion-po-sprint-0.md`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/ceremonias/acta-reunion-po-sprint-0.md) | Transcripción conservada por el equipo |
| Entrevista al PO (Sprint 0) | 8 de agosto de 2026 | Entrevista del Scrum Master al PO | [Sprint 0 › Resultados de la entrevista](Sprint-0#resultados-de-la-entrevista) | Transcripción publicada en la wiki |
| Planificación del Sprint 1 | — | Trabajo del equipo sobre el backlog | [Sprint 0 › Sprint 1 planning](Sprint-0#sprint-1-planning) | [Hito Sprint 1](https://github.com/RestrepoJuanP/PaneLingo/milestone/1?closed=1) |
| Coordinación durante el Sprint 1 | 4 al 8 de septiembre de 2026 | Chat de WhatsApp del equipo | [`registro-coordinacion-sprint-1.md`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/ceremonias/registro-coordinacion-sprint-1.md) | Capturas del chat conservadas por el equipo |
| Sprint Review del Sprint 1 | 9 de septiembre de 2026 | Videollamada con el PO | [`acta-review-sprint-1.md`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/ceremonias/acta-review-sprint-1.md) | Grabación entregada en el formulario del docente |
| Retrospectiva del Sprint 1 | — | No se hizo reunión | Acuerdos en el registro de coordinación | Capturas del chat conservadas por el equipo |

Durante el Sprint 1 no hubo dailies sincrónicas: la coordinación diaria se hizo por el chat del equipo. Tampoco hubo una retrospectiva como reunión; sus acuerdos de mejora surgieron en ese chat.

## Validación del prototipo con el PO — 4 de agosto de 2026

El equipo presentó el problema y recorrió el mockup. El PO, traductor profesional, contó que hoy usa InDesign, Photoshop, una aplicación de guiones y un OCR. Consideró el problema bien planteado y pidió tres mejoras:

1. **Página en blanco:** obtener la página limpia, con las burbujas en blanco, para guardarla o añadir el texto después.
2. **Fuentes tipográficas:** ofrecer fuentes de cómic gratuitas y permitir subir las fuentes con licencia propia.
3. **Traducción sin selector de estilo:** un único bloque en el que la IA lea el contexto y traduzca de forma lineal.

La tercera ya está aplicada y recogida en [HU-16](https://github.com/RestrepoJuanP/PaneLingo/issues/16). Las dos primeras implican editar la imagen y quedan para una épica posterior.

## Coordinación durante el Sprint 1 — 4 al 8 de septiembre de 2026

El equipo se coordinó por WhatsApp. Se acordó desarrollar lo pendiente antes de la review del miércoles 9 y se constató que casi todas las historias ya estaban implementadas, con los pull requests revisados entre pares.

**Acuerdos de mejora para el Sprint 2**, surgidos de esa conversación: la carga de desarrollo se concentró en una o dos personas, el resto del equipo no tenía visibilidad del avance y la documentación quedó para el final. El equipo acordó:

1. Comunicar el avance por el chat del equipo.
2. Repartir las historias entre todos los integrantes desde la planificación.
3. Coordinar mejor las entregas, incluida la documentación.

## Sprint Review del Sprint 1 — 9 de septiembre de 2026

Asistieron todo el equipo y el PO. Se presentaron las diez historias del sprint y se hizo una demostración en vivo del registro, la creación y configuración de álbumes y la carga de páginas.

El PO probó un título de álbum largo con caracteres de idiomas asiáticos y se mostró correctamente. No tuvo observaciones sobre lo implementado y pidió dos funciones nuevas, ya en el backlog:

- [HU-49 — Cambiar la imagen de portada del álbum](https://github.com/RestrepoJuanP/PaneLingo/issues/49)
- [HU-50 — Buscar álbumes por título](https://github.com/RestrepoJuanP/PaneLingo/issues/50)

Su motivo: tiene más de 200 trabajos, muchos con títulos parecidos, y hoy los localiza con la vista previa de Windows de la primera página.

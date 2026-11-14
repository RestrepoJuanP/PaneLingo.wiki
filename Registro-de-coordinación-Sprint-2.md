# Registro de coordinación del equipo — Sprint 2

> Anexo de [Ceremonias](Ceremonias), de la sección [Sustentación](Sprint-2#sustentación) de la página Sprint 2.

| Campo | Valor |
|---|---|
| Proyecto | PaneLingo — Proyecto Integrador 2 |
| Sprint | 2 |
| Periodo | 10 de septiembre al 21 de octubre de 2026 |
| Canal | Chat de WhatsApp del equipo, clase del 14 de octubre y pull requests en GitHub |
| Evidencia | Exportación del chat conservada por el equipo; historial de issues y PR en GitHub |

Como en el Sprint 1, el equipo no celebró dailies sincrónicas: la coordinación se hizo de forma asíncrona por el chat y por los pull requests. Este registro resume lo relevante para el seguimiento del sprint.

## Planificación

No hubo una reunión de planning aparte. El alcance del sprint se fijó en el backlog con la etiqueta "Sprint 2" desde la planificación del Sprint 0 (HU-11 a HU-19), más los compromisos de la [Review del Sprint 1](Acta-Review-Sprint-1): la portada (HU-49) y la búsqueda (HU-50). Durante el sprint se adelantaron HU-21 y HU-26, y se añadió HU-69 a pedido del PO.

## Cronología

| Fecha | Integrante | Resumen |
|---|---|---|
| 13 de septiembre | Equipo | Se fusiona la documentación de evidencias del Sprint 1 (PR #48). |
| 1 de octubre | Andrés Vélez y Juan Pablo Restrepo | Se recuperan las grabaciones de las reuniones con el PO para revisar sus acuerdos; se fusionan las actas de ceremonias y los anexos del Sprint 1 (PR #51), atendiendo la observación del docente de formalizar los acuerdos con el PO. |
| 14 de octubre | Simón Mazo Gómez | Informa que la próxima review será con el docente en horario de clase; la presencia del PO es opcional. |
| 14 de octubre | Tomás Sepúlveda y Simón Mazo Gómez | En clase preparan la prueba de aceptación con el formulario del curso. Se elige el flujo de la biblioteca: crear un álbum, editarlo, cargar imágenes y moverse entre álbumes, porque tiene criterios de entrada y salida claros. Tomás actúa como evaluador. Es el piloto del [protocolo de usabilidad](Sprint-2#protocolo-de-pruebas-de-usabilidad). |
| 19 de octubre | Simón Mazo Gómez | Abre el PR de HU-49 y HU-50: el lápiz de la tarjeta lleva a la edición completa, portada al crear o editar el álbum, y búsqueda por título sin mayúsculas ni signos. Crea las páginas de la wiki del Sprint 2. |
| 19 de octubre | Sebastián Salazar y Tomás Sepúlveda | Recuerdan las fechas: funcionalidades listas para la review del miércoles 21 y wiki y documentos para el viernes 23. |
| 20 de octubre | Andrés Vélez | Conecta el OCR con Azure AI Vision (créditos de la cuenta de la universidad) y pide el mockup para rehacer la interfaz; Tomás comparte el enlace del mockup de Claude Design. |
| 21 de octubre | Andrés Vélez | Informa que HU-11 a HU-15 (todo el OCR) están listas y propone la traducción con la API gratuita de Gemini. |
| 21 de octubre | Juan Pablo Restrepo y Simón Mazo Gómez | Acuerdan mantener los PR por la metodología del curso y estandarizar el código en inglés; la wiki sigue en español. |
| 21 de octubre | Sebastián Salazar y Juan Pablo Restrepo | Organizan la llamada para grabar el video de la review (máximo 10 minutos, entrega a las 6 p. m.). |
| 21 de octubre | Andrés Vélez | Plantea que el PO pidió generar la imagen traducida y editarla sobre la página, algo que el alcance del MVP excluía; queda como propuesta para el Sprint 3. |

## Lecciones del sprint

**Lo que funcionó**
- El trabajo se repartió mejor que en el Sprint 1: Simón Mazo Gómez entregó HU-49 y HU-50, y Andrés Vélez el OCR y la traducción, con revisión de pares en cada PR.
- Cada HU llegó con sus CP, sus pruebas automáticas y su Quality Gate.

**Lo que hay que mejorar**
- La mayor parte del desarrollo se concentró en la última semana del sprint.
- Las ramas apiladas se fusionaron primero en bases equivocadas (#57 a #60) y hubo que rehacer la integración.
- El cambio de alcance de la imagen traducida apareció el último día.

## Acuerdos de mejora para el Sprint 3

1. Hacer una planning al inicio del sprint con el PO para decidir la épica "Edición de imagen".
2. Repartir las HU desde la planning y abrir los PR durante el sprint, no al final.
3. Fusionar las ramas apiladas en orden y con *merge commit*.

# Acta de la Sprint Review — Sprint 3

> Anexo de [Ceremonias](Ceremonias) y de la sección [Sustentación](Sprint-3#sustentación) de la página Sprint 3.

| Campo | Valor |
|---|---|
| Proyecto | PaneLingo — Proyecto Integrador 2 |
| Sprint | 3 (producto final) |
| Fecha | 12 de noviembre de 2026 |
| Modalidad | Videollamada por Google Meet, grabada para el formulario del docente |
| Duración | 7 min 4 s |
| Asistentes | Tomás Sepúlveda Franco (Scrum Master), Andrés Vélez (Tech Lead), Sebastián Salazar, Simón Mazo Gómez y Juan Pablo Restrepo (equipo de desarrollo) |
| **Video final de la review** | [PaneLingo — Review del Sprint 3 (9:38, 1080p60)](https://www.youtube.com/watch?v=9VEO22EdJfU): apertura con el problema, la solución y la comparación con el mercado; la grabación del equipo; la demo sobre la versión desplegada y los resultados |
| Grabación original | [Videollamada del 12/11/2026 (7:04)](https://youtu.be/_Mbw2RPnL88) |
| Evidencia | Transcripción conservada por el equipo; coordinación en el [registro del Sprint 3](Registro-de-coordinación-Sprint-3) |

## Objetivo del sprint

Cerrar el flujo completo de PaneLingo: guardar y continuar el trabajo, consultar el estado y el progreso, eliminar álbumes, exportar los resultados y devolver la traducción a la imagen (épica EP-08 Edición de imagen).

## Desarrollo de la reunión

| Tiempo | Integrante | Tema y resumen |
|---|---|---|
| 00:00 | Tomás Sepúlveda Franco | **Presentación del producto.** PaneLingo reúne en una sola aplicación web las herramientas que hoy necesita un traductor de cómics, con traducción asistida por IA para ganar productividad. |
| 00:42 | Simón Mazo Gómez | **Historias del sprint, parte 1:** eliminar álbum (HU-20), consultar el estado de una página (HU-22), guardar el trabajo (HU-23), continuar un trabajo guardado (HU-24), consultar el progreso del álbum (HU-25), exportar (HU-27) y descargar resultados (HU-28) y añadir una región de texto a mano (HU-85). |
| 01:17 | Sebastián Salazar | **Épica EP-08:** eliminar una región y marcarla «No traducir» (HU-86), vista previa de la página traducida (HU-87), limpiar el texto original (HU-88), maquetar la traducción (HU-89) y exportar en PNG (HU-90); además, la corrección BUG-096 de las páginas en gris de 16 bits. |
| 02:10 | Juan Pablo Restrepo | **HU-91, descartada.** La limpieza con IA del texto que está sobre el dibujo se evaluó con un *spike*: Gemini no edita imágenes en su nivel gratuito; enviar obras con derechos de autor a un tercero compromete su privacidad; y la alternativa local con OpenCV borraba partes del dibujo y alteraba los colores. |
| 04:32 | Andrés Vélez | **Demo del flujo completo:** crear el álbum y cargar una página, procesarla (detección de los cuadros de texto), traducirla con IA al idioma del álbum, comparar la página original con la traducida, editar, reintentar y aprobar las siete regiones, y exportar el álbum desde «Revisión y exportación» a DOCX, abriendo el documento descargado. |
| 06:54 | Tomás Sepúlveda Franco | **Cierre.** |

## Resultados

| Planificado | Estado |
|---|---|
| HU-20, HU-22 a HU-25, HU-27 y HU-28 | Entregadas |
| HU-85 a HU-90 (EP-08) | Entregadas |
| HU-91 | Descartada tras el *spike* (ADR-003, P4) |
| BUG-063, BUG-071 a BUG-074 y BUG-096 | Corregidos |

El hito [Sprint 3](https://github.com/RestrepoJuanP/PaneLingo/milestone/3?closed=1) quedó cerrado con sus 20 ítems.

## Seguimiento posterior a la review

La demo se hizo sobre la versión local. Lo que quedaba para la entrega se acordó en el chat del equipo el mismo día («cuando quede lista la wiki con el despliegue y lo que falte») y se completó así:

| # | Pendiente | Responsable | Estado |
|---|---|---|---|
| 1 | Desplegar la aplicación en una nube pública | Andrés Vélez | Hecho: [https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io) (PR [#106](https://github.com/RestrepoJuanP/PaneLingo/pull/106)) |
| 2 | Completar la wiki con el despliegue y el resto de entregables | Andrés Vélez | Hecho: página [Sprint 3](Sprint-3) |
| 3 | Revisar la exportación en PNG de las páginas con texto sobre el dibujo | Andrés Vélez | Hecho: la traducción quedaba encima del texto original y se corrigió con el fondo detrás del texto (PR [#107](https://github.com/RestrepoJuanP/PaneLingo/pull/107)) |
| 4 | Llevar al PO las decisiones pendientes de ADR-003 (P1-bis, P3-bis y P10) | Scrum Master | Pendiente ([#84](https://github.com/RestrepoJuanP/PaneLingo/issues/84)) |

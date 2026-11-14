# Acta de Review — Sprint 2

> Anexo de [Ceremonias](Ceremonias), de la sección [Sustentación](Sprint-2#sustentación) de la página Sprint 2.

| Campo | Valor |
|---|---|
| Proyecto | PaneLingo — Proyecto Integrador 2 |
| Ceremonia | Sprint Review |
| Sprint | 2 |
| Fecha | 21 de octubre de 2026 |
| Modalidad | Video grabado en videollamada, dirigido al docente. La review fue en horario de clase, cuando el PO trabaja, así que no participó |
| Duración | 11 min 44 s |
| Grabación | [Review del Sprint 2 en YouTube](https://youtu.be/i-YLCrO6Fbc), entregada en el formulario del docente |

## Asistentes

| Integrante | Rol | Parte que presentó |
|---|---|---|
| Tomás Sepúlveda Franco | Líder del proyecto / Scrum Master | Apertura y cierre |
| Andrés Felipe Vélez | Tech Lead, responsable de OCR e IA | Demo de la aplicación |
| Simón Mazo Gómez | Desarrollador backend | Historias del sprint en el backlog |
| Juan Pablo Restrepo | Diseñador UX/UI | Pendientes y plan del Sprint 3 |
| Sebastián Salazar Henao | Desarrollador frontend | Casos de prueba |

## 1. Objetivo del sprint

Que el traductor pueda extraer el texto de sus páginas con OCR, corregirlo, obtener una traducción asistida por IA y revisarla y aprobarla, y organizar su biblioteca por estado.

## 2. Qué se presentó

1. **Demo (00:22).** Andrés Vélez mostró:
   - la nueva página principal: continuar donde se dejó, estadísticas, progreso por álbum y por página, y edición de álbumes con portada;
   - el flujo completo sobre una página de *Naruto*: procesar con OCR, revisar y corregir las regiones detectadas, "Traducir página", editar, reintentar una traducción con IA y aprobar las diez;
   - la carga de páginas.
2. **Historias del sprint (03:20).** Simón Mazo Gómez las recorrió en el backlog: visualizar páginas (HU-11), detectar regiones y extraer texto (HU-12 y HU-13), visualizar y corregir el texto (HU-14 y HU-15), traducción con IA, edición y aprobación (HU-16 a HU-19) y archivar álbumes (HU-69).
3. **Casos de prueba (05:25).** Sebastián Salazar explicó los CP de HU-11 a HU-15, con sus pasos y resultados esperados; los del resto de historias están en la wiki.

## 3. Deudas y pendientes presentados

Juan Pablo Restrepo (04:39):
- Lo planificado para el Sprint 3: exportar y descargar resultados (HU-27 y HU-28) y guardar y continuar el trabajo (HU-23 y HU-24).
- La deuda acordada con el PO: generar con IA la imagen traducida y poder editarla, que el alcance del MVP había dejado fuera.

## 4. Observaciones recibidas

El docente no ha enviado observaciones sobre el video ni sobre la entrega a la fecha de esta acta (28 de octubre de 2026).

## 5. Compromisos

| # | Compromiso | Seguimiento |
|---|---|---|
| 1 | Implementar exportar y descargar resultados, y guardar y continuar el trabajo | [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27), [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28), [HU-23](https://github.com/RestrepoJuanP/PaneLingo/issues/23) y [HU-24](https://github.com/RestrepoJuanP/PaneLingo/issues/24), Sprint 3 |
| 2 | Decidir con el PO el alcance de la imagen traducida y editable, y registrarla como épica | Planning del Sprint 3 |
| 3 | Ejecutar el protocolo de pruebas de usabilidad | Sprint 3 |
| 4 | Corregir los bugs encontrados en la revisión de la entrega | [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) y [BUG-071](https://github.com/RestrepoJuanP/PaneLingo/issues/71) a [BUG-074](https://github.com/RestrepoJuanP/PaneLingo/issues/74), Sprint 3 |

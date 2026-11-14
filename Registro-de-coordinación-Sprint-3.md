# Registro de coordinación del equipo — Sprint 3

> Anexo de [Ceremonias](Ceremonias), de la sección [Sustentación](Sprint-3#sustentación) de la página Sprint 3.

| Campo | Valor |
|---|---|
| Proyecto | PaneLingo — Proyecto Integrador 2 |
| Sprint | 3 |
| Periodo | 22 de octubre al 13 de noviembre de 2026 |
| Canal | Chat de WhatsApp del equipo, videollamada de la review y pull requests en GitHub |
| Evidencia | Exportación del chat conservada por el equipo; historial de issues y PR en GitHub; [grabación de la review](https://youtu.be/_Mbw2RPnL88) y [video final](https://www.youtube.com/watch?v=9VEO22EdJfU) |

Como en los sprints anteriores, el equipo no celebró dailies sincrónicas: la coordinación se hizo de forma asíncrona por el chat y por los pull requests. Este registro resume lo relevante para el seguimiento del sprint; los datos personales del chat no se publican.

## Planificación

El alcance del sprint quedó fijado en el backlog con la etiqueta "Sprint 3": las historias pendientes del flujo principal (HU-20, HU-22 a HU-25, HU-27 y HU-28), los bugs encontrados al ejecutar los CP del Sprint 2 (BUG-063 y BUG-071 a BUG-074) y la épica EP-08 Edición de imagen (HU-85 a HU-91), que respondió a la deuda acordada en la [Review del Sprint 2](Acta-Review-Sprint-2) y cuyas decisiones están en [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md).

## Cronología

| Fecha | Integrante | Resumen |
|---|---|---|
| 29 de octubre | Andrés Vélez y Juan Pablo Restrepo | Coordinan quién asiste a una actividad presencial del curso. |
| 10 de noviembre | Sebastián Salazar | Informa que entre el fin de semana y ese día terminó 11 funcionalidades y corrigió 5 bugs, y que en el backlog quedan tres historias. Comparte el documento maestro del Sprint 3 y adelanta parte del entregable en `docs/`. |
| 10 de noviembre | Juan Pablo Restrepo | Se compromete a terminar lo pendiente (la épica EP-08) y sube el trabajo del día. |
| 10 de noviembre | Andrés Vélez y Juan Pablo Restrepo | Acuerdan grabar el video de la review; el documento maestro no exige la presencia del PO. |
| 11 de noviembre | Juan Pablo Restrepo y Simón Mazo Gómez | Juan Pablo abre los PR de EP-08 (#98 a #103) y asigna la revisión de pares; Simón y Sebastián los aprueban. |
| 11 de noviembre | Juan Pablo Restrepo y Andrés Vélez | Los PR #98 a #103 se fusionaron por error en sus ramas base y solo uno llegó a `main`. Juan Pablo abre el #104 para integrarlos; Andrés lo revisa y aprueba. Es la misma lección del Sprint 2 sobre las ramas apiladas. |
| 12 de noviembre | Sebastián Salazar y equipo | Acuerdan la hora para grabar el video según los parciales de cada uno. |
| 12 de noviembre | Los cinco integrantes | Graban la Sprint Review en videollamada (Google Meet), con la demo sobre la aplicación local. |
| 12 de noviembre | Tomás Sepúlveda | Publica el [video de la review](https://youtu.be/_Mbw2RPnL88) para la encuesta del curso, a la espera de la wiki con el despliegue. |
| 13 de noviembre | Andrés Vélez | Despliega la aplicación en AWS con Docker, corrige los hallazgos de la evaluación heurística y de la review (PR #106 a #108), publica el manual de usuario y completa la wiki del Sprint 3. |

## Lecciones del sprint

**Lo que funcionó**
- El sprint cerró todas las historias planificadas; la única descartada (HU-91) se decidió con un *spike* y criterios fijados de antemano.
- Cada PR mantuvo sus CP, sus pruebas automáticas y el Quality Gate; la suite pasó de 491 pruebas en el Sprint 2 a 690.
- Revisar la exportación después de la review permitió encontrar y corregir antes de la entrega que la traducción quedaba encima del texto original.

**Lo que hay que mejorar**
- El desarrollo volvió a concentrarse en los últimos días del sprint.
- Las ramas apiladas se fusionaron otra vez en bases equivocadas (#98 a #103) pese al acuerdo del Sprint 2.
- La retrospectiva no se hizo como reunión; estas lecciones salen del chat y del historial de PR.

## Acuerdos para un hipotético Sprint 4

1. Abrir cada PR contra `main` salvo que dependa de otro, y en ese caso fusionarlos en orden y comprobar la base antes de aprobar.
2. Ejecutar las pruebas de usabilidad sobre la versión desplegada y convertir sus hallazgos graves en HU.
3. Llevar al PO las decisiones pendientes de ADR-003 (P1-bis, P3-bis y P10).

> **Sprint 3 — Producto final: entrega completa**
>
> | # | Entregable del documento maestro | Peso | Sección |
> |---|---|---:|---|
> | 1 | Caso de negocio, versión final (Sección 6. Viabilidad) | 10 % | [Caso de negocio](#caso-de-negocio) |
> | 2 | Resultados de las pruebas de usabilidad | 20 % | [Resultados de las pruebas de usabilidad](#resultados-de-las-pruebas-de-usabilidad) |
> | 3 | Manual de usuario | 20 % | [Manual de usuario](#manual-de-usuario) |
> | 4 | Despliegue de la aplicación en una nube pública | 10 % | [Despliegue](#despliegue-de-la-aplicación) |
> | 5 | Desarrollo del producto final, casos de prueba y pruebas automáticas | 20 % | [Desarrollo del producto final](#desarrollo-del-producto-final) |
> | 6 | Presentación (cliente y profesor) | 20 % | [Sustentación](#sustentación) |
>
> **Aplicación desplegada:** [https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io) · **Manual de usuario:** [PDF](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/manual/PaneLingo-Manual-de-usuario.pdf)
>
> **Anexos:** [Casos de prueba del Sprint 3](Sprint-3-Casos-de-prueba) · [Pruebas automáticas del Sprint 3](Sprint-3-Pruebas-automáticas) · [Despliegue en AWS](Sprint-3-Despliegue) · [Manual de usuario en línea](Manual-de-usuario) · [Backlog y tablero](Backlog-y-tablero) · [Ceremonias](Ceremonias)
>
> Lo entregado antes está en [Sprint 0](Sprint-0), [Sprint 1](Sprint-1) y [Sprint 2](Sprint-2).

**Objetivo del sprint.** Cerrar el flujo completo de PaneLingo para que un traductor pueda organizar un álbum, consultar el estado de sus páginas, conservar y retomar su trabajo, devolver la traducción a la imagen y exportar el resultado; y llevar el producto a una nube pública con su manual de usuario.

# Caso de negocio

> Versión final del caso de negocio. Las secciones 1 a 3 están en [Sprint 1 › Caso de negocio](Sprint-1#caso-de-negocio) y las secciones 4 (Finanzas) y 5 (Riesgos) en [Sprint 2 › Caso de negocio](Sprint-2#caso-de-negocio). Esta página completa la **Sección 6. Viabilidad del proyecto** y atiende las observaciones de la evaluación del Sprint 2: análisis de sensibilidad, costos a escala, riesgos de privacidad y planes de contingencia.

## Sección 6. Viabilidad del proyecto

### 6.1 Viabilidad técnica

La pregunta es si el producto, tal como se planteó, se puede construir y operar con la tecnología y el equipo disponibles. La evidencia del Sprint 3 dice que sí:

| Criterio | Evidencia | Resultado |
|---|---|---|
| Alcance funcional | RF-01 a RF-15 implementados: 37 historias de usuario entregadas en tres sprints (10, 14 y 13); solo HU-91 se descartó, con un *spike* que la justificó (ADR-003, P4) | Cumplido |
| Calidad | 690 pruebas automáticas, cobertura del 97 %, Quality Gate de 7 pasos y CI obligatoria en cada pull request | Cumplido |
| Despliegue | La aplicación corre en AWS con Docker, HTTPS automático y un trabajador de tareas en segundo plano ([Despliegue](#despliegue-de-la-aplicación)) | Cumplido |
| Dependencia de terceros | OCR (Azure AI Vision) y traducción (Google Gemini) están detrás de adaptadores: cambiar de proveedor toca un solo módulo, y las pruebas no dependen de ellos | Riesgo controlado (R1, R4) |
| Precisión del OCR en manga | Confianza media del 91 % en las últimas 500 regiones reales; las dudosas se marcan para revisión humana | Aceptable con revisión |
| Escalabilidad | SQLite y Huey sobre SQLite bastan para el piloto. La configuración ya se lee de variables de entorno, así que el paso a PostgreSQL y a una cola administrada es de configuración, no de rediseño | Viable con inversión prevista en 4.2 |

**Conclusión técnica:** el proyecto es viable. Los dos límites conocidos, el texto sobre el dibujo que la limpieza no resuelve y el OCR de texto vertical a mano, están señalados en la interfaz y no bloquean el flujo: el traductor los completa a mano.

### 6.2 Viabilidad operativa

| Aspecto | Cómo se cubre |
|---|---|
| Uso por el público objetivo | El flujo se recorre sin conocimientos técnicos; el [manual de usuario](#manual-de-usuario) cubre cada función con capturas. Los resultados de usabilidad se consignan en la [sección correspondiente](#resultados-de-las-pruebas-de-usabilidad) |
| Operación diaria | Un solo servidor con `docker compose`: actualizar es `git pull` y `docker compose up -d --build`. Las migraciones se aplican solas al arrancar |
| Soporte | Un desarrollador a medio tiempo (presupuestado en 4.2) atiende incidencias; la CI impide publicar código que no pase las pruebas |
| Continuidad | Datos en un volumen persistente con copia diaria automática; el procedimiento de restauración está en [Despliegue en AWS](Sprint-3-Despliegue#6-copias-de-seguridad-y-restauración) |
| Cumplimiento | Las imágenes son privadas y aisladas por propietario; las claves viven solo en variables de entorno. Ver el riesgo R14 de privacidad más abajo |

### 6.3 Análisis costo-beneficio

**Beneficio para el cliente.** Se comparó el tiempo de una página típica de manga (unas 10 regiones) en el proceso manual de un traductor independiente frente a PaneLingo. Los tiempos manuales salen de la entrevista al PO del 08/08/2026 y de los flujos de *scanlation* descritos en el [análisis de mercado](Sprint-1#21-investigación-de-mercado); los de PaneLingo, de las demostraciones del equipo. Son **estimaciones** que las pruebas de usabilidad deben confirmar.

| Actividad por página | Proceso manual | Con PaneLingo | Ahorro |
|---|---:|---:|---:|
| Transcribir el texto de origen | 6 min | 1 min (OCR y corrección de lo dudoso) | 5 min |
| Traducir con el contexto de la página | 15 min | 6 min (revisar y editar la propuesta de la IA) | 9 min |
| Borrar el texto original (limpieza) | 15 min | 3 min (automática en globos; manual solo lo marcado) | 12 min |
| Colocar la traducción (maquetación) | 15 min | 6 min (caja y estilo ajustables) | 9 min |
| Organizar y entregar | 4 min | 1 min (exportar DOCX o PNG) | 3 min |
| **Total por página** | **55 min** | **17 min** | **38 min (69 %)** |

Con las 200 páginas al mes que supone la Sección 4.2, un cliente ahorra unas **127 horas al mes**. Aun valorando su hora en solo COP 15.000, el ahorro equivale a **COP 1,9 millones al mes** frente a una suscripción de COP 30.000: la relación beneficio-costo para el cliente supera 60 a 1. Es la razón de fondo para esperar la adopción que proyecta la Sección 4.3.

**Indicadores deseables** que el producto debe medir en operación:

| Indicador | Línea base | Meta del primer año | Cómo se mide |
|---|---|---|---|
| Tiempo por página | 55 min (manual) | ≤ 20 min | Tiempo entre procesar y aprobar la página |
| Regiones corregidas tras el OCR | — | ≤ 15 % | Regiones con corrección / regiones detectadas |
| Traducciones editadas tras la IA | — | < 50 % (hipótesis H4) | Regiones editadas / regiones traducidas |
| Retención mensual de clientes | — | ≥ 90 % | Clientes que renuevan / clientes del mes anterior |
| Errores que llegan al cliente | — | 0 bloqueantes por mes | Incidencias de gravedad 4 |

**Costo real de la infraestructura del piloto.** La Sección 4.2 presupuestó COP 319.200 al mes en DigitalOcean para atender a 425 clientes. El piloto desplegado en el Sprint 3 corre en una sola instancia de AWS:

| Rubro (AWS, us-east-2, precios de lista) | USD al mes | COP al mes |
|---|---:|---:|
| EC2 `t3.small` (2 vCPU, 2 GB) bajo demanda | 15,18 | 60.700 |
| Disco EBS gp3 de 20 GB | 1,60 | 6.400 |
| IPv4 pública (IP elástica) | 3,65 | 14.600 |
| Certificado HTTPS (Let's Encrypt) y DNS (sslip.io) | 0 | 0 |
| **Total del piloto** | **20,43** | **81.700** |

El piloto cuesta una cuarta parte de lo presupuestado porque aún no usa base de datos ni cola administradas; para pasar de unas decenas a cientos de clientes se adopta la arquitectura de 4.2.

**Costos a escala.** Lo que cambia al crecer, con el costo variable de COP 3.380 por cliente de la Sección 4.2:

| Escenario | Clientes | Infraestructura fija al mes | Variables al mes | Ingreso neto al mes | Margen operativo al mes |
|---|---:|---:|---:|---:|---:|
| Piloto | 30 | 81.700 | 101.400 | 756.300 | −3.056.800 |
| Lanzamiento | 181 | 319.200 | 611.800 | 4.563.000 | 2.000 (equilibrio) |
| Primer año | 425 | 319.200 | 1.436.500 | 10.714.250 | 5.328.550 |
| Crecimiento | 1.000 | 1.200.000 \*\* | 3.380.000 | 25.210.000 | 17.000.000 |
| Escala | 5.000 | 4.800.000 \*\* | 16.900.000 | 126.050.000 | 100.720.000 \*\*\* |

El margen descuenta, en todos los escenarios, los costos fijos no tecnológicos de 4.2 (soporte, contabilidad, facturación y pauta: COP 3.630.000 al mes). \*\* Servidores redundantes, base de datos con réplica y almacenamiento de objetos. \*\*\* A esta escala se suma un equipo de soporte de tres personas (unos COP 8 millones al mes), que deja el margen en unos COP 92,7 millones.

**Análisis de sensibilidad** del resultado del primer año (Sección 4.3), cambiando una variable a la vez:

| Variable | Pesimista | Base | Optimista |
|---|---:|---:|---:|
| Clientes (×0,5 / ×1 / ×1,3) | −23.104.525 | 1.181.350 | 15.752.875 |
| Precio (COP 25.000 / 30.000 / 35.000 con IVA) | −8.167.200 | 1.181.350 | 10.530.300 |
| Costo variable por cliente (+50 % / base / −20 %) | −2.578.900 | 1.181.350 | 2.685.450 |
| Punto de equilibrio en clientes | 224 (precio bajo) | 181 | 152 (precio alto) |

La variable que más pesa es el **ritmo de adopción**: con la mitad de los clientes el primer año pierde COP 23 millones y el equilibrio se corre al segundo año. El costo de las APIs de IA, en cambio, apenas mueve el resultado: aunque Azure o Google subieran un 50 % sus precios, el año cerraría con una pérdida menor de COP 2,6 millones.

### 6.4 Riesgos de privacidad y planes de contingencia

La evaluación del Sprint 2 pidió incluir riesgos de privacidad y planes de contingencia. Se añaden al inventario de la [Sección 5](Sprint-2#sección-5-riesgos):

| Código | Riesgo | Probabilidad / impacto | Mitigación (antes) | Contingencia (si ocurre) |
|---|---|---|---|---|
| R14 | Tratamiento de datos personales sin cumplir la Ley 1581 de 2012 (*habeas data*): correos, nombres y obras de los clientes | Posible / crítico | Política de tratamiento de datos y aviso de privacidad antes del lanzamiento; mínimo de datos (nombre y correo); aislamiento por propietario probado en cada vista | Notificar a la SIC y a los afectados en los plazos de ley, revocar sesiones y rotar claves |
| R15 | Envío de páginas a proveedores de IA fuera de Colombia | Muy probable / moderado | Informarlo en los términos; usar los planes de pago, que no entrenan con los datos del cliente | Cambiar de proveedor gracias al adaptador, sin tocar el resto del código |
| R1 / R4 | Proveedor de OCR o de IA caído o con cambio de condiciones | Muy probable / marginal | Adaptadores, tiempo de espera y «Reintentar» en la interfaz | Activar el proveedor alterno; mientras tanto, el traductor puede escribir el texto a mano |
| R10 | Pérdida de datos | Poco probable / crítico | Volumen persistente con copia diaria automática y retención de siete días | Restaurar la última copia (procedimiento en [Despliegue](Sprint-3-Despliegue#6-copias-de-seguridad-y-restauración)) |
| R13 | Falta de financiación | Posible / crítico | Piloto de bajo costo (COP 81.700 al mes) para validar la adopción antes de invertir | Precio de COP 35.000 y menor pauta: el equilibrio baja a 152 clientes |

### 6.5 Conclusión

**El proyecto es viable.** Técnicamente, el producto está construido, probado y desplegado, y sus dependencias externas están aisladas. Operativamente, lo sostiene un solo servidor y un desarrollador a medio tiempo, con un manual que permite usarlo sin acompañamiento. Financieramente, cada cliente deja un margen de contribución de COP 21.830 al mes y el negocio alcanza el equilibrio con 181 clientes, a cambio de una financiación inicial de unos COP 44 millones. El beneficio para el cliente, unas 127 horas ahorradas al mes, justifica con holgura el precio.

La viabilidad financiera depende sobre todo de la velocidad de adopción. Por eso la recomendación es **lanzar primero el piloto de bajo costo**, medir los indicadores de 6.3 con los primeros 30 clientes y decidir la inversión en pauta y en infraestructura a escala con datos reales.

# Resultados de las pruebas de usabilidad

> Ejecución del [protocolo de pruebas de usabilidad](Sprint-2#protocolo-de-pruebas-de-usabilidad) definido en el Sprint 2, sobre la versión desplegada.

## 1. Estado de la ejecución

| Actividad | Estado |
|---|---|
| Piloto con el formulario del curso (tarea de creación de álbum y carga de página) | **Ejecutado el 14/10/2026** con dos participantes (sección 3) |
| Sesiones completas T1 a T8 con SUS sobre la versión desplegada | **Ejecutadas el 13/11/2026** con dos participantes (P3 y P4) |
| Protocolo actualizado para el producto final (tareas T7 y T8 añadidas) | Listo |
| Instrumentos: hoja de registro, SEQ, SUS, consentimiento | Listos (abajo) |
| Versión desplegada para las sesiones | [https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io) |
| Evaluación heurística del equipo sobre el producto final | Hecha el 13/11/2026 (sección 4) |
| Sesión con un traductor profesional (P5, el PO) | **Ejecutada el 14/11/2026** con el mismo cuestionario (sección 3) |

## 2. Ajustes al protocolo para el producto final

El protocolo del Sprint 2 dejaba fuera la exportación y la imagen traducida. Con el producto final se añaden dos tareas:

| # | Tarea (lo que se le dice al participante) | Éxito | Tiempo máximo |
|---|---|---|---|
| T7 | "Quieres publicar la página en español. Haz que el texto original desaparezca y coloca la traducción en los globos." | Página limpia, maquetada y aprobada como «Maquetada» | 5 min |
| T8 | "Entrega el trabajo: descarga las páginas traducidas y, aparte, un documento con el guion." | ZIP de PNG y DOCX descargados | 3 min |

Hipótesis nuevas: **H7**, el 80 % termina T7 sin ayuda gracias a la lista de comprobación del editor; **H8**, los participantes distinguen el DOCX (guion) del ZIP (páginas) por su descripción.

## 3. Resultados de las sesiones ejecutadas

**Sesión piloto del 14 de octubre de 2026**, registrada por el equipo en el formulario de pruebas del curso.

| Campo | Valor |
|---|---|
| Versión probada | PaneLingo V.3.0, en el entorno local del equipo (aún no estaba desplegada), con la cuenta del equipo |
| Modalidad | Videollamada por Microsoft Teams; la aplicación se abrió en Google Chrome |
| Equipo | Portátil ASUS Vivobook (16 GB de RAM); Linux en una sesión y Windows en la otra |
| Calidad de la conexión | Buena en ambas sesiones |
| Objetivo de la prueba | Validar que el usuario sabe crear una página dentro de un álbum (equivale a la tarea T1 del protocolo) |

| Participante | Perfil (protocolo, sección 3) | Resultado | Tiempo | Errores | Satisfacción (1 a 5) | Comentario del participante | Fallas técnicas |
|---|---|---|---:|---:|---:|---|---|
| P1 | Estudiante de Ingeniería de Sistemas, sin experiencia en traducción | Exitosa con ayuda | 2 min | 0 | 5 | "Es intuitivo, es rápido y en cuanto a usabilidad se encuentra muy bien la aplicación." Consideró la propuesta muy bien planteada. | Ninguna |
| P2 | Estudiante de Ingeniería de Sistemas, sin experiencia en traducción | Exitosa con ayuda | 2 min | 0 | 5 | "Muy intuitiva, cumple con lo prometido"; valoró que estuviera bien implementada. Pidió la IA para detectar y editar el texto. | Ninguna |


**Sesión completa del 13 de noviembre de 2026** (P3), sobre la versión desplegada, sin moderador: el participante recibió el cuestionario del protocolo (tareas T1 a T8 con éxito, tiempo y SEQ; SUS; tres preguntas abiertas) y lo respondió por escrito.

| Campo | Valor |
|---|---|
| Participante | P3: ingeniero de sistemas, sin experiencia en traducción (perfil «estudiante o profesional sin experiencia en traducción»); no había usado PaneLingo |
| Versión probada | La desplegada en https://13-185-1-92.sslip.io, con una cuenta propia |
| Material | Una página de manga en inglés elegida por el participante |

| Tarea | Resultado | Tiempo | SEQ |
|---|---|---:|---:|
| T1 — Crear el álbum y cargar la página | Sin ayuda | 20 s | 2 |
| T2 — Procesar la página e identificar lo mal leído | Sin ayuda | 30 s | 5 |
| T3 — Corregir un texto | Sin ayuda | 15 s | 4 |
| T4 — Traducir y editar una traducción | Sin ayuda | 20 s | 5 |
| T5 — Aprobar la página | Sin ayuda | 20 s | 4 |
| T6 — Archivar el álbum y encontrarlo | Sin ayuda | 10 s | 2 |
| T7 — Limpiar y maquetar la página | Sin ayuda | 20 s | 5 |
| T8 — Descargar el PNG y el DOCX | Sin ayuda | 10 s | 4 |

**SUS de P3:** respuestas 5, 2, 4, 2, 4, 2, 4, 3, 5, 1 → (17 + 15) × 2,5 = **80**.

**Respuestas abiertas de P3:**
- *Lo más difícil:* «Hacer el proceso completo de traducción».
- *Qué cambiaría:* «Que los paneles largos se traduzcan completos y no haya que cambiarlos». En T2 añadió: «Las partes que tienen textos muy largos no se traducen completas».
- *¿La usaría?* «Sip, me parece que integra bien todas las aplicaciones que usamos los traductores día a día».

**Sesión completa del 13 de noviembre de 2026** (P4), con el mismo cuestionario y en las mismas condiciones que P3.

| Campo | Valor |
|---|---|
| Participante | P4: trabaja en temas administrativos en empresas y ha traducido «muy pocos cómics, más por afición» (perfil «traductor aficionado»); no había usado PaneLingo |
| Versión probada | La desplegada en https://13-185-1-92.sslip.io, con una cuenta propia |

| Tarea | Resultado | Tiempo | SEQ | Observación del participante |
|---|---|---:|---:|---|
| T1 — Crear el álbum y cargar la página | Sin ayuda | 16 s | 3 | — |
| T2 — Procesar la página e identificar lo mal leído | Sin ayuda | 20 s | 6 | «Lee bien las burbujas, pero en ocasiones no reconoce algunas onomatopeyas fuera de ellas» |
| T3 — Corregir un texto | Sin ayuda | 10 s | 6 | — |
| T4 — Traducir y editar una traducción | Sin ayuda | 15 s | 4 | — |
| T5 — Aprobar la página | Sin ayuda | 17 s | 5 | — |
| T6 — Archivar el álbum y encontrarlo | Sin ayuda | 7 s | 3 | — |
| T7 — Limpiar y maquetar la página | Sin ayuda | 20 s | 7 | — |
| T8 — Descargar el PNG y el DOCX | Sin ayuda | 24 s | 3 | — |

SEQ promedio de P4: **4,6** de 7.

**SUS de P4:** respuestas 4, 2, 4, 2, 4, 1, 5, 2, 5, 2 → (17 + 16) × 2,5 = **82,5**.

**Respuestas abiertas de P4:**
- *Lo más difícil:* «Familiarizarse con el proceso de exportación a DOCX».
- *Qué cambiaría:* «Añadiría la opción de poder aprobar todas las traducciones de un panel en un solo botón».
- *¿La usaría?* «Sí, es una herramienta que sirve mucho para traducciones iniciales y, en mi caso, de realizarlo como algo no profesional, ahorra bastante tiempo y reúne varias herramientas en la misma web».

**Sesión con el PO del 14 de noviembre de 2026** (P5), con el mismo cuestionario y en las mismas condiciones que P3 y P4. Como establece el [protocolo](Sprint-2#protocolo-de-pruebas-de-usabilidad), el PO participó en la definición y en las reviews del producto, así que sus resultados se analizan aparte.

| Campo | Valor |
|---|---|
| Participante | P5: el Product Owner, traductor profesional (perfil «traductor profesional») |
| Versión probada | La desplegada en https://13-185-1-92.sslip.io |
| Material | Una página de manga en inglés para traducir al español |

| Tarea | Resultado | Tiempo | SEQ | Observación del participante |
|---|---|---:|---:|---|
| T1 — Crear el álbum y cargar la página | Sin ayuda | 15 s | 2 | — |
| T2 — Procesar la página e identificar lo mal leído | Sin ayuda | 25 s | 4 | «Algunas palabras de otros idiomas no se detectan bien» |
| T3 — Corregir un texto | Sin ayuda | 20 s | 5 | — |
| T4 — Traducir y editar una traducción | Sin ayuda | 15 s | 4 | — |
| T5 — Aprobar la página | Sin ayuda | 25 s | 4 | — |
| T6 — Archivar el álbum y encontrarlo | Sin ayuda | 8 s | 2 | — |
| T7 — Limpiar y maquetar la página | Sin ayuda | 25 s | 6 | — |
| T8 — Descargar el PNG y el DOCX | Sin ayuda | 15 s | 4 | — |

SEQ promedio de P5: **3,9** de 7.

**SUS de P5:** respuestas 4, 2, 4, 3, 4, 2, 2, 3, 5, 2 → (14 + 13) × 2,5 = **67,5**.

**Respuestas abiertas de P5:**
- *Lo más difícil:* «Hacer el proceso completo de exportación».
- *Qué cambiaría:* «Que sea un poco más intuitiva y la misma página me guíe».
- *¿La usaría?* «Sí, me facilita y me evita tener que usar varias aplicaciones a la vez y todo está en una sola página».

Los nombres de los participantes los conserva el equipo y no se publican.

**Resumen de métricas (cinco participantes; el PO, aparte):**

| Métrica | Meta del protocolo | Usuarios nuevos (P1 a P4) | PO (P5) | ¿Cumple? |
|---|---|---|---|---|
| Éxito sin ayuda en T1 | ≥ 80 % | 2 de 4 (50 %): P1 y P2 necesitaron ayuda en el piloto; P3 y P4 no | Sin ayuda | No (3 de 5 en total, 60 %) |
| Éxito sin ayuda en T2 a T8 | ≥ 80 % por tarea | 14 de 14 (P3 y P4, 100 %) | 7 de 7 | Sí |
| Tiempo por tarea | Menor que el máximo (2 a 5 min) | 7 s a 2 min | 8 s a 25 s | Sí |
| Errores por tarea | ≤ 1 | 0 (P1 y P2); P3 y P4 no reportaron errores | No reportó errores | Sí |
| Facilidad percibida (SEQ) | Promedio ≥ 5,5 | **4,3** (P3: 3,9; P4: 4,6). Por tarea: T1 2,5 · T2 5,5 · T3 5 · T4 4,5 · T5 4,5 · T6 2,5 · T7 6 · T8 3,5 | **3,9** | No. Con el PO, 4,1; por tarea: T1 2,3 · T2 5 · T3 5 · T4 4,3 · T5 4,3 · T6 2,3 · T7 6 · T8 3,7 |
| Satisfacción general (SUS) | ≥ 68 | Promedio **81,3** (P3: 80; P4: 82,5) | **67,5** | Sí en usuarios nuevos; el PO queda a 0,5 puntos de la meta. Con el PO, 76,7 |
| Satisfacción del piloto | — | 5 de 5 (P1 y P2) | — | — |

## 3b. Análisis de resultados

| Hipótesis | Evidencia | Resultado |
|---|---|---|
| H1 — 80 % crea el álbum y carga sin ayuda en < 3 min | 2 de 4 usuarios nuevos sin ayuda (P3 y P4 sí; el piloto no) y el PO también sin ayuda; todos en ≤ 2 min; SEQ de T1 = 2,3 con el PO (la más baja junto con T6) | **No se cumple**: con la versión final mejoró (3 de 3), pero el total queda en 60 % |
| H2 — Se identifican las regiones por revisar | P3 (30 s), P4 (20 s) y el PO (25 s) lo lograron y señalaron lo que el OCR leyó mal: textos largos, onomatopeyas fuera de los globos y palabras en otros idiomas | Se cumple |
| H3 — El resaltado cruzado evita corregir la región equivocada | P3, P4 y el PO corrigieron sin errores en 15 s, 10 s y 20 s | Se cumple |
| H4 — Se edita menos de la mitad de las traducciones | No se midió el número de traducciones editadas | Sin datos |
| H5 — Aprobar una página en < 3 min | 20 s (P3), 17 s (P4) y 25 s (PO); P4 pidió aprobar todo con un botón | Se cumple |
| H6 — Se entiende que archivar no borra | P3 (10 s, SEQ 2), P4 (7 s, SEQ 3) y el PO (8 s, SEQ 2) archivaron y encontraron el álbum | Se cumple con fricción |
| H7 — Limpiar y maquetar sin ayuda | P3 (20 s, SEQ 5), P4 (20 s, SEQ 7) y el PO (25 s, SEQ 6): la tarea mejor valorada | Se cumple |
| H8 — Se distinguen DOCX y PNG | Los tres descargaron los dos formatos (10 s, 24 s y 15 s), pero con SEQ 4, 3 y 4; a P4 le costó familiarizarse con la exportación DOCX y el PO la señaló como lo más difícil | Se cumple con fricción |

**Hallazgos de usuarios:**

| # | Hallazgo | Participantes | Gravedad (1 a 4) | Decisión |
|---|---|---|---:|---|
| H-1 | Crear el álbum y cargar la primera página no es evidente a la primera (ayuda en el piloto, SEQ 2, 3 y 2). El PO pide que la aplicación sea «un poco más intuitiva» y que «la misma página me guíe» | P1, P2, P3, P4, P5 | 3 | Mitigado con el manual (capítulos 4 y 5). Propuesta Sprint 4: HU «Asistente del primer álbum» que encadene crear álbum y cargar páginas en un solo paso y guíe al usuario por el flujo |
| H-2 | Los textos largos «no se traducen completos». La traducción con Gemini no recorta el texto (una respuesta incompleta falla entera), así que lo observado es que la traducción **no cabe en la caja** y la imagen la recorta («El texto no cabe»), igual que el hallazgo U4 | P3 | 3 | El editor ya avisa y permite ampliar la caja o fijar un tamaño menor. Propuesta Sprint 4: HU «Ajustar automáticamente la caja al texto traducido» |
| H-3 | Archivar y encontrar el álbum archivado se percibe difícil (SEQ 2, 3 y 2) | P3, P4, P5 | 2 | Propuesta Sprint 4: mostrar un enlace a «Archivados» en el aviso de archivado |
| H-4 | El OCR a veces no detecta las onomatopeyas que están fuera de los globos | P4 | 2 | Ya tiene solución en la interfaz: **Añadir región** (HU-85) para dibujarlas a mano; el manual lo explica (capítulos 6 y 12) |
| H-5 | Aprobar región por región se hace largo; se pide aprobar todas las traducciones de la página con un botón | P4 | 2 | Hoy existe «Aprobar y pasar a la siguiente» con Ctrl+Enter. La aprobación una a una es deliberada (HU-19: revisión humana de cada texto). Propuesta Sprint 4: HU «Aprobar todas las traducciones revisadas», con confirmación |
| H-6 | Exportar se percibe poco fácil (SEQ de T8 = 3,7); a P4 le costó familiarizarse con la exportación a DOCX y el PO la señaló como lo más difícil («el proceso completo de exportación») | P3, P4, P5 | 2 | El manual la explica paso a paso (capítulo 9). Propuesta Sprint 4: descargar desde el aviso «Lista para descargar» sin volver a la página |
| H-7 | El OCR lee mal algunas palabras en otros idiomas dentro del texto en inglés | P5 | 2 | Se corrigen a mano en la lista de regiones antes de traducir (T3, que el PO completó en 20 s); el manual lo explica (capítulo 6) |

- **Satisfacción alta:** SUS promedio de 81,3 (80 y 82,5) y 5 de 5 en el piloto. P3 dice que usaría PaneLingo porque «integra bien todas las aplicaciones que usamos los traductores día a día», y P4, traductor aficionado, porque «ahorra bastante tiempo y reúne varias herramientas en la misma web». El PO, traductor profesional, también la usaría porque le evita «usar varias aplicaciones a la vez». Los participantes del piloto la describen como intuitiva y rápida.
- **El PO, más exigente:** su SUS (67,5) queda justo por debajo de la meta y es el más bajo de los tres; le resta sobre todo la pregunta 7 («la mayoría aprendería a usarla rápido», 2 de 5). Coincide con los usuarios nuevos en los puntos débiles (crear el álbum, archivar y exportar) y pide más guía dentro de la propia página.
- **Petición atendida:** la IA para detectar y editar el texto, que pidió P2 en el piloto, se entregó después: OCR y traducción en el Sprint 2, y limpieza y maquetación en el Sprint 3.

**Limitaciones:** se completaron los cinco participantes, pero el traductor profesional es el PO, que conoce el producto; por eso sus resultados se presentan aparte. El piloto cubrió solo T1 con una versión anterior. Las sesiones de P3, P4 y P5 fueron sin moderador, así que los tiempos son los que ellos reportaron y no se observaron errores ni ayudas. Ninguna SEQ de P3 pasa de 5, por lo que pudo haber usado una escala de 1 a 5; P4 y P5 sí usaron valores por encima de 5.

**Cálculo del SUS:** en las preguntas impares se resta 1 a la respuesta; en las pares, se resta la respuesta de 5. La suma se multiplica por 2,5 y da un puntaje de 0 a 100 (meta ≥ 68).

## 4. Evaluación heurística previa (equipo)

Antes de las sesiones, el equipo recorrió todo el flujo con la cuenta de pruebas y una versión idéntica a la desplegada, revisando las 147 pantallas alcanzables desde la biblioteca. Hallazgos y su tratamiento:

| # | Hallazgo | Gravedad (1 a 4) | Tratamiento |
|---|---|---:|---|
| U1 | Un álbum «Completado» mostraba «2 por revisar»: las regiones añadidas a mano y vacías seguían contando aunque la página estuviera aprobada | 3 | Corregido antes de la entrega; regresión automática en `test_library_progress.py` |
| U2 | El aviso de limpieza decía «necesita limpieza manual o con IA», pero la limpieza con IA (HU-91) se descartó | 2 | Corregido: el aviso dice «limpieza manual» |
| U3 | Faltaba el icono de la pestaña del navegador y cada página registraba un error 404 | 1 | Corregido: icono SVG con la marca |
| U4 | Las cajas estrechas de texto vertical japonés dejan la traducción en letra muy pequeña o con «El texto no cabe» | 2 | Aviso visible en el editor; el manual explica cómo ampliar la caja. Propuesta para un hipotético Sprint 4: HU «Ajustar automáticamente la caja al texto traducido» |
| U5 | El texto sobre el dibujo queda en «Limpieza manual» y se veía debajo de la traducción, también en el PNG exportado | 3 | Corregido antes de la entrega: fondo detrás del texto, automático en esas regiones, con opción Blanco o Sin fondo en el editor; regresión en `test_text_background.py` |

## 5. Conclusiones

1. **PaneLingo es eficiente y satisface:** con la versión final, los tres participantes (P3, P4 y el PO) completaron las 8 tareas sin ayuda, cada una en menos de 30 segundos. Los usuarios nuevos dieron un SUS promedio de 81,3 (por encima del promedio de la industria, 68) y el PO, 67,5, en el límite de la meta. El piloto dio la mejor calificación de satisfacción. La facilidad percibida (SEQ 4,1 con el PO) queda por debajo de la meta de 5,5: las tareas se logran, pero no todas se sienten fáciles.
2. **El primer paso y el archivado son los puntos débiles:** crear el álbum y cargar la primera página costó ayuda en el piloto, y junto con archivar fue la tarea peor valorada (SEQ 2,3 ambas, con el PO). Con la versión final, los tres participantes la completaron sin ayuda. Se mitigó con el manual de usuario y queda propuesto un asistente del primer álbum para un Sprint 4.
3. **Las traducciones largas necesitan más espacio:** el texto traducido no cabe en globos pequeños y se recorta en la imagen. El editor ya lo avisa y permite ajustarlo; el ajuste automático de la caja queda como HU de un Sprint 4.
4. La evaluación heurística del equipo encontró cinco problemas (U1 a U5); los sencillos se corrigieron antes de la entrega, entre ellos el fondo blanco detrás del texto que la limpieza no puede borrar (U5).
5. **Peticiones para un Sprint 4:** aprobar todas las traducciones revisadas de una vez y detectar mejor las onomatopeyas fuera de los globos (hoy se añaden a mano con «Añadir región»).
6. **El PO valida el producto y pide guía:** como traductor profesional lo usaría porque reúne en una sola página lo que hoy hace con varias aplicaciones. Su principal petición, que la página guíe el flujo, refuerza el asistente del primer álbum propuesto para el Sprint 4, y su mayor dificultad, la exportación, coincide con H-6.

# Manual de usuario

El manual está pensado para el cliente: explica, paso a paso y con capturas reales, cómo usar cada función de PaneLingo.

| Formato | Enlace |
|---|---|
| **PDF para descargar o imprimir** (18 páginas, con la identidad visual de PaneLingo) | [PaneLingo-Manual-de-usuario.pdf](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/manual/PaneLingo-Manual-de-usuario.pdf) |
| Versión en línea en esta wiki | [Manual de usuario](Manual-de-usuario) |
| Fuente editable (HTML) | [`docs/manual/manual.html`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/manual/manual.html) |

**Contenido:** 1. Bienvenida y recorrido de una página · 2. Primeros pasos (cuenta, acceso y contraseña) · 3. La biblioteca · 4. Álbumes · 5. Cargar páginas · 6. Detectar y corregir el texto · 7. Traducir y aprobar · 8. Limpiar y maquetar la página · 9. Exportar el resultado · 10. Estados y progreso · 11. Uso en el celular y accesibilidad · 12. Preguntas frecuentes y glosario.

![Biblioteca con las partes señaladas en el manual](images/sprint-3/04-biblioteca.jpg)

# Despliegue de la aplicación

| Campo | Valor |
|---|---|
| **URL pública** | [https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io) |
| Nube | Amazon Web Services, región `us-east-2` (Ohio) |
| Servidor | EC2 `t3.small`, Ubuntu 24.04, disco de 20 GB e IP elástica |
| Contenedores | `web` (Django + Gunicorn), `worker` (Huey) y `caddy` (proxy inverso con HTTPS automático de Let's Encrypt) |
| Tipo de despliegue | Manual y reproducible con `docker compose`, desde la rama `main` |
| Fecha y responsable | 13 de noviembre de 2026 · Andrés Vélez (Tech Lead) |
| Costo | USD 20,43 al mes (detalle en [6.3](#63-análisis-costo-beneficio)) |

Arquitectura:

```
Internet ──HTTPS 443──▶ Caddy ──HTTP──▶ Gunicorn (Django) ──▶ SQLite + imágenes (volumen /data)
                          │                    │
                          └─ /static/ ◀────────┘ (archivos estáticos)
                                               Huey (worker) ──▶ Azure AI Vision · Google Gemini
```

**Seguridad y resiliencia:** solo los puertos 80, 443 y 22 (este último restringido a la IP del administrador) están abiertos; `DEBUG` está apagado; las cookies son seguras y HTTPS es obligatorio; los secretos viven en un `.env` del servidor que nunca entra al repositorio ni a la imagen; los contenedores se reinician solos ante fallos y al reiniciar la instancia; las migraciones se aplican al arrancar y los datos están en un volumen que sobrevive a cada nueva versión.

El procedimiento completo, paso a paso, con la actualización, las copias de seguridad, la restauración y la solución de problemas está en el anexo **[Despliegue en AWS](Sprint-3-Despliegue)**. La URL también está en el [README](https://github.com/RestrepoJuanP/PaneLingo#readme).

# Desarrollo del producto final

## Cumplimiento funcional

El Sprint 3 entrega trece historias: siete del flujo principal y seis de la épica EP-08 Edición de imagen, que añadió el requisito RF-15 a pedido del PO.

| Historia | Capacidad entregada | Casos de prueba |
|---|---|---|
| [HU-20](https://github.com/RestrepoJuanP/PaneLingo/issues/20) | Eliminar un álbum propio con confirmación accesible y borrado en cascada | [CP-20.1 a CP-20.5](Sprint-3-Casos-de-prueba#hu-20) |
| [HU-22](https://github.com/RestrepoJuanP/PaneLingo/issues/22) | Consultar y filtrar el estado de cada página, con actualización automática | [CP-22.1 a CP-22.4](Sprint-3-Casos-de-prueba#hu-22) |
| [HU-23](https://github.com/RestrepoJuanP/PaneLingo/issues/23) | Autoguardar correcciones y traducciones, reintentar fallos y evitar sobrescrituras entre pestañas | [CP-23.1 a CP-23.5](Sprint-3-Casos-de-prueba#hu-23) |
| [HU-24](https://github.com/RestrepoJuanP/PaneLingo/issues/24) | Continuar desde la última página y región trabajadas, incluso en otra sesión | [CP-24.1 a CP-24.4](Sprint-3-Casos-de-prueba#hu-24) |
| [HU-25](https://github.com/RestrepoJuanP/PaneLingo/issues/25) | Progreso del álbum por páginas aprobadas y desglose por estado | [CP-25.1 a CP-25.4](Sprint-3-Casos-de-prueba#hu-25) |
| [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27) | Preparar en segundo plano un DOCX con las traducciones aprobadas | [CP-27.1 a CP-27.4](Sprint-3-Casos-de-prueba#hu-27) |
| [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28) | Descarga privada de exportaciones e historial | [CP-28.1 a CP-28.4](Sprint-3-Casos-de-prueba#hu-28) |
| [HU-85](https://github.com/RestrepoJuanP/PaneLingo/issues/85) | Añadir a mano una región que el OCR no detectó | [CP-85.1 a CP-85.7](Sprint-3-Casos-de-prueba#hu-85) |
| [HU-86](https://github.com/RestrepoJuanP/PaneLingo/issues/86) | Eliminar falsos positivos con deshacer y marcar «No traducir» | [CP-86.1 a CP-86.6](Sprint-3-Casos-de-prueba#hu-86) |
| [HU-87](https://github.com/RestrepoJuanP/PaneLingo/issues/87) | Vista previa de la página traducida, con fuentes SIL OFL | [CP-87.1 a CP-87.7](Sprint-3-Casos-de-prueba#hu-87) |
| [HU-88](https://github.com/RestrepoJuanP/PaneLingo/issues/88) | Limpiar el texto original en una capa aparte, conservando la original | [CP-88.1 a CP-88.8](Sprint-3-Casos-de-prueba#hu-88) |
| [HU-89](https://github.com/RestrepoJuanP/PaneLingo/issues/89) | Maquetar cada traducción (caja, fuente, tamaño, alineación, color) y aprobar la página como «Maquetada» | [CP-89.1 a CP-89.9](Sprint-3-Casos-de-prueba#hu-89) |
| [HU-90](https://github.com/RestrepoJuanP/PaneLingo/issues/90) | Exportar las páginas traducidas como PNG en un ZIP | [CP-90.1 a CP-90.7](Sprint-3-Casos-de-prueba#hu-90) |

**Descartada:** [HU-91](https://github.com/RestrepoJuanP/PaneLingo/issues/91), limpiar con IA el texto sobre el dibujo (prioridad *Could*). El *spike* no la justificó: Gemini no edita imágenes en su nivel gratuito y el *inpainting* con OpenCV dejó aceptables 0 de 3 regiones reales frente a un criterio de 2 de 3. Detalle en [ADR-003, P4](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91).

| ![Espacio de trabajo con la vista traducida](images/sprint-3/08c-vista-traducida.jpg) | ![Editor de maquetación](images/sprint-3/09-maquetacion.jpg) |
|---|---|
| Espacio de trabajo: vista «Traducida» | Editor de maquetación (HU-89) |
| ![Revisión y exportación](images/sprint-3/10-exportar.jpg) | ![Página exportada en PNG](images/sprint-3/export-png.jpg) |
| Revisión y exportación (HU-27, HU-28, HU-90) | Página del ZIP exportado |

## Decisiones funcionales de cierre

- El progreso del álbum se mide por **páginas aprobadas** (HU-25).
- El autoguardado usa control optimista de versiones: una pestaña antigua no pisa un cambio más reciente (HU-23).
- **Continuar** se basa en la última actividad manual del usuario (HU-24).
- La página traducida se **compone por capas** (original, imagen limpia y textos) y no se genera con IA. Un único algoritmo de maquetación, en el servidor, alimenta la vista previa, el editor y la exportación (ADR-003).
- «Maquetada» es un estado aparte de la aprobación; cada exportación es una instantánea inmutable.
- Una página aprobada no deja regiones por revisar en ningún contador (corrección U1 de la evaluación heurística).
- Las regiones en «Limpieza manual» llevan por defecto un fondo blanco detrás de la traducción, para que no se lea encima del texto original (corrección U5).

## Correcciones de cierre

| Bug | Corrección | Regresión automática |
|---|---|---|
| [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) | El aviso de volver a procesar coincide con las correcciones que se pierden | `albums/tests/test_corrections.py` |
| [BUG-071](https://github.com/RestrepoJuanP/PaneLingo/issues/71) | Páginas 404 y 500 en español y con el diseño de la aplicación | `config/tests/test_error_pages.py` |
| [BUG-072](https://github.com/RestrepoJuanP/PaneLingo/issues/72) | Las regiones aprobadas no cuentan como por revisar | `albums/tests/test_library_progress.py` |
| [BUG-073](https://github.com/RestrepoJuanP/PaneLingo/issues/73) | Una página sin texto no bloquea el «Completado» | `albums/tests/test_processing.py` |
| [BUG-074](https://github.com/RestrepoJuanP/PaneLingo/issues/74) | La portada inválida se rechaza igual al crear y al editar | `albums/tests/test_cover.py` |
| [BUG-096](https://github.com/RestrepoJuanP/PaneLingo/issues/96) | Las páginas en gris de 16 bits se escalan a 8 bits al clasificar regiones | `albums/tests/test_ocr_layout.py` |
| U1 a U3 (evaluación heurística) | Página aprobada sin regiones por revisar, aviso de limpieza sin «IA» e icono de la pestaña | `albums/tests/test_library_progress.py`, `albums/tests/test_cleaning.py` |
| U5 (review y evaluación heurística) | Fondo detrás del texto maquetado: la traducción ya no queda encima del texto original que la limpieza no pudo borrar, en el editor, la vista previa y el PNG | `albums/tests/test_text_background.py` (9 pruebas) |

## Casos de prueba y pruebas automáticas

| Indicador | Valor |
|---|---|
| Casos de prueba del Sprint 3 | 74, todos con prueba automática ([anexo](Sprint-3-Casos-de-prueba)) |
| Pruebas automáticas de la suite | 690 |
| Cobertura de código | 97 % |
| Quality Gate | 7/7: Ruff, Black, verificaciones, `manage.py check`, pruebas y `pip-audit` |
| CI | GitHub Actions en cada pull request a `main` ([Integración continua](Integración-continua-y-PR-aprobados-por-pares)) |

La estrategia, la matriz HU → CA → CP → prueba y cómo reproducir la ejecución están en **[Pruebas automáticas del Sprint 3](Sprint-3-Pruebas-automáticas)**.

## Gestión técnica del desarrollo

- **GitHub Flow:** una rama por historia (`feature/HU-XX-…`), por bug (`fix/BUG-XXX-…`) y por tarea (`chore/…`, `docs/…`); `main` protegida y fusionada solo por pull request con CI en verde y revisión de pares.
- **Commits** en formato Conventional Commits con el identificador de la HU.
- **Trazabilidad:** cada HU es un issue con sus CA y CP; cada prueba cita en su docstring el CP que verifica.
- **Decisiones** registradas en ADR: [ADR-001](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-001-proveedor-ocr-y-tareas-asincronas.md) (OCR y tareas), [ADR-002](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-002-traduccion-asistida-por-ia.md) (traducción con IA) y [ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md) (edición de imagen).
- **Backlog al día:** ver [Backlog y tablero](Backlog-y-tablero#estado-al-cierre-del-sprint-3).

## Pendientes y propuestas para un Sprint 4

| Propuesta | Origen |
|---|---|
| «Completado» exige páginas maquetadas | ADR-003, P1-bis (decisión del PO pendiente) |
| Cambiar el tipo globo/narración sin reprocesar | ADR-003, P10 |
| Ajuste automático de la caja al texto traducido | Hallazgo U4 |
| Asistente del primer álbum (crear y cargar en un paso, con guía en la propia página) | Usabilidad, hallazgo H-1 |
| Enlace a «Archivados» en el aviso de archivado | Usabilidad, hallazgo H-3 |
| Aprobar todas las traducciones revisadas de una página | Usabilidad, hallazgo H-5 |
| Mejor detección de onomatopeyas fuera de los globos | Usabilidad, hallazgo H-4 |
| Descargar desde el aviso «Lista para descargar» | Usabilidad, hallazgo H-6 |
| Envío real de correo de recuperación (proveedor transaccional) | Fuera del MVP; presupuestado en 4.2 |
| PostgreSQL y almacenamiento de objetos para escalar | Sección 6.3, costos a escala |

# Sustentación

## Review con el cliente

| Campo | Valor |
|---|---|
| Fecha | 12 de noviembre de 2026 |
| Modalidad | Videollamada grabada por los cinco integrantes, tipo *pitch* |
| Duración | 7 min 4 s |
| **Video final de la review** | [PaneLingo — Review del Sprint 3 (9:38, 1080p60)](https://www.youtube.com/watch?v=9VEO22EdJfU): apertura con el problema, la solución y la comparación con el mercado; la grabación del equipo; la demo sobre la versión desplegada y los resultados |
| Grabación original | [Videollamada del 12/11/2026 (7:04)](https://youtu.be/_Mbw2RPnL88) |
| Acta | [Acta de la Review del Sprint 3](Acta-Review-Sprint-3) |
| Transcripción | Conservada por el equipo; el resumen está abajo |

**Contenido del video:**

| Tiempo | Integrante | Tema |
|---|---|---|
| 00:00 | Tomás Sepúlveda Franco | Presentación del producto: una sola plataforma web que reúne las herramientas que hoy necesita un traductor de cómics, con traducción asistida por IA para ganar productividad |
| 00:42 | Simón Mazo Gómez | Historias del sprint, primera parte: eliminar álbum, estado de una página, guardar y continuar el trabajo, progreso del álbum, exportar y descargar resultados y añadir una región de texto a mano |
| 01:17 | Sebastián Salazar | Historias de la épica EP-08: eliminar una región y marcarla «No traducir», vista previa traducida, limpiar el texto original, maquetar la traducción y exportar en PNG; y la corrección BUG-096 de las páginas en gris de 16 bits |
| 02:10 | Juan Pablo Restrepo | Por qué se descartó HU-91 (limpieza con IA del texto sobre el dibujo): Gemini no edita imágenes en el nivel gratuito, enviar obras con derechos de autor a un tercero compromete su privacidad, y OpenCV borraba partes del dibujo y alteraba los colores |
| 04:32 | Andrés Vélez | Demo del flujo completo: crear álbum, cargar y procesar una página, traducirla con IA, comparar original y traducida, editar, reintentar y aprobar las siete regiones, y exportar el álbum en «Revisión y exportación» a DOCX, abriendo el documento descargado |
| 06:54 | Tomás Sepúlveda Franco | Cierre |

**Deudas y elementos pendientes presentados:** HU-91, descartada tras el *spike* (ver [Desarrollo › HU-91](#cumplimiento-funcional)); las decisiones del PO pendientes de ADR-003 (P1-bis, P3-bis y P10).

**Ajustes posteriores a la review:** al revisar la exportación en PNG se vio que, en las regiones que la limpieza no puede borrar (texto sobre el dibujo), la traducción quedaba encima del texto original. Se corrigió antes de la entrega con un **fondo detrás del texto**: automático (blanco solo en las regiones de «Limpieza manual»), blanco o sin fondo, idéntico en el editor, la vista previa y el PNG ([correcciones de cierre](#correcciones-de-cierre)).

## Para el profesor

| Área | Qué se presenta | Dónde está |
|---|---|---|
| Desarrollo de código | Demo de las 13 HU del Sprint 3 sobre la versión desplegada | [Desarrollo del producto final](#desarrollo-del-producto-final) |
| Despliegue | Acceso a la URL pública, arquitectura y procedimiento | [Despliegue](#despliegue-de-la-aplicación) |
| Caso de negocio | Viabilidad técnica y operativa, costo-beneficio (69 % menos de tiempo por página), costos a escala, sensibilidad y conclusión | [Caso de negocio](#caso-de-negocio) |
| Pruebas de usabilidad | Cinco participantes (el PO, aparte), SUS promedio de 81,3 en usuarios nuevos y 67,5 del PO, H1 sin cumplir y propuestas del Sprint 4 | [Resultados de usabilidad](#resultados-de-las-pruebas-de-usabilidad) |
| Manual de usuario | Demostración interactiva del manual con la aplicación abierta | [Manual de usuario](#manual-de-usuario) |

## Ceremonias del sprint

Las actas y registros del Sprint 3 se indexan en el anexo [Ceremonias](Ceremonias). Como en los sprints anteriores, la coordinación diaria se hizo por el chat del equipo; el resumen, con las lecciones del sprint, está en el [registro de coordinación del Sprint 3](Registro-de-coordinación-Sprint-3).

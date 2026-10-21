> **Sprint 2 — MVP versión 2: entrega completa**
>
> 1. [Caso de negocio](#caso-de-negocio): Sección 4 (Finanzas) y Sección 5 (Riesgos)
> 2. [Casos de prueba](#casos-de-prueba) del Sprint 2, diseñados y ejecutados
> 3. [Pruebas automáticas de software](#pruebas-automáticas-de-software)
> 4. [Protocolo de pruebas de usabilidad](#protocolo-de-pruebas-de-usabilidad)
> 5. [Desarrollo MVP V2](#desarrollo-mvp-v2)
> 6. [Sustentación](#sustentación)
>
> **Anexos:** [Backlog y tablero](Backlog-y-tablero) · [Ceremonias](Ceremonias) · [Registro de coordinación del Sprint 2](Registro-de-coordinación-Sprint-2) · [Acta de la Review del Sprint 2](Acta-Review-Sprint-2)
>
> Lo entregado en el Sprint 1 está en la página [Sprint 1](Sprint-1).

# Caso de negocio

> Segunda versión del caso de negocio. Según el documento maestro, en el Sprint 2 se desarrollan **solo** la Sección 4 (Finanzas) y la Sección 5 (Riesgos). Las secciones 1 a 3 (descripción del negocio, análisis del mercado y producto) se entregaron en el Sprint 1 y siguen vigentes en [Sprint 1 › Caso de negocio](Sprint-1#caso-de-negocio).

## Sección 4. Finanzas

Valores en pesos colombianos (COP) de octubre de 2026. Las cifras son **estimaciones** para un proyecto académico; cada tabla indica sus supuestos. La hoja de cálculo de origen es `Presupuesto_PaneLingo.xlsx`, ajustada al stack actual (Django, Huey, Azure AI Vision y Google Gemini) y completada con los rubros que pide el esquema.

### 4.1 Presupuesto pre-operación

Lo que costaría desarrollar el producto y llevarlo al mercado: cuatro meses de proyecto (agosto a noviembre de 2026), los dos últimos con un piloto en la nube.

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal |
|---|---|---:|---:|---:|
| **PERSONAL** | | | | |
| Equipo de desarrollo (Scrum Master, Tech Lead, frontend, backend y UX/UI) | Hora | 25.000 | 800 | 20.000.000 |
| Asesoría del Product Owner (traductor profesional) | Hora | 60.000 | 4 | 240.000 |
| **EQUIPOS** | | | | |
| Portátil de desarrollo, prorrateado 4 de 36 meses de vida útil | Equipo | 389.000 | 5 | 1.945.000 |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| Infraestructura del piloto: servidor, base de datos PostgreSQL, almacenamiento, cola de tareas, dominio con SSL, copias y monitoreo | Mes | 1.000.000 | 2 | 2.000.000 |
| APIs del piloto: OCR (Azure AI Vision) y traducción (Google Gemini) | Mes | 550.000 | 2 | 1.100.000 |
| Herramientas de desarrollo: GitHub, Django, Ruff, Black, pip-audit y fuentes con licencia libre | Licencia | 0 | 1 | 0 |
| **TRANSPORTE** | | | | |
| Desplazamientos a reuniones presenciales del equipo | Viaje | 7.000 | 20 | 140.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro del software ante la Dirección Nacional de Derecho de Autor | Trámite | 0 | 1 | 0 |
| Registro de la marca "PaneLingo" ante la Superintendencia de Industria y Comercio, una clase | Trámite | 1.200.000 | 1 | 1.200.000 |
| **PUBLICIDAD** | | | | |
| Pauta en redes sociales para el lanzamiento | Mes | 500.000 | 3 | 1.500.000 |
| Página de presentación y material gráfico | Paquete | 300.000 | 1 | 300.000 |
| **RESERVA TÉCNICA** (variaciones de consumo de los servicios) | Global | 600.000 | 1 | 600.000 |
| **TOTAL** | | | | **29.025.000** |

**Supuestos:**
- **Personal:** 5 integrantes × 10 horas semanales × 16 semanas = 800 horas, a la tarifa de un desarrollador junior en Colombia (unos COP 4.000.000 al mes por 160 horas). El Product Owner es externo y se valora su participación en las cuatro reuniones del proyecto.
- **Equipos:** cada integrante usa su propio portátil (unos COP 3.500.000); se imputa solo la parte de su vida útil que consume el proyecto.
- **Licencias:** en desarrollo, Azure (plan F0) y Gemini (nivel gratuito) no cobran; el piloto en la nube sí, con los valores de la hoja de cálculo.
- **Propiedad intelectual:** el registro de software en la DNDA es gratuito; la tarifa de la SIC es aproximada y debe confirmarse antes de radicar.
- La reserva técnica es la de la hoja de cálculo original.

### 4.2 Presupuesto de la operación

Costos de mantener el servicio funcionando una vez lanzado. No incluyen salarios: en el primer año el equipo fundador no cobra, y el mantenimiento lo hace el mismo equipo.

#### Costos fijos

| Rubro | Valor mensual (COP) |
|---|---:|
| Servidor de la aplicación (Django y trabajador de tareas) | 300.000 |
| Base de datos PostgreSQL administrada | 200.000 |
| Almacenamiento de imágenes en la nube | 150.000 |
| Cola de tareas en segundo plano (Huey sobre Redis) | 100.000 |
| Dominio y DNS (prorrateado) | 25.000 |
| Copias de seguridad | 75.000 |
| Monitoreo y registros de errores | 75.000 |
| Correo transaccional (recuperación de contraseña) | 50.000 |
| Otros servicios y margen técnico | 125.000 |
| **Total mensual** | **1.100.000** |
| **Total anual** | **13.200.000** |

#### Costos variables

Dependen de cuántas páginas procesa cada cliente. Supuesto de uso: un cliente de pago procesa 200 páginas al mes.

| Rubro | Valor por página (COP) | Valor por cliente al mes (COP) |
|---|---:|---:|
| OCR: Azure AI Vision Read, unos USD 1,50 por cada 1.000 páginas | 6 | 1.200 |
| Traducción: Google Gemini Flash-Lite, unos 2.000 tokens por página | 2 | 400 |
| Almacenamiento y transferencia de las imágenes | 1 | 200 |
| Comisión de la pasarela de pagos, unos 3 % + COP 900 por cobro sobre COP 30.000 | — | 1.800 |
| **Total** | **9** | **3.600** |

El precio de lista de cada proveedor cambia; los valores deben revisarse antes de fijar precios. La tasa usada es de COP 4.000 por dólar.

### 4.3 Proyección del primer año

Con un precio de **COP 30.000 por cliente al mes** (por debajo de las alternativas analizadas en la [Sección 2](Sprint-1#21-investigación-de-mercado)) y un crecimiento de 30 a 425 clientes de pago:

| Mes | Clientes | Ingresos | Egresos | Utilidad |
|---|---:|---:|---:|---:|
| Enero | 30 | 900.000 | 1.500.000 | −600.000 |
| Febrero | 45 | 1.350.000 | 1.550.000 | −200.000 |
| Marzo | 65 | 1.950.000 | 1.650.000 | 300.000 |
| Abril | 85 | 2.550.000 | 1.750.000 | 800.000 |
| Mayo | 110 | 3.300.000 | 1.900.000 | 1.400.000 |
| Junio | 140 | 4.200.000 | 2.050.000 | 2.150.000 |
| Julio | 175 | 5.250.000 | 2.200.000 | 3.050.000 |
| Agosto | 215 | 6.450.000 | 2.400.000 | 4.050.000 |
| Septiembre | 260 | 7.800.000 | 2.650.000 | 5.150.000 |
| Octubre | 310 | 9.300.000 | 2.900.000 | 6.400.000 |
| Noviembre | 365 | 10.950.000 | 3.200.000 | 7.750.000 |
| Diciembre | 425 | 12.750.000 | 3.500.000 | 9.250.000 |
| **Total** | | **66.750.000** | **27.250.000** | **39.500.000** |

La operación es rentable desde el tercer mes, y la utilidad acumulada (COP 30,25 millones a noviembre) recupera la inversión pre-operativa de COP 29 millones en el **undécimo mes**. Los egresos de la proyección son conservadores: superan en todos los meses la suma de los costos fijos (COP 1,1 millones) y los variables (COP 3.600 por cliente).

## Sección 5. Riesgos

### 5.1 Inventario de riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Cambio de condiciones de las APIs | Google o Microsoft reducen el nivel gratuito, cambian precios o retiran el modelo usado. Ya ocurrió: `gemini-2.5-flash` dejó de estar disponible para cuentas nuevas durante el Sprint 2. |
| R2 | OCR insuficiente en manga | El texto manuscrito, vertical o sobre el dibujo se lee con baja confianza. En la página real de *Naruto* hubo regiones con 62 % a 65 %. |
| R3 | Traducciones de la IA incorrectas | La IA cambia el sentido, inventa texto o copia los saltos de línea del OCR ("¡Idio/ta!!"). |
| R4 | Servicio externo no disponible | Azure o Gemini no responden (sin red, "503 alta demanda") y la página queda sin procesar o sin traducir. |
| R5 | Filtración de claves de API | Las claves de Azure o Gemini terminan en el repositorio, en un registro o en un mensaje. |
| R6 | Acceso a imágenes de otra cuenta | Un usuario ve páginas, portadas o textos que no son suyos. |
| R7 | Cambios de alcance del cliente | El PO pide funciones fuera del alcance acordado, como la imagen traducida y editable, que la wiki excluye del MVP. |
| R8 | Concentración del trabajo | El desarrollo depende de una o dos personas (lección del Sprint 1) y el resto no conoce el código. |
| R9 | Derechos de autor del contenido | Los usuarios suben cómics protegidos y el servicio se usa para distribuir traducciones no autorizadas. |
| R10 | Pérdida de datos | Se pierden la base de datos o las imágenes por un fallo del servidor sin copias. |
| R11 | Conflictos al integrar ramas | Las ramas apiladas se fusionan en un orden o con un método que genera conflictos, como pasó con los PR #57 a #60. |
| R12 | Vulnerabilidades en dependencias | Una librería tiene una falla conocida, como la de Pillow corregida en el PR #56. |

### 5.2 Matriz de probabilidad e impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy probable** | Mínimo | Bajo: **R4**, **R11** | Moderado: **R2**, **R7** | Moderado | Extremo |
| **Posible** | Mínimo | Bajo | Moderado: **R1**, **R3**, **R8**, **R12** | Moderado | Alto: **R9** |
| **Poco probable** | Mínimo | Bajo | Bajo | Moderado: **R5**, **R10** | Alto |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado: **R6** | Alto |

**Prioridad:** R9 (alto) primero; luego los moderados, empezando por los que ya ocurrieron en el Sprint 2 (R1, R2, R3, R7); R4 y R11 (bajos) se vigilan.

### 5.3 Matriz RACI

R: responsable de ejecutar · A: rinde cuentas y aprueba · C: consultado · I: informado.

| Actividad de gestión de riesgos | Product Owner (Juan Sebastián Lopez) | Scrum Master (Tomás Sepúlveda) | Tech Lead (Andres Velez) | Equipo de desarrollo (Sebastian Salazar, Simon Mazo, Juan Pablo Restrepo) | Docente |
|---|---|---|---|---|---|
| 1. Identificar riesgos | C | A | R | R | I |
| 2. Valorar probabilidad e impacto | C | A | R | C | I |
| 3. Definir estrategias de mitigación | C | A | R | C | I |
| 4. Mitigar riesgos técnicos (R1 a R6, R10 a R12) | I | I | A | R | — |
| 5. Mitigar riesgos de alcance y de negocio (R7, R9) | A | R | C | I | I |
| 6. Mitigar riesgos del equipo (R8) | I | A | C | R | I |
| 7. Monitorear los riesgos en cada sprint | I | A | R | R | — |
| 8. Comunicar el estado de los riesgos en la review | I | R | C | I | I |

### 5.4 Estrategias de mitigación

| Riesgo | Estrategia | Responsable |
|---|---|---|
| R1 | Cada proveedor está detrás de un adaptador (`albums/ocr/` y `albums/translation/`, ADR-001 y ADR-002): cambiar de modelo o de proveedor es cambiar la configuración. El modelo se fija en `.env`, no en el código, y las pruebas usan un proveedor simulado. | Tech Lead |
| R2 | Cada región guarda su confianza; por debajo del umbral, o si el alfabeto no coincide con el idioma del álbum, se marca "Revisar" (HU-13). El traductor corrige el texto antes de traducir (HU-15). Medir la precisión por idioma con `ocr_accuracy_report` cuando el PO entregue el juego de páginas (CP-13.4). | Tech Lead |
| R3 | La IA solo propone: ninguna traducción es final hasta que el traductor la revisa y la aprueba (HU-17 a HU-19). Se envía el contexto de toda la página (HU-16) y la instrucción pide texto corrido. | Tech Lead y Product Owner |
| R4 | Las llamadas se hacen en segundo plano (Huey); si fallan, la página pasa a "Error" con un mensaje claro y el botón "Reintentar", sin perder lo ya hecho (CP-12.4 y CP-16.4). | Equipo de desarrollo |
| R5 | Las claves viven solo en `.env`, que está en `.gitignore`; `.env.example` no tiene secretos. Rotar una clave en cuanto se sospeche una fuga. | Tech Lead |
| R6 | Toda consulta se filtra por propietario y un recurso ajeno responde 404; las imágenes se sirven por una vista con control de acceso, no por `/media/` (HU-11). La auditoría de rutas falla si aparece una ruta sin clasificar. | Equipo de desarrollo |
| R7 | Todo cambio de alcance se registra como HU nueva con sus CA y se prioriza en la planning; las decisiones del PO quedan escritas (actas, ADR, cuerpo de los PR). La imagen traducida se propone como épica del Sprint 3. | Product Owner y Scrum Master |
| R8 | Repartir las HU entre todos desde la planning; todo PR necesita la aprobación de otro integrante; cada HU deja su documentación y sus CP en la wiki. | Scrum Master |
| R9 | Términos de uso que exijan tener los derechos o el permiso del titular; el contenido es privado de cada cuenta (no se publica ni se comparte); procedimiento para retirar contenido ante una reclamación. | Product Owner |
| R10 | Migrar a PostgreSQL administrado con copias automáticas diarias y almacenamiento de imágenes con redundancia antes del lanzamiento (rubros del presupuesto de operación). | Tech Lead |
| R11 | GitHub Flow con una rama por HU; regla de `main` con CI y aprobación obligatorias; fusionar las ramas apiladas con *merge commit*, no con *squash*. | Scrum Master |
| R12 | `pip-audit` corre en cada PR y bloquea la fusión si hay vulnerabilidades conocidas. | Equipo de desarrollo |

---

# Casos de prueba

## 1. Objetivo

Validar que las historias de usuario entregadas en el Sprint 2 cumplen sus criterios de aceptación antes de darlas por terminadas.

El alcance comprende:
- Visualización de páginas y procesamiento con OCR: detección de regiones, extracción de texto, visualización y corrección (HU-11 a HU-15).
- Traducción asistida por IA: generación, revisión, edición y aprobación (HU-16 a HU-19).
- Biblioteca de álbumes: visualización, estado, portada, búsqueda y archivo (HU-21, HU-26, HU-49, HU-50 y HU-69).

Los casos de prueba del Sprint 1 (HU-01 a HU-10) están en [Sprint 1 › Casos de prueba](Sprint-1#casos-de-prueba) y siguen verificándose como regresión en cada PR.

## 2. Convención

Se mantiene la del Sprint 1: **HU → CA → CP → BUG**, con el número del issue como identificador (HU-16 es el issue #16; BUG-063, el #63). Los criterios se redactan como *Dado que… / Cuando… / Entonces…*, cada CA tiene al menos un CP y cada CP indica si es *Happy Path* o *Flujo alternativo* y qué prueba automática lo verifica.

## 3. Criterios de aceptación y casos de prueba

### HU-11 — Visualizar páginas de un álbum

**Historia de usuario:**  
Como traductor, quiero ver las páginas de un álbum para elegir la que deseo traducir o revisar.

**Decisión del 2026-10-20 (pregunta abierta del DoR):** la página seleccionada abre directamente el espacio de trabajo, donde HU-12 a HU-15 muestran sus regiones y su texto. No hay un visor aparte.

### Criterios de aceptación

**CA-11.1:** Dado que el usuario tiene un álbum con 3 páginas, cuando lo abre, entonces ve sus 3 páginas ordenadas por número, cada una con su miniatura, su número y su estado, y solo de ese álbum. *(Implementado en el Sprint 1 con HU-09.)*

**CA-11.2:** Dado que el álbum tiene páginas, cuando el usuario selecciona la página 2, entonces la ve a tamaño completo con su número, su nombre original, sus dimensiones, su estado y su fecha de carga, y puede pasar a la anterior o a la siguiente con botones y con el teclado.

**CA-11.3:** Dado que el álbum no tiene páginas, cuando el usuario lo abre, entonces ve "Este álbum aún no tiene páginas" y el botón "Cargar páginas". *(Implementado en el Sprint 1.)*

**CA-11.4:** Dado que una página pertenece a un álbum de otra cuenta, cuando se pide su vista, su imagen o su miniatura por dirección directa, entonces se responde "Página no encontrada" (404) y la imagen no se entrega. *Sin sesión iniciada, la aplicación pide iniciar sesión (como en todas las vistas privadas) y tampoco entrega la imagen.*

### CP-11.2 — Seleccionar una página — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum propio con tres páginas. |
| **Pasos** | Pulsar la miniatura de la página 2; pulsar "Anterior" y "Siguiente"; repetir con las flechas ← y → del teclado. |
| **Resultado esperado** | Se ve la página 2 a tamaño completo con su número, archivo original, dimensiones, tamaño, estado y fecha de carga, e indica "Página 2 de 3". Los botones y las flechas llevan a las páginas 1 y 3; en la primera y la última no hay a dónde ir. Si se eliminó una página intermedia, la navegación la salta. |
| **CA relacionado** | CA-11.2 |
| **Prueba automática** | `albums/tests/test_page_view.py` › `PageSelectionTests` |
| **Estado** | Aprobada |

### CP-11.4 — Las imágenes de otra cuenta no son accesibles — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe una página, con su miniatura, en un álbum de otra cuenta. |
| **Pasos** | Con sesión iniciada, pedir por dirección directa su vista, su imagen y su miniatura. Repetir sin sesión. Pedir también la dirección del archivo en `/media/`. |
| **Resultado esperado** | Con sesión: 404 en las tres. Sin sesión: se pide iniciar sesión. La dirección de `/media/` responde 404: las imágenes solo se entregan por las vistas protegidas, también las portadas de HU-49. |
| **CA relacionado** | CA-11.4 (cierra la deuda DT-02) |
| **Prueba automática** | `test_page_view.py` › `ImageAccessTests`, `CoverAccessTests`; `config/tests/test_route_access.py` |
| **Estado** | Aprobada |

### HU-12 — Detectar regiones de texto

**Historia de usuario:**  
Como traductor, quiero que el sistema detecte automáticamente las regiones con texto de una página para no tener que marcarlas a mano.

Decisiones técnicas: [ADR-001 — Proveedor de detección y OCR, y ejecución asíncrona](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-001-proveedor-ocr-y-tareas-asincronas.md). Implementación: [PR #54](https://github.com/RestrepoJuanP/PaneLingo/pull/54).

### Criterios de aceptación

**CA-12.1:** Dado que el usuario tiene una página propia en "Pendiente de procesamiento", cuando pulsa "Procesar página", entonces la página pasa a "Procesando", el usuario puede seguir usando PaneLingo y, al terminar la detección, la página pasa a "Procesada" con sus regiones de texto guardadas, cada una con su posición y su tipo (globo de diálogo o cuadro narrativo).

**CA-12.2:** Dado que la página ya está "Procesada", cuando el usuario la abre, entonces ve cada región resaltada sobre la imagen y numerada según el orden de lectura del idioma de origen: de derecha a izquierda en japonés.

**CA-12.3:** Dado que la página no contiene texto, cuando el usuario la procesa, entonces la página pasa a "Procesada" con 0 regiones y se muestra "No se detectó texto en esta página."

**CA-12.4:** Dado que el servicio externo no responde o devuelve un error, cuando el usuario procesa la página, entonces la página pasa a "Error", se muestra el motivo con la opción "Reintentar" y no se pierden los datos que la página ya tenía.

**CA-12.5:** Dado que la página ya tiene regiones detectadas, cuando el usuario pulsa "Volver a procesar", entonces el sistema pide confirmación antes de reemplazarlas.

**CA-12.6:** Dado que una página pertenece a otra cuenta, cuando el usuario intenta verla o procesarla desde su dirección directa, entonces recibe "Página no encontrada" (404).

> **Cambio respecto al backlog:** CA-12.4 decía que la página "vuelve a Pendiente de procesamiento". El 2026-10-20 se decidió añadir el estado **"Error"**, para distinguir una página que falló de una que nunca se procesó (supuesto S1 del ADR-001).

### CP-12.1 — Procesar una página — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Sesión iniciada; página propia en "Pendiente de procesamiento". |
| **Pasos** | Abrir la página desde la rejilla del álbum, pulsar "Procesar página", navegar a otra pantalla y volver. |
| **Resultado esperado** | La página pasa a "Procesando" y la aplicación sigue respondiendo. Al terminar, la vista se actualiza sola: la página queda "Procesada" y cada región se guarda con su posición y su tipo. |
| **CA relacionado** | CA-12.1 |
| **Prueba automática** | `albums/tests/test_processing.py` › `ProcessPageTests`, `LiveRefreshTests` |
| **Estado** | Aprobada |

### CP-12.2 — Ver las regiones en orden de lectura — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia "Procesada", en un álbum con japonés como idioma de origen, con dos globos en la misma fila. |
| **Pasos** | Abrir la página y recorrer las regiones con el tabulador. |
| **Resultado esperado** | Cada región aparece resaltada y numerada; la de la derecha es la n.º 1. Cada región enlaza con su elemento de la lista y el lector de pantalla anuncia su número y su tipo. En un álbum coreano, la n.º 1 es la de la izquierda. |
| **CA relacionado** | CA-12.2 |
| **Prueba automática** | `test_processing.py` › `RegionDisplayTests`; `test_ocr_layout.py` › `ReadingOrderTests` |
| **Estado** | Aprobada |

### CP-12.3 — Página sin texto — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia sin texto, en "Pendiente de procesamiento". |
| **Pasos** | Pulsar "Procesar página" y esperar a que termine. |
| **Resultado esperado** | La página pasa a "Procesada" con 0 regiones y se muestra "No se detectó texto en esta página." |
| **CA relacionado** | CA-12.3 |
| **Prueba automática** | `test_processing.py` › `PageWithoutTextTests` |
| **Estado** | Aprobada |

### CP-12.4 — Falla el servicio de detección — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | El servicio de detección no responde o devuelve un error. |
| **Pasos** | Pulsar "Procesar página"; después, con el servicio repuesto, pulsar "Reintentar". |
| **Resultado esperado** | La página pasa a "Error", con el chip rojo también en la rejilla del álbum, el motivo y la opción "Reintentar"; las regiones anteriores se conservan. Lo mismo ocurre si se queda "Procesando" más de cinco minutos. Al reintentar, termina en "Procesada". |
| **CA relacionado** | CA-12.4 |
| **Prueba automática** | `test_processing.py` › `DetectionFailureTests`; `test_ocr_providers.py` › `AzureReadFailureTests` |
| **Estado** | Aprobada |

### CP-12.5 — Volver a procesar una página ya procesada — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia "Procesada" con regiones. |
| **Pasos** | Pulsar "Volver a procesar" y seleccionar "Cancelar"; repetir y confirmar con "Volver a procesar". |
| **Resultado esperado** | Se pide confirmación porque se reemplazarán las regiones. Al cancelar no cambia nada; al confirmar, las regiones se reemplazan por las nuevas. |
| **CA relacionado** | CA-12.5 |
| **Prueba automática** | `test_processing.py` › `ReprocessTests` |
| **Estado** | Aprobada |

### CP-12.6 — Solo se procesan páginas propias — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe una página de otra cuenta. |
| **Pasos** | Abrir su dirección directa y enviar una petición a su dirección de procesar. |
| **Resultado esperado** | Ambas responden "Página no encontrada" (404) y la página ajena no cambia. |
| **CA relacionado** | CA-12.6 |
| **Prueba automática** | `test_processing.py` › `OwnershipTests`; `config/tests/test_route_access.py` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-12

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Agrupación de líneas y orden de lectura | Unitarias, con ejemplos | Algoritmo puro, con entradas y salidas exactas; es el "texto en desorden" que señaló el PO |
| Clasificación globo / cuadro narrativo | Unitarias con imágenes sintéticas de Pillow | Lógica aislada y sin archivos binarios en el repositorio |
| Adaptador de Azure AI Vision Read | Integración con la red simulada (`unittest.mock`) | Comprueba el contrato de la API y cada error HTTP sin gastar cuota |
| Procesamiento de páginas | Escenarios (una clase por CP) con el proveedor simulado | Cada criterio de aceptación tiene su prueba |
| Vistas y control de acceso | Integración Django (`TestCase` + `Client`) con Huey en modo inmediato | Recorre petición → tarea → estado final y verifica el 404 entre cuentas |

Evidencia del Quality Gate (7/7, 303 pruebas): [`docs/evidence/sprint-2/etapa-01/`](https://github.com/RestrepoJuanP/PaneLingo/tree/main/docs/evidence/sprint-2/etapa-01).

---

### HU-13 — Extraer texto mediante OCR

**Historia de usuario:**  
Como traductor, quiero que el sistema extraiga con OCR el texto de las regiones detectadas para no tener que transcribirlo a mano.

Decisiones técnicas: ADR-001, supuestos S6 (idioma de origen) y S7 (umbral de confianza).

### Criterios de aceptación

**CA-13.1:** Dado que una página propia tiene regiones de texto detectadas, cuando termina el OCR, entonces cada región tiene su texto de origen y un nivel de confianza del 0 al 100 %, y el texto queda guardado aunque el usuario cierre sesión.

**CA-13.2:** Dado que el álbum tiene "Japonés" como idioma de origen, cuando se ejecuta el OCR, entonces el reconocimiento se hace en japonés. *Se verifica comprobando que el texto esté en el alfabeto del idioma de origen; si no lo está, la región se marca para revisión (S6).*

**CA-13.3:** Dado que la confianza de una región queda por debajo del umbral acordado (70 % provisional), cuando termina el OCR, entonces la región se marca para revisión y la página pasa a "Necesita revisión".

**CA-13.4:** Dado el juego de páginas de prueba de un idioma, cuando se procesan con OCR, entonces al menos el umbral acordado de regiones conserva el texto y el orden de sus caracteres.

**CA-13.5:** Dado que el OCR falla en una o varias regiones, cuando termina, entonces esas regiones quedan sin texto y marcadas para revisión, y el resto de la página conserva su resultado.

### CP-13.1 — Texto y confianza por región — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia en un álbum japonés, con texto legible. |
| **Pasos** | Procesar la página, cerrar sesión, volver a entrar y abrirla. |
| **Resultado esperado** | Cada región muestra su texto en japonés y su confianza ("Confianza 97 %"). El texto sigue ahí después de volver a iniciar sesión. |
| **CA relacionado** | CA-13.1 |
| **Prueba automática** | `albums/tests/test_processing.py` › `OcrTextTests`; `test_ocr_providers.py` › `AzureReadSuccessTests` |
| **Estado** | Aprobada |

### CP-13.2 — Texto en otro alfabeto — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum con japonés como idioma de origen. |
| **Pasos** | Procesar una página cuyo texto reconocido esté solo en letras latinas. |
| **Resultado esperado** | La región se marca "Revisar" y la página pasa a "Necesita revisión". Un texto japonés con alguna palabra en inglés, o sin letras ("!?", "…"), no se marca. |
| **CA relacionado** | CA-13.2 |
| **Prueba automática** | `test_ocr_review.py` › `SourceScriptTests`; `test_processing.py` › `OcrTextTests` |
| **Estado** | Aprobada |

### CP-13.3 — Región con baja confianza — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página con una región que el OCR lee con una confianza inferior al 70 %. |
| **Pasos** | Procesar la página y abrirla. |
| **Resultado esperado** | Esa región muestra "Revisar", el panel indica "1 necesita revisión." y la página queda en "Necesita revisión". Con todas las regiones por encima del umbral, queda "Procesada". |
| **CA relacionado** | CA-13.3 |
| **Prueba automática** | `test_ocr_review.py` › `NeedsReviewTests`; `test_processing.py` › `OcrTextTests` |
| **Estado** | Aprobada |

### CP-13.4 — Precisión mínima por idioma — Esquema con ejemplos

| Campo | Descripción |
|---|---|
| **Precondición** | Juego de páginas de prueba por idioma, con el texto esperado de cada región. |
| **Pasos** | `python manage.py ocr_accuracy_report <carpeta> --output informe-ocr.md` con `OCR_PROVIDER=azure`. |
| **Resultado esperado** | El informe muestra, por idioma, el porcentaje de regiones con su texto exacto y en su orden, y si alcanza el umbral acordado. |
| **CA relacionado** | CA-13.4 |
| **Prueba automática** | `test_ocr_accuracy_report.py` › `AccuracyReportTests` (el cálculo del informe) |
| **Estado** | **Pendiente**: faltan el juego de páginas de prueba y los umbrales del PO |

| idioma | umbral |
|---|---|
| Japonés | por definir |
| Coreano | por definir |
| Chino simplificado | por definir |
| Inglés | por definir |

### CP-13.5 — Falla el OCR en una región — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | El OCR no devuelve texto para una de las regiones de la página. |
| **Pasos** | Procesar la página y abrirla. |
| **Resultado esperado** | Esa región aparece como "Sin texto reconocido" y marcada "Revisar"; las demás conservan su texto. |
| **CA relacionado** | CA-13.5 |
| **Prueba automática** | `test_processing.py` › `OcrTextTests`; `test_ocr_review.py` › `NeedsReviewTests` |
| **Estado** | Aprobada |

### HU-14 — Visualizar texto detectado

**Historia de usuario:**  
Como traductor, quiero ver el texto que detectó el OCR junto a la página para comprobar que se reconoció correctamente.

**Decisión del 2026-10-20 (pregunta abierta del DoR):** el orden de lectura no se corrige a mano en esta HU; si hace falta, irá en una HU nueva.

### Criterios de aceptación

**CA-14.1:** Dado que una página propia ya está procesada, cuando el usuario la abre, entonces ve en un panel la imagen con sus regiones numeradas y en el otro el texto de cada región en orden de lectura, con su tipo y su nivel de confianza.

**CA-14.2:** Dado que la página tiene regiones, cuando el usuario selecciona una región en la imagen, entonces se resalta su texto en la lista, y al revés.

**CA-14.3:** Dado que hay regiones marcadas para revisión, cuando el usuario abre la página, entonces esas regiones se distinguen visualmente y con texto, no solo con color, y puede mostrar solo las pendientes de revisar.

**CA-14.4:** Dado que la página está en "Pendiente de procesamiento", cuando el usuario la abre, entonces ve "Esta página aún no se ha procesado" y el botón "Procesar página".

**CA-14.5:** Dado que el usuario recorre las regiones con el teclado, cuando avanza por ellas, entonces el foco es visible en todo momento y el lector de pantalla anuncia el número, el tipo y el texto de cada región.

### CP-14.1 — Vista dividida de imagen y texto — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia procesada con dos regiones. |
| **Pasos** | Abrir la página. |
| **Resultado esperado** | A un lado, la imagen con las regiones numeradas; al otro, "Texto detectado" con el texto de cada región en orden de lectura, su tipo y su confianza. |
| **CA relacionado** | CA-14.1 |
| **Prueba automática** | `albums/tests/test_detected_text_view.py` › `SplitViewTests` |
| **Estado** | Aprobada |

### CP-14.2 — Relacionar la región con su texto — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página procesada con varias regiones. |
| **Pasos** | Pulsar la región 2 en la imagen; después pulsar el texto de la región 1 en la lista. |
| **Resultado esperado** | Al pulsar la región 2 se resaltan a la vez su caja y su texto, y la lista se desplaza hasta él. Al pulsar el texto 1 se resaltan su texto y su caja. |
| **CA relacionado** | CA-14.2 |
| **Prueba automática** | `test_detected_text_view.py` › `LinkedSelectionTests` |
| **Estado** | Aprobada |

### CP-14.3 — Destacar lo que conviene revisar — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página con una región de baja confianza y otra fiable. |
| **Pasos** | Abrir la página y elegir el filtro "Por revisar". |
| **Resultado esperado** | La región dudosa tiene borde discontinuo y "!" junto a su número en la imagen, y "Revisar" en la lista. Con el filtro solo se ve esa región. Si ninguna necesita revisión, el filtro no aparece. |
| **CA relacionado** | CA-14.3 |
| **Prueba automática** | `test_detected_text_view.py` › `ReviewHighlightTests` |
| **Estado** | Aprobada |

### CP-14.4 — La página aún no se ha procesado — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página en "Pendiente de procesamiento". |
| **Pasos** | Abrir la página. |
| **Resultado esperado** | Se ve "Esta página aún no se ha procesado." y el botón "Procesar página". |
| **CA relacionado** | CA-14.4 |
| **Prueba automática** | `test_detected_text_view.py` › `UnprocessedPageTests` |
| **Estado** | Aprobada |

### CP-14.5 — Uso completo con teclado — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página procesada; lector de pantalla activo. |
| **Pasos** | Recorrer la página con Tab y Mayús+Tab. |
| **Resultado esperado** | Cada caja y cada texto reciben el foco, con el contorno visible. El lector anuncia, por ejemplo, "Región 1: globo de diálogo, necesita revisión. Texto: たぶん". |
| **CA relacionado** | CA-14.5 |
| **Prueba automática** | `test_detected_text_view.py` › `KeyboardAndScreenReaderTests` |
| **Estado** | Aprobada |

### HU-15 — Corregir texto detectado

**Historia de usuario:**  
Como traductor, quiero corregir el texto que detectó el OCR para solucionar los errores antes de traducir.

**Decisiones del 2026-10-20 (preguntas abiertas del DoR):**
- **CA-15.5:** una región que se deja vacía se acepta como "sin texto que traducir"; no se elimina.
- **Añadir, eliminar o fusionar regiones a mano** queda fuera de esta HU; si el PO lo aprueba, irá en una HU nueva.
- **Volver a procesar** una página reemplaza sus regiones y, con ellas, las correcciones (supuesto S2 del ADR-001); el modal de confirmación avisa de cuántas se perderán.

### Criterios de aceptación

**CA-15.1:** Dado que el usuario ve el texto detectado de una página propia, cuando edita el texto de la región 3 y lo guarda, entonces la región conserva el texto corregido, queda marcada como "revisada por el usuario" y el texto original del OCR se conserva para consultarlo.

**CA-15.2:** Dado que el usuario corrigió el texto de la región 3, cuando se genera la traducción de la página (HU-16), entonces se traduce el texto corregido y no el original del OCR.

**CA-15.3:** Dado que el usuario corrigió el texto de la región 3, cuando pulsa "Restaurar texto del OCR", entonces la región vuelve al texto detectado originalmente.

**CA-15.4:** Dado que el usuario editó una región y no la ha guardado, cuando intenta salir de la página, entonces se le avisa de que hay cambios sin guardar y no se pierden hasta que confirme que quiere salir.

**CA-15.5:** Dado que el usuario borra todo el texto de una región, cuando guarda, entonces la región se acepta como "sin texto que traducir".

### CP-15.1 — Corregir el texto de una región — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia procesada; la región 1 necesita revisión. |
| **Pasos** | Abrir "Corregir texto" en la región 1, cambiar el texto y pulsar "Guardar corrección". |
| **Resultado esperado** | La región muestra el texto corregido y la etiqueta "Corregida", deja de pedir revisión y debajo se ve "Texto del OCR: …". Si ninguna otra región la necesita, la página pasa de "Necesita revisión" a "Procesada". Las demás regiones no cambian. |
| **CA relacionado** | CA-15.1 |
| **Prueba automática** | `albums/tests/test_corrections.py` › `CorrectRegionTests` |
| **Estado** | Aprobada |

### CP-15.2 — La traducción usa el texto corregido — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Una región corregida y otra sin corregir. |
| **Pasos** | Consultar el texto que vale para traducir de cada región (`TextRegion.final_text`, el que usará HU-16). |
| **Resultado esperado** | La corregida devuelve el texto corregido; la otra, el del OCR. |
| **CA relacionado** | CA-15.2 |
| **Prueba automática** | `test_corrections.py` › `TranslationTextTests` |
| **Estado** | Aprobada (se verificará de punta a punta cuando exista HU-16) |

### CP-15.3 — Deshacer una corrección — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Región corregida cuyo texto del OCR era dudoso. |
| **Pasos** | Pulsar "Restaurar texto del OCR". |
| **Resultado esperado** | La región vuelve al texto detectado, pierde la etiqueta "Corregida" y, como el texto del OCR era dudoso, vuelve a pedir revisión. |
| **CA relacionado** | CA-15.3 |
| **Prueba automática** | `test_corrections.py` › `RestoreTests` |
| **Estado** | Aprobada |

### CP-15.4 — Salir con cambios sin guardar — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página procesada con texto detectado. |
| **Pasos** | Editar el texto de una región sin guardarlo e intentar salir: pulsar "Volver al álbum", usar las flechas de navegación o recargar. |
| **Resultado esperado** | El navegador avisa de que hay cambios sin guardar y no sale hasta que se confirma. Sin cambios, no avisa. Al guardar una región no se avisa por ella. |
| **CA relacionado** | CA-15.4 |
| **Prueba automática** | `test_corrections.py` › `UnsavedChangesTests` (marcas del formulario); el aviso del navegador se comprobó a mano |
| **Estado** | Aprobada |

### CP-15.5 — Dejar vacía una región — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Región con texto detectado. |
| **Pasos** | Borrar todo su texto y pulsar "Guardar corrección". |
| **Resultado esperado** | La región no se elimina: se muestra "Sin texto que traducir", queda corregida y no pide revisión. |
| **CA relacionado** | CA-15.5 |
| **Prueba automática** | `test_corrections.py` › `EmptyRegionTests` |
| **Estado** | Aprobada |

Además, `CorrectionAccessTests` comprueba que una región de otra cuenta responde 404 y que un GET responde 405.

### HU-16 — Generar traducción asistida por IA

**Historia de usuario:**  
Como traductor, quiero generar con IA una traducción que tenga en cuenta el contexto de la página completa para partir de una propuesta inicial.

**Decisiones del 2026-10-21 (ADR-002):**
- **Proveedor:** Google Gemini (nivel gratuito de AI Studio), detrás de un adaptador. Las pruebas usan un proveedor simulado.
- **⚠️ Riesgo de privacidad:** en el nivel gratuito, Google puede usar el texto enviado para mejorar sus productos. Se acepta solo para el MVP y con material de prueba; lo debe aceptar el PO.
- **"Reintentar con IA" por región** (el "Retry AI" del mockup): envía la página entera como contexto, pero solo cambia esa región.
- **Volver a procesar** una página borra sus traducciones, y el aviso dice cuántas se perderán (T6).

### Criterios de aceptación

**CA-16.1:** Dado que tengo una página propia con el texto de origen revisado, cuando pulso "Traducir página", entonces cada región recibe una propuesta de traducción, que queda "Generada" y asociada a su región, y puedo seguir usando PaneLingo mientras se genera.

**CA-16.2:** Cuando se solicita la traducción, entonces el servicio recibe todas las regiones de la página en orden de lectura, con su tipo, y los idiomas de origen y destino del álbum.

**CA-16.3:** Dado que la región 2 tiene una traducción "Aprobada", cuando vuelvo a pulsar "Traducir página", entonces la región 2 conserva su traducción aprobada y solo se regeneran las regiones sin aprobar.

**CA-16.4:** Cuando el servicio devuelve un error o se agota el tiempo de espera, entonces veo un mensaje de error con la opción "Reintentar" y las traducciones que ya existían no se pierden.

**CA-16.5:** Dado que la página no tiene regiones con texto, entonces el botón "Traducir página" no está disponible y se explica el motivo.

**CA-16.6:** Cuando pulso "Traducir página", entonces no se me pide elegir un tipo o estilo de traducción y la IA traduce a partir del contexto de la página.

### CP-16.1 — Traducir una página — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia procesada, con dos regiones de texto y ninguna traducida. |
| **Pasos** | Pulsar "Traducir página" en el espacio de trabajo. |
| **Resultado esperado** | Aparece "Traduciendo la página 1. Puedes seguir usando PaneLingo mientras tanto." y la vista se actualiza sola al terminar. Cada región muestra "ES · traducción" con su propuesta y el estado "Generada". "Reintentar con IA" en una sola región cambia solo esa región. |
| **CA relacionado** | CA-16.1 |
| **Prueba automática** | `albums/tests/test_translation.py` › `TranslatePageTests`, `RetryRegionTests` |
| **Estado** | Aprobada |

### CP-16.2 — Se envía el contexto de la página — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página japonesa procesada; la región 1 tiene una corrección de HU-15. |
| **Pasos** | Pulsar "Traducir página" y revisar la petición que recibe el proveedor. |
| **Resultado esperado** | Viajan todas las regiones con texto en orden de lectura, con su tipo ("Globo de diálogo" o "Cuadro narrativo") y los idiomas "Japonés" y "Español". La región 1 viaja con el texto corregido. Una región vaciada a propósito no viaja. |
| **CA relacionado** | CA-16.2 |
| **Prueba automática** | `albums/tests/test_translation.py` › `PageContextTests`; `albums/tests/test_translation_providers.py` › `GeminiRequestTests` |
| **Estado** | Aprobada |

### CP-16.3 — No se pisan las traducciones aprobadas — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida con la región 2 "Aprobada". |
| **Pasos** | Pulsar "Traducir de nuevo". |
| **Resultado esperado** | La región 2 conserva su traducción y su estado "Aprobada". Viaja como contexto, pero no se pide su traducción. "Reintentar con IA" no aparece en una región aprobada. |
| **CA relacionado** | CA-16.3 |
| **Prueba automática** | `albums/tests/test_translation.py` › `ApprovedTranslationTests` |
| **Estado** | Aprobada |

### CP-16.4 — Falla el servicio de IA — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida; el servicio de IA no responde, rechaza la clave, agota la cuota o devuelve una respuesta ilegible. |
| **Pasos** | Pulsar "Traducir de nuevo". |
| **Resultado esperado** | Se ve el motivo (por ejemplo, "El servicio de traducción no está disponible.") con "Se conservan las traducciones anteriores" y el botón "Reintentar". Las traducciones anteriores siguen igual. Una traducción colgada más de 5 minutos también pasa a error. |
| **CA relacionado** | CA-16.4 |
| **Prueba automática** | `albums/tests/test_translation.py` › `TranslationFailureTests`; `albums/tests/test_translation_providers.py` › `GeminiResponseTests` |
| **Estado** | Aprobada |

### CP-16.5 — Página sin texto de origen — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página procesada sin texto, o con todas sus regiones marcadas "sin texto que traducir". |
| **Pasos** | Abrir la página. |
| **Resultado esperado** | "Traducir página" aparece deshabilitado, con el motivo: "Esta página no tiene texto que traducir" o "No hay texto pendiente de traducir". Un envío directo no encola nada. |
| **CA relacionado** | CA-16.5 |
| **Prueba automática** | `albums/tests/test_translation.py` › `NothingToTranslateTests` |
| **Estado** | Aprobada |

### CP-16.6 — Sin selector de estilo de traducción — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página procesada con texto. |
| **Pasos** | Pulsar "Traducir página". |
| **Resultado esperado** | La traducción empieza sin pedir ningún tipo o estilo: no hay selector en la pantalla y la página se traduce. |
| **CA relacionado** | CA-16.6 |
| **Prueba automática** | `albums/tests/test_translation.py` › `NoStyleSelectorTests` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-16 de HU-16

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Contexto de la página | Escenarios con el proveedor simulado, que guarda la última petición | Se comprueba exactamente lo que viaja: orden, tipo, idiomas, texto corregido y regiones excluidas |
| Adaptador de Gemini | Integración con la red simulada (`unittest.mock`) | Contrato con la API (clave en cabecera, esquema JSON) y cada error HTTP, sin gastar cuota |
| Traducir, reintentar y fallar | Escenarios por CP, con Huey inmediato | Un caso de prueba por criterio de aceptación |
| Aislamiento | Página o región ajena → 404; GET → 405 (`config/tests/test_route_access.py`) | Definición de terminado |

### HU-17 — Revisar traducción generada

**Historia de usuario:**  
Como traductor, quiero revisar las traducciones generadas para comprobar que son precisas y coherentes.

### HU-18 — Editar traducción generada

**Historia de usuario:**  
Como traductor, quiero modificar una traducción generada por IA para mejorar su precisión y adaptarla al contexto.

**Decisiones del 2026-10-21 (ADR-002):**
- **T3:** HU-17 y HU-18 se fusionan en una sola pantalla, el espacio de trabajo del mockup, como recomienda la nota INVEST del issue.
- **T4:** se navega entre regiones con los botones "Anterior" y "Siguiente" y con **Alt+↑ / Alt+↓**. Las flechas solas ya pasan de página, y las teclas sueltas chocan con los lectores de pantalla.
- **T1 (CA-18.4):** una traducción vacía se acepta como "se deja sin traducir". Queda "Editada" y se podrá aprobar en HU-19.
- **Mientras la IA traduce la página no se guarda ninguna edición**, para que la tarea no la sobrescriba.

### Criterios de aceptación

**CA-17.1:** Cuando abro la revisión de la página, entonces veo, por cada región, su texto de origen y su traducción lado a lado, y la región se resalta sobre la imagen de la página.

**CA-17.2:** Cuando pulso "Siguiente" o uso el atajo de teclado correspondiente, entonces paso a la siguiente región en orden de lectura y el foco se mueve a esa región.

**CA-17.3:** Cada región muestra su estado ("Generada", "Editada" o "Aprobada"), veo cuántas regiones de la página faltan por aprobar y puedo mostrar solo las regiones sin aprobar.

**CA-17.4:** Cuando recorro las traducciones sin editarlas, entonces ningún texto ni estado cambia.

**CA-18.1:** Cuando modifico la traducción de la región 3 y la guardo, entonces la región conserva el texto editado como versión de trabajo, su estado pasa a "Editada" y la propuesta original de la IA se conserva y se puede consultar.

**CA-18.2:** Dado que la región 2 está "Aprobada", cuando modifico su traducción y guardo, entonces su estado vuelve a "Editada" y necesita aprobarse de nuevo.

**CA-18.3:** Cuando escribo una traducción con saltos de línea, signos ¿ ¡ y puntos suspensivos, entonces se guarda y se muestra exactamente como la escribí.

**CA-18.4:** Cuando borro todo el texto de una traducción y guardo, entonces se acepta como "se deja sin traducir" (decisión T1).

### CP-17.1 — Comparar el origen con la traducción — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página propia traducida (HU-16). |
| **Pasos** | Abrir el espacio de trabajo de la página y pulsar un bloque. |
| **Resultado esperado** | Cada bloque muestra "JA · texto de origen" y debajo "ES · traducción". Al pulsar el bloque se resalta su región en la imagen. |
| **CA relacionado** | CA-17.1 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `CompareTests` |
| **Estado** | Aprobada |

### CP-17.2 — Recorrer las traducciones — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida con varias regiones. |
| **Pasos** | Pulsar "Siguiente" y "Anterior", y luego usar Alt+↓ y Alt+↑. |
| **Resultado esperado** | La selección pasa a la región siguiente o anterior en orden de lectura, se resalta en la imagen y el foco se mueve a su bloque. |
| **CA relacionado** | CA-17.2 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `StepThroughTests` (marcado y orden). El comportamiento con teclado se verificó a mano en el navegador (21/10/2026) |
| **Estado** | Aprobada |

### CP-17.3 — Identificar lo que falta por aprobar — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida: una región editada y otra aprobada. |
| **Pasos** | Mirar los chips y el contador, y pulsar el filtro "Sin aprobar". |
| **Resultado esperado** | Los chips dicen "Editada" y "Aprobada". El contador dice "1 traducción sin aprobar de 2". El filtro deja solo la región sin aprobar y, con todo aprobado, se lee "Todas las traducciones están aprobadas." |
| **CA relacionado** | CA-17.3 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `PendingApprovalTests` |
| **Estado** | Aprobada |

### CP-17.4 — Revisar no cambia nada por sí solo — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida. |
| **Pasos** | Abrir la página, recorrer las regiones y cambiar de filtro, sin editar. |
| **Resultado esperado** | Ningún texto ni estado de traducción cambia. |
| **CA relacionado** | CA-17.4 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `ReviewChangesNothingTests` |
| **Estado** | Aprobada |

### CP-18.1 — Editar y guardar una traducción — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Región con una propuesta de la IA ("Generada"). |
| **Pasos** | Cambiar la traducción y pulsar "Guardar traducción". |
| **Resultado esperado** | Aparece "Se guardó la traducción de la región N.". La región queda "Editada" con el texto nuevo, y "Ver propuesta de la IA" muestra la propuesta original. Una región sin traducir también admite una traducción escrita a mano. Si se sale sin guardar, el navegador avisa. |
| **CA relacionado** | CA-18.1 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `EditTranslationTests` |
| **Estado** | Aprobada |

### CP-18.2 — Editar una traducción ya aprobada — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Región "Aprobada"; página "Aprobada". |
| **Pasos** | Cambiar la traducción y guardar. |
| **Resultado esperado** | La región vuelve a "Editada" y pierde la fecha de aprobación. La página deja de estar "Aprobada". |
| **CA relacionado** | CA-18.2 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `EditApprovedTests` |
| **Estado** | Aprobada |

### CP-18.3 — Se respeta el formato del texto — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Región traducida. |
| **Pasos** | Escribir "¿Qué haces?", salto de línea, "¡Baja ya!…" y guardar. |
| **Resultado esperado** | Se guarda y se muestra exactamente igual, con el salto de línea, los signos de apertura y los puntos suspensivos. |
| **CA relacionado** | CA-18.3 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `FormattingTests` |
| **Estado** | Aprobada |

### CP-18.4 — Traducción vacía — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Región traducida. |
| **Pasos** | Borrar todo el texto (o dejar solo espacios) y guardar. |
| **Resultado esperado** | Aparece "La región N se deja sin traducir.". La región queda "Editada" con el campo vacío y la indicación "Se deja sin traducir." |
| **CA relacionado** | CA-18.4 |
| **Prueba automática** | `albums/tests/test_translation_review.py` › `EmptyTranslationTests` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-17-18

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Comparar, recorrer y filtrar | Integración de plantillas (`assertContains`) | Verifica el HTML que recibe el usuario: etiquetas, enlaces con la imagen, orden y filtro |
| Revisar sin cambiar nada | Escenario que compara la base de datos antes y después | CA-17.4 es justo que no haya efectos |
| Editar, formato y vacío | Escenarios por vista con el servicio `albums/translation_review.py` | Comprueban lo guardado y los estados |
| Aislamiento | Región ajena → 404; GET → 405 (`config/tests/test_route_access.py`) | Definición de terminado |

### HU-19 — Aprobar traducción

**Historia de usuario:**  
Como traductor, quiero aprobar una traducción revisada para indicar que está lista como versión final.

**Decisiones del 2026-10-21 (ADR-002):**
- **T2:** no hay "Aprobar todas". En su lugar, "Aprobar" pasa directamente a la siguiente región sin aprobar, también con **Ctrl+Enter** desde el campo de la traducción, como el "Enter: aprobar y pasar al siguiente" del mockup.
- **"Aprobar" guarda también lo escrito en el campo**, para no perder una edición al aprobar directamente.
- **T1:** una traducción vacía ("se deja sin traducir") se puede aprobar. Las regiones sin texto que traducir no cuentan para aprobar la página (T5).

### Criterios de aceptación

**CA-19.1:** Cuando pulso "Aprobar" en la región 3, entonces la región 3 queda "Aprobada", con la fecha de aprobación, y el contador de regiones pendientes de la página disminuye en 1.

**CA-19.2:** Cuando apruebo la última región pendiente de la página, entonces la página pasa al estado "Aprobada".

**CA-19.3:** Dado que la región 4 no tiene traducción, entonces la acción "Aprobar" no está disponible en esa región y se explica el motivo.

**CA-19.4:** Dado que la región 3 está "Aprobada", cuando pulso "Retirar aprobación", entonces la región vuelve a "Editada" y la página deja de estar "Aprobada".

**CA-19.5:** Cuando cierro sesión y vuelvo a abrir la página, entonces las regiones aprobadas siguen "Aprobadas".

### CP-19.1 — Aprobar una región — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida con dos regiones "Generadas". |
| **Pasos** | Pulsar "Aprobar" en la región 1, o Ctrl+Enter en su campo de traducción. |
| **Resultado esperado** | Aparece "Región 1 aprobada.". La región muestra "✓ Aprobada el <fecha>". El contador pasa a "1 traducción sin aprobar de 2" y la barra a "1/2 aprobadas". La vista salta a la región 2. Si se había editado el campo, se guarda lo escrito. |
| **CA relacionado** | CA-19.1 |
| **Prueba automática** | `albums/tests/test_translation_approval.py` › `ApproveRegionTests` |
| **Estado** | Aprobada |

### CP-19.2 — La página queda aprobada — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Página traducida con una sola región sin aprobar. |
| **Pasos** | Aprobar la última región pendiente. |
| **Resultado esperado** | Aparece "Todas las traducciones están aprobadas: página aprobada.". La página pasa a "Aprobada" y la barra marca "N/N aprobadas". Una región vaciada a propósito no impide aprobar la página, y "se deja sin traducir" se puede aprobar. |
| **CA relacionado** | CA-19.2 |
| **Prueba automática** | `albums/tests/test_translation_approval.py` › `PageApprovalTests` |
| **Estado** | Aprobada |

### CP-19.3 — No se aprueba una región sin traducción — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | La región 2 nunca se tradujo ("Sin traducir"). |
| **Pasos** | Mirar la región 2 e intentar aprobarla. |
| **Resultado esperado** | "Aprobar" está deshabilitado, con el motivo "Para aprobarla necesita una traducción: tradúcela con IA o escríbela.". Un envío directo responde "La región 2 todavía no tiene traducción que aprobar.". Al escribir una traducción, "Aprobar" se habilita y aprueba. |
| **CA relacionado** | CA-19.3 |
| **Prueba automática** | `albums/tests/test_translation_approval.py` › `NoTranslationTests` |
| **Estado** | Aprobada |

### CP-19.4 — Retirar una aprobación — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Página "Aprobada", con todas sus regiones aprobadas. |
| **Pasos** | Pulsar "Retirar aprobación" en la región 1. |
| **Resultado esperado** | Aparece "Se retiró la aprobación de la región 1.". La región vuelve a "Editada", sin fecha de aprobación, y la página deja de estar "Aprobada". |
| **CA relacionado** | CA-19.4 |
| **Prueba automática** | `albums/tests/test_translation_approval.py` › `WithdrawApprovalTests` |
| **Estado** | Aprobada |

### CP-19.5 — La aprobación se conserva — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Una región aprobada. |
| **Pasos** | Cerrar sesión, volver a entrar y abrir la página. |
| **Resultado esperado** | La región sigue "Aprobada", con su fecha. |
| **CA relacionado** | CA-19.5 |
| **Prueba automática** | `albums/tests/test_translation_approval.py` › `ApprovalPersistsTests` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-19

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Aprobar, retirar y estado de la página | Escenarios por vista con el servicio `albums/translation_review.py` | Comprueban estados, fechas, contadores y el paso a la siguiente región |
| Región sin traducción | Escenario de la interfaz (deshabilitado con motivo) y de la vista (el servidor también lo impide) | CA-19.3 no puede depender solo de JavaScript |
| Persistencia | Escenario con cierre y nuevo inicio de sesión | CA-19.5 |
| Aislamiento | Región ajena → 404; GET → 405 (`config/tests/test_route_access.py`) | Definición de terminado |

### HU-21 — Visualizar álbumes

**Historia de usuario:**  
Como traductor, quiero ver mis álbumes para llegar rápido al proyecto en el que quiero trabajar.

**Estado real:** "Mis álbumes" se construyó en el Sprint 1 como apoyo a HU-05, sin una HU que lo respaldara. Era un hueco de trazabilidad. Los cinco criterios ya se cumplían en `main`, y la revisión del 21/10/2026 lo confirmó: **no hizo falta cambiar código**. Faltaban los CP formales y pruebas que los citaran, que son lo que aporta esta HU. Las mismas pruebas pasan también con el rediseño de la biblioteca de #61.

### Criterios de aceptación

**CA-21.1:** Dado que tengo 3 álbumes, cuando abro "Mis álbumes", entonces veo 3 tarjetas, y cada una muestra la portada, el título, el par de idiomas (por ejemplo "JA → ES"), el número de páginas, la última edición y el estado.

**CA-21.2:** Dado que otra cuenta tiene el álbum "Ajeno", cuando abro "Mis álbumes", entonces "Ajeno" no aparece.

**CA-21.3:** Cuando pulso la tarjeta de un álbum, entonces llego a su detalle, con sus páginas.

**CA-21.4:** Dado que no tengo álbumes, cuando abro "Mis álbumes", entonces veo un estado vacío con el botón "Nuevo álbum".

**CA-21.5:** Cuando abro "Mis álbumes", entonces los álbumes aparecen del editado más recientemente al más antiguo.

### CP-21.1 — Ver la biblioteca de álbumes — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Sesión iniciada con 3 álbumes propios. |
| **Pasos** | Abrir "Mis álbumes". |
| **Resultado esperado** | Se ven 3 tarjetas. Cada una muestra su portada, el título, el par de idiomas ("JA → ES"), el número de páginas, "Editado hace …" y el chip de estado. |
| **CA relacionado** | CA-21.1 |
| **Prueba automática** | `albums/tests/test_library.py` › `LibraryCardsTests` |
| **Estado** | Aprobada |

### CP-21.2 — Solo veo mis álbumes — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | La cuenta propia tiene el álbum "Propio" y otra cuenta tiene "Ajeno". |
| **Pasos** | Abrir "Mis álbumes". |
| **Resultado esperado** | Aparece "Propio" y no aparece "Ajeno". |
| **CA relacionado** | CA-21.2 |
| **Prueba automática** | `albums/tests/test_library.py` › `LibraryIsolationTests`; también `albums/tests/test_views.py` › `AlbumLibraryIsolationTests` |
| **Estado** | Aprobada |

### CP-21.3 — Abrir un álbum — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Un álbum propio. |
| **Pasos** | Pulsar el título o la portada de su tarjeta. |
| **Resultado esperado** | Se abre el detalle del álbum, con su sección "Páginas". |
| **CA relacionado** | CA-21.3 |
| **Prueba automática** | `albums/tests/test_library.py` › `OpenAlbumTests`; también `albums/tests/test_detail.py` › `AlbumCardLinkTests` |
| **Estado** | Aprobada |

### CP-21.4 — Biblioteca vacía — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Sesión iniciada sin álbumes propios. |
| **Pasos** | Abrir "Mis álbumes". |
| **Resultado esperado** | En lugar de la rejilla aparece "Todavía no tienes álbumes", con el botón "Nuevo álbum" y la acción "Crear mi primer álbum". |
| **CA relacionado** | CA-21.4 |
| **Prueba automática** | `albums/tests/test_library.py` › `EmptyLibraryTests` |
| **Estado** | Aprobada |

### CP-21.5 — Orden de la biblioteca — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Tres álbumes editados en días distintos. |
| **Pasos** | Abrir "Mis álbumes"; luego editar el más antiguo y volver a abrirla. |
| **Resultado esperado** | Aparecen del editado más recientemente al más antiguo. Tras editar el más antiguo, pasa al primer lugar. |
| **CA relacionado** | CA-21.5 |
| **Prueba automática** | `albums/tests/test_library.py` › `LibraryOrderTests` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-21

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Tarjetas, aislamiento, apertura y estado vacío | Integración Django (`TestCase` + `Client`) | Recorren la petición completa y verifican lo que ve el usuario |
| Orden | Escenario con fechas de edición fijadas | Comprueba el orden exacto sin depender de la velocidad de la prueba |

### HU-26 — Identificar proyectos por estado

**Historia de usuario:**  
Como traductor, quiero ver el estado de cada álbum para saber en cuáles debo seguir trabajando.

**Decisión del PO (21/10/2026):** el estado se **deriva** del avance de las páginas; no lo declara el usuario. Un álbum está "Completado" solo cuando todas sus páginas están aprobadas.

### Criterios de aceptación

**CA-26.1:** Dado un álbum, su estado se deriva de sus páginas: sin páginas → "Borrador"; con páginas sin procesar o en proceso → "En progreso"; todas procesadas y alguna con regiones sin aprobar → "En revisión"; todas aprobadas → "Completado".

**CA-26.2:** Cuando elijo un filtro de estado en "Mis álbumes", solo veo los álbumes de ese estado, y cada filtro indica cuántos álbumes contiene.

**CA-26.3:** Cuando cierro sesión y vuelvo a entrar, cada álbum conserva el estado que le corresponde.

### CP-26.1 — El estado se deriva de las páginas — Esquema con ejemplos

| Campo | Descripción |
|---|---|
| **Precondición** | Álbumes sin páginas, con páginas pendientes, con todo procesado y con todo aprobado. |
| **Pasos** | Abrir "Mis álbumes" y leer el chip de estado de cada tarjeta. |
| **Resultado esperado** | "Borrador", "En progreso", "En revisión" y "Completado" respectivamente. La tarjeta muestra además la barra de progreso por regiones. |
| **CA relacionado** | CA-26.1 |
| **Prueba automática** | `albums/tests/test_library_progress.py` › `DerivedStatusTests` |
| **Estado** | Aprobada |

### CP-26.2 — Filtrar la biblioteca por estado — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Nueve álbumes: cuatro en progreso y cinco en revisión. |
| **Pasos** | Elegir "En progreso", luego "Por revisar"; combinar "En progreso" con la búsqueda "flash". |
| **Resultado esperado** | Las pills muestran "Todos 9 · En progreso 4 · Por revisar 5 · Completados 0 · Borradores 0". Cada filtro deja solo sus álbumes, y el filtro se combina con la búsqueda. Un filtro desconocido muestra todos. |
| **CA relacionado** | CA-26.2 |
| **Prueba automática** | `albums/tests/test_library_progress.py` › `LibraryFilterTests` |
| **Estado** | Aprobada |

### CP-26.3 — El estado se conserva — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Álbumes con estados distintos. |
| **Pasos** | Cerrar sesión, volver a entrar y abrir "Mis álbumes". |
| **Resultado esperado** | Cada álbum mantiene su estado, porque se calcula de las páginas y regiones guardadas, no de la sesión. |
| **CA relacionado** | CA-26.3 |
| **Prueba automática** | `albums/tests/test_library_progress.py` › `DerivedStatusTests` (el estado se calcula en cada consulta) |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-26

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Regla del estado derivado | Escenarios con páginas en cada situación | La regla es la decisión del PO; cada fila del esquema es un caso |
| Filtros y recuentos | Escenarios de la vista "Mis álbumes" | Comprueban la lista, los recuentos y la combinación con la búsqueda |
| Resúmenes de la cabecera | Escenarios con datos reales | Las estadísticas no pueden ser cifras fijas del mockup |

### HU-49 — Cambiar la imagen de portada del álbum

**Historia de usuario:**  
Como traductor, quiero cambiar la portada de un álbum para reconocerlo de un vistazo entre muchos trabajos parecidos.

**Origen:** solicitud del PO en la Sprint Review del Sprint 1 (9/09/2026).

**Alcance entregado:** subir una imagen propia como portada al crear o editar el álbum, y quitarla para volver a la portada generada. **Usar una página del álbum como portada (CA-49.1) y su efecto al borrar esa página (CA-49.5) no se implementaron** y pasan al Sprint 3.

### Criterios de aceptación

**CA-49.2:** Cuando subo como portada una imagen JPG, PNG o WEBP de hasta 10 MB, esa imagen pasa a ser la portada del álbum.

**CA-49.3:** Cuando intento subir un archivo que no es imagen, que supera los 10 MB o que está dañado, la portada no cambia y veo el mismo motivo de rechazo que en la carga de páginas (HU-09).

**CA-49.4:** Dado que el álbum tiene una portada elegida por mí, cuando la quito, el álbum vuelve a mostrar la ilustración generada.

**CA-49.6:** Cuando intento cambiar la portada de un álbum de otra cuenta, recibo "Página no encontrada" (404) y la portada no cambia.

### CP-49.1 — Subir una portada — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum "Superman" con la portada generada. |
| **Pasos** | Abrir "Editar álbum" (también desde el lápiz de la tarjeta), elegir una imagen PNG y guardar. |
| **Resultado esperado** | La tarjeta de "Mis álbumes" y el detalle muestran la imagen subida. También se puede elegir al crear el álbum. Al reemplazarla, el archivo anterior se borra del disco. |
| **CA relacionado** | CA-49.2 |
| **Prueba automática** | `albums/tests/test_cover.py` › `test_create_album_with_cover`, `test_edit_replaces_cover_and_deletes_the_old_file`, `test_list_card_shows_the_cover_and_links_to_edit` |
| **Estado** | Aprobada |

### CP-49.2 — Imagen no válida — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum "Superman". |
| **Pasos** | Subir como portada un archivo de texto renombrado a `.png`. |
| **Resultado esperado** | El formulario se vuelve a mostrar con "Envíe una imagen válida. El fichero que ha enviado no era una imagen o se trataba de una imagen corrupta." y la portada no cambia. |
| **CA relacionado** | CA-49.3 |
| **Prueba automática** | `albums/tests/test_cover.py` › `test_fake_image_is_rejected` |
| **Estado** | Aprobada |

### CP-49.3 — Quitar la portada — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | "Superman" tiene una portada subida. |
| **Pasos** | En "Editar álbum", marcar "Quitar portada" y guardar. |
| **Resultado esperado** | Vuelve la ilustración generada. Editar sin subir archivo no toca la portada, y al borrar el álbum se borra el archivo. |
| **CA relacionado** | CA-49.4 |
| **Prueba automática** | `albums/tests/test_cover.py` › `test_remove_cover_returns_to_the_default`, `test_edit_without_file_keeps_current_cover`, `test_deleting_the_album_removes_the_cover_file` |
| **Estado** | Aprobada |

### CP-49.4 — Portada de un álbum ajeno — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe un álbum de otra cuenta. |
| **Pasos** | Enviar el formulario de edición con una portada a la dirección del álbum ajeno. |
| **Resultado esperado** | Responde 404 y la portada ajena no cambia. |
| **CA relacionado** | CA-49.6 |
| **Prueba automática** | `albums/tests/test_cover.py` › `test_foreign_album_cover_cannot_be_changed` |
| **Estado** | Aprobada |

### HU-50 — Buscar álbumes por título

**Historia de usuario:**  
Como traductor con muchos trabajos, quiero buscar mis álbumes por título para encontrarlos sin recorrer toda la biblioteca.

**Origen:** solicitud del PO en la Sprint Review del Sprint 1 (9/09/2026). La búsqueda ignora mayúsculas y tildes, y filtra mientras se escribe.

### Criterios de aceptación

**CA-50.1:** Cuando escribo una parte del título, solo veo los álbumes que la contienen y el término sigue escrito en el buscador.

**CA-50.2:** La búsqueda no distingue mayúsculas (ni tildes).

**CA-50.3:** Dado el álbum "凪のあすから", cuando busco "凪", lo veo.

**CA-50.4:** Cuando busco "xyz" y no hay coincidencias, veo un aviso con la opción de limpiar la búsqueda.

**CA-50.5:** Cuando limpio la búsqueda, vuelvo a ver todos mis álbumes.

**CA-50.6:** La búsqueda nunca muestra álbumes de otra cuenta.

### CP-50.1 — Buscar por una parte del título — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbumes "The Flash", "Flash", "The Flash (pruebas)" y "Alfabeto equivocado", entre otros. |
| **Pasos** | Escribir "FLASH" en el buscador; luego "álfabeto". |
| **Resultado esperado** | Mientras se escribe, quedan los tres álbumes de Flash; con "álfabeto" queda "Alfabeto equivocado" aunque el título no lleva tilde. El término sigue en el buscador. |
| **CA relacionado** | CA-50.1, CA-50.2 |
| **Prueba automática** | `albums/tests/test_search.py` › `test_partial_match_ignores_case`, `test_match_ignores_accents_in_both_directions`, `LiveSearchTests` |
| **Estado** | Aprobada |

### CP-50.2 — Títulos con caracteres japoneses — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum "凪のあすから". |
| **Pasos** | Buscar "凪". |
| **Resultado esperado** | Aparece "凪のあすから". |
| **CA relacionado** | CA-50.3 |
| **Prueba automática** | Sin prueba propia: la normalización se verificó a mano (ver ejecución). Pendiente añadirla |
| **Estado** | Aprobada (manual) |

### CP-50.3 — Sin resultados y limpiar — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Biblioteca con álbumes. |
| **Pasos** | Buscar "xyz"; pulsar "Limpiar búsqueda". |
| **Resultado esperado** | "Ningún álbum coincide con tu búsqueda" con "Limpiar búsqueda"; al limpiar vuelven todos. Sin JavaScript, el botón "Buscar" sigue funcionando. |
| **CA relacionado** | CA-50.4, CA-50.5 |
| **Prueba automática** | `albums/tests/test_search.py` › `test_no_results_shows_a_specific_empty_state`, `test_no_results_offers_to_clear_the_search`, `test_empty_or_blank_query_lists_everything`, `test_without_javascript_the_search_button_remains` |
| **Estado** | Aprobada |

### CP-50.4 — Solo álbumes propios — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Otra cuenta tiene un álbum cuyo título coincide. |
| **Pasos** | Buscar ese título, con la página completa y con la búsqueda automática. |
| **Resultado esperado** | Solo aparecen álbumes propios en ambos casos. |
| **CA relacionado** | CA-50.6 |
| **Prueba automática** | `albums/tests/test_search.py` › `test_other_accounts_albums_never_appear`, `test_live_requests_keep_owner_isolation` |
| **Estado** | Aprobada |

### HU-69 — Archivar álbum

**Historia de usuario:**  
Como traductor, quiero archivar los álbumes en los que ya no trabajo para que no estorben en mi biblioteca sin perderlos.

**Origen:** respuesta del Product Owner del 21 de octubre de 2026 a la pregunta 6.2 del cierre del Sprint 1. El mockup trae el filtro "Archived" en la biblioteca.

**Decisiones de diseño:**
- Archivar es **independiente del estado derivado** (HU-26): un álbum archivado conserva si estaba "En revisión" o "Completado", y lo recupera al desarchivarlo. Se guarda en un campo propio, `archived_at`.
- **Sin confirmación**, porque se puede deshacer desde el aviso. Archivar no borra nada ni cambia la fecha de edición del álbum.
- La **cuota mensual de OCR** sigue contando las páginas de álbumes archivados, porque ese uso ya se hizo; las estadísticas de la biblioteca, no.

### Criterios de aceptación

**CA-69.1:** Cuando elijo "Archivar" en el menú "···" de la tarjeta o en el detalle del álbum, entonces el álbum queda archivado sin pedir confirmación y veo el aviso "Álbum archivado" con la opción "Deshacer".

**CA-69.2:** Dado que el álbum está archivado, cuando abro "Mis álbumes", uso los filtros por estado o busco por su título, entonces no aparece, y el filtro "Archivados (1)" lo muestra.

**CA-69.3:** Dado que el álbum está archivado, cuando elijo "Desarchivar" (o "Deshacer" en el aviso), entonces vuelve a la biblioteca con su estado derivado de siempre.

**CA-69.4:** Dado que el álbum está archivado, cuando abro su detalle, entonces veo el aviso "Este álbum está archivado" con el botón "Desarchivar" y puedo abrir sus páginas.

**CA-69.5:** Dado que el álbum está archivado, entonces no cuenta en las estadísticas de la biblioteca, en el aviso de regiones por revisar de la barra lateral ni en "Continuar donde lo dejaste".

**CA-69.6:** Cuando intento archivar o desarchivar un álbum de otra cuenta, entonces recibo "no encontrado" (404) y el álbum no cambia.

### CP-69.1 — Archivar un álbum — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum propio "Neon Yokai Bureau" activo. |
| **Pasos** | Abrir el menú "···" de su tarjeta y elegir "Archivar" (o pulsar "Archivar" en su detalle). |
| **Resultado esperado** | Sin confirmación, aparece "Álbum «Neon Yokai Bureau» archivado." con "Deshacer". Se vuelve a la misma vista de la biblioteca (mismo filtro y búsqueda); una dirección de otro dominio en `next` se ignora. La fecha "Editado hace…" no cambia. |
| **CA relacionado** | CA-69.1 |
| **Prueba automática** | `albums/tests/test_archive.py` › `ArchiveAlbumTests` |
| **Estado** | Aprobada |

### CP-69.2 — Los archivados no aparecen en la biblioteca

| Campo | Descripción |
|---|---|
| **Precondición** | "Neon Yokai Bureau" archivado y "Ember Line" activo. |
| **Pasos** | Abrir "Mis álbumes" con "Todos", "En progreso" y "Por revisar"; buscar "neon"; elegir "Archivados". |
| **Resultado esperado** | "Neon Yokai Bureau" no aparece en los filtros por estado ni en la búsqueda. El filtro "Archivados (1)" lo muestra, con "Archivado hace…". Si todos los álbumes están archivados, la biblioteca dice "Todos tus álbumes están archivados" y ofrece "Ver archivados". |
| **CA relacionado** | CA-69.2 |
| **Prueba automática** | `albums/tests/test_archive.py` › `HiddenFromLibraryTests` |
| **Estado** | Aprobada |

### CP-69.3 — Desarchivar — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | "Neon Yokai Bureau" archivado con una página "Por revisar". |
| **Pasos** | Pulsar "Desarchivar" en el menú "···" o en el detalle, o "Deshacer" en el aviso. |
| **Resultado esperado** | Aparece "Álbum «Neon Yokai Bureau» devuelto a la biblioteca." y el álbum vuelve a "Todos" con su estado "En revisión". |
| **CA relacionado** | CA-69.3 |
| **Prueba automática** | `albums/tests/test_archive.py` › `UnarchiveTests` |
| **Estado** | Aprobada |

### CP-69.4 — Un álbum archivado sigue accesible

| Campo | Descripción |
|---|---|
| **Precondición** | "Neon Yokai Bureau" archivado. |
| **Pasos** | Abrir su detalle desde "Archivados" y luego una de sus páginas. |
| **Resultado esperado** | El detalle muestra "Este álbum está archivado." con "Desarchivar" y sin "Archivar". Sus páginas se abren con normalidad. |
| **CA relacionado** | CA-69.4 |
| **Prueba automática** | `albums/tests/test_archive.py` › `ArchivedDetailTests` |
| **Estado** | Aprobada |

### CP-69.5 — Los archivados no cuentan en los resúmenes

| Campo | Descripción |
|---|---|
| **Precondición** | El álbum tiene una página "Por revisar" con una región por revisar, y es el único con trabajo pendiente. |
| **Pasos** | Ver la biblioteca, archivar el álbum y volver a verla. |
| **Resultado esperado** | Antes: la barra lateral avisa de 1 región por revisar y aparece "Continuar donde lo dejaste". Después: el aviso marca 0, "Continuar donde lo dejaste" desaparece y las estadísticas "Regiones por revisar" y "Páginas procesadas esta semana" marcan 0. |
| **CA relacionado** | CA-69.5 |
| **Prueba automática** | `albums/tests/test_archive.py` › `SummariesTests` |
| **Estado** | Aprobada |

### CP-69.6 — Solo álbumes propios — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe un álbum de otra cuenta. |
| **Pasos** | Enviar un POST a `/albumes/<id ajeno>/archivar/` y a `/albumes/<id ajeno>/desarchivar/`. |
| **Resultado esperado** | Ambas responden 404 y el álbum ajeno no cambia. Por GET, las dos rutas responden 405. |
| **CA relacionado** | CA-69.6 |
| **Prueba automática** | `albums/tests/test_archive.py` › `ArchiveAccessTests` y `config/tests/test_route_access.py` |
| **Estado** | Aprobada |

#### Estrategia de pruebas automáticas de HU-69

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Archivar y desarchivar | Escenarios por vista con el servicio `albums/archiving.py` | Comprueban el campo, el aviso con "Deshacer", la vuelta a la página de origen y que no cambia la fecha de edición |
| Biblioteca y búsqueda | Escenarios de la vista "Mis álbumes" con cada filtro | CA-69.2 en todos los filtros, la búsqueda y el estado vacío |
| Resúmenes | Escenario antes y después de archivar | Estadísticas, barra lateral y "Continuar" en una sola prueba (CA-69.5) |
| Aislamiento | Álbum ajeno → 404; GET → 405 (`config/tests/test_route_access.py`) | Definición de terminado |

## 4. Ejecución de los casos de prueba

**Entorno de HU-11 a HU-15:**
- Copia limpia de `main` (commit `00bd938`), Django en `localhost:8002` y trabajador de Huey.
- **Azure AI Vision Read real** (plan F0, región westus).
- Navegador Chromium a 1440 × 900.

**Datos:** dos cuentas de prueba (la propia y una ajena) con:
- un álbum japonés de 3 páginas, una de ellas en blanco;
- un álbum japonés con dos páginas reales de manga que había subido el equipo: una página de *Naruto* (355 × 563 px) y una comparación con el original japonés y la traducción inglesa lado a lado;
- un álbum en inglés;
- un álbum marcado como japonés con una página en inglés, para el caso de alfabeto equivocado;
- un álbum de la cuenta ajena.

**Fecha:** 21/10/2026.

| CP | Resultado | Lo observado |
|---|---|---|
| CP-11.2 | ✅ Aprobada | Página 2 de 3: número, archivo original, 800 × 1130 px, 7,4 KB, "Pendiente de procesamiento" y fecha de carga. "Anterior" y "Siguiente" enlazan a las páginas 1 y 3; la flecha → del teclado pasa a la página 3 |
| CP-11.4 | ✅ Aprobada | Con sesión, la vista, la imagen y la miniatura de la página ajena responden 404, igual que su ruta directa en `/media/`. Sin sesión, las tres redirigen a iniciar sesión y no entregan la imagen |
| CP-12.1 | ✅ Aprobada | "Procesar página" → la página pasa a "Procesando" y, sin recargar a mano, a "Procesada" |
| CP-12.2 | ✅ Aprobada | Página de prueba: 2 regiones en orden japonés (de derecha a izquierda). Página real de *Naruto*: 10 regiones numeradas de derecha a izquierda y de arriba abajo, viñeta por viñeta |
| CP-12.3 | ✅ Aprobada | La página en blanco queda "Procesada", con 0 regiones y "No se detectó texto en esta página." |
| CP-12.4 | ✅ Aprobada | Ocurrió de verdad: el trabajador no tenía red. La página pasó a "Error" con "El servicio de detección de texto no está disponible." y el botón "Reintentar"; al reintentar con red, se procesó bien. Se reprodujo después con una dirección de Azure inexistente, con el mismo resultado |
| CP-12.5 | ✅ Aprobada | "Volver a procesar" pide confirmación y avisa de las 2 regiones y de la corrección que se perderán; al confirmar, las regiones se reemplazan. Ver BUG en la sección 6 |
| CP-12.6 | ✅ Aprobada | Pedir procesar o consultar el estado de la página ajena responde 404 y la página sigue "Pendiente" |
| CP-13.1 | ✅ Aprobada | Cada región guarda su texto y su confianza: 99 % en la página de prueba; entre 62 y 97 % en la página real de *Naruto*, más pequeña y con texto a mano. Ver la observación de la sección 6 |
| CP-13.2 | ✅ Aprobada | Página en inglés en un álbum japonés: las 12 regiones quedan marcadas. En la comparación de *Naruto*, las 4 regiones japonesas pasan y las 3 inglesas se marcan "Revisar" aunque tengan 92 a 99 % de confianza |
| CP-13.3 | ✅ Aprobada | Página en inglés: la región 9 (65 %) se marca y las otras 11 (91 a 98 %) no. Página de *Naruto*: se marcan las regiones 5, 7 y 10 (64 %, 62 % y 65 %) y la región 6, que solo leyó una "M" sin letras japonesas; la página pasa a "Necesita revisión" |
| CP-13.4 | ⛔ Bloqueada | Falta el juego de páginas de prueba y la precisión mínima que debe fijar el PO. El comando `ocr_accuracy_report` está listo y probado |
| CP-13.5 | 🤖 Solo automática | Azure no permite provocar a mano el fallo de una sola región; se cubre con 2 pruebas automáticas |
| CP-14.1 | ✅ Aprobada | La imagen con sus regiones numeradas y, al lado, el texto de cada una con su tipo ("Globo de diálogo") y su confianza |
| CP-14.2 | ✅ Aprobada | Pulsar una región resalta su texto en la lista y pulsar un texto resalta su región en la imagen, en las páginas de prueba y de *Naruto* |
| CP-14.3 | ✅ Aprobada | Las regiones por revisar tienen borde discontinuo y "!" junto al número, no solo color. El filtro "Por revisar" deja solo las marcadas: 1 en la página en inglés y 4 en la de *Naruto* |
| CP-14.4 | ✅ Aprobada | La página sin procesar muestra "Esta página aún no se ha procesado" y "Procesar página" |
| CP-14.5 | ✅ Aprobada | Con Tab el foco llega a cada región con contorno visible del color de marca; cada región se anuncia con número, tipo, si necesita revisión y su texto |
| CP-15.1 | ✅ Aprobada | Página de prueba: región 1 corregida. Página de *Naruto*: la región 10, que el OCR leyó "パカもの— -E", se corrige a 「バカもの――――!!!」; se ve "Corregida", el texto nuevo y el aviso de guardado |
| CP-15.2 | ✅ Aprobada (parcial) | El texto final de la región, el que usará la traducción, es el corregido; el original del OCR se conserva aparte. La traducción misma llega con HU-16 |
| CP-15.3 | ✅ Aprobada | "Restaurar texto del OCR" vuelve al texto detectado (región 1 de la página de prueba y región 10 de *Naruto*), y la región vuelve a "Revisar" |
| CP-15.4 | ✅ Aprobada | Con una edición sin guardar, el navegador pide confirmación antes de salir de la página |
| CP-15.5 | ✅ Aprobada | Vaciar una región y guardar: queda "Corregida" con "Sin texto que traducir". En *Naruto* se usó la región 6, una "M" suelta sin nada que traducir |
| CP-16.1 a CP-16.6 | ✅ Aprobados | Con Gemini real, "Traducir página" tradujo las 9 regiones de la página de *Naruto* en unos 15 s (por ejemplo, 「イルカ先生だ」 → "Es el Iruka-sensei") y "Reintentar con IA" cambió solo la región elegida. Se encontró y corrigió que la IA copiaba los saltos de línea del OCR. En la página 1 de *Batman*, ya en `main`, tradujo las 12 regiones |
| CP-17.1 a CP-18.4 | ✅ Aprobados | Alt+↓ y Alt+↑ recorren las regiones sin guardar nada; la edición de la región 10 se guardó con su salto de línea y el chip "Editada", con la propuesta de la IA consultable |
| CP-19.1 a CP-19.5 | ✅ Aprobados | Ctrl+Enter aprobó la región 1 y saltó a la 2 ("1/7 aprobadas"); al aprobar la última, la página pasó a "Aprobada". En *Batman*: "Región 1 aprobada." y "11 traducciones sin aprobar de 12" |
| CP-21.1 a CP-21.5 | ✅ Aprobados | La biblioteca muestra los nueve álbumes de la cuenta, del más reciente al más antiguo, y cada tarjeta abre su detalle |
| CP-26.1 a CP-26.3 | ✅ Aprobados | Pills "Todos 9 · En progreso 4 · Por revisar 5 · Completados 0 · Borradores 0", coherentes con las tarjetas; filtro y búsqueda combinados. "Completado" se verifica con pruebas automáticas |
| CP-49.1 a CP-49.4 | ✅ Aprobados | Archivo falso rechazado con su motivo; PNG subido como portada de "Superman"; "Quitar portada" volvió a la ilustración generada |
| CP-50.1 a CP-50.4 | ✅ Aprobados | "FLASH" y "álfabeto" encuentran sus álbumes; "xyz" muestra el aviso con "Limpiar búsqueda"; la búsqueda en vivo devuelve solo el bloque de resultados |
| CP-69.1 a CP-69.6 | ✅ Aprobados | "The Flash" se archivó desde su tarjeta con "Deshacer", apareció en "Archivados 1" conservando "En revisión" y se desarchivó desde el detalle |

HU-16 a HU-69 se ejecutaron el mismo día sobre su rama y, tras la fusión, sobre `main` (commit `875fa56`) en `localhost:8000`, con Azure y Gemini reales y la cuenta del equipo.

**Totales:** 64 CP diseñados; 62 aprobados (CP-15.2 y CP-50.2 con observación), 1 bloqueado (CP-13.4) y 1 cubierto solo por pruebas automáticas (CP-13.5).

### Evidencias por cada CP

Capturas a 1440 × 900 tomadas el 21/10/2026 sobre la misma copia de `main`, con Azure real.

- **CP-11.2 y CP-14.4** — La página 2 de 3 muestra sus datos (número, archivo original, dimensiones, tamaño, estado y fecha de carga) y los botones "Anterior" y "Siguiente". Como aún no está procesada, el panel dice "Esta página aún no se ha procesado" y ofrece "Procesar página".

  ![CP-11.2 y CP-14.4](images/sprint-2/cp-11-2-datos-y-navegacion.png)

- **CP-11.4 y CP-12.6** — Con la sesión de otra cuenta, la página ajena responde "no encontrada" (404). En desarrollo Django muestra su página técnica; en producción se ve la página de error normal. Pedir su imagen, su miniatura o procesarla da el mismo 404.

  ![CP-11.4](images/sprint-2/cp-11-4-pagina-ajena-404.png)

- **CP-12.1** — Al procesar la página de *Naruto*, la página pasa a "Procesando": se ve el aviso de que puede seguir usando PaneLingo y el botón queda deshabilitado. Como es un reproceso, las regiones anteriores siguen a la vista hasta que llegan las nuevas. La vista se actualiza sola al terminar, sin recargar a mano.

  ![CP-12.1](images/sprint-2/cp-12-1a-procesando.png)

- **CP-12.2, CP-13.1 y CP-14.1** — Página real de *Naruto*:
  - 10 regiones numeradas en orden de lectura japonés: de derecha a izquierda y de arriba abajo, viñeta por viñeta;
  - en el panel, el texto reconocido de cada una con su tipo y su confianza;
  - el resumen indica "4 necesitan revisión".

  ![CP-12.2](images/sprint-2/cp-12-2-regiones-orden-de-lectura.png)

- **CP-12.3** — Una página en blanco queda "Procesada" con el mensaje "No se detectó texto en esta página."

  ![CP-12.3](images/sprint-2/cp-12-3-pagina-sin-texto.png)

- **CP-12.4** — Con el servicio de detección inalcanzable, la página pasa a "Error". Muestra el motivo ("El servicio de detección de texto no está disponible.") y el botón "Reintentar". Para la captura se reprodujo apuntando el trabajador a una dirección de Azure inexistente; la primera vez ocurrió de forma espontánea, por falta de red.

  ![CP-12.4](images/sprint-2/cp-12-4-servicio-no-disponible.png)

- **CP-12.5** — "Volver a procesar" pide confirmación. Avisa de que se reemplazarán las 10 regiones y de que se perderá la corrección hecha a mano. En el aviso se ve el BUG-063 de la sección 6.

  ![CP-12.5](images/sprint-2/cp-12-5-confirmar-volver-a-procesar.png)

- **CP-13.2** — Comparación de *Naruto* (original japonés y traducción inglesa lado a lado) en un álbum japonés:
  - las regiones japonesas (1, 2, 3 y 6) pasan;
  - las inglesas (4, 5 y 7) se marcan para revisión, con borde discontinuo y "!", aunque su confianza sea alta: el texto no está en el alfabeto del idioma de origen.

  ![CP-13.2](images/sprint-2/cp-13-2-alfabeto-equivocado.png)

- **CP-13.3 y CP-14.3** — En la página de *Naruto*, con el filtro "Por revisar (4)":
  - quedan solo las regiones marcadas; la primera es la 5, con 65 % de confianza;
  - en la imagen se distinguen por el borde discontinuo y el "!";
  - la página está en "Necesita revisión".

  ![CP-13.3 y CP-14.3](images/sprint-2/cp-14-3-filtro-por-revisar.png)

- **CP-14.2** — Al pulsar la región 4 en la imagen, se resalta a la vez su recuadro y su texto en la lista (abajo a la derecha).

  ![CP-14.2](images/sprint-2/cp-14-2-region-y-texto-enlazados.png)

- **CP-14.5** — Con la tecla Tab, el foco llega a la región 1 (arriba a la derecha) y se ve el contorno de foco alrededor de su recuadro. El lector de pantalla anuncia su número, su tipo y su texto.

  ![CP-14.5](images/sprint-2/cp-14-5-foco-con-teclado.png)

- **CP-15.1** — La región 10, que el OCR leyó mal ("パカもの— -E", 62 %), corregida a 「バカもの――――!!!」. Muestra "Corregida", el texto nuevo y el aviso "Se guardó la corrección de la región 10."

  ![CP-15.1](images/sprint-2/cp-15-1-region-corregida.png)

- **CP-15.3** — "Restaurar texto del OCR" devuelve la región 10 al texto detectado. Vuelve a quedar marcada "Revisar" y aparece "Se restauró el texto del OCR de la región 10."

  ![CP-15.3](images/sprint-2/cp-15-3-texto-restaurado.png)

- **CP-15.5** — La región 6 (una "M" suelta, sin nada que traducir) vaciada y guardada queda "Corregida" con "Sin texto que traducir", y la página pasa a 3 regiones por revisar.

  ![CP-15.5](images/sprint-2/cp-15-5-sin-texto-que-traducir.png)

**Sin captura:**
- **CP-15.4:** el aviso de cambios sin guardar es un cuadro del propio navegador y no aparece en una captura de la página.
- **CP-15.2:** se comprueba en la base de datos.
- **CP-13.5:** solo tiene prueba automática.
- **CP-13.4:** está bloqueado.

## 5. Bugs encontrados

| Bug | CP | Descripción | Gravedad | Estado |
|---|---|---|---|---|
| [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) — Concordancia en el aviso de reprocesar | CP-12.5 | Con una sola corrección, el aviso dice "Se perderán **1 corrección** que hiciste a mano"; debería decir "Se perderá 1 corrección". Está en `templates/albums/page_detail.html` y la prueba lo da por bueno | Baja: solo redacción, no impide el resultado esperado | Registrado, pendiente de corrección |

### Observaciones (no son bugs)

- **El umbral del 70 % deja pasar texto mal leído.** En la página real de *Naruto* (355 × 563 px, por debajo de la resolución recomendada), Azure unió dos globos cercanos en la región 2 y confundió caracteres. Aun así, devolvió 80 % de confianza, así que la región no se marcó para revisión. Es un dato para que el PO fije el umbral definitivo y el juego de páginas de CA-13.4. Mientras tanto, HU-15 permite corregir la región a mano.
- **La barra lateral no acompaña el desplazamiento en `main`.** Al bajar hasta el final de una página larga, la barra lateral se queda arriba, como se ve en las capturas de CP-15.1 y CP-15.3. Se corrigió en el PR #61, ya fusionado.

## 6. Trazabilidad HU → CA → CP → prueba

| HU | CA | CP | Prueba automática | Estado |
|---|---|---|---|---|
| HU-11 | CA-11.2 | CP-11.2 | `albums/tests/test_page_view.py` › `PageSelectionTests` | Aprobada |
| HU-11 | CA-11.4 (cierra la deuda DT-02) | CP-11.4 | `test_page_view.py` › `ImageAccessTests`, `CoverAccessTests`; `config/tests/test_route_access.py` | Aprobada |
| HU-12 | CA-12.1 | CP-12.1 | `albums/tests/test_processing.py` › `ProcessPageTests`, `LiveRefreshTests` | Aprobada |
| HU-12 | CA-12.2 | CP-12.2 | `test_processing.py` › `RegionDisplayTests`; `test_ocr_layout.py` › `ReadingOrderTests` | Aprobada |
| HU-12 | CA-12.3 | CP-12.3 | `test_processing.py` › `PageWithoutTextTests` | Aprobada |
| HU-12 | CA-12.4 | CP-12.4 | `test_processing.py` › `DetectionFailureTests`; `test_ocr_providers.py` › `AzureReadFailureTests` | Aprobada |
| HU-12 | CA-12.5 | CP-12.5 | `test_processing.py` › `ReprocessTests` | Aprobada |
| HU-12 | CA-12.6 | CP-12.6 | `test_processing.py` › `OwnershipTests`; `config/tests/test_route_access.py` | Aprobada |
| HU-13 | CA-13.1 | CP-13.1 | `albums/tests/test_processing.py` › `OcrTextTests`; `test_ocr_providers.py` › `AzureReadSuccessTests` | Aprobada |
| HU-13 | CA-13.2 | CP-13.2 | `test_ocr_review.py` › `SourceScriptTests`; `test_processing.py` › `OcrTextTests` | Aprobada |
| HU-13 | CA-13.3 | CP-13.3 | `test_ocr_review.py` › `NeedsReviewTests`; `test_processing.py` › `OcrTextTests` | Aprobada |
| HU-13 | CA-13.4 | CP-13.4 | `test_ocr_accuracy_report.py` › `AccuracyReportTests` (el cálculo del informe) | **Pendiente**: faltan el juego de páginas de prueba y los umbrales del PO |
| HU-13 | CA-13.5 | CP-13.5 | `test_processing.py` › `OcrTextTests`; `test_ocr_review.py` › `NeedsReviewTests` | Aprobada |
| HU-14 | CA-14.1 | CP-14.1 | `albums/tests/test_detected_text_view.py` › `SplitViewTests` | Aprobada |
| HU-14 | CA-14.2 | CP-14.2 | `test_detected_text_view.py` › `LinkedSelectionTests` | Aprobada |
| HU-14 | CA-14.3 | CP-14.3 | `test_detected_text_view.py` › `ReviewHighlightTests` | Aprobada |
| HU-14 | CA-14.4 | CP-14.4 | `test_detected_text_view.py` › `UnprocessedPageTests` | Aprobada |
| HU-14 | CA-14.5 | CP-14.5 | `test_detected_text_view.py` › `KeyboardAndScreenReaderTests` | Aprobada |
| HU-15 | CA-15.1 | CP-15.1 | `albums/tests/test_corrections.py` › `CorrectRegionTests` | Aprobada |
| HU-15 | CA-15.2 | CP-15.2 | `test_corrections.py` › `TranslationTextTests` | Aprobada (se verificará de punta a punta cuando exista HU-16) |
| HU-15 | CA-15.3 | CP-15.3 | `test_corrections.py` › `RestoreTests` | Aprobada |
| HU-15 | CA-15.4 | CP-15.4 | `test_corrections.py` › `UnsavedChangesTests` (marcas del formulario); el aviso del navegador se comprobó a mano | Aprobada |
| HU-15 | CA-15.5 | CP-15.5 | `test_corrections.py` › `EmptyRegionTests` | Aprobada |
| HU-16 | CA-16.1 | CP-16.1 | `albums/tests/test_translation.py` › `TranslatePageTests`, `RetryRegionTests` | Aprobada |
| HU-16 | CA-16.2 | CP-16.2 | `albums/tests/test_translation.py` › `PageContextTests`; `albums/tests/test_translation_providers.py` › `GeminiRequestTests` | Aprobada |
| HU-16 | CA-16.3 | CP-16.3 | `albums/tests/test_translation.py` › `ApprovedTranslationTests` | Aprobada |
| HU-16 | CA-16.4 | CP-16.4 | `albums/tests/test_translation.py` › `TranslationFailureTests`; `albums/tests/test_translation_providers.py` › `GeminiResponseTests` | Aprobada |
| HU-16 | CA-16.5 | CP-16.5 | `albums/tests/test_translation.py` › `NothingToTranslateTests` | Aprobada |
| HU-16 | CA-16.6 | CP-16.6 | `albums/tests/test_translation.py` › `NoStyleSelectorTests` | Aprobada |
| HU-17 | CA-17.1 | CP-17.1 | `albums/tests/test_translation_review.py` › `CompareTests` | Aprobada |
| HU-17 | CA-17.2 | CP-17.2 | `albums/tests/test_translation_review.py` › `StepThroughTests` (marcado y orden). El comportamiento con teclado se verificó a mano en el navegador (21/10/2026) | Aprobada |
| HU-17 | CA-17.3 | CP-17.3 | `albums/tests/test_translation_review.py` › `PendingApprovalTests` | Aprobada |
| HU-17 | CA-17.4 | CP-17.4 | `albums/tests/test_translation_review.py` › `ReviewChangesNothingTests` | Aprobada |
| HU-18 | CA-18.1 | CP-18.1 | `albums/tests/test_translation_review.py` › `EditTranslationTests` | Aprobada |
| HU-18 | CA-18.2 | CP-18.2 | `albums/tests/test_translation_review.py` › `EditApprovedTests` | Aprobada |
| HU-18 | CA-18.3 | CP-18.3 | `albums/tests/test_translation_review.py` › `FormattingTests` | Aprobada |
| HU-18 | CA-18.4 | CP-18.4 | `albums/tests/test_translation_review.py` › `EmptyTranslationTests` | Aprobada |
| HU-19 | CA-19.1 | CP-19.1 | `albums/tests/test_translation_approval.py` › `ApproveRegionTests` | Aprobada |
| HU-19 | CA-19.2 | CP-19.2 | `albums/tests/test_translation_approval.py` › `PageApprovalTests` | Aprobada |
| HU-19 | CA-19.3 | CP-19.3 | `albums/tests/test_translation_approval.py` › `NoTranslationTests` | Aprobada |
| HU-19 | CA-19.4 | CP-19.4 | `albums/tests/test_translation_approval.py` › `WithdrawApprovalTests` | Aprobada |
| HU-19 | CA-19.5 | CP-19.5 | `albums/tests/test_translation_approval.py` › `ApprovalPersistsTests` | Aprobada |
| HU-21 | CA-21.1 | CP-21.1 | `albums/tests/test_library.py` › `LibraryCardsTests` | Aprobada |
| HU-21 | CA-21.2 | CP-21.2 | `albums/tests/test_library.py` › `LibraryIsolationTests`; también `albums/tests/test_views.py` › `AlbumLibraryIsolationTests` | Aprobada |
| HU-21 | CA-21.3 | CP-21.3 | `albums/tests/test_library.py` › `OpenAlbumTests`; también `albums/tests/test_detail.py` › `AlbumCardLinkTests` | Aprobada |
| HU-21 | CA-21.4 | CP-21.4 | `albums/tests/test_library.py` › `EmptyLibraryTests` | Aprobada |
| HU-21 | CA-21.5 | CP-21.5 | `albums/tests/test_library.py` › `LibraryOrderTests` | Aprobada |
| HU-26 | CA-26.1 | CP-26.1 | `albums/tests/test_library_progress.py` › `DerivedStatusTests` | Aprobada |
| HU-26 | CA-26.2 | CP-26.2 | `albums/tests/test_library_progress.py` › `LibraryFilterTests` | Aprobada |
| HU-26 | CA-26.3 | CP-26.3 | `albums/tests/test_library_progress.py` › `DerivedStatusTests` (el estado se calcula en cada consulta) | Aprobada |
| HU-49 | CA-49.2 | CP-49.1 | `albums/tests/test_cover.py` › `test_create_album_with_cover`, `test_edit_replaces_cover_and_deletes_the_old_file`, `test_list_card_shows_the_cover_and_links_to_edit` | Aprobada |
| HU-49 | CA-49.3 | CP-49.2 | `albums/tests/test_cover.py` › `test_fake_image_is_rejected` | Aprobada |
| HU-49 | CA-49.4 | CP-49.3 | `albums/tests/test_cover.py` › `test_remove_cover_returns_to_the_default`, `test_edit_without_file_keeps_current_cover`, `test_deleting_the_album_removes_the_cover_file` | Aprobada |
| HU-49 | CA-49.6 | CP-49.4 | `albums/tests/test_cover.py` › `test_foreign_album_cover_cannot_be_changed` | Aprobada |
| HU-50 | CA-50.1, CA-50.2 | CP-50.1 | `albums/tests/test_search.py` › `test_partial_match_ignores_case`, `test_match_ignores_accents_in_both_directions`, `LiveSearchTests` | Aprobada |
| HU-50 | CA-50.3 | CP-50.2 | Sin prueba propia: la normalización se verificó a mano (ver ejecución). Pendiente añadirla | Aprobada (manual) |
| HU-50 | CA-50.4, CA-50.5 | CP-50.3 | `albums/tests/test_search.py` › `test_no_results_shows_a_specific_empty_state`, `test_no_results_offers_to_clear_the_search`, `test_empty_or_blank_query_lists_everything`, `test_without_javascript_the_search_button_remains` | Aprobada |
| HU-50 | CA-50.6 | CP-50.4 | `albums/tests/test_search.py` › `test_other_accounts_albums_never_appear`, `test_live_requests_keep_owner_isolation` | Aprobada |
| HU-69 | CA-69.1 | CP-69.1 | `albums/tests/test_archive.py` › `ArchiveAlbumTests` | Aprobada |
| HU-69 | CA-69.2 | CP-69.2 | `albums/tests/test_archive.py` › `HiddenFromLibraryTests` | Aprobada |
| HU-69 | CA-69.3 | CP-69.3 | `albums/tests/test_archive.py` › `UnarchiveTests` | Aprobada |
| HU-69 | CA-69.4 | CP-69.4 | `albums/tests/test_archive.py` › `ArchivedDetailTests` | Aprobada |
| HU-69 | CA-69.5 | CP-69.5 | `albums/tests/test_archive.py` › `SummariesTests` | Aprobada |
| HU-69 | CA-69.6 | CP-69.6 | `albums/tests/test_archive.py` › `ArchiveAccessTests` y `config/tests/test_route_access.py` | Aprobada |

---

# Pruebas automáticas de software

> Estrategia, implementación y resultados de las pruebas automáticas del Sprint 2. La configuración de calidad del proyecto (Ruff, Black, Django checks, pip-audit, ramas e integración continua) se documentó en [Sprint 1 › Calidad del software](Sprint-1#calidad-del-software); aquí se resume solo lo que cambió.

## 1. Resumen

| Indicador | Resultado en `main` (21/10/2026, commit `875fa56`) |
|---|---|
| Pruebas automáticas | **491 ejecutadas, 491 aprobadas, 0 fallidas**, en unos 11 segundos |
| Pruebas nuevas del Sprint 2 | 262, en 13 historias de usuario; las 229 del Sprint 1 siguen pasando como regresión |
| Cobertura de código | **97 %**: 2.014 sentencias, 61 sin cubrir. Mínimo exigido en la CI: 90 % |
| Historias con happy path y flujo alternativo automatizados | 13 de 13 |
| Servicios externos en las pruebas | Ninguno: Azure y Gemini se sustituyen por proveedores simulados, así que las pruebas no gastan cuota ni dependen de la red |

## 2. Estrategia

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Reglas de maquetación del OCR: orden de lectura, tipo de región, unión de líneas (HU-12) | **Unitarias** | Son funciones puras con muchas combinaciones (derecha a izquierda, vertical, varias viñetas); probarlas aisladas es rápido y señala exactamente qué regla falla |
| Reglas de revisión del OCR: umbral de confianza y alfabeto del idioma (HU-13) | **Unitarias** con **esquema de ejemplos** | Cada idioma y cada umbral es una fila de la tabla de CA-13.2 y CA-13.3 |
| Proveedores de OCR (Azure) y de traducción (Gemini) | **Integración** con respuestas HTTP simuladas | Verifican el contrato con el servicio (petición, cabeceras, esquema JSON de la respuesta y errores 4xx/5xx) sin llamar a la red ni gastar cuota |
| Procesar y traducir en segundo plano (HU-12, HU-16) | **Integración** entre vista, tarea de Huey y proveedor simulado | Comprueban el ciclo completo de estados (pendiente → procesando → procesada / error) y que nada se pierde si el servicio falla |
| Cada historia de usuario del sprint (HU-11 a HU-69) | **Escenarios** con el cliente de pruebas de Django, uno por CP | Recorren la funcionalidad como el usuario: petición, respuesta, mensajes y datos guardados. Su docstring cita el CP que verifican |
| Flujo completo de una página: cargar → procesar → corregir → traducir → editar → aprobar | **Escenarios encadenados** (E2E del servidor) | Garantizan que las historias encajan: por ejemplo, que la traducción usa el texto corregido (CP-15.2) y que el álbum queda "Completado" al aprobar todo (CP-26.1) |
| Aislamiento por propietario y control de acceso de todas las rutas | **Auditoría** de rutas | Una prueba recorre todas las URL del proyecto: las privadas exigen sesión, lo ajeno responde 404 y las acciones solo aceptan POST (405). Falla si aparece una ruta sin clasificar |
| Contrato entre plantillas y JavaScript (búsqueda en vivo, filtros, atajos) | **Escenarios de la interfaz** | Verifican los atributos `data-*` de los que depende el script y que todo funcione sin JavaScript (mejora progresiva) |
| Higiene de plantillas | **Regresión** sobre todas las plantillas | Ninguna plantilla puede dejar sintaxis de Django visible en el HTML (BUG-046 del Sprint 1) |
| Precisión del OCR por idioma (CA-13.4) | **Comando de medición** (`ocr_accuracy_report`) con pruebas propias | La precisión se mide con páginas reales, no con un proveedor simulado; el comando queda listo para el juego de páginas del PO |

## 3. Cobertura por historia de usuario

Todas las historias del sprint tienen al menos una prueba del happy path y otra de un flujo alternativo, como exige el documento maestro.

| HU | Pruebas | Happy path (ejemplo) | Flujo alternativo (ejemplo) |
|---|---:|---|---|
| HU-11 Visualizar páginas | 17 | La vista de una página muestra sus datos y la navegación | Las imágenes de otra cuenta responden 404, también por `/media/` |
| HU-12 Detectar regiones | 64 | Procesar una página la deja "Procesada" con sus regiones en orden de lectura | El servicio falla: la página queda en "Error" con "Reintentar" |
| HU-13 OCR | 17 | Cada región guarda su texto y su confianza | Texto en otro alfabeto o con baja confianza se marca "Revisar" |
| HU-14 Ver texto detectado | 10 | Vista dividida con la región y su texto enlazados | Página sin procesar: aviso y "Procesar página" |
| HU-15 Corregir texto | 13 | Corregir y guardar una región | Restaurar el texto del OCR; región vacía "sin texto que traducir" |
| HU-16 Traducción con IA | 38 | Traducir una página con el contexto completo | Falla la IA; no se pisan las traducciones aprobadas |
| HU-17 y HU-18 Revisar y editar | 20 | Editar y guardar una traducción | Editar una aprobada le quita la aprobación; traducción vacía |
| HU-19 Aprobar | 16 | Aprobar una región y pasar a la siguiente | Sin traducción no se puede aprobar; retirar la aprobación |
| HU-21 Biblioteca | 7 | Cada álbum tiene su tarjeta, del más reciente al más antiguo | Biblioteca vacía; álbumes de otra cuenta no aparecen |
| HU-26 Estado de los álbumes | 18 | El estado se deriva de las páginas; filtrar por estado | Filtro desconocido; resúmenes sin datos ajenos |
| HU-49 Portada | 9 | Subir y reemplazar la portada | Archivo que no es imagen; portada de un álbum ajeno |
| HU-50 Búsqueda | 17 | Coincidencia parcial sin mayúsculas ni tildes | Sin resultados; sin JavaScript; nunca álbumes ajenos |
| HU-69 Archivar | 16 | Archivar con "Deshacer" | Desarchivar; álbum ajeno 404 |
| Transversales | 16 | Auditoría de rutas, higiene de plantillas, recursos estáticos y sistema de diseño | — |

**Coherencia con los CP:** cada CP de la sección [Casos de prueba](#casos-de-prueba) nombra la clase o la prueba que lo verifica, y cada prueba cita en su docstring el CP o el CA que cubre. La matriz de trazabilidad está en [Casos de prueba › Trazabilidad](#trazabilidad-hu--ca--cp--prueba).

**Lo que no se automatiza:** las pruebas automáticas no sustituyen a las manuales. La calidad real del OCR y de la traducción con páginas reales, la claridad de la interfaz y la accesibilidad con lector de pantalla se verificaron a mano (sección de ejecución de los CP) y se evaluarán con usuarios en el [Protocolo de pruebas de usabilidad](#protocolo-de-pruebas-de-usabilidad).

**Huecos conocidos:**
- CP-50.2 (búsqueda con caracteres japoneses) solo tiene verificación manual.
- CP-13.4 (precisión mínima por idioma) espera el juego de páginas y los umbrales del PO.

## 4. Integración continua y cobertura

| Requisito del documento maestro | Cómo se cumple |
|---|---|
| Ejecutar las pruebas automáticas en cada pull request | El workflow `.github/workflows/quality.yml` corre en cada PR hacia `main`: Ruff, Black, `manage.py check`, las pruebas con cobertura y `pip-audit` |
| Evitar el merge si las pruebas fallan | La regla de `main` exige el check "Analisis estatico, pruebas y auditoria" en verde, una aprobación de otro integrante y los comentarios resueltos. No se puede empujar directamente a `main` |
| Llevar un control sobre el coverage | `coverage` con `fail_under = 90` en `pyproject.toml`: la CI falla si la cobertura baja del 90 %. El informe se publica en el resumen de cada ejecución y como artefacto HTML descargable (PR #64) |

Todos los PR fusionados en `main` durante el Sprint 2 (#53 a #70) pasaron la CI y tuvieron la aprobación de otro integrante.

## 5. Correcciones de lo detectado en el Sprint 1

| Detectado en el Sprint 1 | Herramienta | Corrección en el Sprint 2 |
|---|---|---|
| Vulnerabilidad conocida en Pillow | pip-audit | Actualización a Pillow 13 (PR #56) |
| DT-03: las imágenes se servían por `/media/` sin control de acceso | Revisión de seguridad | Las páginas y portadas se sirven por una vista que comprueba el propietario; `/media/` responde 404 a lo ajeno (HU-11, CP-11.4) |
| Ruff y Black | Ruff, Black | Sin hallazgos abiertos: el Quality Gate de cada etapa terminó 7/7 (evidencias en `docs/evidence/sprint-2/etapa-01` a `etapa-11`) |
| DT-04: cuatro advertencias de `check --deploy` sobre HTTPS | Django checks | Siguen abiertas a propósito: solo aplican al desplegar con HTTPS (ver [deudas](#deudas-técnicas-y-pendientes)) |

## 6. Cómo reproducir

```bash
pip install -r requirements-dev.txt
coverage run manage.py test
coverage report
```

O el Quality Gate completo, que guarda las evidencias: `SPRINT=2 bash scripts/quality_gate.sh NN`.

---

# Protocolo de pruebas de usabilidad

> Plan de las pruebas de usabilidad con usuarios finales. Según el documento maestro, en el Sprint 2 **solo se planean**; se ejecutan en el Sprint 3.

## 1. Objetivo

Validar que un traductor, sin ayuda, puede llevar una página de cómic desde la carga hasta la traducción aprobada en PaneLingo, y encontrar sus trabajos en la biblioteca, en tiempos razonables y sin errores graves.

**Antecedente (piloto del 14/10/2026).** En la clase, el equipo hizo una primera prueba guiada con el formulario del curso, con Tomás Sepúlveda como evaluador. Su objetivo fue *validar que el usuario sabe navegar a través de sus álbumes en el dashboard*: crear un álbum con título e idiomas, cargar al menos una imagen y abrir el menú de edición. Este protocolo amplía ese piloto al flujo completo del Sprint 2: OCR, corrección, traducción y aprobación.

## 2. Alcance

| Entra en la prueba | Queda fuera |
|---|---|
| Biblioteca: crear álbum, buscar, filtrar por estado y archivar | Registro e inicio de sesión (se dan hechos) |
| Carga de páginas | Recuperación de contraseña |
| Procesar una página (OCR) y revisar las regiones detectadas | Exportación e imagen traducida (Sprint 3) |
| Corregir el texto detectado | Eliminación de álbumes (Sprint 3) |
| Traducir con IA, editar y aprobar traducciones | Rendimiento con cientos de páginas |

## 3. Participantes

| Perfil | Cantidad | Cómo se consigue |
|---|---|---|
| Traductor profesional de cómic o manga (usuario objetivo) | 2 | El Product Owner y un colega suyo |
| Traductor aficionado o de *scanlation* | 2 | Comunidades de lectores conocidas por el equipo |
| Estudiante con conocimiento de inglés o japonés, sin experiencia en traducción | 1 | Compañeros de la universidad, de otro equipo |

Cinco participantes bastan para encontrar la mayoría de los problemas de usabilidad de un flujo (Nielsen). Ninguno puede haber usado PaneLingo antes, salvo el PO, cuyos resultados se analizan aparte.

## 4. Criterios de entrada y de salida

**Entrada** (condiciones para empezar):
- La versión de `main` del cierre del Sprint 2 corre con el OCR y la traducción reales, y la conexión es estable.
- Cada participante tiene una cuenta creada, con la sesión iniciada y la biblioteca vacía.
- El equipo tiene preparado el material: dos páginas de manga en japonés (una con texto a mano) y una página en inglés.
- El participante firmó el consentimiento para grabar la pantalla y el audio.

**Salida** (la prueba termina cuando):
- El participante completó las seis tareas, o las abandonó, o se agotó su tiempo máximo.
- Respondió el cuestionario posterior (SEQ por tarea y SUS al final) y la entrevista breve.
- El evaluador registró tiempos, errores y ayudas de cada tarea.

## 5. Tareas

Cada tarea se lee en voz alta y se entrega impresa. Están redactadas como objetivos del usuario, sin nombrar botones.

| # | Tarea (lo que se le dice al participante) | Objetivo real del usuario | Éxito | Tiempo máximo |
|---|---|---|---|---|
| T1 | "Vas a empezar a traducir el tomo 1 de un manga del japonés al español. Prepara el trabajo y sube estas dos páginas." | Organizar un trabajo nuevo | Álbum con título, idiomas JA → ES y las 2 páginas cargadas | 3 min |
| T2 | "Haz que la aplicación lea el texto de la primera página y dime qué partes crees que leyó mal." | Saber qué texto hay que revisar | Página procesada y el participante señala las regiones marcadas "Revisar" | 2 min |
| T3 | "La aplicación leyó mal uno de los globos. Corrígelo." | Dejar el texto de origen correcto | Región corregida y guardada | 2 min |
| T4 | "Pide una traducción automática de la página y cambia la traducción de un globo que no te convenza." | Obtener un borrador y ajustarlo | Página traducida y una traducción editada y guardada | 3 min |
| T5 | "Da por buena la traducción de toda la página." | Cerrar la página como versión final | Todas las regiones aprobadas y la página "Aprobada" | 3 min |
| T6 | "Ya terminaste otro trabajo y no quieres verlo en tu lista, pero tampoco perderlo. Después, encuéntralo de nuevo." | Ordenar la biblioteca | Álbum archivado y luego localizado en "Archivados" o por búsqueda | 2 min |

## 6. Hipótesis

Cada hipótesis parte de una decisión de diseño o de un supuesto del equipo.

| # | Hipótesis | Decisión o supuesto en que se basa | Tarea |
|---|---|---|---|
| H1 | El 80 % de los participantes crea el álbum y carga las páginas en menos de 3 minutos sin ayuda. | Modal de "Crear álbum" y zona de carga del mockup | T1 |
| H2 | Los participantes identifican las regiones por revisar sin explicación, gracias al borde discontinuo y la marca "!". | Las regiones dudosas no se señalan solo con color (HU-14) | T2 |
| H3 | Relacionar una región de la imagen con su texto (y viceversa) evita que se corrija el globo equivocado. | Resaltado cruzado imagen ↔ lista (CA-14.2) | T3 |
| H4 | La traducción con IA reduce el trabajo: los participantes editan menos de la mitad de las traducciones propuestas. | Supuesto del producto: la IA da un buen borrador (ADR-002) | T4 |
| H5 | "Aprobar y pasar a la siguiente" (y Ctrl+Enter) permite aprobar una página de 10 regiones en menos de 3 minutos. | Flujo de aprobación de HU-19, tomado del mockup | T5 |
| H6 | Los participantes entienden que archivar no borra el álbum. | Archivar sin confirmación y con "Deshacer" (HU-69) | T6 |

## 7. Preguntas de investigación

| # | Pregunta | Hipótesis | Cómo se responde |
|---|---|---|---|
| P1 | ¿El flujo de creación y carga es comprensible a la primera? | H1 | Éxito y tiempo de T1; errores de formulario |
| P2 | ¿Las señales de "Revisar" se entienden y se confía en ellas? | H2 | Regiones señaladas frente a regiones marcadas en T2; comentarios |
| P3 | ¿El espacio de trabajo dividido ayuda a corregir el texto correcto? | H3 | Errores (región equivocada) en T3 |
| P4 | ¿Qué tan útil es el borrador de la IA para un traductor? | H4 | Porcentaje de traducciones editadas en T4; SEQ; entrevista |
| P5 | ¿Aprobar es rápido o se vuelve repetitivo? | H5 | Tiempo por región en T5; uso del atajo |
| P6 | ¿Queda claro qué pasa con un álbum archivado? | H6 | Éxito de T6 y respuesta a "¿qué crees que pasó con el álbum?" |

## 8. Métricas y criterios de evaluación

| Métrica | Cómo se mide | Meta |
|---|---|---|
| Tasa de éxito por tarea | Tarea completada sin ayuda del evaluador | ≥ 80 % en cada tarea |
| Tiempo por tarea | Cronómetro desde que termina la lectura de la tarea hasta el éxito | Por debajo del tiempo máximo de la tabla de tareas |
| Errores | Acciones que se deshacen o llevan a un estado no deseado | ≤ 1 por tarea en promedio |
| Ayudas | Veces que el participante pide ayuda | ≤ 1 en toda la prueba |
| Facilidad percibida (SEQ) | "¿Qué tan fácil fue esta tarea?" del 1 al 7, tras cada tarea | Promedio ≥ 5,5 |
| Satisfacción general (SUS) | Cuestionario System Usability Scale de 10 preguntas al final | Puntaje ≥ 68 (promedio de la industria) |
| Edición de traducciones | Traducciones editadas / traducciones propuestas en T4 | < 50 % (H4) |

## 9. Procedimiento

| Paso | Duración | Qué se hace |
|---|---|---|
| 1. Bienvenida | 3 min | Se explica el objetivo: se evalúa la aplicación, no a la persona. Se firma el consentimiento y se inicia la grabación. |
| 2. Contexto | 2 min | Se presenta PaneLingo en una frase, sin mostrar la interfaz. |
| 3. Tareas | 15 min | El participante hace T1 a T6 pensando en voz alta; tras cada una responde la SEQ. |
| 4. Cuestionario | 3 min | SUS. |
| 5. Entrevista | 5 min | ¿Qué fue lo más difícil? ¿Qué cambiarías? ¿Usarías PaneLingo en tu trabajo? ¿Qué te faltó? |
| 6. Cierre | 2 min | Agradecimiento; se detiene la grabación. |

Duración total: unos 30 minutos por participante, en videollamada con pantalla compartida o de forma presencial.

## 10. Rol del evaluador e instrucciones

**Evaluador (moderador):** no interviene salvo que el participante pida ayuda de forma explícita; si la pide, se registra como ayuda. Se limita a observar, tomar notas y hacer las preguntas posteriores. No explica la interfaz ni sugiere caminos.

**Observador:** un segundo integrante registra en la hoja de registro el tiempo, los errores, las ayudas y las frases relevantes del participante.

**Instrucciones al participante (se leen al empezar):** "Vamos a pedirte seis tareas en una aplicación para traducir cómics. Ya tienes la sesión iniciada. Hazlas como lo harías en tu trabajo y di en voz alta lo que piensas. No hay respuestas incorrectas: si algo te cuesta, es un problema de la aplicación, no tuyo. Si te atascas, puedes pedir ayuda, pero intenta primero por tu cuenta."

## 11. Registro y análisis

- **Hoja de registro por participante:** por cada tarea, éxito (sí / con ayuda / no), tiempo, número de errores, SEQ y observaciones.
- **Análisis:** promedio y rango de cada métrica por tarea; lista de problemas encontrados con su gravedad (1 cosmético a 4 bloqueante) y el número de participantes que lo sufrieron.
- **Resultado:** cada problema de gravedad 3 o 4 se registra como bug o como HU en el backlog, enlazado a esta prueba.

## 12. Cronograma

| Actividad | Responsable | Sprint |
|---|---|---|
| Aprobar este protocolo con el PO | Scrum Master | 3 (primera semana) |
| Preparar cuentas, material y consentimiento | Equipo de desarrollo | 3 |
| Ejecutar las cinco sesiones | Moderador y observador por turnos | 3 |
| Analizar resultados y registrar problemas en el backlog | Equipo | 3 |

---

# Desarrollo MVP V2

**Objetivo del sprint:** que el traductor pueda extraer el texto de sus páginas con OCR, corregirlo, obtener una traducción asistida por IA y revisarla y aprobarla en un espacio de trabajo, y que pueda organizar su biblioteca por estado.

**Resultado:** objetivo cumplido. Las 14 historias entregadas están cerradas y el código está en `main` del [repositorio](https://github.com/RestrepoJuanP/PaneLingo).

## Cumplimiento funcional

| HU | Título | Entregado | PR |
|---|---|---|---|
| [HU-11](https://github.com/RestrepoJuanP/PaneLingo/issues/11) | Visualizar páginas de un álbum | Vista de cada página con sus datos, navegación anterior/siguiente (también con el teclado) y acceso a las imágenes solo para su propietario. | [#58](https://github.com/RestrepoJuanP/PaneLingo/pull/58), [#62](https://github.com/RestrepoJuanP/PaneLingo/pull/62) |
| [HU-12](https://github.com/RestrepoJuanP/PaneLingo/issues/12) | Detectar regiones de texto | "Procesar página" en segundo plano con Azure AI Vision Read; regiones en orden de lectura (derecha a izquierda en manga); estados, errores y "Reintentar". | [#54](https://github.com/RestrepoJuanP/PaneLingo/pull/54) |
| [HU-13](https://github.com/RestrepoJuanP/PaneLingo/issues/13) | Extraer texto mediante OCR | Texto y confianza por región; marca "Revisar" por baja confianza o por alfabeto distinto al del idioma; comando de medición de precisión. | [#57](https://github.com/RestrepoJuanP/PaneLingo/pull/57), [#62](https://github.com/RestrepoJuanP/PaneLingo/pull/62) |
| [HU-14](https://github.com/RestrepoJuanP/PaneLingo/issues/14) | Visualizar texto detectado | Espacio de trabajo dividido: imagen con regiones numeradas y lista de textos enlazadas entre sí, zoom, filtro "Por revisar" y uso completo con teclado. | [#59](https://github.com/RestrepoJuanP/PaneLingo/pull/59), [#62](https://github.com/RestrepoJuanP/PaneLingo/pull/62) |
| [HU-15](https://github.com/RestrepoJuanP/PaneLingo/issues/15) | Corregir texto detectado | Corrección por región, restaurar el texto del OCR, región vacía "sin texto que traducir" y aviso al salir con cambios sin guardar. | [#60](https://github.com/RestrepoJuanP/PaneLingo/pull/60), [#62](https://github.com/RestrepoJuanP/PaneLingo/pull/62) |
| [HU-16](https://github.com/RestrepoJuanP/PaneLingo/issues/16) | Generar traducción asistida por IA | "Traducir página" con Google Gemini, enviando el contexto de toda la página; sin selector de estilo; no pisa traducciones aprobadas; "Reintentar con IA" por región. | [#65](https://github.com/RestrepoJuanP/PaneLingo/pull/65) |
| [HU-17](https://github.com/RestrepoJuanP/PaneLingo/issues/17) | Revisar traducción generada | Origen y traducción lado a lado, recorrido de regiones y filtro "Sin aprobar". | [#66](https://github.com/RestrepoJuanP/PaneLingo/pull/66) |
| [HU-18](https://github.com/RestrepoJuanP/PaneLingo/issues/18) | Editar traducción generada | Edición y guardado por región; editar una traducción aprobada le quita la aprobación. | [#66](https://github.com/RestrepoJuanP/PaneLingo/pull/66) |
| [HU-19](https://github.com/RestrepoJuanP/PaneLingo/issues/19) | Aprobar traducción | "Aprobar y pasar a la siguiente" (Ctrl+Enter), retirar la aprobación y página "Aprobada" al aprobar todas sus regiones. | [#67](https://github.com/RestrepoJuanP/PaneLingo/pull/67) |
| [HU-21](https://github.com/RestrepoJuanP/PaneLingo/issues/21) | Visualizar álbumes | Biblioteca con tarjetas ordenadas por la última edición, estado vacío y acceso al detalle. | [#68](https://github.com/RestrepoJuanP/PaneLingo/pull/68) |
| [HU-26](https://github.com/RestrepoJuanP/PaneLingo/issues/26) | Identificar proyectos por estado | Estado derivado de las páginas (decisión del PO), filtros por estado con recuento, barra de progreso y resumen de la biblioteca como en el mockup. | [#61](https://github.com/RestrepoJuanP/PaneLingo/pull/61) |
| [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49) | Cambiar la portada del álbum | Subir una portada al crear o editar el álbum, y quitarla. | [#53](https://github.com/RestrepoJuanP/PaneLingo/pull/53) |
| [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50) | Buscar álbumes por título | Búsqueda sin mayúsculas ni tildes que filtra mientras se escribe, combinada con los filtros de estado. | [#53](https://github.com/RestrepoJuanP/PaneLingo/pull/53), [#55](https://github.com/RestrepoJuanP/PaneLingo/pull/55) |
| [HU-69](https://github.com/RestrepoJuanP/PaneLingo/issues/69) | Archivar álbum | Archivar y desarchivar con "Deshacer"; filtro "Archivados"; los archivados no cuentan en los resúmenes. | [#70](https://github.com/RestrepoJuanP/PaneLingo/pull/70) |

HU-26 estaba planificada para el Sprint 3 y se adelantó; HU-49, HU-50 y HU-69 surgieron de pedidos del PO durante el proyecto.

### Pantallas construidas o rediseñadas

Biblioteca con resumen, filtros por estado, búsqueda en vivo y archivados; detalle del álbum con progreso y filtro de páginas; espacio de trabajo de una página (imagen con regiones, zoom y panel de texto detectado y traducción); edición de álbum con portada. Todas siguen el mockup de Claude Design en español.

## Gestión técnica del desarrollo

| Práctica | Cómo se aplicó |
|---|---|
| GitHub Flow | Una rama por HU (`feature/HU-XX-…`), PR hacia `main` revisado por otro integrante y CI obligatoria |
| Commits | Conventional Commits con el ID de la HU, por ejemplo `feat(albums): HU-69 archive and unarchive albums` |
| Trazabilidad | Cada PR enlaza su HU con "Closes #N", lista los CA cubiertos y los CP verificados, y cierra el issue al fusionarse |
| Quality Gate | Siete pasos (Ruff, Black, verificación, Django checks, pruebas y pip-audit) al final de cada etapa, con evidencias en `docs/evidence/sprint-2/` |
| Decisiones de arquitectura | Registradas como ADR en el repositorio: [ADR-001](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-001-proveedor-ocr-y-tareas-asincronas.md) (OCR con Azure y tareas en segundo plano con Huey) y [ADR-002](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-002-traduccion-asistida-por-ia.md) (traducción con Google Gemini) |
| Secretos | Las claves de Azure y Gemini están solo en `.env`, fuera de Git |

## Deudas técnicas y pendientes

| Pendiente | Detalle | Destino |
|---|---|---|
| HU-49: portada desde una página | CA-49.1 (elegir una página del álbum como portada) y CA-49.5 (qué pasa al borrar esa página) no se implementaron | Sprint 3 |
| CP-13.4 | La precisión mínima del OCR por idioma necesita el juego de páginas y los umbrales del PO | Sprint 3, con el PO |
| [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) | Concordancia en el aviso de volver a procesar ("se perderá" / "se perderán") | Sprint 3 |
| HU-22 | Del estado de una página falta CA-22.2 y CA-22.3; CA-22.4 (filtro por estado en el detalle) ya está | Sprint 3 |
| CP-50.2 | La búsqueda con caracteres japoneses no tiene prueba automática propia | Sprint 3 |
| DT-04 | Las cuatro advertencias de HTTPS de `check --deploy` | Antes de desplegar |
| Imagen traducida y editable | El PO quiere exportar PNG con la traducción insertada y editarla sobre la imagen; el alcance del MVP lo excluía. Se propone la épica "Edición de imagen" | Decisión del PO para el Sprint 3 |

Siguen en el backlog del Sprint 3: [HU-20](https://github.com/RestrepoJuanP/PaneLingo/issues/20), [HU-22](https://github.com/RestrepoJuanP/PaneLingo/issues/22) a [HU-25](https://github.com/RestrepoJuanP/PaneLingo/issues/25), [HU-27](https://github.com/RestrepoJuanP/PaneLingo/issues/27) y [HU-28](https://github.com/RestrepoJuanP/PaneLingo/issues/28).

## Decisiones técnicas

- **OCR con Azure AI Vision Read** detrás de un adaptador, con un proveedor simulado para las pruebas (ADR-001).
- **Tareas en segundo plano con Huey** sobre SQLite: procesar y traducir no bloquean la página; el estado se consulta sin recargar.
- **Traducción con Google Gemini** (`gemini-3.5-flash-lite`, nivel gratuito) detrás de un adaptador, con la página completa como contexto y respuesta en JSON con esquema (ADR-002). Los modelos Flash completos se descartaron por su límite diario y sus errores de "alta demanda".
- **Estado del álbum derivado** de sus páginas, no declarado por el usuario (decisión del PO del 21/10/2026).
- **Archivar** es independiente del estado: se guarda aparte y no cambia la fecha de edición.

# Sustentación

## Review con el cliente

| Campo | Valor |
|---|---|
| Fecha | 21 de octubre de 2026 |
| Modalidad | Video de hasta 10 minutos, grabado en videollamada por todo el equipo |
| Entrega | Formulario del docente, hasta las 6 p. m. del 21 de octubre |
| Grabación | ⏳ Enlace por añadir |
| Acta | [Acta de la Review del Sprint 2](Acta-Review-Sprint-2) |

**Guion (tipo pitch):**
1. **Problema y objetivo del sprint:** el traductor pierde tiempo copiando texto de las imágenes y traduciendo globo a globo; en este sprint PaneLingo lee el texto y propone la traducción.
2. **Demo:** cargar una página → procesar con OCR → corregir una región marcada → traducir con IA → editar y aprobar → ver el álbum "En revisión" o "Completado" en la biblioteca, buscarlo y archivarlo.
3. **Calidad:** 491 pruebas automáticas, 97 % de cobertura y CI que bloquea la fusión.
4. **Deudas y pendientes:** los de la tabla anterior, en especial la imagen traducida y editable que pidió el PO.

## Para el profesor

| Área | Qué se presenta | Dónde está |
|---|---|---|
| Desarrollo de código | Demo de las 14 HU del Sprint 2 sobre `main` | [Desarrollo MVP V2](#desarrollo-mvp-v2) |
| Caso de negocio | Presupuesto pre-operación (COP 29 millones), operación (COP 1,1 millones fijos al mes y COP 3.600 variables por cliente), proyección del primer año y 12 riesgos con su matriz, RACI y mitigación | [Caso de negocio](#caso-de-negocio) |
| Protocolo de pruebas de usabilidad | Seis tareas, seis hipótesis, métricas (éxito, tiempo, errores, SEQ y SUS) y cinco participantes, para ejecutar en el Sprint 3 | [Protocolo de pruebas de usabilidad](#protocolo-de-pruebas-de-usabilidad) |
| Pruebas automáticas | Estrategia por tipo de prueba, cobertura por HU y demo técnica: `coverage run manage.py test` y la CI de un PR | [Pruebas automáticas de software](#pruebas-automáticas-de-software) |

## Ceremonias del sprint

Las actas y registros del Sprint 2 están indexados en el anexo [Ceremonias](Ceremonias) y en el repositorio, en [`docs/ceremonias/`](https://github.com/RestrepoJuanP/PaneLingo/tree/main/docs/ceremonias). Como en el Sprint 1, la coordinación diaria se hizo por el chat del equipo; el resumen está en el [registro de coordinación del Sprint 2](Registro-de-coordinación-Sprint-2).

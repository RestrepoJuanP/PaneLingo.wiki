> Anexo de [Sprint 3 › Desarrollo del producto final](Sprint-3#desarrollo-del-producto-final). Casos de prueba de las historias del Sprint 3, diseñados a partir de sus criterios de aceptación y ejecutados. Cada caso tiene al menos una prueba automática; las partes interactivas de CP-89.2, CP-89.3, CP-89.6 y CP-89.8 se ejecutaron además a mano el 11/11/2026. La trazabilidad HU → CA → CP → prueba está en [Pruebas automáticas del Sprint 3](Sprint-3-Pruebas-automáticas).

| Historia | Título | Casos |
|---|---|---:|
| [HU-20](#hu-20) | Eliminar álbum | 5 |
| [HU-22](#hu-22) | Consultar estado de una página | 4 |
| [HU-23](#hu-23) | Guardar el trabajo realizado | 5 |
| [HU-24](#hu-24) | Continuar un trabajo guardado | 4 |
| [HU-25](#hu-25) | Consultar progreso del álbum | 4 |
| [HU-27](#hu-27) | Exportar resultados de traducción | 4 |
| [HU-28](#hu-28) | Descargar resultados exportados | 4 |
| [HU-85](#hu-85) | Añadir una región de texto a mano | 7 |
| [HU-86](#hu-86) | Eliminar una región y marcarla «No traducir» | 6 |
| [HU-87](#hu-87) | Vista previa de la página traducida | 7 |
| [HU-88](#hu-88) | Limpiar el texto original de la página | 8 |
| [HU-89](#hu-89) | Maquetar la traducción sobre la imagen | 9 |
| [HU-90](#hu-90) | Exportar las páginas traducidas como PNG | 7 |
| [HU-91](#hu-91) | Limpiar con IA el texto que está sobre el dibujo (descartada) | — |
| **Total** | **13 historias entregadas y 1 descartada** | **74** |

<a id="hu-20"></a>

# HU-20 — Eliminar álbum

## Decisión funcional

La eliminación es permanente, sin papelera y sin pedir que se escriba el
título. CA-20.1 define el modal con los botones “Eliminar definitivamente” y
“Cancelar”, y CA-20.2 exige que el álbum y sus páginas se eliminen. Esta
decisión deja el archivado existente como la alternativa recuperable.

Como traductor, quiero eliminar un álbum que ya no necesito para mantener
organizada mi lista de proyectos.

### CP-20.1 — Ver la confirmación — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Sesión iniciada y álbum propio “Neon Yokai Bureau” con 24 páginas. |
| Pasos | Pulsar “Eliminar” en el detalle del álbum. |
| Resultado esperado | El modal identifica el álbum, avisa que se borrarán las 24 páginas y ofrece “Eliminar definitivamente” y “Cancelar”. |
| CA relacionado | CA-20.1 |
| Pruebas automáticas | `albums/tests/test_album_delete.py` › `test_confirmation_identifies_the_album_and_its_pages`, `test_detail_offers_an_accessible_confirmation_modal` |

### CP-20.2 — Confirmar la eliminación — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio con páginas, regiones, traducciones y archivos. |
| Pasos | Confirmar “Eliminar definitivamente”. |
| Resultado esperado | Se eliminan el álbum, sus datos y archivos; se vuelve a “Mis álbumes” y aparece el mensaje de confirmación. |
| CA relacionado | CA-20.2 |
| Prueba automática | `test_confirming_deletes_the_album_pages_regions_and_files` |

### CP-20.3 — Cancelar la eliminación — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Confirmación de eliminación abierta. |
| Pasos | Pulsar “Cancelar”, el velo o Escape. |
| Resultado esperado | No cambia ningún dato y el sistema de modal devuelve el foco al botón “Eliminar”. |
| CA relacionado | CA-20.3 |
| Prueba automática | `test_canceling_keeps_the_album_and_returns_to_the_trigger`; contrato genérico de modal en `static/js/app.js`. |

### CP-20.4 — Intentar eliminar un álbum ajeno — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Existe un álbum de otra cuenta. |
| Pasos | Abrir su confirmación o enviar un POST a su dirección de eliminación. |
| Resultado esperado | Ambas peticiones responden 404 y el álbum permanece intacto. |
| CA relacionado | CA-20.4 |
| Prueba automática | `test_a_foreign_album_returns_404_and_survives` |

### CP-20.5 — Abrir la dirección no elimina — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio existente. |
| Pasos | Realizar un GET a la dirección de eliminación. |
| Resultado esperado | Se muestra la confirmación y no se modifica el álbum, sus páginas ni sus archivos. |
| CA relacionado | CA-20.5 |
| Prueba automática | `test_a_get_never_deletes_the_album` |

### Seguridad y accesibilidad

- La vista usa `OwnedAlbumMixin`: una cuenta ajena recibe 404.
- El formulario POST exige CSRF y la ruta requiere sesión.
- El modal tiene nombre accesible, atrapa el foco, se cierra con Escape y lo
  devuelve al enlace que lo abrió mediante el sistema común de modales.
- La confirmación también existe como página privada sin JavaScript.

---

<a id="hu-22"></a>

# HU-22 — Consultar estado de una página

> Casos de prueba de HU-22 para el Sprint 3. Las transiciones reutilizan las
> pruebas de las historias que producen cada estado y el detalle del álbum
> añade las pruebas de presentación, filtrado y actualización automática.

Como traductor, quiero ver el estado de cada página para saber cuáles están
pendientes, en revisión o terminadas.

### CP-22.1 — Ver el estado de cada página — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio con páginas en estados diferentes. |
| Pasos | Abrir el detalle del álbum. |
| Resultado esperado | Cada página muestra un chip con su estado escrito y una variante visual semántica. |
| CA relacionado | CA-22.1 |
| Prueba automática | `albums/tests/test_library_progress.py` › `PageFilterTests::test_each_page_shows_its_status_as_text` |

### CP-22.2 — Transiciones de estado — Esquema con ejemplos

| Estado inicial | Evento | Estado final | Prueba automática |
|---|---|---|---|
| Pendiente | Iniciar procesamiento | Procesando | `test_processing.py` › `ProcessPageTests::test_the_page_moves_to_processing_and_the_task_is_queued` |
| Procesando | OCR fiable | Procesada | `test_processing.py` › `ProcessPageTests::test_finished_detection_leaves_the_page_processed` |
| Procesando | OCR con baja confianza | Necesita revisión | `test_processing.py` › `OcrTextTests::test_low_confidence_marks_the_region_and_the_page` |
| Procesada | Aprobar la última traducción | Aprobada | `test_translation_approval.py` › `PageApprovalTests::test_approving_the_last_region_approves_the_page` |
| Aprobada | Editar una traducción | Procesada | `test_translation_review.py` › `EditApprovedTests::test_the_page_stops_being_approved` |

CA relacionado: CA-22.2.

### CP-22.3 — Actualización automática — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Página propia en estado “Procesando” y detalle del álbum abierto. |
| Pasos | Esperar a que termine el procesamiento. |
| Resultado esperado | El chip y la barra se actualizan sin recarga manual y el cambio se anuncia mediante una región `aria-live="polite"`. Al terminar se detienen las consultas. |
| CA relacionado | CA-22.3 |
| Pruebas automáticas | `test_library_progress.py` › `PageStatusLiveTests`; `test_processing.py` › `LiveRefreshTests` |

### CP-22.4 — Filtrar páginas por estado — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum con páginas pendientes, procesadas y por revisar. |
| Pasos | Elegir “Por revisar”. |
| Resultado esperado | Solo aparecen las páginas que necesitan revisión y se conserva el recuento por estado. |
| CA relacionado | CA-22.4 |
| Pruebas automáticas | `test_library_progress.py` › `PageFilterTests::test_the_filter_shows_only_those_pages`, `test_the_progress_card_splits_the_pages` |

### Aislamiento y accesibilidad

- `test_processing.py` › `LiveRefreshTests::test_the_status_of_a_foreign_page_is_not_found` verifica que una página ajena responde 404.
- La ruta `albums:page_status` permanece clasificada como privada en `config/tests/test_route_access.py`.
- El texto del estado evita comunicarlo únicamente mediante color.

---

<a id="hu-23"></a>

# HU-23 — Guardar el trabajo realizado

## Decisión funcional

El autoguardado aplica tanto a la corrección del texto de origen como a la
traducción. Se ejecuta después de dos segundos sin escribir y al abandonar el
campo para cambiar de región.

Cada formulario envía la fecha de su última versión conocida. Si otra pestaña,
ventana o dispositivo ya guardó una versión más reciente, el servidor responde
con conflicto y **no sobrescribe** el texto guardado. El navegador conserva el
texto local pendiente y explica que la región cambió en otra pestaña.

## Casos de prueba

### CP-23.1 — Autoguardar el trabajo — Happy path

- **Dado** que el usuario está editando una corrección o traducción propia
- **Cuando** deja de escribir durante dos segundos o cambia de región
- **Entonces** el texto se guarda en la región correcta
- **Y** se muestra `Guardado` con la hora del guardado

### CP-23.2 — Fallo de conexión y recuperación

- **Dado** que hay cambios pendientes
- **Cuando** el autoguardado no puede comunicarse con el servidor
- **Entonces** el texto permanece en el campo
- **Y** se muestra `No se pudo guardar` junto con `Reintentar`
- **Y** al recuperar la conexión se vuelve a intentar automáticamente

### CP-23.3 — Cerrar con cambios pendientes

- **Dado** que el texto actual aún no se ha guardado
- **Cuando** el usuario intenta cerrar, recargar o salir de la página
- **Entonces** el navegador solicita confirmación

### CP-23.4 — Aislamiento y asociación

- **Dado** un cambio perteneciente a un usuario, álbum, página y región
- **Cuando** se autoguarda
- **Entonces** solo cambia esa región
- **Y** una región perteneciente a otra cuenta responde 404

### CP-23.5 — Edición concurrente

- **Dado** que dos pestañas cargaron la misma versión de una región
- **Y** la primera pestaña ya guardó un cambio
- **Cuando** la segunda intenta guardar su texto
- **Entonces** el servidor responde con conflicto
- **Y** no sobrescribe la versión de la primera pestaña
- **Y** la segunda conserva su texto local pendiente

---

<a id="hu-24"></a>

# HU-24 — Continuar un trabajo guardado

## Decisión funcional

El botón **Continuar** aparece en las tarjetas de álbumes activos que tienen
páginas y trabajo pendiente: estados **En progreso** o **En revisión**. No se
muestra en álbumes vacíos, completados ni archivados.

El último punto se deriva de la actividad manual persistida en las regiones:
correcciones del texto de origen, traducciones editadas y aprobaciones. Una
propuesta generada automáticamente no cuenta como trabajo manual. El enlace
incluye un ancla `#region-N`, por lo que la página se abre con esa región
seleccionada.

Como traductor, quiero retomar un proyecto guardado para seguir la traducción
desde donde la dejé.

### CP-24.1 — Retomar desde el último punto — Happy path

| Campo | Descripción |
|---|---|
| Precondición | El último cambio manual del álbum fue en la región 3 de la página 7. |
| Pasos | Pulsar **Continuar** en la tarjeta del álbum. |
| Resultado esperado | Se abre la página 7 con la región 3 seleccionada. |
| CA relacionado | CA-24.1 |
| Prueba automática | `ResumeLastPointTests::test_continue_opens_the_last_page_and_region` |

### CP-24.2 — Recuperar en otro dispositivo

| Campo | Descripción |
|---|---|
| Precondición | El usuario guardó texto, traducción y estado en una sesión anterior. |
| Pasos | Iniciar una sesión nueva y abrir la biblioteca. |
| Resultado esperado | Se recuperan los mismos datos y el mismo enlace para continuar; otra cuenta no puede verlos. |
| CA relacionado | CA-24.2 |
| Pruebas automáticas | `ResumeAcrossSessionsTests`, `ResumeAccessTests` |

### CP-24.3 — Álbum sin trabajo previo — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | El álbum tiene páginas, pero ninguna actividad manual guardada. |
| Pasos | Pulsar **Continuar**. |
| Resultado esperado | Se abre la primera página que no está aprobada. |
| CA relacionado | CA-24.3 |
| Prueba automática | `ResumeFallbackTests::test_album_without_previous_work_opens_first_unapproved_page` |

### CP-24.4 — El último punto ya no existe — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Se eliminó la página que contenía el único punto trabajado. |
| Pasos | Pulsar **Continuar**. |
| Resultado esperado | Se abre la primera página no aprobada, sin errores. |
| CA relacionado | CA-24.4 |
| Prueba automática | `ResumeFallbackTests::test_deleted_last_page_falls_back_without_errors` |

---

<a id="hu-25"></a>

# HU-25 — Consultar progreso del álbum

## Decisión funcional

El progreso se mide por **páginas aprobadas**. Aunque el issue conserva una
pregunta abierta sobre páginas frente a regiones, CA-25.1 y CA-25.2 fijan la
unidad mediante los ejemplos “8 de 24 páginas aprobadas (33 %)” y “9 de 24
páginas aprobadas (38 %)”. Las regiones no ponderan el porcentaje.

Como traductor, quiero ver el progreso de cada álbum para saber cuánto trabajo
me falta.

### CP-25.1 — Ver el progreso — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio con 24 páginas, ocho aprobadas. |
| Pasos | Abrir “Mis álbumes” y luego el detalle del álbum. |
| Resultado esperado | Ambas pantallas muestran una barra con “8 de 24 páginas aprobadas (33 %)”. |
| CA relacionado | CA-25.1 |
| Prueba automática | `albums/tests/test_library_progress.py` › `AlbumApprovalProgressTests::test_library_and_detail_show_approved_page_progress` |

### CP-25.2 — Actualizar el progreso — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum con 24 páginas, ocho aprobadas. |
| Pasos | Aprobar una página adicional y volver a consultar el álbum. |
| Resultado esperado | El progreso muestra “9 de 24 páginas aprobadas (38 %)”. |
| CA relacionado | CA-25.2 |
| Prueba automática | `AlbumApprovalProgressTests::test_progress_changes_when_one_more_page_is_approved` |

### CP-25.3 — Desglosar por estado — Happy Path

| Campo | Descripción |
|---|---|
| Precondición | Álbum con páginas en diferentes estados. |
| Pasos | Abrir el detalle del álbum. |
| Resultado esperado | Se muestran las cantidades de pendientes, en proceso, en revisión y aprobadas. Las páginas con error cuentan como pendientes y las procesadas todavía no aprobadas cuentan como en revisión. |
| CA relacionado | CA-25.3 |
| Prueba automática | `AlbumApprovalProgressTests::test_detail_breaks_pages_down_into_four_states` |

### CP-25.4 — Álbum sin páginas — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio sin páginas. |
| Pasos | Abrir “Mis álbumes” y el detalle del álbum. |
| Resultado esperado | Se muestra “Sin páginas” y no “0 %”. |
| CA relacionado | CA-25.4 |
| Prueba automática | `AlbumApprovalProgressTests::test_album_without_pages_says_so_instead_of_showing_zero_percent` |

### Accesibilidad y aislamiento

- La barra usa `role="progressbar"`, `aria-valuenow`, límites de 0 a 100 y
  `aria-valuetext` con la fracción completa.
- El cálculo se realiza sobre los álbumes ya filtrados por propietario en la
  biblioteca y en `OwnedAlbumMixin`; no se expone información de otras cuentas.

---

<a id="hu-27"></a>

# HU-27 — Exportar resultados de traducción

## Decisión de alcance

HU-27 exporta **texto estructurado en DOCX**. El documento sigue el flujo
actual del PO: organiza por página y región el texto de origen y su
traducción aprobada.

**Segundo formato (HU-90).** La épica EP-08 Edición de imagen (RF-15,
[ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md)) añadió a la misma pantalla un
segundo formato: **«Páginas traducidas (PNG en un ZIP)»**, con cada página
limpia y con la traducción maquetada. El usuario elige el formato antes de
confirmar; el DOCX se genera exactamente igual que antes. Ambos formatos
comparten la tarea en segundo plano, la instantánea inmutable y el historial.
Los casos del formato PNG están en [CP de HU-90](#hu-90).

La exportación conserva una instantánea del contenido aprobado al confirmar.
Así, el usuario puede seguir trabajando mientras Huey prepara el archivo sin
que una edición posterior cambie silenciosamente ese DOCX.

Como traductor, quiero exportar los resultados de un álbum para utilizarlos
fuera de PaneLingo.

### CP-27.1 — Exportar traducciones aprobadas a DOCX — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio con traducciones aprobadas. |
| Pasos | Abrir **Revisión y exportación** y pulsar **Exportar DOCX**. |
| Resultado esperado | Se prepara un DOCX que incluye título e idiomas y, para cada región aprobada, página, orden de lectura, tipo, texto de origen y traducción. Desde HU-90 se elige primero el formato; con «Documento de texto (DOCX)» el resultado es el mismo (CP-90.1). |
| CA relacionado | CA-27.1 |
| Pruebas automáticas | `ExportDocumentTests` |

### CP-27.2 — Hay regiones sin aprobar — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | El álbum tiene traducciones aprobadas y pendientes. |
| Pasos | Abrir la pantalla de exportación y confirmar. |
| Resultado esperado | Se informa cuántas regiones no se incluirán y el servidor exige confirmación; el DOCX contiene solo las aprobadas. |
| CA relacionado | CA-27.2 |
| Pruebas automáticas | `UnapprovedRegionsTests` |

### CP-27.3 — No hay nada aprobado — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Ninguna región tiene traducción aprobada. |
| Pasos | Abrir la pantalla o manipular un POST de exportación. |
| Resultado esperado | La acción está deshabilitada, se explica el motivo y no se crea un archivo vacío. |
| CA relacionado | CA-27.3 |
| Pruebas automáticas | `NothingApprovedTests` |

### CP-27.4 — Preparación en segundo plano

| Campo | Descripción |
|---|---|
| Precondición | Hay al menos una traducción aprobada. |
| Pasos | Confirmar la exportación. |
| Resultado esperado | Se muestra **Preparando exportación…**, el usuario puede seguir trabajando y el estado se actualiza automáticamente a listo o error. Dos pulsaciones no encolan dos tareas. |
| CA relacionado | CA-27.4 |
| Pruebas automáticas | `BackgroundExportTests` |

## Seguridad y almacenamiento

- Las pantallas y el estado filtran por `album__owner`; otra cuenta recibe 404.
- El DOCX se guarda bajo `media/albums/user_<id>/album_<id>/exports/`, pero
  su dirección no se publica ni se sirve directamente.
- Al eliminar el álbum, su archivo exportado también se elimina.
- HU-28 añadió la respuesta de descarga autenticada y el nombre entregado al
  navegador.
- El ZIP de PNG de HU-90 se guarda en la misma carpeta privada y sigue las
  mismas reglas.

---

<a id="hu-28"></a>

# HU-28 — Descargar resultados exportados

## Decisión de alcance

PaneLingo conserva el historial completo de exportaciones y no las elimina por
caducidad. Cada descarga entrega el archivo inmutable que preparó HU-27; nunca
lo regenera con el estado actual del álbum.

**Segundo formato (HU-90).** Desde HU-90 el historial puede tener dos
formatos: el DOCX y el ZIP de páginas PNG. La misma vista descarga los dos;
`export_download_name` elige la extensión según `AlbumExport.format`. El
nombre del DOCX no cambia y el del ZIP es `{álbum}_{idioma}_{fecha}_png.zip`
([ADR-003, P3](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md)). El historial muestra el
formato de cada exportación y el aislamiento del ZIP lo verifica CP-90.7.

Como traductor, quiero descargar el archivo que genera la exportación para
conservar una copia de mi trabajo.

### CP-28.1 — Descargar una exportación terminada — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Una exportación propia terminó correctamente. |
| Pasos | Abrir **Revisión y exportación** y pulsar **Descargar**. |
| Resultado esperado | Se entrega exactamente el archivo guardado (DOCX o, desde HU-90, ZIP de PNG). El nombre incluye el título del álbum, el idioma de destino y la fecha; el del ZIP termina en `_png.zip`. Las exportaciones anteriores siguen disponibles en el historial. |
| CA relacionado | CA-28.1 |
| Pruebas automáticas | `FinishedExportDownloadTests` |

### CP-28.2 — No hay exportación disponible — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | El álbum no tiene una exportación terminada o el archivo ya no existe. |
| Pasos | Abrir la pantalla o solicitar directamente una dirección de descarga. |
| Resultado esperado | No se ofrece **Descargar** y la dirección inexistente responde 404. |
| CA relacionado | CA-28.2 |
| Pruebas automáticas | `UnavailableExportTests` |

### CP-28.3 — Solo el propietario puede descargar

| Campo | Descripción |
|---|---|
| Precondición | Existe una exportación de otra cuenta. |
| Pasos | Solicitar su descarga con otra sesión o sin sesión. |
| Resultado esperado | Se responde 404, sin redirección ni entrega del archivo. |
| CA relacionado | CA-28.3 |
| Pruebas automáticas | `ExportDownloadAccessTests` |

### CP-28.4 — La exportación todavía se está preparando

| Campo | Descripción |
|---|---|
| Precondición | La exportación se encuentra en estado **Preparando**. |
| Pasos | Abrir la pantalla o manipular directamente la dirección de descarga. |
| Resultado esperado | No aparece **Descargar** y la dirección responde 404 hasta que la tarea termine. |
| CA relacionado | CA-28.4 |
| Pruebas automáticas | `UnavailableExportTests` |

## Seguridad

- La vista hereda de `PrivateViewMixin`, filtra por `album__owner` y exige que
  el estado sea `ready`.
- CA-28.3 especializa el comportamiento anónimo: responde 404 en vez de llevar
  al inicio de sesión, para no confirmar que existe el identificador.
- El archivo se abre desde el almacenamiento privado y se envía como adjunto;
  nunca se publica su dirección de `media/`.

---

<a id="hu-85"></a>

# HU-85 — Añadir una región de texto a mano

## Decisión funcional

Una región añadida manualmente guarda su caja en píxeles de la imagen
original y utiliza el mismo proveedor OCR que el procesamiento completo. El
servidor valida la caja, lee únicamente el recorte y recalcula el orden de
lectura de todas las regiones.

La interacción con puntero es una mejora progresiva: el formulario de
coordenadas permite realizar la misma operación sin ratón. El ADR-003 se usa
como base provisional y conserva pendiente la aprobación formal del PO.

Como traductor, quiero marcar una zona donde el OCR no detectó texto para que
también pueda corregirse, traducirse y aprobarse.

### CP-85.1 — Dibujar una región y leer su texto — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Página propia procesada con regiones existentes. |
| Pasos | Pulsar “Añadir región” y dibujar una caja de al menos 16 × 16 px. |
| Resultado esperado | Se ejecuta OCR sobre el recorte, se crea una región “Añadida a mano”, se determina su tipo y se renumera el orden de lectura. |
| CA relacionado | CA-85.1 |
| Pruebas automáticas | `ManualRegionTests::test_drawn_region_is_read_marked_and_inserted_in_reading_order`, `test_ocr_crop_is_padded_to_the_provider_minimum` |

### CP-85.2 — El OCR no encuentra texto — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | El recorte no contiene texto reconocible. |
| Pasos | Añadir la región. |
| Resultado esperado | La región se crea vacía, queda por revisar, se muestra el aviso y el campo de texto recibe el foco. Si falla el proveedor, no se crea nada y se puede reintentar. |
| CA relacionado | CA-85.2 |
| Pruebas automáticas | `test_empty_ocr_result_creates_an_editable_region_with_the_warning`, `test_provider_failure_keeps_the_page_unchanged_and_can_be_retried` |

### CP-85.3 — Caja inválida — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Página propia procesada. |
| Pasos | Enviar una caja de 10 × 10 px o una que sale de la imagen. |
| Resultado esperado | El servidor muestra un error asociado al formulario y no crea ninguna región. |
| CA relacionado | CA-85.3 |
| Prueba automática | `test_too_small_and_outside_boxes_are_rejected_by_the_server` |

### CP-85.4 — Cancelar el dibujo — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Modo “Añadir región” activo. |
| Pasos | Pulsar Escape, “Cancelar” o volver a pulsar la herramienta. |
| Resultado esperado | El modo termina, el rectángulo provisional desaparece y no se envía el formulario. |
| CA relacionado | CA-85.4 |
| Prueba automática | `test_pointer_mode_can_be_cancelled_and_reports_a_small_box` |

### CP-85.5 — Usar el flujo existente — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Página aprobada. |
| Pasos | Añadir, corregir, traducir y aprobar una región manual. |
| Resultado esperado | La página deja de estar aprobada al añadirla y vuelve a aprobarse cuando termina el flujo de la región nueva. |
| CA relacionado | CA-85.5 |
| Prueba automática | `test_new_region_reopens_an_approved_page_and_uses_existing_workflow` |

### CP-85.6 — Crear mediante el formulario — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Uso exclusivo de teclado. |
| Pasos | Escribir x, y, ancho y alto y pulsar “Añadir y leer”. |
| Resultado esperado | Se crea exactamente la misma región que con el dibujo y cada control tiene una etiqueta asociada. |
| CA relacionado | CA-85.6 |
| Prueba automática | `test_coordinate_form_is_labelled_and_creates_the_same_region` |

### CP-85.7 — Solo páginas propias — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Existe una página de otra cuenta. |
| Pasos | Enviar el POST de creación con su identificador. |
| Resultado esperado | La respuesta es 404 y no se crea ninguna región. Un GET a la ruta de acción responde 405. |
| CA relacionado | CA-85.7 |
| Pruebas automáticas | `test_foreign_page_returns_not_found_and_creates_nothing`, `test_get_does_not_create_a_region` |

## Seguridad y accesibilidad

- La vista usa `private_view`, acepta solo POST y busca la página por
  `album__owner`.
- Las coordenadas se validan otra vez en el servidor.
- El formulario mantiene etiquetas, errores asociados y foco visible.
- El modo de dibujo se cancela con Escape y comunica su estado mediante una
  región `aria-live="polite"`.
- La interfaz sigue siendo operable con teclado mediante el formulario de
  coordenadas.

---

<a id="hu-86"></a>

# HU-86 — Eliminar una región y marcarla «No traducir»

## Trazabilidad

| CP | Criterio | Prueba automática |
|---|---|---|
| CP-86.1 | Eliminar un falso positivo y renumerar | `DeleteRegionTests.test_delete_removes_the_region_and_renumbers_the_following_ones` |
| CP-86.2 | Deshacer conserva todos los datos | `DeleteRegionTests.test_undo_restores_every_edit_and_the_original_reading_order` |
| CP-86.3 | «No traducir» excluye de IA, aprobación y exportación | `SkipTranslationTests.test_skipped_region_keeps_source_and_is_excluded_from_every_flow` |
| CP-86.4 | Volver a traducir deja la región pendiente | `SkipTranslationTests.test_enable_translation_returns_an_empty_pending_region` |
| CP-86.5 | Vaciar texto y conservar original son decisiones distintas | `SkipTranslationTests.test_empty_text_and_skip_translation_remain_distinct_decisions` |
| CP-86.6 | Una región ajena responde 404 | `RegionManagementAccessTests.test_foreign_region_actions_return_not_found_without_changes` |

## Notas de implementación

- La región eliminada se guarda en la sesión con texto OCR, corrección,
  traducción, fechas, estado, coordenadas y orden de lectura.
- La instantánea incluye una huella del estado posterior de la página. Cualquier
  cambio antes de pulsar «Deshacer» invalida la restauración para no sobrescribir
  trabajo nuevo.
- `skip_translation` es distinto de una corrección vacía: el primero conserva
  el dibujo original; la segunda indica que la zona deberá limpiarse sin escribir
  traducción.
- Las cuatro acciones son `POST`, usan CSRF y verifican al propietario de la
  página; los objetos de otra cuenta responden 404.

---

<a id="hu-87"></a>

# HU-87 — Vista previa de la página traducida

## Trazabilidad

| CP | Criterio | Prueba automática |
|---|---|---|
| CP-87.1 | Alternar «Original / Traducida» y recordar elección | `TranslatedPreviewTests.test_original_and_translated_selector_controls_the_decorative_layer` |
| CP-87.2 | Ajustar texto, respetar 8 px y avisar desborde | `FitTextTests` y `TranslatedPreviewTests.test_long_and_impossible_text_are_reflowed_or_warned` |
| CP-87.3 | Comic Neue regular/cursiva y caracteres españoles | `TranslatedPreviewTests.test_dialogue_and_narration_use_local_comic_neue_variants` |
| CP-87.4 | Actualizar tras autoguardado sin recargar | `TranslatedPreviewTests.test_translation_autosave_returns_and_renders_a_new_preview` |
| CP-87.5 | Diferenciar sin traducir de «No traducir» | `TranslatedPreviewTests.test_untranslated_uses_source_and_skipped_region_has_no_overlay` |
| CP-87.6 | Escalar con −, + y Ajustar | `TranslatedPreviewTests.test_preview_font_uses_container_units_and_shares_the_zoom_target` |
| CP-87.7 | Selector por teclado y capa decorativa | `TranslatedPreviewTests.test_selector_is_keyboard_operable_and_preview_is_not_announced_twice` |

## Fuentes

- Comic Neue Regular, Bold e Italic desde Google Fonts.
- Bangers Regular queda disponible para onomatopeyas de la maquetación.
- Ambas familias incluyen su aviso SIL Open Font License 1.1 en
  `static/fonts/`.

---

<a id="hu-88"></a>

# HU-88 — Limpiar el texto original de la página

## Decisión aplicada

La limpieza se mide y ejecuta por región. Se conserva siempre la imagen
original y se genera una capa PNG privada e independiente. La implementación
sigue ADR-003 aunque su aprobación formal siga pendiente; esta excepción fue
autorizada para no bloquear la historia.

Las constantes del algoritmo están centralizadas en `albums/cleaning.py`:

- `RING_WIDTH = 3`
- `COLOR_TOLERANCE = 24`
- `UNIFORM_RATIO = 0.85`
- ampliación de la caja: 2 px por lado

La validación automática usa imágenes sintéticas reproducibles. Queda como
validación manual pendiente probar tres páginas reales elegidas por Producto.

## Casos de prueba

### CP-88.1 — Limpiar una página — Happy path

1. Dada una página procesada con ocho regiones sobre fondos uniformes.
2. Cuando el traductor pulsa «Limpiar página».
3. Entonces se encola `clean_page_task`, se muestra «Limpiando la página…» y
   cada región queda rellena con su color de fondo.
4. Y la imagen original y los trazos externos permanecen iguales.

Automatización: `PageCleaningTests.test_eight_uniform_regions_are_filled_without_touching_original`
y `test_cleaning_is_queued_and_shown_as_in_progress`.

### CP-88.2 — Fondo no uniforme

1. Dada una región cuyo anillo no alcanza 85 % de píxeles similares.
2. Cuando se limpia la página.
3. Entonces la región queda sin modificar, con estado «Limpieza manual» y el
   resumen indica cuántas regiones requieren limpieza manual o con IA.

Automatización: `test_non_uniform_region_is_left_for_manual_cleaning`.

### CP-88.3 — Región marcada «No traducir»

1. Dada una región excluida de traducción.
2. Cuando se limpia la página.
3. Entonces sus píxeles se conservan y su estado de limpieza es `kept`.

Automatización: `test_skipped_region_remains_identical`.

### CP-88.4 — Comparar las tres vistas

1. Dada una página con capa limpia.
2. Cuando se abre el workspace.
3. Entonces aparecen «Original», «Limpia» y «Traducida»; la vista limpia no
   muestra cajas y la traducida compone el texto sobre la capa limpia.

Automatización: `test_workspace_offers_original_clean_and_translated_views`.

### CP-88.5 — Restaurar una región

1. Dada una región ya rellenada.
2. Cuando se pulsa «Restaurar original».
3. Entonces solo esa caja vuelve a los píxeles originales y queda «Sin limpiar».

Automatización: `test_restore_puts_back_original_pixels_and_pending_status`.

### CP-88.6 — Fallo de limpieza

1. Dado un error al construir la capa limpia.
2. Cuando termina la tarea.
3. Entonces se conserva el original, se muestra el error y se ofrece reintentar.

Automatización: `test_failure_keeps_original_and_offers_retry`.

### CP-88.7 — Cambios posteriores de regiones

1. Dada una página limpia.
2. Cuando se añade, elimina o cambia «No traducir» en una región.
3. Entonces se actualizan solo los píxeles de esa región, sin rehacer la página.

Automatización: `test_region_actions_update_only_their_area` y
`test_new_region_is_cleaned_without_rebuilding_the_page`.

### CP-88.8 — Aislamiento por propietario

1. Dada una página que pertenece a otra cuenta.
2. Cuando se solicita limpiar, descargar su capa limpia o restaurar una región.
3. Entonces las tres operaciones responden 404.

Automatización: `test_foreign_cleaning_resources_and_actions_return_not_found`.

---

<a id="hu-89"></a>

# HU-89 — Maquetar la traducción sobre la imagen

## Decisión de alcance

La maquetación se calcula **una sola vez, en el servidor**
(`albums/typesetting.py`, `layout_for_region`). El editor solo pinta las
líneas, el tamaño y la caja que devuelve el servidor, y la exportación PNG
de HU-90 dibuja con la misma función (`render_page`). Las coordenadas se
guardan en píxeles de la imagen original. Las decisiones están en
[ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md) (P1, P2, P6, P7 y P8); su
aprobación formal por el PO sigue pendiente.

La pestaña **Maquetación** se abre con `?paso=maquetacion` en el espacio de
trabajo de la página y solo está disponible cuando la página tiene imagen
limpia (HU-88) y regiones de texto.

Las pruebas automáticas cubren todo lo que decide el servidor. La
interacción con ratón y teclado ocurre en JavaScript, que el cliente de
pruebas de Django no ejecuta: esas partes se verifican a mano con el
procedimiento de cada caso y se registran en la sección
[Resultado de la ejecución manual](#resultado-de-la-ejecución-manual).

Como traductor, quiero ajustar cada texto traducido directamente sobre la
página (su posición, tamaño, fuente y alineación) para que la página final
se vea como un cómic editado profesionalmente.

Issue: [#89](https://github.com/RestrepoJuanP/PaneLingo/issues/89)

**Antecedentes comunes:** sesión iniciada; una página propia limpia, con sus
traducciones aprobadas, abierta en la pestaña **Maquetación**.

### CP-89.1 — Maquetación automática de partida — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Página limpia con traducciones aprobadas y sin maquetación guardada. |
| Pasos | Abrir la pestaña **Maquetación**. |
| Resultado esperado | Cada traducción aparece sobre la imagen limpia, dentro de la caja de su región del OCR, ajustada con `fit_text` y con la fuente por defecto de su tipo (Comic Neue regular en diálogo, cursiva en narración). Las líneas y el tamaño los emite el servidor. |
| CA relacionado | CA-89.1 |
| Pruebas automáticas | `albums/tests/test_typesetting_editor.py::LayoutAlgorithmTests::test_default_layout_uses_the_ocr_box_and_the_kind_font`, `albums/tests/test_typesetting_workspace.py::InitialLayoutTests::test_each_region_carries_the_server_lines_and_size`, `albums/tests/test_typesetting_workspace.py::InitialLayoutTests::test_the_editor_starts_from_the_cleaned_image` |
| Estado | Cubierto por prueba automática |

### CP-89.2 — Seleccionar un texto — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Pestaña **Maquetación** abierta con al menos dos textos. |
| Pasos | Hacer clic en el texto de la región 2. Después, recargar y llegar al mismo texto solo con `Tab`. |
| Resultado esperado | El texto queda seleccionado con un marco y tiradores en las cuatro esquinas, y el panel lateral muestra fuente, tamaño (automático o fijo), alineación, color y texto. Cada caja es enfocable, con `role="button"` y el nombre «Región N, texto: …». |
| CA relacionado | CA-89.2 |
| Prueba automática | `albums/tests/test_typesetting_workspace.py::EditorMarkupTests::test_each_box_carries_urls_versions_and_an_accessible_name` (marcado accesible de cada caja) |
| Parte manual | **Selección con clic y con `Tab`, marco, tiradores y panel.** Procedimiento: (1) con el ratón, pulsar el texto de la región 2 y comprobar marco, cuatro tiradores y los valores del panel; (2) recargar, pulsar `Tab` hasta llegar a la región 2, comprobar que el foco es visible y que `Espacio` la selecciona; (3) con un lector de pantalla, comprobar que se anuncia «Región 2, texto: …». |
| Estado | Marcado cubierto por prueba automática; interacción verificada a mano el 11/11/2026 (ver [Resultado de la ejecución manual](#resultado-de-la-ejecución-manual)) |

### CP-89.3 — Mover y cambiar el tamaño de la caja — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Un texto seleccionado. |
| Pasos | Arrastrar el texto y uno de sus tiradores. Después, con el foco en la caja, usar las flechas, `Mayús` + flechas y `Alt` + flechas. Intentar llevar la caja fuera de la imagen. |
| Resultado esperado | La caja se mueve o cambia de tamaño y el texto se vuelve a ajustar. Las flechas mueven 1 px de la imagen, `Mayús` + flechas 10 px y `Alt` + flechas cambian el tamaño. La caja no sale de los bordes de la imagen: el servidor rechaza una caja que se sale y acepta una que llega justo al borde. |
| CA relacionado | CA-89.3 |
| Pruebas automáticas | `albums/tests/test_typesetting_editor.py::LayoutStyleTests::test_a_box_outside_the_image_is_rejected`, `albums/tests/test_typesetting_editor.py::LayoutStyleTests::test_a_box_touching_the_edges_is_accepted` |
| Parte manual | **Arrastre, tiradores y teclado.** Procedimiento: (1) arrastrar la caja y soltarla; comprobar que el texto se reajusta y que la barra pasa por «Guardando…» y después muestra el mensaje de guardado; (2) arrastrar el tirador inferior derecho y comprobar el reajuste; (3) con el foco en la caja, pulsar `→` una vez y `Mayús` + `→` una vez y comprobar en el panel que la posición cambia 1 y 10 px; (4) pulsar `Alt` + `↓` y comprobar que crece el alto; (5) arrastrar la caja contra cada borde y comprobar que no sale de la imagen. |
| Estado | Límites cubiertos por prueba automática; interacción verificada a mano el 11/11/2026 (ver [Resultado de la ejecución manual](#resultado-de-la-ejecución-manual)) |

### CP-89.4 — Cambiar el estilo — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Un texto seleccionado. |
| Pasos | En el panel, elegir «Bangers», tamaño fijo 28 px, alineación izquierda y color `#FFFFFF`. Después, volver a «Tamaño automático». |
| Resultado esperado | El texto se ve con ese estilo sobre la imagen y el servidor lo guarda y lo devuelve recalculado. «Tamaño automático» vuelve al ajuste de `fit_text`. Un valor inválido (fuente fuera del registro, tamaño fuera de 8–200, color sin formato `#RRGGBB`) responde 400 con su campo y no guarda nada. |
| CA relacionado | CA-89.4 |
| Pruebas automáticas | `albums/tests/test_typesetting_editor.py::LayoutStyleTests::test_the_panel_style_of_the_scenario_is_applied`, `albums/tests/test_typesetting_editor.py::LayoutStyleTests::test_each_valid_style_is_saved`, `albums/tests/test_typesetting_editor.py::LayoutStyleTests::test_each_invalid_value_is_rejected_and_nothing_changes`, `albums/tests/test_typesetting_editor.py::RenderPageTests::test_left_and_right_alignment_are_drawn_where_they_belong` (la alineación izquierda y derecha se dibuja donde corresponde, ±2 px) |
| Estado | Cubierto por prueba automática |

### CP-89.5 — Editar el texto sobre la imagen — Happy path

| Campo | Descripción |
|---|---|
| Precondición | La región 2 tiene la traducción aprobada. |
| Pasos | Hacer doble clic en el texto (o pulsar `Enter` con él seleccionado), cambiarlo y pulsar `Ctrl+Enter`. |
| Resultado esperado | El texto se guarda como la traducción de la región (el mismo dato que edita HU-18), la lista de regiones muestra el texto nuevo y la región vuelve a «Editada» (CA-18.2). |
| CA relacionado | CA-89.5 |
| Prueba automática | `albums/tests/test_typesetting_editor.py::TranslationEditTests::test_editing_updates_the_translation_and_removes_approval` |
| Estado | Cubierto por prueba automática |

### CP-89.6 — Guardado, deshacer y restablecer — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Varios cambios de maquetación hechos en la página. |
| Pasos | Hacer un cambio y esperar. Pulsar `Ctrl+Z` varias veces. Pulsar **Restablecer** en una región. |
| Resultado esperado | Cada cambio se guarda solo, sin botón «Guardar», y la barra lo indica. `Ctrl+Z` deshace el último cambio de maquetación de la página, hasta 20 pasos. **Restablecer** devuelve la caja del OCR, la fuente del tipo, el tamaño automático, la alineación al centro y el color negro. |
| CA relacionado | CA-89.6 |
| Prueba automática | `albums/tests/test_typesetting_editor.py::LayoutResetTests::test_reset_restores_the_ocr_box_and_the_default_style` |
| Parte manual | **Guardado automático y `Ctrl+Z` por teclado.** Procedimiento: (1) cambiar la alineación y comprobar que la barra muestra «Guardando…» y después el mensaje de guardado, sin pulsar ningún botón; (2) recargar y comprobar que el cambio sigue; (3) hacer tres cambios y pulsar `Ctrl+Z` tres veces: cada pulsación deshace uno, y el contador del botón **Deshacer** baja; (4) hacer 21 cambios y comprobar que solo se pueden deshacer 20; (5) con el foco en el editor de texto, comprobar que `Ctrl+Z` deshace la escritura y no la maquetación. |
| Estado | **Restablecer** cubierto por prueba automática; guardado y `Ctrl+Z` verificados a mano el 11/11/2026 (ver [Resultado de la ejecución manual](#resultado-de-la-ejecución-manual)) |

### CP-89.7 — Aprobar la maquetación — Happy path / Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Página limpia; en un caso con todas las traducciones aprobadas y en otro con una sin aprobar. |
| Pasos | Pulsar **Aprobar página** en la pestaña **Maquetación**. Después, cambiar un texto o un estilo. Repetir con una traducción sin aprobar y con una página sin imagen limpia. |
| Resultado esperado | La página queda «Maquetada» en la rejilla del álbum. Cualquier cambio posterior le quita ese estado. Sin todas las traducciones aprobadas o sin imagen limpia, **Aprobar página** no está disponible y se explica el motivo con texto. Sin JavaScript, el botón funciona como formulario normal y vuelve a la página con un mensaje. |
| CA relacionado | CA-89.7 |
| Pruebas automáticas | `albums/tests/test_typesetting_editor.py::TypesetApprovalTests::test_approving_with_everything_ready`, `::test_the_grid_shows_the_typeset_chip`, `::test_rejected_without_a_cleaned_image`, `::test_rejected_with_translations_not_approved`, `::test_without_javascript_it_redirects_with_a_message`, `::test_a_later_change_removes_the_typeset_state`; `albums/tests/test_typesetting_workspace.py::EditorMarkupTests::test_approve_is_disabled_with_its_reason`, `::test_an_approved_page_says_so_in_text`, `::test_layout_responses_carry_the_page_status` |
| Estado | Cubierto por prueba automática |

**Regresión de los 20 caminos.** `albums/tests/test_typesetting_editor.py::TypesetInvalidationTests::test_every_path_clears_the_typeset_state`
recorre, cada uno en su `subTest`, los 20 caminos que cambian una página
maquetada (maquetar, restablecer, editar por formulario y por autoguardado,
aprobar con texto, corregir, restaurar el origen, aplicar traducciones,
eliminar y restaurar una región, «No traducir» y volver a traducir, región
manual, retirar y abandonar la aprobación, limpiar, reemplazar y restaurar la
limpieza, procesar y guardar regiones) y comprueba que todos borran
«Maquetada» (ADR-003, P1). `test_reapproving_an_approved_region_keeps_the_typeset_state`
fija el caso contrario: volver a aprobar sin cambios no la borra.

### CP-89.8 — Lo que se ve es lo que se exporta — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Página maquetada con estilos distintos en varias regiones. |
| Pasos | Comparar el editor con el PNG que genera la exportación de HU-90. |
| Resultado esperado | Las líneas, el tamaño y la posición de cada texto en el editor coinciden con el PNG exportado, con una diferencia máxima de 2 px. El PNG tiene la resolución de la original y solo cambian los píxeles de las cajas traducidas. |
| CA relacionado | CA-89.8 |
| Pruebas automáticas | `albums/tests/test_typesetting_editor.py::RenderPageTests::test_the_render_keeps_resolution_and_mode`, `::test_pixels_change_inside_each_box_and_nowhere_else`, `::test_the_drawn_text_matches_the_layout_within_two_pixels`, `::test_the_stored_style_is_drawn`, `::test_left_and_right_alignment_are_drawn_where_they_belong`; `albums/tests/test_png_export.py::ImageFidelityTests::test_same_resolution_rgb_and_identical_to_render_page` |
| Parte manual | **Comparación visual del editor con el PNG.** Procedimiento: (1) maquetar una página con una región en Bangers a tamaño fijo, otra alineada a la izquierda y otra con color; (2) exportar en PNG (HU-90), descargar el ZIP y abrir la página; (3) poner el editor al 100 % de zoom y comparar, región por región, los saltos de línea, el tamaño y la posición con el PNG; (4) anotar cualquier diferencia visible. |
| Estado | Coincidencia de ±2 px cubierta por prueba automática; comparación visual hecha a mano el 11/11/2026 (ver [Resultado de la ejecución manual](#resultado-de-la-ejecución-manual)) |

### CP-89.9 — Solo páginas propias — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Existe una región y una página de otra cuenta. |
| Pasos | Enviar a sus identificadores los POST de maquetar, restablecer, editar el texto y aprobar la página. |
| Resultado esperado | Las cuatro acciones responden 404 y nada cambia. |
| CA relacionado | CA-89.9 |
| Prueba automática | `albums/tests/test_typesetting_editor.py::ForeignResourceTests::test_every_endpoint_answers_404_without_changes` |
| Estado | Cubierto por prueba automática |

**Total: 9 CP; 52 pruebas automáticas nuevas** en
`albums/tests/test_typesetting_editor.py` (30, una de ellas añadida en la
verificación final del Módulo 6) y
`albums/tests/test_typesetting_workspace.py` (22).

Pruebas de apoyo sin CP propio: pestañas y `?paso=` (`StepTabsTests`, 5),
funcionamiento sin JavaScript (`WithoutJavascriptTests`, 2), fuentes y
límites emitidos por el servidor en lugar de escritos en el JavaScript
(`EditorMarkupTests` y `EditorScriptTests`, 6, patrón BUG-043), versión
desactualizada → 409 (`test_a_stale_version_is_a_conflict_and_nothing_changes`),
tamaño fijo que no cabe (`test_a_fixed_size_that_does_not_fit_is_kept`,
ADR-003 P2), regiones sin aprobar o «No traducir» (ADR-003 P6) y aviso de
«Limpieza manual» sin bloqueo (ADR-003 P7).

Evidencia del Quality Gate:
[`etapa-89/`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-3/etapa-89/E89-quality-gate-RESUMEN.md) y
[`etapa-89b/`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-3/etapa-89b/E89b-quality-gate-RESUMEN.md).

## Resultado de la ejecución manual

Ejecutada el 11/11/2026 en local, con los proveedores simulados, siguiendo la
lista de comprobación de la verificación final (Módulo 6). Todas las
comprobaciones resultaron correctas. El resultado lo informó el responsable;
no se versionaron capturas. Si el equipo las toma, puede enlazarlas en la
columna «Evidencia».

| CP | Parte manual | Fecha | Responsable | Resultado | Evidencia |
|---|---|---|---|---|---|
| CP-89.2 | Selección con clic y con `Tab`, marco, tiradores y panel | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| CP-89.3 | Arrastre, tiradores y teclado (flechas, `Mayús`, `Alt` + flechas, incluido `Alt` + `←` sin volver a la página anterior); límites de la imagen | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| CP-89.6 | Guardado automático y `Ctrl+Z` por teclado; **Restablecer** | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| CP-89.8 | Comparación visual del editor con el PNG exportado | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |

Comprobaciones complementarias de la misma lista, sin CP propio:

| Comprobación | Fecha | Responsable | Resultado | Evidencia |
|---|---|---|---|---|
| Aprobar la página y perder «Maquetada» al cambiar un estilo | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| Editor por debajo de 900 px (800 y 375 px): pestañas, **Aprobar página**, enlace a propiedades, sin desplazamiento horizontal | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| Pestaña Maquetación sin JavaScript: nota visible y **Aprobar página** como formulario | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| Foco visible, anuncio del lector de pantalla y movimiento reducido en el editor | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |

## Seguridad y accesibilidad

- Las rutas de maquetación usan `private_view`, solo aceptan POST y buscan la
  región por `page__album__owner`; lo ajeno responde 404.
- El servidor valida fuente, tamaño, alineación, color y caja; el navegador
  no decide ningún límite.
- Cada caja es un elemento enfocable con nombre accesible, el foco no se
  pierde al guardar y los requisitos de **Aprobar página** se dicen con
  texto, no solo con color.
- Sin JavaScript se ven la nota de la pestaña y **Aprobar página** como
  formulario con CSRF.

---

<a id="hu-90"></a>

# HU-90 — Exportar las páginas traducidas como PNG

## Decisión de alcance

HU-90 añade un **segundo formato** a la exportación de HU-27 y HU-28: las
páginas traducidas como PNG dentro de un ZIP. El DOCX se sigue generando
igual. Ambos formatos comparten la tarea en segundo plano, el historial, la
instantánea inmutable y la descarga privada; `AlbumExport.format` distingue
`docx` de `png_zip` y `export_download_name` elige la extensión.

Cada PNG se dibuja con `render_page` (`albums/typesetting.py`), la misma
función que alimenta el editor de HU-89: no hay un segundo algoritmo. Las
precisiones acordadas al implementar la historia están en
[ADR-003](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md), P3, P5, P6 y P9:

- **Nombres (P3):** `{álbum}_{idioma}_{fecha}_png.zip` y
  `pagina-{número:03d}.png` con el número real de la página. El ZIP no
  incluye la carpeta `limpias/` mientras el PO no la pida.
- **Precisión de CA-90.4 (P9):** una página sin maquetar se exporta con la
  maquetación **guardada**, que es la que se ve en el editor, y no con una
  automática nueva que descartaría los ajustes del traductor.
- **Página traducida sin imagen limpia (P9):** se exporta como la original,
  sin textos, y se avisa.
- **Imágenes de 16 bits (P9):** se escalan a 8 bits con `albums/imaging.py`
  en lugar de recortarse. BUG-096 completó esa corrección en la clasificación
  de regiones.

Como traductor, quiero descargar las páginas del álbum ya traducidas como
imágenes para entregarlas o publicarlas sin pasar por otro programa.

Issue: [#90](https://github.com/RestrepoJuanP/PaneLingo/issues/90)

**Antecedentes comunes:** sesión iniciada; un álbum propio con páginas
limpias y traducciones aprobadas; pantalla **Revisión y exportación**
(`/albumes/<id>/exportar/`).

### CP-90.1 — Elegir el formato — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Álbum propio con al menos una traducción aprobada en una página limpia. |
| Pasos | Abrir **Revisión y exportación**. |
| Resultado esperado | Se puede elegir «Documento de texto (DOCX)», como hasta ahora, o «Páginas traducidas (PNG en un ZIP)», con dos botones de opción nativos. El DOCX se sigue generando como antes. |
| CA relacionado | CA-90.1 |
| Pruebas automáticas | `albums/tests/test_png_export.py::FormatChoiceTests::test_the_dialog_offers_both_formats_as_native_radios`, `albums/tests/test_png_export.py::FormatChoiceTests::test_docx_still_works_the_same` |
| Estado | Cubierto por prueba automática |

### CP-90.2 — Exportar en PNG — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Álbum con las páginas 1, 2 y 4 (la 3 se eliminó). |
| Pasos | Elegir «Páginas traducidas (PNG en un ZIP)», confirmar y descargar el resultado. |
| Resultado esperado | Se muestra «Preparando exportación…» mientras la tarea corre. Al terminar se descarga un ZIP llamado `{álbum}_{idioma}_{fecha}_png.zip` que contiene `pagina-001.png`, `pagina-002.png` y `pagina-004.png`, en ese orden. |
| CA relacionado | CA-90.2 |
| Pruebas automáticas | `albums/tests/test_png_export.py::ArchiveContentTests::test_zip_name_type_and_page_order_with_a_gap`, `albums/tests/test_png_export.py::PreparingPngExportTests::test_png_export_waits_as_preparing_and_is_queued_once` (la exportación queda «Preparando», la pantalla lo muestra y un segundo POST no crea otra) |
| Estado | Cubierto por prueba automática. La espera reutiliza el mecanismo de HU-27 (CP-27.4), ahora verificado también con el formato PNG. |

### CP-90.3 — Fidelidad de cada imagen — Happy path

| Campo | Descripción |
|---|---|
| Precondición | Páginas originales en RGB, en escala de grises, en RGBA, con paleta y en gris de 16 bits. |
| Pasos | Exportar en PNG y abrir cada imagen del ZIP. |
| Resultado esperado | Cada PNG tiene la resolución de la original y es idéntico, píxel a píxel, a `render_page` (lo que muestra el editor). Las originales en escala de grises salen en `L` y las de color en `RGB`, sin canal alfa. Una paleta solo de grises sale en `L` y una con colores, en `RGB`. Un PNG gris de 16 bits se escala a 8 bits y no sale blanco. |
| CA relacionado | CA-90.3 |
| Pruebas automáticas | `albums/tests/test_png_export.py::ImageFidelityTests::test_same_resolution_rgb_and_identical_to_render_page`, `::test_a_grayscale_original_exports_in_l`, `::test_an_rgba_original_exports_in_rgb_without_alpha`, `::test_a_gray_palette_exports_in_l_and_a_color_one_in_rgb`, `::test_a_sixteen_bit_gray_page_is_scaled_not_whitened` |
| Estado | Cubierto por prueba automática |

### CP-90.4 — Páginas sin maquetar — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Una página con texto que traducir no está maquetada; otra no tiene texto. |
| Pasos | Pedir la exportación en PNG. |
| Resultado esperado | Antes de confirmar se avisa «1 página no está maquetada: se exportará con la maquetación que se ve en el editor. Las regiones sin traducción aprobada conservarán el texto original.» La página sin texto no cuenta. El servidor exige confirmar el aviso, y la página se exporta con su maquetación guardada (precisión de ADR-003, P9). |
| CA relacionado | CA-90.4 |
| Pruebas automáticas | `albums/tests/test_png_export.py::UntypesetPagesTests::test_the_warning_counts_only_pages_with_text_to_typeset`, `::test_confirmation_is_required_before_exporting`, `::test_an_untypeset_page_uses_its_saved_layout` |
| Estado | Cubierto por prueba automática |

### CP-90.5 — Páginas sin texto y «No traducir» — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Una página en blanco y una región marcada «No traducir». |
| Pasos | Exportar en PNG. |
| Resultado esperado | La página en blanco sale idéntica a la original y la región «No traducir» conserva su texto original. |
| CA relacionado | CA-90.5 |
| Pruebas automáticas | `albums/tests/test_png_export.py::BlankAndKeptTextTests::test_a_blank_page_is_identical_to_the_original`, `albums/tests/test_png_export.py::BlankAndKeptTextTests::test_a_skipped_region_keeps_its_original_text` |
| Estado | Cubierto por prueba automática |

### CP-90.6 — Falla la exportación — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | La tarea falla a mitad, o la imagen limpia o la original cambian o desaparecen después de congelar el contenido. |
| Pasos | Pedir la exportación en PNG y esperar a que termine la tarea. |
| Resultado esperado | Se muestra «No se pudo preparar la exportación. Inténtalo de nuevo.» y no queda ningún ZIP ni archivo temporal para descargar. |
| CA relacionado | CA-90.6 |
| Pruebas automáticas | `albums/tests/test_png_export.py::FailureTests::test_a_failure_mid_task_leaves_an_error_and_no_file`, `::test_a_cleaned_image_changed_after_the_snapshot_fails`, `::test_a_missing_original_fails` |
| Estado | Cubierto por prueba automática |

### CP-90.7 — Solo álbumes propios — Flujo alternativo

| Campo | Descripción |
|---|---|
| Precondición | Existe un álbum con una exportación PNG terminada en otra cuenta. |
| Pasos | Pedir exportarlo o descargar su ZIP. |
| Resultado esperado | Las dos acciones responden 404. |
| CA relacionado | CA-90.7 |
| Prueba automática | `albums/tests/test_png_export.py::ForeignAlbumTests::test_foreign_export_and_download_answer_not_found` |
| Estado | Cubierto por prueba automática |

**Total: 7 CP; 23 pruebas automáticas nuevas** en
`albums/tests/test_png_export.py` (una de ellas añadida en la verificación
final del Módulo 6).

Pruebas de apoyo sin CP propio: sin traducciones aprobadas en una página
limpia no hay PNG (`test_png_needs_something_to_draw`), el historial muestra
el formato (`test_history_shows_the_format_of_each_export`), la miniatura de
16 bits no sale blanca (`test_a_sixteen_bit_thumbnail_is_not_white`), aviso
de «Limpieza manual» (`test_manual_cleaning_is_warned`) y página traducida
sin imagen limpia (`test_an_uncleaned_page_is_exported_untranslated_and_warned`).

Evidencia del Quality Gate:
[`etapa-90/`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-3/etapa-90/E90-quality-gate-RESUMEN.md) y, tras
BUG-096, [`etapa-90b/`](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-3/etapa-90b/E90b-quality-gate-RESUMEN.md).

## Resultado de la ejecución manual

Todos los CP de HU-90 tienen cobertura automática completa. Esta tabla
registra la verificación en el navegador. La del 11/11/2026 se hizo en local; la
versión desplegada sigue pendiente.

| CP | Comprobación | Fecha | Responsable | Resultado | Evidencia |
|---|---|---|---|---|---|
| CP-90.2 | Descargar el ZIP y abrirlo con el explorador del sistema | 11/11/2026 | Juan Pablo | Correcto | Lista de comprobación del Módulo 6 ejecutada en local (`runserver`, proveedores simulados). Resultado informado por el responsable; sin capturas versionadas |
| CP-90.3 | Abrir los PNG en un visor y comprobar resolución y modo | | | Pendiente | La lista del 11/11/2026 comparó el PNG con el editor (CP-89.8), pero no incluía comprobar a mano la resolución ni el modo; los cubre `ImageFidelityTests` |

## Seguridad y almacenamiento

- La exportación y la descarga filtran por `album__owner`; lo ajeno responde
  404, igual que el DOCX de HU-28.
- El ZIP se guarda en el almacenamiento privado del álbum y solo se entrega
  por la vista de descarga autenticada.
- Las páginas se dibujan una a una y cada imagen se cierra al terminar, para
  no cargar el álbum entero en memoria.

---

<a id="hu-91"></a>

# HU-91 — Limpiar con IA el texto que está sobre el dibujo (descartada)

Issue: [#91](https://github.com/RestrepoJuanP/PaneLingo/issues/91) ·
Prioridad *Could* · Precedida de un *spike*

**Estado: descartada. No tiene casos de prueba ni pruebas automáticas.**

El *spike* del 10 de noviembre de 2026 comparó las dos opciones de la
historia y ninguna cumplió:

- **Gemini con edición de imagen:** descartado sin enviar ninguna imagen.
  Ningún modelo que edite imágenes tiene nivel gratuito y el proyecto no
  tiene `GEMINI_API_KEY`.
- **OpenCV (`cv2.inpaint`):** 0 de 3 regiones reales aceptables con
  cualquiera de las 16 configuraciones probadas, frente a un criterio fijado
  de antemano de al menos 2 de 3. La máscara por umbral no separa el texto
  del dibujo.

Por eso no se añade ninguna dependencia y los CP-91.1 a CP-91.6 propuestos
en el issue no se redactan. Las regiones que la limpieza de HU-88 deja en
«Limpieza manual» se avisan antes de aprobar la maquetación y antes de
exportar, y la caja del editor de HU-89 puede tapar el texto original.

El material, las configuraciones, el resultado y las alternativas con su
coste están en
[ADR-003, P4 — Spike de HU-91](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/adr/ADR-003-edicion-de-imagen.md#p4--spike-de-hu-91).

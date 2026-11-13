> Anexo de [Sprint 3 › Manual de usuario](Sprint-3#manual-de-usuario). Esta es la versión en línea, resumida; la versión completa para el cliente, con todas las capturas señaladas, es el **[PDF del manual de usuario](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/manual/PaneLingo-Manual-de-usuario.pdf)** (18 páginas).

PaneLingo es una plataforma web para **traductores de cómics, manga y webtoons**. La unidad de trabajo es la página completa: la IA lee todas las viñetas en orden de lectura y propone cada traducción sabiendo lo que vino antes. Tú tienes siempre la última palabra.

**El recorrido de una página:** 1. Cargar → 2. Detectar el texto (OCR) → 3. Corregir → 4. Traducir y aprobar → 5. Limpiar y maquetar → 6. Exportar.

**Qué necesitas:** un navegador actualizado, la dirección de PaneLingo ([https://13-185-1-92.sslip.io](https://13-185-1-92.sslip.io)) e imágenes JPG, PNG o WEBP de hasta 10 MB por página.

## 1. Cuenta y acceso

- **Crear cuenta:** pestaña *Crear cuenta*, nombre, correo y una contraseña de al menos 8 caracteres.
- **Iniciar sesión:** correo y contraseña. Marca *Mantener la sesión iniciada* solo en un equipo propio.
- **Recuperar la contraseña:** *¿Olvidaste tu contraseña?* envía un enlace que caduca en una hora. Al cambiarla se cierran las demás sesiones.
- **Cerrar sesión:** menú del perfil, abajo a la izquierda (en el celular, barra inferior).

![Iniciar sesión](images/sprint-3/01-iniciar-sesion.jpg)

## 2. La biblioteca

Tu pantalla de inicio: resumen del trabajo, **Continuar donde lo dejaste**, búsqueda por título (tecla `/`), filtros por estado y una tarjeta por álbum con su progreso por páginas aprobadas. El menú **···** de cada tarjeta permite editar, archivar o eliminar.

![Biblioteca](images/sprint-3/04-biblioteca.jpg)

## 3. Álbumes

1. Pulsa **+ Nuevo álbum**.
2. Escribe el título y elige el idioma de origen y el de destino.
3. Opcional: sube una portada. Pulsa **Crear álbum**.

**Archivar** oculta un álbum sin borrarlo (filtro *Archivados*). **Eliminar** borra el álbum con todo su trabajo y no se puede deshacer.

![Nuevo álbum](images/sprint-3/05-nuevo-album.jpg)

## 4. Cargar páginas

Desde el álbum pulsa **Cargar páginas**, arrastra las imágenes y pulsa **Cargar**. Se aceptan JPG, PNG y WEBP de hasta 10 MB; por debajo de 2 megapíxeles la página se carga con un aviso de baja resolución.

![Cargar páginas](images/sprint-3/07-cargar-paginas.jpg)

## 5. Detectar y corregir el texto

Abre una página y pulsa **Procesar página**. PaneLingo detecta los globos y cuadros de narración, los numera en orden de lectura y lee su texto. Las regiones con confianza baja se marcan **Revisar**.

- Corrige el texto de origen y pulsa **Guardar corrección** (*Restaurar original* lo deshace).
- **Añadir región** dibuja a mano un texto que el OCR no vio.
- **Eliminar región** quita un falso positivo; **No traducir** deja una firma o un letrero fuera de la traducción.
- Todo se **guarda solo**; si abres la misma página en dos pestañas, la antigua no pisa los cambios recientes.

![Página que necesita revisión](images/sprint-3/08e-pagina-por-revisar.jpg)

## 6. Traducir y aprobar

1. Pulsa **Traducir página**: la IA propone una traducción para cada región con el contexto de toda la página.
2. Edita lo que quieras; se guarda solo.
3. Pulsa **Aprobar** en cada región. Con todas aprobadas, la página pasa a **Aprobada**.

*Reintentar con IA* pide otra propuesta para una sola región; *Retirar aprobación* permite volver a editar.

![Vista traducida](images/sprint-3/08c-vista-traducida.jpg)

## 7. Limpiar y maquetar la página

1. **Limpiar página** crea una copia sin el texto original; la imagen original nunca cambia. Compara las vistas *Original*, *Limpia* y *Traducida*.
2. En la pestaña **Maquetación**, selecciona un texto con un clic o con `Tab`; muévelo, cambia su caja, su fuente (Comic Neue o Bangers), su tamaño, su alineación y su color.
3. Pulsa **Aprobar página**: queda **Maquetada**.

Los textos sobre el dibujo que la limpieza no puede borrar quedan en **Limpieza manual**: PaneLingo pone un **fondo blanco** detrás de su traducción para que no se lea encima del original. Lo cambias en **Fondo** (Automático, Blanco o Sin fondo).

| Atajo | Acción |
|---|---|
| Flechas / `Mayús` + flechas | Mover 1 px / 10 px |
| `Alt` + flechas | Cambiar el tamaño de la caja |
| `Enter` o doble clic | Editar el texto |
| `Ctrl` + `Enter` · `Escape` | Guardar · cancelar |
| `Ctrl` + `Z` | Deshacer |

| ![Vista limpia](images/sprint-3/08b-vista-limpia.jpg) | ![Maquetación](images/sprint-3/09-maquetacion.jpg) |
|---|---|
| Vista limpia | Editor de maquetación |

## 8. Exportar

En **Revisión y exportación** elige **Documento de texto (DOCX)**, un guion por página y región, o **Páginas traducidas (PNG en un ZIP)**, listas para publicar. Pulsa **Confirmar y exportar** y, cuando aparezca *Lista para descargar*, **Descargar**. El historial guarda cada exportación.

![Exportar](images/sprint-3/10-exportar.jpg)

## 9. Estados

| Página | Significado |
|---|---|
| Pendiente de procesamiento | Recién cargada |
| Procesando | El OCR está leyendo |
| Procesada | Falta traducir y aprobar |
| Necesita revisión | Hay regiones dudosas |
| Aprobada | Todas sus traducciones aprobadas |
| Maquetada | Además, la maquetación aprobada |
| Error | Falló el procesamiento: *Reintentar* |

| Álbum | Cuándo |
|---|---|
| Borrador | Sin páginas |
| En progreso | Alguna página sin procesar o procesándose |
| En revisión | Todas procesadas, alguna sin aprobar |
| Completado | Todas aprobadas |

## 10. Preguntas frecuentes

| Situación | Qué hacer |
|---|---|
| El OCR no encontró un globo | *Añadir región* |
| Quedó texto original visible tras limpiar | Es *Limpieza manual*: elige **Fondo › Blanco** y ajusta la caja para taparlo |
| «El texto no cabe» | Agranda la caja, usa un tamaño fijo menor o acorta la frase |
| No puedo exportar | Necesitas al menos una traducción aprobada |
| Ya no uso un álbum | Archívalo en lugar de eliminarlo |

PaneLingo también funciona en el celular: el menú se convierte en una barra inferior. Para maquetar con precisión, conviene un computador.

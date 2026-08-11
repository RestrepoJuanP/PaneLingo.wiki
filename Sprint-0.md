# Definición del producto

## Sección 1. Generalidades del proyecto

### Descripción del problema y solución de software

Problema identificado

La traducción de cómics, mangas y webtoons suele realizarse mediante un proceso fragmentado que requiere diferentes herramientas para:

- Extraer manualmente el texto de las imágenes.
- Traducir los diálogos y textos narrativos.
- Corregir los resultados.
- Organizar las páginas y los archivos.
- Registrar el avance del proyecto.
- Editar nuevamente las imágenes traducidas.

Este proceso consume tiempo, genera trabajo repetitivo y dificulta mantener organizadas las traducciones en progreso. Además, las herramientas de traducción convencionales suelen procesar frases de manera aislada, sin considerar el contexto visual y narrativo de la página completa.

Solución propuesta

PaneLingo es una plataforma web para la traducción asistida de cómics, mangas y webtoons mediante tecnologías de reconocimiento óptico de caracteres OCR e inteligencia artificial.

### Personas y roles del proyecto


| Integrante | Correo | Rol | Responsabilidades |
| --- | --- | --- | --- |
| Juan Sebastián Lopez | js.lopez.academic.2003@gmail.com | Product Owner | Define la visión del producto, prioriza los requisitos y valida que la solución responda a las necesidades reales de los traductores. |
| Tomás Sepúlveda Franco | tsepulvedf@eafit.edu.co | Líder del proyecto/Scrum master | Coordina las actividades, facilita la comunicación del equipo y realiza seguimiento al avance del proyecto. |
| Sebastian Salazar Henao | ssalazarh3@eafit.edu.co | Desarrollador frontend | Implementa la interfaz de usuario, el diseño responsivo y la interacción con álbumes, páginas y traducciones. |
| Simon Mazo Gomez | smazog@eafit.edu.co | Desarrollador backend | Implementa la lógica de negocio, autenticación, almacenamiento, gestión de proyectos y comunicación con servicios externos. |
| Andres Felipe Velez | afveleza@eafit.edu.co | Responsable de OCR e IA | Integra y evalúa los servicios de reconocimiento de texto y traducción asistida por inteligencia artificial. |
| Juan Pablo Restrepo | jprestrep@eafit.edu.co | Diseñador UX/UI | Diseña los flujos, prototipos y componentes visuales para que la aplicación sea intuitiva y eficiente. |

El Product Owner es un traductor e intérprete profesional independiente. Su experiencia permite validar los procesos del sistema desde la perspectiva de un usuario real del sector de la traducción.


### Público objetivo y contexto

**Público objetivo principal**
**Traductores profesionales independientes**

Personas que trabajan como traductores freelance y necesitan reducir el tiempo empleado en transcribir, organizar y traducir páginas de cómics.

Sus principales necesidades son:

- Administrar varios proyectos.
- Guardar y recuperar el trabajo en progreso.
- Revisar las traducciones generadas automáticamente.
- Mantener el control sobre la calidad final.
- Mejorar su productividad y capacidad de entrega.

**Público objetivo secundario**
**Equipos pequeños de traducción y localización**

Grupos que colaboran en la traducción, revisión y edición de cómics, mangas o webtoons. Necesitan centralizar la información y conocer el estado de cada página.

**Creadores de contenido independientes**

Autores o ilustradores que desean publicar sus obras en diferentes idiomas sin depender de procesos de localización complejos.

**Editoriales pequeñas**

Organizaciones que requieren una herramienta para agilizar las primeras etapas de traducción y revisión de sus publicaciones.

**Estudiantes y aficionados**

Usuarios interesados en traducir contenido visual con fines educativos, personales o colaborativos.

**Contexto de uso**

PaneLingo será utilizado principalmente desde navegadores web en computadores de escritorio y portátiles. También podrá consultarse desde tabletas o dispositivos móviles mediante una interfaz responsiva.

El usuario podrá obtener las imágenes mediante:

- Escáner.
- Cámara fotográfica o teléfono móvil.
- Capturas digitales.
- Archivos proporcionados por autores o editoriales.

**Sistemas de software relacionados**
PaneLingo podrá interactuar con los siguientes sistemas:

- Servicio externo de OCR.
- Modelo o API de inteligencia artificial.
- Servicio de autenticación.
- Base de datos.
- Almacenamiento de imágenes en la nube.
- Servicio de notificaciones.
- Plataforma de pagos, en una futura versión comercial.
- Herramientas de exportación de imágenes o documentos.
- Sistemas de hardware relacionados
- Computador de escritorio o portátil.
- Teléfono móvil o tableta.
- Cámara digital.
- Escáner.
- Servidores o infraestructura en la nube.
- Conexión a Internet.

**Diagrama de contexto**

<img width="1325" height="838" alt="image" src="https://github.com/user-attachments/assets/0212eb24-bc8d-4781-a9f0-0ef1e0ab14ec" />

### Descripción del proceso de interacción

**Traductor profesional o freelance**

1. El usuario crea una cuenta o inicia sesión.
2. Accede a su panel principal.
3. Crea un álbum para un nuevo cómic.
4. Registra el título y los idiomas de origen y destino.
5. Carga una o varias imágenes de páginas completas.
6. PaneLingo analiza la calidad de las imágenes.
7. El sistema detecta las regiones que contienen texto.
8. El OCR extrae el texto de los globos y cuadros narrativos.
9. El usuario revisa y corrige el texto detectado.
10. La IA genera una traducción considerando el contexto disponible.
11. El usuario modifica, aprueba o vuelve a generar cada traducción.
12. El sistema guarda automáticamente los cambios.
13. El usuario marca la página como revisada o finalizada.
14. Cuando termina el álbum, exporta los resultados.

**Creador independiente o editorial**

1. Inicia sesión en la plataforma.
2. Crea un álbum para una obra.
3. Carga las páginas que desea localizar.
4. Selecciona los idiomas correspondientes.
5. Revisa los textos extraídos y las traducciones generadas.
6. Realiza correcciones o solicita la participación de un traductor.
7. Comprueba el estado general del álbum.
8. Descarga o exporta el trabajo final.

**Integrante de un equipo de localización**

1. Accede a un proyecto compartido.
2. Consulta las páginas que tiene asignadas.
3. Revisa el texto detectado mediante OCR.
4. Modifica o aprueba las traducciones.
5. Añade comentarios o notas terminológicas.
6. Cambia el estado de la página.
7. El resto del equipo puede consultar el progreso actualizado.

> La colaboración simultánea y la asignación de páginas pueden considerarse características de una versión posterior al producto mínimo viable.

**Administrador del sistema**

1. Accede al panel administrativo.
2. Consulta el estado general de la plataforma.
3. Gestiona usuarios y permisos.
4. Revisa errores de procesamiento.
5. Supervisa el consumo de OCR, IA y almacenamiento.
6. Gestiona reportes o solicitudes de soporte.
7. Configura límites y parámetros generales del sistema.

**Flujo general de traducción**

<img width="441" height="1250" alt="image" src="https://github.com/user-attachments/assets/dbbb8ae4-5106-4865-8680-68f22571fc4d" />


### Glosario de términos

| Término | Definición | 
| --- | --- | 
| PaneLingo | Plataforma web para gestionar y realizar traducciones asistidas de cómics mediante OCR e inteligencia artificial.| 
| OCR | Reconocimiento óptico de caracteres. Tecnología que identifica y extrae texto presente dentro de una imagen. | 
| Inteligencia artificial | Tecnología empleada para analizar información y generar sugerencias de traducción a partir del texto extraído. | 
| Traducción asistida | Traducción generada o apoyada por una herramienta automática, pero revisada y controlada por una persona. | 
| Álbum | Espacio dentro de PaneLingo que agrupa las páginas y traducciones pertenecientes a un mismo cómic. | 
| Página | Imagen completa de una página de cómic, manga o webtoon cargada en un álbum. | 
| Panel o viñeta | Sección visual de una página que representa una escena o momento específico de la historia. | 
| Globo de diálogo | Elemento gráfico que contiene las palabras pronunciadas o pensadas por un personaje. | 
| Cuadro narrativo | Área de texto utilizada para narraciones, descripciones, cambios de tiempo o información contextual. | 
| Región de texto | Zona de la imagen identificada por el sistema como contenedora de texto. | 
| Orden de lectura | Secuencia en la que deben interpretarse los paneles y textos de una página. | 
| Texto de origen | Texto original extraído de la página antes de realizar la traducción. | 
| Texto de destino | Resultado traducido al idioma seleccionado por el usuario. | 
| Idioma de origen | Idioma en el que se encuentra originalmente el contenido. |
| Idioma de destino | Idioma al cual se traducirá el contenido. |
| Confianza del OCR | Indicador que representa el nivel de certeza del sistema sobre el texto reconocido. |
| Revisión humana | Verificación y corrección realizada por el usuario sobre los resultados generados automáticamente. |
| Localización | Adaptación de una obra a otro idioma y contexto cultural, no limitada a una traducción literal. |
| API | Interfaz que permite que PaneLingo se comunique con servicios externos, como OCR o modelos de IA. |
| Producto mínimo viable — MVP | Primera versión funcional del producto que contiene las características esenciales para validar la solución con usuarios reales. |
| Product Owner | Persona responsable de definir la visión del producto, priorizar las funcionalidades y representar las necesidades de los usuarios. |


## Sección 2. Determinación de necesidades

**Proceso de elicitación**

Para identificar las principales necesidades de PaneLingo se utilizamos la siguiente técnica:

**Entrevista semiestructurada**

Se realizará una entrevista con el Product Owner, quien es traductor e intérprete profesional independiente. Su objetivo será conocer cómo realiza actualmente la traducción de cómics, qué herramientas utiliza, cuáles son las actividades que consumen más tiempo y qué espera de PaneLingo.

### Resultados de la entrevista

La entrevista fue realizada por el Scrum Master al Product Owner el día 8 de agosto de 2026, lo que se encuentra a continuación es la transcripción de dicha entrevista.

**¿Cómo realiza actualmente la traducción de una página de cómic?**

- Primero se debe obtener el script del comic, se coloca en una herramienta de texto con el texto original, y abajo la traducción que se realiza. Después se limpia la pagina cerciorándose que todo el texto del lenguaje original haya sido limpiado, cosas como SFX se pueden dejar dentro de las paginas en su idioma original a no ser que queramos hacer el esfuerzo. Como ultimo una vez que hayamos limpiado la pagina y hayamos hecho el script, con un programa colocamos  el texto ya traducido en el comic. 

**¿Qué herramientas utiliza durante el proceso?**

- Photoshop, Indesign, Illustrator para los titulos y caratulas,  DokiDokiDic / Yomininja para lenguajes asiaticos, Clip Studio Paint, Google Docs / Write / Word, Herramienta para propia para pegar scripts con mayor facilidad. 

**¿Qué actividades requieren más tiempo?**

- Depende de la persona, pero usualmente el control de calidad, la traducción son los que usualmente o la limpieza de paginas pueden tomar la mayoría de tiempo. 

**¿Cómo organiza sus traducciones en progreso y finalizadas?**

- Se colocan en diferentes carpetas. Los archivos del comic original van en una carpeta llamada "Raw". Usualmente guardo los archivos de Photoshop en una llamada "Cleaned". Guardo todo lo relacionado a SFX en png transparentes hechos en Clip Studio Paint en una carpeta llamada "SFX". El script se sube y se edita en Google Docs. Y el archivo InDesign e Illustrator van en una carpeta aparte llamada "InDesign". Por ultimo al exportar los archivos de InDesign con todo ya colocado se genera una carpeta con el nombre del comic. 

**¿Qué errores encuentra al extraer texto de imágenes?**

- Cuando es texto de un lenguaje que utiliza nuestra alfabeto rara vez presenta errores, principalmente estos problemas aparece cuando el comic es japones, chino o coreano, ya que le cuesta de vez en cuando obtener los caracteres y muchas veces imprime el texto en desorden.

**¿Qué información debería conservar PaneLingo entre sesiones?**

- Las paginas ya editadas, las fuentes de texto ya subidas por el usuario, la traducción y los cambios hechos en esta misma. 

**¿Qué nivel de control necesita sobre la traducción generada por IA?**

- El poder editar la traducción original, y pedir modificaciones si es posible en algunos textos para que esta se conecte mejor o suene mas natural dependiendo del contexto. 

**¿Qué resultados espera descargar o exportar?**

- Archivos PNG con la pagina ya completamente modificada, con su traducción y las paginas limpias del texto en su lenguaje original, con la resolución, y el formato de color correcto.

### Requisitos funcionales

Los siguientes requisitos constituyen un resultado preliminar y deberán validarse con el Product Owner

1. RF-01 El sistema debe permitir que el usuario cree una cuenta personal.
2. RF-02 El sistema debe permitir iniciar y cerrar sesión.
3. RF-03 El sistema debe permitir recuperar el acceso a una cuenta.
4. RF-04 El usuario debe poder crear, editar y eliminar un álbum para cada cómic.
5. RF-05 Cada álbum debe almacenar sus páginas, idiomas y progreso de traducción.
6. RF-06 El usuario debe poder cargar imágenes completas de páginas de cómic.
7. RF-07 El sistema debe detectar y extraer el texto presente en las imágenes mediante OCR.
8. RF-08 El usuario debe poder revisar y corregir el texto detectado por el OCR.
9. RF-09 El sistema debe generar una traducción asistida por IA considerando el contenido de la página.
10. RF-10 El usuario debe poder editar y aprobar las traducciones generadas.
11. RF-11 El sistema debe guardar el trabajo realizado y permitir continuarlo posteriormente.
12. RF-12 El usuario debe poder consultar el progreso de cada álbum y página.
13. RF-13 El usuario debe poder identificar sus proyectos en progreso y finalizados.
14. RF-14 El sistema debe permitir exportar o descargar los resultados de la traducción.


### Análisis de la competencia

Análisis realizado el 1 de agosto de 2026. Los precios pueden cambiar.

| Aplicación | Empresa o proveedor | Costo | Factor diferenciador de PaneLingo |
| --- | --- | --- | --- |
| Ichigo Reader | Ichigo LLC | Prueba gratuita; plan Tier 1 por USD 5,99 mensuales y Tier 2 por USD 19,99 mensuales. Ofrece traducción mediante IA, OCR y carga de imágenes, PDF y ZIP. | PaneLingo se enfocará en guardar y organizar el trabajo por álbumes, permitiendo consultar el progreso y retomar traducciones pendientes. |
| AI Manga Translator | Peter’s Lab | Versión gratuita; paquetes desde USD 0,01 por página y suscripciones desde USD 0,009 por página. Incluye detección de texto, OCR, traducción contextual y composición del texto traducido. | PaneLingo se plantea como un espacio permanente de trabajo donde el traductor pueda revisar, modificar, aprobar y administrar sus proyectos. |
| ImageTrans | BasicCAT | Licencia personal por USD 10,99 y comercial por USD 299, ambas mediante pago único. Es una aplicación de escritorio para detectar, extraer, traducir, eliminar y reinsertar texto en imágenes. | PaneLingo será una plataforma web basada en cuentas personales, con acceso a los proyectos guardados y organización mediante álbumes desde diferentes dispositivos. |

**Conclusión del análisis**

PaneLingo se diferencia por combinar la traducción asistida de páginas de cómic con la gestión persistente del trabajo del usuario. Su propuesta central es permitir que cada persona organice sus cómics en álbumes, conserve su progreso y mantenga control sobre la revisión de los textos y traducciones.

## Sección 3. User Story Mapping y Backlog del producto

### Story mapping

- Enlace al tablero en Miro: https://miro.com/app/board/uXjVHzh1o-s=/?share_link_id=482611323852

### Backlog

- Enlace al backlog del proyecto: https://github.com/users/RestrepoJuanP/projects/3

### Sprint 1 planning

Objetivo: habilitar el acceso del usuario, la creación/configuración de proyectos y la gestión inicial de páginas, incluyendo su carga y eliminación.

Modelo de estimación por tallas: S = esfuerzo bajo, M = esfuerzo medio, L = esfuerzo alto y XL = esfuerzo muy alto. La talla expresa esfuerzo relativo considerando complejidad, incertidumbre y trabajo técnico.

### US-01 - Crear cuenta de usuario

Actividad: Gestionar acceso    |    Tarea: Crear cuenta

Como traductor, quiero crear una cuenta personal para poder acceder a PaneLingo y gestionar mis proyectos de traducción.

### Tareas propuestas para el Sprint 1

- Diseñar e implementar el formulario de registro.
- Validar los campos obligatorios y el formato de los datos ingresados.
- Implementar la creación y persistencia de la cuenta de usuario.
- Mostrar mensajes de confirmación o error según el resultado del registro.
- Realizar pruebas funcionales del flujo de creación de cuenta.

### Criterios de aceptación propuestos

- El usuario puede ingresar los datos requeridos para crear una cuenta personal.
- El sistema valida que los campos obligatorios estén completos antes de crear la cuenta.
- Si la información es válida, el sistema registra la cuenta y confirma que fue creada correctamente.
- Si la creación de la cuenta falla, el sistema informa al usuario y no crea un registro incompleto.

**Estimación de esfuerzo: S (modelo de tallas)**

**Responsable: Simon Mazo**

### US-02 - Iniciar sesión

Actividad: Gestionar acceso    |    Tarea: Iniciar sesión

Como traductor, quiero iniciar sesión para acceder a mis álbumes y traducciones guardadas.

### Tareas propuestas para el Sprint 1

- Diseñar e implementar el formulario de inicio de sesión.
- Validar las credenciales ingresadas por el usuario.
- Implementar la creación de la sesión autenticada.
- Redirigir al panel principal cuando el acceso sea válido.
- Manejar los errores de autenticación y realizar pruebas funcionales.

### Criterios de aceptación propuestos

- El usuario puede ingresar sus credenciales de acceso.
- El sistema valida las credenciales antes de permitir el acceso.
- Con credenciales válidas, el usuario accede a su panel principal.
- Con credenciales inválidas, el sistema rechaza el acceso e informa al usuario.

**Estimación de esfuerzo: S (modelo de tallas)**

**Responsable: Simon Mazo**

### US-03 - Cerrar sesión

Actividad: Gestionar acceso    |    Tarea: Cerrar sesión

Como traductor, quiero cerrar sesión para proteger el acceso a mi información y proyectos.

### Tareas propuestas para el Sprint 1

- Agregar la opción de cerrar sesión en la interfaz.
- Invalidar la sesión activa del usuario.
- Restringir el acceso a vistas privadas después del cierre de sesión.
- Redirigir al usuario a la pantalla de inicio de sesión.
- Realizar pruebas del cierre de sesión.

### Criterios de aceptación propuestos

- El usuario autenticado dispone de una opción para cerrar sesión.
- Al cerrar sesión, el sistema finaliza el acceso activo del usuario.
- Después de cerrar sesión, las vistas privadas ya no pueden consultarse sin autenticación.
- El sistema redirige al usuario a una pantalla pública o de inicio de sesión.

**Estimación de esfuerzo: S (modelo de tallas)**

**Responsable: Simon Mazo/Sebastian Salazar**

### US-04 - Recuperar contraseña

Actividad: Gestionar acceso    |    Tarea: Recuperar contraseña

Como traductor, quiero recuperar el acceso a mi cuenta cuando olvide mi contraseña para poder continuar trabajando en mis proyectos.

### Tareas propuestas para el Sprint 1

Diseñar el flujo de recuperación de contraseña.

- Permitir que el usuario solicite la recuperación desde la pantalla de autenticación.
- Implementar la identificación de la cuenta y el mecanismo seguro de recuperación.
- Permitir el establecimiento de una nueva contraseña.
- Mostrar mensajes de confirmación o error y probar el flujo completo.

### Criterios de aceptación propuestos

- El usuario puede iniciar el proceso de recuperación de acceso desde la pantalla de autenticación.
- El sistema solicita la información necesaria para identificar la cuenta.
- Si la cuenta puede ser identificada, el sistema permite completar el proceso de recuperación de acceso.
- Al finalizar correctamente el proceso, el usuario puede volver a autenticarse con su cuenta.

**Estimación de esfuerzo: L (modelo de tallas)**

**Responsable: Simon Mazo**

### US-05 - Crear álbum

Actividad: Gestionar proyectos    |    Tarea: Crear álbum

Como traductor, quiero crear un álbum para organizar las páginas pertenecientes a un mismo cómic, manga o webtoon.

### Tareas propuestas para el Sprint 1

- Diseñar e implementar el formulario de creación de álbum.
- Implementar la estructura de datos necesaria para almacenar un álbum.
- Asociar el álbum creado con el usuario autenticado.
- Persistir la información del nuevo álbum.
- Mostrar el álbum creado y realizar pruebas funcionales.

### Criterios de aceptación propuestos

- El usuario autenticado puede iniciar la creación de un nuevo álbum.
- El sistema permite registrar la información requerida del álbum.
- Al guardar correctamente, el nuevo álbum aparece asociado al usuario que lo creó.
- El álbum creado queda disponible para agregar páginas y continuar el proceso de traducción.

**Estimación de esfuerzo: M (modelo de tallas)**

**Responsable: Simon Mazo/Sebastian Salazar**

### US-06 - Asignar título al álbum

Actividad: Gestionar proyectos    |    Tarea: Configurar álbum

Como traductor, quiero asignar un título a un álbum para identificar fácilmente mi proyecto de traducción.

### Tareas propuestas para el Sprint 1

- Agregar el campo de título al formulario del álbum.
- Validar el valor ingresado para el título.
- Guardar el título asociado al álbum.
- Mostrar el título al consultar el proyecto.
- Verificar que las modificaciones del título se persistan correctamente.

### Criterios de aceptación propuestos

- Durante la creación o edición de un álbum, el usuario puede definir su título.
- El sistema almacena el título asociado al álbum correspondiente.
- El título se muestra al usuario cuando consulta sus álbumes.
- Si el título es modificado, el sistema refleja el cambio al volver a consultar el álbum.

**Estimación de esfuerzo: S (modelo de tallas)**

**Responsable: Sebastian Salazar**

### US-07 - Configurar idiomas del álbum

Actividad: Gestionar proyectos    |    Tarea: Configurar álbum

Como traductor, quiero seleccionar el idioma de origen y el idioma de destino de un álbum para definir cómo se realizará la traducción.

### Tareas propuestas para el Sprint 1

- Definir la lista inicial de idiomas disponibles.
- Implementar los selectores de idioma de origen y destino.
- Validar la selección de ambos idiomas.
- Guardar la configuración de idiomas del álbum.
- Recuperar la configuración al consultar el álbum y realizar pruebas.

### Criterios de aceptación propuestos

- El usuario puede seleccionar un idioma de origen para el álbum.
- El usuario puede seleccionar un idioma de destino para el álbum.
- El sistema guarda ambos idiomas como parte de la configuración del álbum.
- Los idiomas configurados están disponibles cuando se procesa y revisa la traducción del álbum.

**Estimación de esfuerzo: M (modelo de tallas)**

**Responsable: Sebastian Salazar/Simon Mazo**

### US-08 - Editar álbum

Actividad: Gestionar proyectos    |    Tarea: Editar álbum

Como traductor, quiero modificar la información de un álbum para mantener actualizados los datos de mi proyecto.

### Tareas propuestas para el Sprint 1

- Agregar una opción para editar un álbum propio.
- Cargar en el formulario la información actual del álbum.
- Permitir modificar los campos editables definidos.
- Guardar los cambios o conservar la información anterior si se cancela.
- Realizar pruebas de edición y persistencia.

### Criterios de aceptación propuestos

- El usuario puede abrir un álbum propio y acceder a una opción de edición.
- El sistema permite modificar la información editable definida para el álbum.
- Al guardar los cambios, la información actualizada queda asociada al mismo álbum.
- Si el usuario cancela la edición, el sistema conserva la información previa.

**Estimación de esfuerzo: M (modelo de tallas)**

**Responsable: Sebastian Salazar/Simon Mazo**

### US-09 - Cargar páginas

Actividad: Gestionar páginas    |    Tarea: Cargar páginas

Como traductor, quiero cargar imágenes completas de páginas de cómic para comenzar el proceso de extracción y traducción del contenido.

### Tareas propuestas para el Sprint 1

- Diseñar e implementar el componente para cargar páginas.
- Permitir seleccionar una o varias imágenes.
- Validar el tipo y las condiciones básicas de los archivos cargados.
- Almacenar las imágenes y asociarlas con el álbum correspondiente.
- Mostrar las páginas cargadas dentro del álbum.
- Manejar errores de carga y realizar pruebas funcionales.

### Criterios de aceptación propuestos

- El usuario puede seleccionar una o varias imágenes para cargarlas en un álbum.
- Las imágenes cargadas quedan asociadas al álbum seleccionado.
- El sistema muestra las páginas cargadas dentro del álbum.
- Una página cargada queda disponible para iniciar su procesamiento de OCR.

**Estimación de esfuerzo: L (modelo de tallas)**

**Responsable: Simon Mazo**

### US-10 - Eliminar imágenes de páginas

Actividad: Gestionar páginas    |    Tarea: Eliminar páginas

Como usuario, quiero eliminar imágenes completas de páginas de cómic para retirar del álbum las páginas que ya no necesito o que fueron cargadas por error.

### Tareas propuestas para el Sprint 1

- Agregar una opción para eliminar una página cargada desde el álbum.
- Mostrar una confirmación antes de ejecutar la eliminación.
- Implementar la eliminación del registro de la página y del archivo almacenado correspondiente.
- Actualizar la visualización del álbum después de eliminar la página.
- Manejar posibles errores de eliminación y realizar pruebas funcionales.

### Criterios de aceptación propuestos

- El usuario puede solicitar la eliminación de una página perteneciente a uno de sus álbumes.
- El sistema identifica claramente la página que se eliminará y solicita confirmación antes de completar la acción.
- Si el usuario confirma, la página deja de aparecer en el álbum y ya no queda disponible para su procesamiento.
- Si el usuario cancela la acción, la página y su información se conservan sin cambios.
- El usuario no puede eliminar páginas pertenecientes a álbumes de otras cuentas.

**Estimación de esfuerzo: M (modelo de tallas)**

**Responsable: Simon Mazo/Sebastian Salazar**

# Diseño de la Arquitectura

## Alcance

El MVP de PaneLingo cubre el flujo individual de traducción asistida descrito en los requisitos RF-01 a RF-14: gestión de cuenta (crear, iniciar/cerrar sesión, recuperar acceso), administración de álbumes y páginas, extracción de texto mediante OCR, traducción asistida por IA, revisión/edición manual, guardado automático del progreso, consulta del estado de los proyectos y exportación de resultados.

Quedan fuera del alcance del MVP, y se consideran para versiones posteriores:

- Colaboración simultánea entre varios integrantes de un equipo y asignación de páginas (mencionado explícitamente en la Sección 1 como funcionalidad post-MVP).
- Comentarios y notas terminológicas compartidas.
- Integración con una plataforma de pagos.
- Servicio de notificaciones (correo o push).
- Panel administrativo completo (gestión avanzada de usuarios, reportes de soporte, configuración de límites); en el MVP se contempla como máximo una vista básica de monitoreo interno.
- Reinserción automática del texto traducido dentro de la imagen (edición de imagen); el MVP exporta el texto traducido asociado a cada región, no una imagen recompuesta.

El objetivo del MVP es validar, con el Product Owner y traductores reales, que el flujo "cargar página → OCR → traducción asistida → revisión → exportación" reduce el tiempo del proceso actual, antes de invertir en las funcionalidades colaborativas y comerciales de la solución completa.

## Dimensiones del sistema y Requisitos no funcionales

**Dimensiones esperadas (escenario MVP)**

| Dimensión | Estimación para el MVP |
| --- | --- |
| Usuarios registrados | 50 – 200 (traductores freelance, equipos pequeños y estudiantes) |
| Usuarios concurrentes | 10 – 30 simultáneos |
| Álbumes por usuario | 5 – 30 en promedio |
| Páginas por álbum | 10 – 60 (típico de un capítulo de manga/webtoon) |
| Peticiones API (CRUD, consultas) | Carga baja–moderada, del orden de pocas decenas de peticiones/segundo en hora pico |
| Peticiones de OCR/IA | Procesos costosos y no instantáneos; se manejan como trabajos asíncronos, no como peticiones síncronas de alta frecuencia |
| Tiempo de respuesta UI (CRUD, navegación) | < 300 ms percibido |
| Tiempo de extracción OCR por página | Meta: < 10 s |
| Tiempo de generación de traducción IA por página | Meta: < 8 s |
| Tamaño promedio de imagen | 1–8 MB por página |

Estas cifras corresponden a un MVP orientado a validar el producto con un grupo reducido de usuarios reales, no a un escenario de escala masiva; el diseño, sin embargo, evita decisiones que impidan escalar horizontalmente más adelante (ver justificación en el diagrama de componentes).

**Otros requisitos no funcionales**

- **Seguridad**: autenticación basada en tokens (JWT) con contraseñas cifradas (hash + salt); comunicación exclusivamente por HTTPS; control de acceso para que un usuario solo pueda ver/editar sus propios álbumes; las claves de los servicios externos de OCR e IA se manejan en el backend, nunca expuestas al cliente.
- **Privacidad de datos**: las imágenes de páginas (que pueden ser obra inédita de autores) se almacenan de forma privada por usuario, sin acceso público por defecto.
- **Disponibilidad**: meta de disponibilidad del 99% para el MVP (no es un sistema de misión crítica); se acepta una ventana de mantenimiento.
- **Usabilidad**: flujo de revisión pensado para minimizar clics repetitivos (aprobar/editar por región de texto), guardado automático para no perder trabajo en curso.
- **Accesibilidad**: cumplimiento base de pautas WCAG nivel AA en el frontend (contraste, navegación por teclado, textos alternativos en imágenes de interfaz).
- **Usabilidad/Contexto de uso**: diseño responsivo, priorizando escritorio/portátil (uso principal) con soporte funcional en tablet/móvil.
- **Escalabilidad**: separación de las tareas de OCR e IA en procesos asíncronos (colas de trabajo) para poder escalar esos workers de forma independiente del resto del backend si el volumen de páginas crece.
- **Mantenibilidad**: arquitectura por capas y módulos con responsabilidades claras, para facilitar que el equipo (5 personas) pueda trabajar en paralelo sobre frontend, backend y el módulo de OCR/IA.
- **Portabilidad**: aplicación 100% web, sin dependencias de sistema operativo, ejecutable en navegadores modernos.
- **Interoperabilidad**: comunicación con servicios externos (OCR, IA) mediante adaptadores/API, de forma que el proveedor concreto pueda cambiarse sin afectar el resto del sistema.

## Modelado del dominio

**Entidades principales**

- **Usuario**: persona registrada en PaneLingo (traductor, creador, integrante de equipo o administrador). Tiene credenciales de acceso y es propietario de sus álbumes.
- **Álbum**: agrupa las páginas y el progreso de traducción de un mismo cómic/manga/webtoon. Define idioma de origen, idioma de destino y estado general (en progreso / finalizado).
- **Página**: imagen completa cargada en un álbum. Tiene un estado propio (pendiente, en revisión, revisada/finalizada) y contiene una o varias regiones de texto.
- **RegionDeTexto**: zona de la imagen detectada como contenedora de texto (puede ser un globo de diálogo o un cuadro narrativo). Incluye texto de origen, texto de destino, confianza del OCR y estado de revisión humana.
- **Traducción**: resultado generado por IA para una región de texto; puede ser editada y aprobada por el usuario; conserva relación con el texto de origen y el texto de destino final.
- **Idioma**: catálogo de idiomas soportados, usado como idioma de origen o destino en un álbum.
- **Exportación**: resultado descargable generado a partir de un álbum (o página) una vez que sus traducciones fueron revisadas/aprobadas.

**Diagrama de clases (modelo de dominio)**

```mermaid
classDiagram
    class Usuario {
        +id
        +nombre
        +correo
        +passwordHash
        +rol
    }

    class Album {
        +id
        +titulo
        +idiomaOrigen
        +idiomaDestino
        +estado
        +fechaCreacion
    }

    class Pagina {
        +id
        +numero
        +imagenUrl
        +estado
        +fechaActualizacion
    }

    class RegionDeTexto {
        +id
        +tipo
        +coordenadas
        +textoOrigen
        +textoDestino
        +confianzaOCR
        +revisadaPorUsuario
    }

    class Traduccion {
        +id
        +textoGenerado
        +textoAprobado
        +estado
        +fechaGeneracion
    }

    class Idioma {
        +codigo
        +nombre
    }

    class Exportacion {
        +id
        +formato
        +fechaGeneracion
        +url
    }

    Usuario "1" --> "0..*" Album : posee
    Album "1" --> "1..*" Pagina : contiene
    Pagina "1" --> "0..*" RegionDeTexto : contiene
    RegionDeTexto "1" --> "0..1" Traduccion : genera
    Album "1" --> "0..*" Exportacion : produce
    Album "1" --> "1" Idioma : idiomaOrigen
    Album "1" --> "1" Idioma : idiomaDestino
```

## Descripción de los componentes

| Componente | Función | Tecnología propuesta |
| --- | --- | --- |
| **Cliente Web (SPA)** | Interfaz de usuario: login, gestión de álbumes/páginas, visor de páginas con regiones de texto, editor de traducciones, panel de progreso. Diseño responsivo. | React (o Next.js) + TypeScript, Tailwind CSS |
| **API Gateway / Backend de aplicación** | Expone la API REST consumida por el cliente; orquesta la lógica de negocio (álbumes, páginas, traducciones); valida autenticación y autorización en cada petición. | Node.js con Express o NestJS |
| **Servicio de Autenticación** | Registro, inicio/cierre de sesión, recuperación de acceso; emisión y validación de tokens JWT; hash de contraseñas. | JWT + bcrypt (o proveedor externo tipo Firebase Auth/Auth0 si se prefiere no gestionarlo directamente) |
| **Módulo de Álbumes y Páginas** | Lógica de negocio de creación/edición/eliminación de álbumes, carga de páginas, cálculo de progreso por álbum. | Módulo dentro del backend, capa de servicios/casos de uso |
| **Adaptador de OCR** | Traduce las peticiones del sistema hacia un proveedor externo de OCR (o motor propio), normaliza el resultado (regiones + texto + confianza) al modelo de dominio de PaneLingo. | Adaptador/wrapper en backend sobre un servicio externo de OCR (p. ej. Google Cloud Vision) o motor propio |
| **Adaptador de IA de traducción** | Envía el texto de origen (con contexto de la página) a un modelo/API de IA y recibe la propuesta de traducción. | Adaptador/wrapper en backend sobre un modelo/API de IA de lenguaje |
| **Cola de trabajos (Job Queue)** | Ejecuta el OCR y la traducción IA como procesos asíncronos, evitando bloquear al usuario mientras se procesan páginas; permite reintentos y escalado independiente de estos workers. | Redis + BullMQ (o equivalente) |
| **Base de datos relacional** | Persiste usuarios, álbumes, páginas, regiones de texto, traducciones y su estado. | PostgreSQL |
| **Almacenamiento de imágenes** | Guarda las imágenes originales de las páginas cargadas, de forma privada por usuario. | Almacenamiento de objetos en la nube (p. ej. Amazon S3 / Google Cloud Storage) |
| **Servicio de Exportación** | Genera el archivo/paquete descargable con los textos traducidos aprobados por álbum o página. | Módulo dentro del backend |
| **Panel administrativo (básico)** | Consulta de estado general de la plataforma y consumo de OCR/IA/almacenamiento. | Vista restringida dentro del mismo backend/frontend (rol administrador) |

## Diagrama de componentes del sistema

```mermaid
graph TD
    U[Usuario / Traductor] -->|HTTPS| FE[Cliente Web SPA<br/>React]
    FE -->|REST API / JWT| GW[API Gateway / Backend<br/>Node.js]

    GW --> AUTH[Servicio de Autenticación]
    GW --> ALB[Módulo de Álbumes y Páginas]
    GW --> EXP[Servicio de Exportación]

    ALB --> DB[(Base de datos<br/>PostgreSQL)]
    AUTH --> DB
    EXP --> DB

    ALB -->|encola trabajo| QUEUE[[Cola de trabajos<br/>Redis / BullMQ]]

    QUEUE --> OCRW[Worker OCR]
    QUEUE --> IAW[Worker Traducción IA]

    OCRW --> OCR_EXT[(Servicio externo de OCR)]
    IAW --> IA_EXT[(API / Modelo de IA)]

    OCRW --> DB
    IAW --> DB

    ALB --> STORAGE[(Almacenamiento de imágenes<br/>S3 / Cloud Storage)]
    FE -->|carga/lectura de imágenes| STORAGE
```

**Justificación del diseño**

Se propone un **monolito modular** (un único backend desplegable, dividido internamente en módulos con responsabilidades claras: autenticación, álbumes/páginas, exportación) en lugar de microservicios independientes. Esta decisión responde a las dimensiones del sistema estimadas para el MVP (decenas de usuarios concurrentes, no miles) y al tamaño del equipo (cinco personas cubriendo frontend, backend y OCR/IA): un monolito modular reduce la complejidad operativa (un solo servicio para desplegar, monitorear y depurar) y acelera el desarrollo, sin cerrar la puerta a extraer módulos como servicios independientes más adelante si el volumen de usuarios lo justifica.

La única excepción deliberada a ese monolito es el **procesamiento de OCR e IA mediante una cola de trabajos asíncrona**. Estas operaciones son las más costosas en tiempo (varios segundos por página) y dependen de servicios externos; ejecutarlas de forma síncrona dentro de la misma petición HTTP bloquearía al usuario y degradaría el tiempo de respuesta general definido como requisito no funcional. Separarlas en workers permite: (1) que el usuario siga navegando mientras su página se procesa, (2) reintentar automáticamente si el proveedor externo de OCR/IA falla, y (3) escalar horizontalmente solo esos workers si el volumen de páginas crece, sin necesidad de escalar todo el backend.

El uso de **adaptadores** para OCR e IA (en vez de acoplar el backend directamente a un proveedor específico) responde al requisito de interoperabilidad: el equipo aún debe evaluar y comparar proveedores de OCR/IA (responsabilidad explícita del rol "Responsable de OCR e IA"), por lo que el proveedor concreto debe poder cambiarse sin reescribir la lógica de negocio.

Finalmente, se separa el **almacenamiento de imágenes** (objetos grandes y binarios) de la **base de datos relacional** (datos estructurados: usuarios, álbumes, páginas, traducciones), siguiendo la práctica estándar de no almacenar archivos binarios pesados directamente en la base de datos, lo que mantiene las consultas del backend rápidas y el almacenamiento de imágenes económicamente escalable.

# Diseño de Interfaces

## Prototipo

En el mockup interactivo de PaneLingo se pueden realizar pruebas de aceptación para verificar que el usuario comprenda y complete correctamente los flujos principales: iniciar sesión, crear un álbum, cargar una página de cómic, visualizar el texto detectado mediante OCR, revisar o editar la traducción generada, guardar el progreso y consultar proyectos en curso o finalizados. Se evaluó con el Product Owner si la navegación es intuitiva, si la información presentada es clara y si el diseño responde adecuadamente a las necesidades.


## Prueba de prototipo

A continuación se muestran diferentes flujos propuestos y probados en el desarrollo inicial. Adicional a esto, en el final enunciamos algunas apreciaciones realizadas por parte del product owner.

## Flujo de creación de cuenta e inicio de sesión.

### Pantalla de creación de cuenta
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/1a1ec07e-de7e-427f-85e4-2efa848151aa" />

### Pantalla de inicio de sesión
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/f78532c1-9740-4adf-95e5-09148be62edc" />

### Pantalla de Menú Principal
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/833a70f6-c835-448f-ad3a-f9efedff45d8" />

## Flujo de creación de album y subida de páginas, visualización y eliminación de album

### Pantalla de Menú Principal
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/e735f024-d3d8-4d34-b7cc-977014fa1d92" />

### Pantalla de creación de album
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/268a4102-cc5d-4879-8804-41e6bfd51c26" />

### Visualización de albumes 
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/718df2e1-ad9f-4782-a313-ae91317896c9" />

### Visualización de páginas del album 
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/28dc50fd-6897-4f5f-8793-de23f4d99d7c" />

### Eliminación de album
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/ae02161a-4380-4823-88d9-f35f74968d87" />

## Flujo de subida individual de páginas, revisión y edición de traducción y guardado de progreso 

### Pantalla principal de subida y escaneo de páginas 
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/70c315b6-92aa-4c0b-b462-08dc8bcc2158" />

### Pantalla de visualización de albumes 
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/718df2e1-ad9f-4782-a313-ae91317896c9" />

### Pantalla de visualización de información de album, páginas y progreso individual de cada una
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/39b93226-05fc-460c-a1b1-19a49d0e156a" />

### Pantalla de edición de página con traducción previa con IA
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/ddcb8454-cb23-4583-92c5-736a66f7a462" />

### Pantalla de revisión general del album
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/7724436e-573d-4567-8664-4198e83099fd" />

## Acuerdos con el Prodcut Owner

El product owner ha aceptado el diseño y el desarrollo teniendo en cuenta los siguientes elementos a mejorar:
1. Permitir que el usuario decida si dejar la hoja en blanco, eliminando el texto de las burbujas o casillas correspondientes.
2. Permitir cambiar las fuentes del texto e incluir nuevas fuentes si se dispone de la licencia correspondiente.


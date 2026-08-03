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

Para identificar las principales necesidades de PaneLingo se utilizarán las siguientes técnicas:

**Entrevista semiestructurada**

Se realizará una entrevista con el Product Owner, quien es traductor e intérprete profesional independiente. Su objetivo será conocer cómo realiza actualmente la traducción de cómics, qué herramientas utiliza, cuáles son las actividades que consumen más tiempo y qué espera de PaneLingo.

**Observación del proceso actual**

El Product Owner explicará o demostrará cómo traduce actualmente una página de cómic. Durante la observación se identificarán las tareas manuales, las herramientas empleadas, los problemas del reconocimiento de texto y la forma en que organiza sus proyectos.

| Técnica | Participantes | Fecha | Evidencia |
| --- | --- | --- | --- |
| Entrevista Semiestructurada | Product owner y scrum master | Fecha | Evidencia |
| Observación del proceso de traducción | Product owner y scrum master | Fecha | Evidencia |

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


### Backlog



### Sprint 1 planning


# Diseño de la Arquitectura

### Alcance


### Dimensiones del sistema y Requisitos no funcionales


### Modelado del dominio


### Descripción de los componentes


### Diagrama de componentes del sistema



### Diseño de Interfaces

# Prototipo

En el mockup interactivo de PaneLingo se pueden realizar pruebas de aceptación para verificar que el usuario comprenda y complete correctamente los flujos principales: iniciar sesión, crear un álbum, cargar una página de cómic, visualizar el texto detectado mediante OCR, revisar o editar la traducción generada, guardar el progreso y consultar proyectos en curso o finalizados. Se evaluó con el Product Owner si la navegación es intuitiva, si la información presentada es clara y si el diseño responde adecuadamente a las necesidades.


# Prueba de prototipo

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


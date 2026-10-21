> **Sprint 1 — MVP versión 1: entrega completa**
>
> 1. [Caso de negocio](#caso-de-negocio)
> 2. [Casos de prueba](#casos-de-prueba)
>    - [Reporte de pruebas del Sprint 2](#reporte-de-pruebas--sprint-2)
> 3. [Calidad del software](#calidad-del-software)
> 4. [Desarrollo MVP V1](#desarrollo-mvp-v1)
> 5. [Sustentación](#sustentación)
>
> **Anexos:** [Evidencias de integración continua](Integración-continua-y-PR-aprobados-por-pares) · [Detalle de pruebas automáticas](Sprint-1-Trazabilidad) · [Decisiones técnicas](Sprint-1-Desarrollo) · [Ceremonias](Ceremonias)

# Caso de negocio

## Sección 1. Descripción del Negocio

### 1.1 Descripción del Negocio

El negocio cliente corresponde inicialmente a la actividad profesional de un traductor e intérprete independiente/freelance, quien realiza proyectos de traducción y requiere herramientas que le permitan mejorar la eficiencia, organización y continuidad de su trabajo.

En el contexto específico de los cómics, manga y webtoons, el proceso de traducción puede involucrar varias actividades separadas: obtención y organización de las páginas, extracción del texto contenido en las imágenes, traducción, revisión, corrección y administración de los avances. Al utilizar herramientas independientes para cada etapa, el flujo de trabajo puede volverse fragmentado y requerir tareas manuales repetitivas.

PaneLingo surge como una solución software orientada a centralizar este proceso. La plataforma permitirá que el traductor gestione sus proyectos mediante una cuenta personal, organice cada obra en álbumes, cargue páginas completas y utilice OCR e inteligencia artificial como herramientas de apoyo para extraer y traducir el contenido. El usuario mantendrá el control sobre la revisión y corrección de los resultados.

Aunque el producto parte de las necesidades de un traductor profesional independiente, su aplicación puede extenderse posteriormente a pequeños equipos de localización, creadores independientes y pequeñas editoriales.

### 1.2 Misión y Visión

**Misión**

- Facilitar el trabajo de traducción y localización de cómics mediante una plataforma que integre organización de proyectos, OCR e inteligencia artificial, reduciendo tareas repetitivas sin eliminar la revisión y el criterio profesional del traductor.

**Visión**

- Convertir a PaneLingo en una plataforma especializada de referencia para la traducción y localización de contenido gráfico, permitiendo que traductores, creadores y equipos pequeños administren todo su flujo de trabajo desde un mismo entorno.

La misión y visión se relacionan directamente con PaneLingo porque la solución no busca reemplazar al traductor, sino asistirlo y centralizar su trabajo. El OCR disminuye la necesidad de transcripción manual, la IA proporciona una propuesta inicial de traducción y las herramientas de organización permiten conservar y continuar los proyectos.

A largo plazo, esta estructura también permite que PaneLingo evolucione desde una herramienta utilizada por traductores individuales hacia una plataforma capaz de apoyar procesos más amplios de localización.

## Sección 2. Análisis del Mercado

### 2.1 Investigación de Mercado

PaneLingo se encuentra en la intersección de tres áreas: traducción asistida por inteligencia artificial, reconocimiento de texto mediante OCR y distribución/localización de cómics digitales.

Existe un mercado internacional considerable para el contenido gráfico digital. La Korea Creative Content Agency reportó que la industria surcoreana de webtoons alcanzó aproximadamente 2.285,6 mil millones de wones en ingresos durante 2024, un crecimiento del 4,4 % frente al año anterior. Además, las exportaciones se distribuyeron principalmente entre Japón, Norteamérica, China, Sudeste Asiático y Europa, evidenciando la necesidad de distribuir contenido entre mercados que utilizan diferentes idiomas.

Esta internacionalización también puede observarse en plataformas de distribución. WEBTOON Entertainment reporta actualmente alrededor de 155 millones de usuarios activos mensuales, más de 27 millones de creadores y presencia en más de 150 países. Estos datos no representan directamente el mercado de PaneLingo, pero sí muestran la escala internacional del ecosistema de historias gráficas digitales en el cual pueden existir necesidades de traducción y localización.

### Soluciones existentes

El mercado ya contiene productos que resuelven diferentes partes del mismo problema:

| Solución | Características relevantes | Modelo / precio actual | 
| --- | --- | --- | 
| Ichigo Reader | Traducción de manga, OCR para japonés, chino y coreano, traducción mediante extensión y carga de imágenes. | Prueba gratuita; Tier 1 USD 5,99/mes y Tier 2 USD 19,99/mes. | 
| AI Manga Translator | OCR, detección automática de globos, traducción mediante IA, eliminación del texto y composición automática. | Desde USD 4,99 por 100 páginas; suscripción de 900 páginas por USD 12,90/mes. | 
| ImageTrans | Herramienta especializada en imágenes y cómics con detección de texto, múltiples OCR, traducción, edición y exportación. | USD 10,99 para uso personal y USD 299 para uso comercial, pago único. | 

Ichigo Reader confirma públicamente sus modalidades y precios actuales. AI Manga Translator ofrece paquetes y suscripciones por número de páginas y afirma incluir detección de globos, traducción IA e inserción del contenido. ImageTrans ofrece un conjunto amplio de funciones de OCR, traducción y edición especializado en cómics, además de licencias personales y comerciales.

La existencia de estas herramientas confirma que existe interés por automatizar parte del proceso de traducción de contenido gráfico. Al mismo tiempo, PaneLingo pretende diferenciarse poniendo mayor énfasis en la administración persistente del proyecto y en el flujo de trabajo del traductor, en lugar de limitarse a proporcionar una traducción inmediata de una imagen.

### Fuentes consultadas

- Korea Creative Content Agency (KOCCA), 2025 Webtoon Industry Survey: estadísticas de tamaño y exportación de la industria.
https://sitehomebos.kocca.kr/kocca/koccanews/reportview.do?menuNo=204767&nttNo=1079

- WEBTOON Entertainment — Investor Relations: alcance internacional, usuarios y creadores. 
https://ir.webtoon.com/

- Ichigo Reader — Pricing: características y modelo comercial de un competidor especializado.
https://ichigoreader.com/subscription

- AI Manga Translator — Pricing: características y precios de una alternativa especializada.
https://ai-manga-translator.com/es/pricing

- ImageTrans — BasicCAT: funciones y licencias de una herramienta de escritorio especializada en cómics.
https://www.basiccat.org/imagetrans/

### 2.2 Segmentación del Mercado

Se identifican inicialmente cuatro segmentos potenciales:

| Segmento | Necesidades principales | 
| --- | --- | 
| Traductores profesionales freelance | Reducir tareas repetitivas, organizar varios proyectos, conservar avances y mantener control sobre la calidad de la traducción. | 
| Pequeños equipos de traducción/localización | Centralizar páginas y traducciones, mantener consistencia y conocer el estado del trabajo. | 
| Creadores y pequeñas editoriales | Llevar sus obras a otros idiomas mediante un proceso más accesible y organizado. | 
| Estudiantes y aficionados | Traducir contenido gráfico mediante una herramienta sencilla que combine OCR y traducción asistida. | 

### Segmento prioritario

Durante las primeras etapas del producto, el segmento prioritario será el de traductores profesionales independientes.

La elección se fundamenta principalmente en que el Product Owner de PaneLingo pertenece directamente a este segmento, permitiendo validar el producto con experiencia profesional real y observar si las funcionalidades propuestas responden efectivamente a las necesidades del proceso de traducción.

Los demás segmentos representan oportunidades posteriores de expansión y deberán ser validados independientemente antes de considerarse mercados objetivo consolidados.

### 2.3 Clientes Objetivo

**Cliente objetivo principal: traductor freelance**

El cliente inicial de PaneLingo es un profesional que realiza trabajos de traducción de manera independiente y que necesita administrar su tiempo y proyectos eficientemente.

Entre sus comportamientos y preferencias relevantes se encuentran:

- Trabaja con varios archivos y recursos digitales durante un proyecto.
- Necesita poder detener y continuar su trabajo sin perder avances.
- Valora la automatización cuando reduce tareas mecánicas.
- Necesita revisar y modificar las traducciones antes de considerarlas terminadas.
- Requiere mantener sus proyectos organizados independientemente.
- Busca reducir el tiempo dedicado a transcribir manualmente textos presentes en imágenes.
- Prefiere que la inteligencia artificial actúe como herramienta de asistencia y no como sustitución de su criterio profesional.

**Cliente objetivo secundario**

Como expansión futura se contemplan pequeños equipos de localización, traductores especializados en manga/webtoon, creadores independientes y pequeñas editoriales que necesiten realizar traducciones sin construir una infraestructura propia para OCR, almacenamiento y procesamiento mediante IA.

Una de las hipótesis de negocio a validar durante el desarrollo será determinar cuáles de estos grupos muestran una mayor disposición real a utilizar y eventualmente pagar por PaneLingo.

## Sección 3. Producto o Servicio

### 3.1 Descripción del Producto / Servicio

PaneLingo es una aplicación web especializada en la gestión y traducción asistida de cómics, manga y webtoons.

El producto centraliza las principales etapas del proceso dentro de una cuenta personal. Entre las funcionalidades planteadas se encuentran:

- Creación e inicio de sesión de usuarios.
- Organización de cada cómic mediante álbumes independientes.
- Configuración de idiomas de origen y destino.
- Carga y administración de imágenes completas de páginas.
- Detección de regiones que contienen texto.
- Extracción del texto mediante OCR.
- Corrección manual del texto reconocido.
- Generación de propuestas de traducción mediante IA.
- Revisión, edición y aprobación humana de las traducciones.
- Almacenamiento y recuperación del progreso.
- Consulta del estado de páginas y proyectos.
- Exportación de los resultados.

El uso de la imagen completa de la página busca proporcionar mayor contexto durante el procesamiento, en lugar de trabajar exclusivamente con frases aisladas.

El MVP se desarrolla progresivamente. El Sprint 1 se concentra en la base del sistema: acceso del usuario, creación y configuración de álbumes y administración inicial de páginas; el procesamiento OCR y la traducción asistida se incorporan en etapas posteriores del backlog. Las historias existentes ya reflejan esta progresión funcional.

**Problema que resuelve**

PaneLingo reduce la fragmentación ocasionada por utilizar varias aplicaciones independientes para organizar archivos, extraer texto, traducir y registrar el progreso.

En lugar de trasladar constantemente información entre herramientas, el usuario podrá gestionar el proceso desde un proyecto persistente asociado a su cuenta.

### 3.2 Propuesta de Valor

**Propuesta de valor principal**

- PaneLingo permite a traductores de cómics centralizar la extracción, traducción, revisión y gestión de sus proyectos en una sola plataforma, utilizando OCR e IA para reducir trabajo repetitivo mientras el profesional conserva el control sobre el resultado final.

Los principales beneficios para el cliente son:

**Mayor eficiencia:** automatización de actividades como la detección y extracción inicial del texto.

**Organización:** cada obra dispone de su propio álbum, páginas y estado de progreso.

**Continuidad:** los proyectos pueden guardarse y retomarse posteriormente.

**Control profesional:** el traductor puede revisar y modificar tanto el OCR como la traducción generada.

**Contexto:** el procesamiento parte de imágenes completas de páginas para disponer de más información que una frase aislada.

**Centralización:** las diferentes etapas del flujo se realizan desde una misma plataforma.

**Relación entre la propuesta de valor y las épicas**

Cada atributo de la propuesta de valor se conecta con una épica del backlog, y cada épica se descompone en historias de usuario:

| Atributo de valor | Épica relacionada | Cómo aporta valor | 
| --- | --- | --- | 
| Acceso persistente | EP-01 Gestión de acceso y cuenta | Permite conservar el trabajo dentro de una cuenta personal. | 
| Organización | EP-02 Gestión de álbumes y proyectos | Separa y administra cada obra como un proyecto independiente. | 
| Manejo del contenido | EP-03 Gestión de páginas | Centraliza las imágenes que serán traducidas. | 
| Reducción de transcripción manual | EP-04 Extracción y revisión mediante OCR | Detecta y extrae automáticamente texto de las páginas. | 
| Aceleración de la traducción | EP-05 Traducción asistida y revisión | Genera propuestas mediante IA manteniendo la revisión humana. | 
| Continuidad del trabajo | EP-06 Gestión del progreso | Guarda los avances y permite continuar posteriormente. | 
| Utilización del resultado | EP-07 Finalización y exportación | Permite obtener el trabajo terminado fuera de PaneLingo. | 

De esta forma, las funcionalidades no se plantean de manera independiente: cada épica contribuye directamente a uno o varios atributos de la propuesta de valor, mientras que las historias de usuario descomponen dichos atributos en comportamientos concretos que pueden implementarse y validar.

# Casos de prueba

## 1. Objetivo

Validar que las funcionalidades comprometidas para el Sprint 1 de PaneLingo cumplen con las historias de usuario y sus criterios de aceptación antes de ser consideradas terminadas.

El alcance de las pruebas comprende:

- Registro y acceso de usuarios.
- Cierre y recuperación de sesión.
- Creación y configuración de álbumes.
- Edición de álbumes.
- Carga de páginas.
- Eliminación de páginas.

## 2. Diseño de Casos de Prueba

### 2.1 Convención utilizada

Se utilizarán los siguientes identificadores:

- HU: Historia de Usuario.
- CA: Criterio de Aceptación.
- CP: Caso de Prueba.
- BUG: Error encontrado durante la ejecución.

Ejemplo:

HU-09 → CA-09.1 → CP-09.1 → BUG-043

Los bugs se numeran con el número de su issue en GitHub (BUG-043 es el issue #43), igual que las historias de usuario (HU-09 es el issue #9).

Los criterios de aceptación se redactan utilizando la estructura especificada por el documento maestro:

Dado que... / Cuando... / Entonces...

El backlog original ya define criterios verificables para las historias del Sprint 1. A continuación se reformulan para adaptarlos al formato solicitado.

Cada historia tiene además sus criterios y casos de prueba en su issue del [backlog](https://github.com/RestrepoJuanP/PaneLingo/issues). Los casos de prueba adicionales están en la [sección 7](#7-casos-de-prueba-adicionales).

## 3. Criterios de aceptación y casos de prueba

### HU-01 — Crear cuenta de usuario

**Historia de usuario:**  
Como traductor, quiero crear una cuenta personal para poder acceder a PaneLingo y gestionar mis proyectos de traducción.

### Criterios de aceptación

**CA-01.1:** Dado que un visitante se encuentra en el formulario de registro, cuando completa correctamente todos los campos obligatorios y confirma el registro, entonces el sistema debe crear su cuenta.

**CA-01.2:** Dado que existen campos obligatorios incompletos o inválidos, cuando el usuario intenta registrarse, entonces el sistema debe impedir la creación de la cuenta e informar los errores.

### CP-01.1 — Registro exitoso — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | El usuario no posee una cuenta con el correo utilizado. |
| **Datos** | Nombre válido, correo válido y contraseña válida. |
| **Pasos** | 1. Abrir registro. 2. Completar campos. 3. Presionar “Crear cuenta”. |
| **Resultado esperado** | Se crea la cuenta y se muestra confirmación. |
| **CA relacionado** | CA-01.1 |
| **Estado** | Aprobada |

### CP-01.2 — Registro con datos incompletos — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario en pantalla de registro. |
| **Datos** | Campo obligatorio vacío. |
| **Pasos** | Completar parcialmente el formulario e intentar registrarse. |
| **Resultado esperado** | No se crea la cuenta y se indican los campos que requieren corrección. |
| **CA relacionado** | CA-01.2 |
| **Estado** | Aprobada |

### HU-02 — Iniciar sesión

**Historia de usuario:**  
Como traductor, quiero iniciar sesión para acceder a mis álbumes y traducciones guardadas.

### Criterios de aceptación

**CA-02.1:** Dado que el usuario posee una cuenta válida, cuando introduce correctamente sus credenciales, entonces debe acceder al panel principal.

**CA-02.2:** Dado que las credenciales son incorrectas, cuando intenta iniciar sesión, entonces el sistema debe rechazar el acceso e informar el error.

### CP-02.1 — Inicio de sesión exitoso — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Existe una cuenta registrada. |
| **Pasos** | Introducir correo y contraseña correctos y seleccionar “Iniciar sesión”. |
| **Resultado esperado** | El usuario accede al panel principal. |
| **CA relacionado** | CA-02.1 |
| **Estado** | Aprobada |

### CP-02.2 — Contraseña incorrecta — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe una cuenta registrada. |
| **Pasos** | Introducir correo correcto y contraseña incorrecta. |
| **Resultado esperado** | El acceso es rechazado y aparece un mensaje de error. |
| **CA relacionado** | CA-02.2 |
| **Estado** | Aprobada |

---

### HU-03 — Cerrar sesión

**Historia de usuario:**  
Como traductor, quiero cerrar sesión para proteger el acceso a mi información y proyectos.

### Criterios de aceptación

**CA-03.1:** Dado que el usuario tiene una sesión activa, cuando selecciona cerrar sesión, entonces el sistema debe finalizarla y redirigirlo a una pantalla pública.

**CA-03.2:** Dado que el usuario ya cerró sesión, cuando intenta acceder a una vista privada, entonces el sistema debe impedir el acceso.

### CP-03.1 — Cierre correcto — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario autenticado. |
| **Pasos** | Seleccionar “Cerrar sesión”. |
| **Resultado esperado** | Sesión cerrada y redirección al inicio/login. |
| **CA relacionado** | CA-03.1 |
| **Estado** | Aprobada |

### CP-03.2 — Acceso después de cerrar sesión — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario acaba de cerrar sesión. |
| **Pasos** | Intentar abrir directamente una URL privada. |
| **Resultado esperado** | El sistema bloquea el acceso y solicita autenticación. |
| **CA relacionado** | CA-03.2 |
| **Estado** | Aprobada |

---

### HU-04 — Recuperar contraseña

**Historia de usuario:**  
Como traductor, quiero recuperar el acceso a mi cuenta cuando olvide mi contraseña para poder continuar trabajando en mis proyectos.

### Criterios de aceptación

**CA-04.1:** Dado que existe una cuenta asociada al usuario, cuando inicia correctamente el proceso de recuperación, entonces debe poder restablecer su acceso.

**CA-04.2:** Dado que los datos suministrados no permiten identificar una cuenta, cuando se solicita recuperación, entonces el sistema no debe modificar ninguna contraseña.

### CP-04.1 — Recuperación exitosa — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Existe la cuenta indicada. |
| **Pasos** | Solicitar recuperación, completar el procedimiento y definir una nueva contraseña. |
| **Resultado esperado** | La nueva contraseña permite iniciar sesión. |
| **CA relacionado** | CA-04.1 |
| **Estado** | Aprobada |

### CP-04.2 — Cuenta inexistente — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | El correo ingresado no corresponde a una cuenta. |
| **Pasos** | Solicitar recuperación utilizando ese correo. |
| **Resultado esperado** | No se envía ningún correo, no cambia ninguna contraseña y se muestra la misma confirmación que con un correo registrado, sin revelar si la cuenta existe. |
| **CA relacionado** | CA-04.2 |
| **Estado** | Aprobada |

---

### HU-05 — Crear álbum

**Historia de usuario:**  
Como traductor, quiero crear un álbum para organizar las páginas pertenecientes a un mismo cómic, manga o webtoon.

### Criterios de aceptación

**CA-05.1:** Dado que un usuario está autenticado, cuando registra correctamente la información requerida para un álbum, entonces el sistema debe crear el álbum y asociarlo a su cuenta.

**CA-05.2:** Dado que falta información obligatoria del álbum, cuando intenta crearlo, entonces el sistema debe impedir la operación e indicar la información faltante.

### CP-05.1 — Crear álbum correctamente — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario autenticado. |
| **Pasos** | Pulsar “Nuevo álbum”, escribir el título, elegir el idioma de origen y el de destino, y pulsar “Crear álbum”. |
| **Resultado esperado** | Se crea el álbum y queda disponible para agregar páginas. |
| **CA relacionado** | CA-05.1 |
| **Estado** | Aprobada |

### CP-05.2 — Crear álbum incompleto — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario autenticado. |
| **Pasos** | Dejar un dato obligatorio sin completar e intentar guardar. |
| **Resultado esperado** | El álbum no se crea y se muestra validación. |
| **CA relacionado** | CA-05.2 |
| **Estado** | Aprobada |

---

### HU-06 — Asignar título al álbum

**Historia de usuario:**  
Como traductor, quiero asignar un título a un álbum para identificar fácilmente mi proyecto de traducción.

### Criterios de aceptación

**CA-06.1:** Dado que el usuario crea o edita un álbum, cuando introduce un título válido y guarda, entonces este debe almacenarse y mostrarse asociado al álbum.

**CA-06.2:** Dado que el título es obligatorio, cuando el usuario intenta guardar un título vacío, entonces el sistema debe impedir la operación.

### CP-06.1 — Asignación correcta del título — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario creando o editando un álbum. |
| **Pasos** | Escribir un título válido y guardar. |
| **Resultado esperado** | El título aparece correctamente asociado al álbum. |
| **CA relacionado** | CA-06.1 |
| **Estado** | Aprobada |

### CP-06.2 — Título vacío — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario creando/editando álbum. |
| **Pasos** | Dejar título vacío e intentar guardar. |
| **Resultado esperado** | El sistema solicita un título y no guarda información inválida. |
| **CA relacionado** | CA-06.2 |
| **Estado** | Aprobada |

---

### HU-07 — Configurar idiomas del álbum

**Historia de usuario:**  
Como traductor, quiero seleccionar el idioma de origen y el idioma de destino de un álbum para definir cómo se realizará la traducción.

### Criterios de aceptación

**CA-07.1:** Dado que el usuario configura un álbum, cuando selecciona los idiomas de origen y destino y guarda, entonces ambos deben quedar asociados al álbum.

**CA-07.2:** Dado que falta uno de los idiomas requeridos, cuando se intenta guardar la configuración, entonces el sistema debe impedir guardar una configuración incompleta.

### CP-07.1 — Configurar idiomas — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum en creación o edición. |
| **Pasos** | Seleccionar idioma origen, idioma destino y guardar. |
| **Resultado esperado** | Ambos idiomas quedan almacenados. |
| **CA relacionado** | CA-07.1 |
| **Estado** | Aprobada |

### CP-07.2 — Idioma faltante — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Álbum en configuración. |
| **Pasos** | Seleccionar únicamente uno de los idiomas e intentar guardar. |
| **Resultado esperado** | Se solicita completar la configuración. |
| **CA relacionado** | CA-07.2 |
| **Estado** | Aprobada |

---

### HU-08 — Editar álbum

**Historia de usuario:**  
Como traductor, quiero modificar la información de un álbum para mantener actualizados los datos de mi proyecto.

### Criterios de aceptación

**CA-08.1:** Dado que el usuario posee un álbum, cuando modifica información válida y guarda, entonces los nuevos valores deben persistir.

**CA-08.2:** Dado que el usuario inició una edición, cuando selecciona cancelar, entonces el sistema debe conservar la información anterior.

### CP-08.1 — Editar y guardar — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Existe un álbum perteneciente al usuario. |
| **Pasos** | Abrir el álbum, pulsar “Editar álbum”, cambiar el título o los idiomas y pulsar “Guardar cambios”. |
| **Resultado esperado** | Se muestran los nuevos valores al volver a consultar el álbum. |
| **CA relacionado** | CA-08.1 |
| **Estado** | Aprobada |

### CP-08.2 — Cancelar edición — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Existe un álbum. |
| **Pasos** | Modificar información y seleccionar “Cancelar”. |
| **Resultado esperado** | Los cambios se descartan y se mantienen los valores anteriores. |
| **CA relacionado** | CA-08.2 |
| **Estado** | Aprobada |

---

### HU-09 — Cargar páginas

**Historia de usuario:**  
Como traductor, quiero cargar imágenes completas de páginas de cómic para comenzar el proceso de extracción y traducción del contenido.

### Criterios de aceptación

**CA-09.1:** Dado que el usuario está dentro de un álbum, cuando selecciona imágenes válidas y realiza la carga, entonces estas deben quedar asociadas y visibles en el álbum.

**CA-09.2:** Dado que se intenta cargar un archivo no permitido o inválido, cuando el sistema procesa la solicitud, entonces debe rechazar el archivo e informar al usuario.

### CP-09.1 — Carga de página válida — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario autenticado y álbum existente. |
| **Datos** | Imagen JPG, JPEG, PNG o WEBP de hasta 10 MB. |
| **Pasos** | Abrir el álbum, pulsar “Añadir páginas”, elegir la imagen con “Elegir archivos” y pulsar “Cargar páginas”. |
| **Resultado esperado** | La página aparece dentro del álbum. |
| **CA relacionado** | CA-09.1 |
| **Estado** | Aprobada |

### CP-09.2 — Archivo no permitido — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | Usuario dentro de un álbum. |
| **Datos** | Archivo con formato no admitido (por ejemplo, un PDF) o que supera los 10 MB. |
| **Pasos** | Intentar cargar el archivo. |
| **Resultado esperado** | El archivo no se almacena y se informa el motivo. |
| **CA relacionado** | CA-09.2 |
| **Estado** | Aprobada |

---

### HU-10 — Eliminar páginas

**Historia de usuario:**  
Como traductor, quiero eliminar páginas de un álbum para retirar las que ya no necesito o que cargué por error.

### Criterios de aceptación

**CA-10.1:** Dado que una página pertenece a un álbum del usuario, cuando solicita eliminarla y confirma la acción, entonces la página debe eliminarse del álbum.

**CA-10.2:** Dado que el usuario inicia la eliminación, cuando cancela la confirmación, entonces la página debe permanecer sin cambios.

### CP-10.1 — Eliminar página — Happy Path

| Campo | Descripción |
|---|---|
| **Precondición** | El álbum contiene al menos una página. |
| **Pasos** | Pulsar el botón de eliminar de la página y confirmar con “Eliminar página”. |
| **Resultado esperado** | La página deja de aparecer en el álbum. |
| **CA relacionado** | CA-10.1 |
| **Estado** | Aprobada |

### CP-10.2 — Cancelar eliminación — Flujo alternativo

| Campo | Descripción |
|---|---|
| **Precondición** | El álbum contiene una página. |
| **Pasos** | Solicitar eliminación y seleccionar “Cancelar”. |
| **Resultado esperado** | La imagen permanece dentro del álbum. |
| **CA relacionado** | CA-10.2 |
| **Estado** | Aprobada |

### HU-12 — Detectar regiones de texto

**Historia de usuario:**  
Como traductor, quiero que el sistema detecte automáticamente las regiones con texto de una página para no tener que marcarlas a mano.

Decisiones técnicas: [ADR-001 — Proveedor de detección y OCR, y ejecución asíncrona](https://github.com/RestrepoJuanP/PaneLingo/blob/feature/HU-12-detect-text-regions/docs/adr/ADR-001-proveedor-ocr-y-tareas-asincronas.md). Implementación: [PR #54](https://github.com/RestrepoJuanP/PaneLingo/pull/54).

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

Evidencia del Quality Gate (7/7, 303 pruebas): [`docs/evidence/sprint-2/etapa-01/`](https://github.com/RestrepoJuanP/PaneLingo/tree/feature/HU-12-detect-text-regions/docs/evidence/sprint-2/etapa-01).

---

## 4. Resumen del diseño

| HU | Funcionalidad | Happy Path | Flujo alternativo |
|---|---|---|---|
| HU-01 | Crear cuenta | CP-01.1 | CP-01.2 |
| HU-02 | Iniciar sesión | CP-02.1 | CP-02.2 |
| HU-03 | Cerrar sesión | CP-03.1 | CP-03.2 |
| HU-04 | Recuperar contraseña | CP-04.1 | CP-04.2 |
| HU-05 | Crear álbum | CP-05.1 | CP-05.2 |
| HU-06 | Asignar título | CP-06.1 | CP-06.2 |
| HU-07 | Configurar idiomas | CP-07.1 | CP-07.2 |
| HU-08 | Editar álbum | CP-08.1 | CP-08.2 |
| HU-09 | Cargar páginas | CP-09.1 | CP-09.2 |
| HU-10 | Eliminar página | CP-10.1 | CP-10.2 |
| **Total** | **10 historias** | **10 CP** | **10 CP** |

Se diseñan inicialmente **20 casos de prueba**, correspondientes a un *happy path* y un flujo alternativo por cada historia de usuario del Sprint 1.

---
## 5. Ejecución de las Pruebas y Reporte de Errores

### 5.1 Procedimiento de ejecución

Para cada caso de prueba, el integrante responsable deberá:

1. Preparar las precondiciones indicadas.
2. Ejecutar exactamente los pasos definidos.
3. Comparar el resultado obtenido con el resultado esperado.
4. Clasificar la prueba como **Aprobada**, **Fallida** o **Bloqueada**.
5. Adjuntar evidencia de la ejecución.
6. Si falla, registrar un bug.
7. Asociar el bug con el caso de prueba y la historia de usuario correspondientes.

**Estados propuestos**

| Estado | Significado |
|---|---|
| **Pendiente** | Todavía no se ha ejecutado. |
| **Aprobada** | El resultado real coincide con el esperado. |
| **Fallida** | El resultado real no coincide con el esperado. |
| **Bloqueada** | No puede ejecutarse debido a otra funcionalidad o error. |

### 5.2 Registro de ejecución

Las fechas y horas son de Colombia y coinciden con los registros de GitHub: la fusión de cada historia, la apertura de cada bug y la fusión de su corrección.

| CP | Fecha de ejecución | Resultado | Comportamiento inesperado | Reejecución tras la corrección |
|---|---|---|---|---|
| CP-01.1 | 04/09/2026 | Aprobada | — | — |
| CP-01.2 | 04/09/2026 | Aprobada | — | — |
| CP-02.1 | 04/09/2026 | Aprobada | — | — |
| CP-02.2 | 04/09/2026 | Aprobada | — | — |
| CP-03.1 | 04/09/2026 | Aprobada | — | — |
| CP-03.2 | 04/09/2026 | Aprobada | — | — |
| CP-04.1 | 04/09/2026 | Aprobada | — | — |
| CP-04.2 | 04/09/2026 | Aprobada | — | — |
| CP-05.1 | 04/09/2026 | Aprobada | — | — |
| CP-05.2 | 04/09/2026 | Aprobada | — | — |
| CP-06.1 | 04/09/2026 | Aprobada | — | — |
| CP-06.2 | 04/09/2026 | Aprobada | — | — |
| CP-07.1 | 04/09/2026 | Aprobada | — | — |
| CP-07.2 | 04/09/2026 | Aprobada | — | — |
| CP-08.1 | 04/09/2026 | Aprobada | — | — |
| CP-08.2 | 04/09/2026 | Aprobada | — | — |
| CP-09.1 | 04/09/2026 21:37 | Aprobada | [BUG-043](https://github.com/RestrepoJuanP/PaneLingo/issues/43): la zona de carga no mostraba los archivos seleccionados | 04/09/2026 21:59, tras el PR #44 — Aprobada |
| CP-09.2 | 04/09/2026 | Aprobada | — | — |
| CP-10.1 | 07/09/2026 11:57 | Aprobada | [BUG-046](https://github.com/RestrepoJuanP/PaneLingo/issues/46): comentarios de plantilla visibles en la rejilla de páginas | 07/09/2026 12:28, tras el PR #47 — Aprobada |
| CP-10.2 | 07/09/2026 11:57 | Aprobada | [BUG-046](https://github.com/RestrepoJuanP/PaneLingo/issues/46): el mismo defecto visual | 07/09/2026 12:28, tras el PR #47 — Aprobada |

**Sobre los dos bugs:** ninguno impedía el resultado esperado de su caso de prueba. En CP-09.1 la página sí quedaba cargada en el álbum, y en CP-10.1 y CP-10.2 la página sí se eliminaba o se conservaba según correspondía. Por eso los casos se clasifican como aprobados, y los defectos se registraron como **comportamientos inesperados** detectados durante la ejecución, cada uno con su issue, su corrección y su reejecución.

### Evidencias por cada CP:

(Durante la captura de las evidencias se observan algunos de los bugs documentados, estos ya fueron solucionados como se puede ver en la demostración hecha al PO del avance final del sprint) 

- **CP-01.1**:

Muestra el caso de éxito con un mensaje de bienvenida para el usuario tras la creación de su cuenta

<img width="872" height="114" alt="image" src="https://github.com/user-attachments/assets/1acd4857-f409-4455-95de-21862bd08f37" />

- **CP-01.2**:

En el caso alternativo, muestra como a la hora de crear la cuenta es obligatorio llenar ciertos campos para poder proceder exitosamente

<img width="634" height="143" alt="image" src="https://github.com/user-attachments/assets/ce707dcf-a95c-4124-b1a0-2024646c05ba" />

<img width="680" height="326" alt="image" src="https://github.com/user-attachments/assets/0507aa9f-14a9-42e0-91cd-769dc20839f7" />

- **CP-02.1**:

En el caso exitoso, el usuario inicia sesión normalmente y puede ver su perfil y la opción para cerrar la sesión

<img width="384" height="139" alt="image" src="https://github.com/user-attachments/assets/07148398-6c13-47c6-9b4a-1eadb2c8a560" />

- **CP-02.2**:

En el caso alternativo, salta un mensaje que avisa al usuario que los datos para el inicio de sesión no son correctos

<img width="827" height="1122" alt="image" src="https://github.com/user-attachments/assets/b8d36ca9-704c-4988-a6e3-b2b3e7daf369" />

- **CP-03.1**:

En el caso exitoso, se devuelve al usuario a la pantalla de inicio de sesión y se muestra una notificación que confirma el cierre de la sesión

<img width="513" height="100" alt="image" src="https://github.com/user-attachments/assets/cbf664e2-cffa-4083-aee8-020d58dfa866" />

- **CP-03.2**:

Al intentar entrar nuevamente a la sesión con la URL privada, la web pide nuevamente la autenticación del usuario por lo que esta lo lleva nuevamente a la página de inicio

<img width="2442" height="1206" alt="image" src="https://github.com/user-attachments/assets/fd08cecd-c9fd-4394-abfd-661655967b96" />

- **CP-04.1**:

En el caso exitoso se envía un correo con un link que permitiría al usuario elegir una contraseña nueva

<img width="730" height="819" alt="image" src="https://github.com/user-attachments/assets/4a5f3f0e-55ed-410c-b67e-8da195721d8b" />

<img width="673" height="745" alt="image" src="https://github.com/user-attachments/assets/597d62ea-a172-4e4a-95e7-c91134c044a5" />

<img width="662" height="670" alt="image" src="https://github.com/user-attachments/assets/c9046427-e377-431b-a658-8d399cb41e66" />

- **CP-04.2**:

En el caso alternativo, si el correo de la cuenta no se encuentra registrado en la base de datos, no se enviará ningún correo

<img width="528" height="667" alt="image" src="https://github.com/user-attachments/assets/d7db4115-e2c8-405a-9ba9-79fd97f8c46f" />

<img width="707" height="472" alt="image" src="https://github.com/user-attachments/assets/0ea6b867-d576-456d-8d02-a2da10553c38" />

- **CP-05.1**:

El caso exitoso permite la creación del álbum con la asignación de un nombre y los idiomas que se trabajan en este

<img width="2213" height="312" alt="image" src="https://github.com/user-attachments/assets/99f82e9e-df38-48cd-9691-2f02693b4d44" />

<img width="420" height="767" alt="image" src="https://github.com/user-attachments/assets/4f681047-545e-4eb0-84b9-fa5c2d0eadcd" />

<img width="666" height="459" alt="image" src="https://github.com/user-attachments/assets/49aa313c-e926-4456-80a8-da2ff7d5731f" />

- **CP-05.2**:

En el flujo alternativo se pide completar campos obligatorios para poder crear un álbum, el usuario vera un mensaje indicando llenar dichos campos

<img width="525" height="1000" alt="image" src="https://github.com/user-attachments/assets/b0c4f73c-6fd9-4f8f-b502-b2f6eb42c94c" />

- **CP-06.1**:

En el caso exitoso, se permite renombrar un álbum ya existente

<img width="549" height="281" alt="image" src="https://github.com/user-attachments/assets/771c63b0-78d0-4a09-91f5-4922eda9a514" />

<img width="797" height="107" alt="image" src="https://github.com/user-attachments/assets/ac6eb443-ad7f-487b-a46a-2d95a64b41b8" />

<img width="251" height="757" alt="image" src="https://github.com/user-attachments/assets/d6f2ace6-4379-4491-8191-ffc391526760" />

- **CP-06.2**:

En el flujo alternativo se pide al usuario completar el campo para poder cumplir el caso de éxito

<img width="388" height="197" alt="image" src="https://github.com/user-attachments/assets/7a8469bd-eab2-40fc-b2e3-32bf6c399dbf" />

- **CP-07.1**:

En el caso exitoso se permite la configuración de los idiomas que se trabajan en un álbum

<img width="472" height="943" alt="image" src="https://github.com/user-attachments/assets/05dd8540-4723-4c84-86b9-3e60b1c76425" />

<img width="990" height="1185" alt="image" src="https://github.com/user-attachments/assets/68ddce6b-d13f-4ece-95e4-72bdc6c091db" />

- **CP-07.2**:

En el flujo alternativo, se le pide al usuario que elija los idiomas del álbum para poder completar el caso de éxito

 
<img width="552" height="1161" alt="image" src="https://github.com/user-attachments/assets/e5f827fa-9fe0-48e5-ba3c-4801b0f89cde" />

- **CP-08.1**:

En el caso exitoso, se muestra una notificación abajo en la pantalla tras la actualización de los datos del álbum

<img width="2270" height="673" alt="image" src="https://github.com/user-attachments/assets/0db248ee-3dbd-4bb0-8b9d-5537c90325b2" />

<img width="2273" height="1344" alt="image" src="https://github.com/user-attachments/assets/c5895ea3-8256-4975-951d-e3fbc4ffa0c5" />

- **CP-08.2**:

En el flujo alternativo, el usuario simplemente da a "cancelar" en lugar de "guardar cambios" por lo que no ocurre nada y el álbum se mantiene igual

<img width="531" height="1196" alt="image" src="https://github.com/user-attachments/assets/2dac810c-07db-41da-ae2f-c65517d59edd" />

<img width="703" height="444" alt="image" src="https://github.com/user-attachments/assets/d3a48942-18fa-4d5c-b5ac-8926e2a0a0f4" />

- **CP-09.1**:

En caso exitoso, se suben páginas/archivos y estas quedan disponibles para futura edición en el álbum

<img width="685" height="437" alt="image" src="https://github.com/user-attachments/assets/5702cd85-c022-4bb8-8e98-ddfd27d45b90" />

<img width="2274" height="334" alt="image" src="https://github.com/user-attachments/assets/11073748-5ca7-4b0d-a597-6d3f2841438f" />

<img width="2277" height="1330" alt="image" src="https://github.com/user-attachments/assets/9ae1b9f1-c0bd-4f06-bd17-ee67fbc4f8c6" />

<img width="2267" height="835" alt="image" src="https://github.com/user-attachments/assets/616eaa19-1ace-43a3-8a95-7b46e08fdc97" />

- **CP-09.2**:

En el flujo alternativo, se realiza la carga de archivos incompatibles y solo se suben los archivos aceptados, se muestra una notificación de aceptación y de denegación para los archivos no aceptados

<img width="2264" height="1346" alt="image" src="https://github.com/user-attachments/assets/3ae0149d-df72-4657-8454-6d230f7eb416" />

<img width="2274" height="1339" alt="image" src="https://github.com/user-attachments/assets/0ddb6b96-ef10-42e5-b586-e448c5a7f862" />

- **CP-10.1**:

En el caso exitoso se completa la eliminación de una página ya cargada en un álbum

<img width="1175" height="465" alt="image" src="https://github.com/user-attachments/assets/aa182fe0-2fd9-485b-8655-0692c6f97898" />

<img width="472" height="350" alt="image" src="https://github.com/user-attachments/assets/3b7860f9-9414-40b3-b084-81a4826824b8" />

<img width="1701" height="960" alt="image" src="https://github.com/user-attachments/assets/8bd2c1c7-02a2-4816-8119-e5baefbbb439" />

- **CP-10.2**:

En el flujo alternativo el usuario simplemente da al botón de cancelar y el álbum se mantendrá igual

<img width="498" height="318" alt="image" src="https://github.com/user-attachments/assets/37cbb2e2-7263-41b6-997e-fc02f4ce4972" />

### 5.3 Detalle de los bugs reportados

> Los identificadores no son consecutivos porque el contador de *issues* de GitHub es **compartido con los pull requests**.

#### BUG-043 — La zona de carga no muestra los archivos seleccionados

| | |
|---|---|
| Issue | [#43](https://github.com/RestrepoJuanP/PaneLingo/issues/43) |
| Detectado en | HU-09, durante la ejecución manual de CP-09.1 |
| Rama | `fix/BUG-043-upload-queue-feedback` |
| PR | [#44](https://github.com/RestrepoJuanP/PaneLingo/issues/44) |

**Síntoma:** tras pulsar "Elegir archivos" y seleccionar, la pantalla seguía mostrando el texto inicial.

**Corrección:** cola de selección en cliente con miniatura, nombre, tamaño y estado; posibilidad de quitar archivos; aviso temprano de extensión o tamaño no admitidos.

**Lo importante de la corrección:** los límites **no se escriben en el JavaScript**. El servidor los emite como atributos de datos y el navegador los lee de ahí, con una prueba que verifica que cambiar el ajuste cambia el atributo. Y el aviso del navegador **nunca bloquea el envío**: es una comodidad, y la autoridad es el servidor.

#### BUG-046 — Comentarios de plantilla renderizados como texto visible

| | |
|---|---|
| Issue | [#46](https://github.com/RestrepoJuanP/PaneLingo/issues/46) |
| Detectado en | HU-10, revisión de la rejilla de páginas |
| Rama | `fix/BUG-046-template-comments` |
| PR | [#47](https://github.com/RestrepoJuanP/PaneLingo/issues/47) |

**Síntoma:** los comentarios `{# ... #}` de varias líneas aparecían como texto en la interfaz. La sintaxis breve de Django solo funciona en una línea.

**Alcance real, mayor que el reportado:** 46 comentarios en 35 plantillas, prácticamente todas las escritas desde la Etapa 2.

**Por qué no se detectó antes:** ninguna prueba podía delatarlo. Todas comprobaban que **apareciera** lo que debía aparecer, ninguna que **no apareciera** lo que no debía.

**Corrección:** conversión a `{% comment %} … {% endcomment %}` y tres pruebas nuevas que verifican delimitadores, texto de comentarios en las 14 pantallas principales, y sintaxis en el código de todas las plantillas.

Se corrigió además un problema **independiente**: la etiqueta `Pendiente de procesamiento` desbordaba la celda de 146 px y pisaba el botón de eliminar.

## 6. Conexión HU–CA–CP–Errores

Para garantizar la trazabilidad, cada caso de prueba debe estar relacionado con un criterio de aceptación y una historia de usuario. En caso de fallo, el bug correspondiente deberá conservar esta misma relación.

### 6.1 Matriz de trazabilidad

| Historia | Criterio | Caso de prueba | Tipo | Bug registrado |
|---|---|---|---|---|
| HU-01 | CA-01.1 | CP-01.1 | Happy Path | N/A |
| HU-01 | CA-01.2 | CP-01.2 | Alternativo | N/A |
| HU-02 | CA-02.1 | CP-02.1 | Happy Path | N/A |
| HU-02 | CA-02.2 | CP-02.2 | Alternativo | N/A |
| HU-03 | CA-03.1 | CP-03.1 | Happy Path | N/A |
| HU-03 | CA-03.2 | CP-03.2 | Alternativo | N/A |
| HU-04 | CA-04.1 | CP-04.1 | Happy Path | N/A |
| HU-04 | CA-04.2 | CP-04.2 | Alternativo | N/A |
| HU-05 | CA-05.1 | CP-05.1 | Happy Path | N/A |
| HU-05 | CA-05.2 | CP-05.2 | Alternativo | N/A |
| HU-06 | CA-06.1 | CP-06.1 | Happy Path | N/A |
| HU-06 | CA-06.2 | CP-06.2 | Alternativo | N/A |
| HU-07 | CA-07.1 | CP-07.1 | Happy Path | N/A |
| HU-07 | CA-07.2 | CP-07.2 | Alternativo | N/A |
| HU-08 | CA-08.1 | CP-08.1 | Happy Path | N/A |
| HU-08 | CA-08.2 | CP-08.2 | Alternativo | N/A |
| HU-09 | CA-09.1 | CP-09.1 | Happy Path | BUG-043 |
| HU-09 | CA-09.2 | CP-09.2 | Alternativo | N/A |
| HU-10 | CA-10.1 | CP-10.1 | Happy Path | BUG-046 |
| HU-10 | CA-10.2 | CP-10.2 | Alternativo | BUG-046 |

El flujo de trazabilidad utilizado será:

```text
Historia de Usuario
        ↓
Criterio de Aceptación
        ↓
Caso de Prueba
        ↓
Ejecución
        ↓
Bug (si falla)
        ↓
Corrección
        ↓
Reejecución
```

---

## 7. Casos de prueba adicionales

Además de los 20 casos anteriores, cada historia del Sprint 1 tiene criterios adicionales: reglas que ya estaban implementadas y probadas, pero que no figuraban como criterio. Se registran aquí con su caso de prueba. También están en el issue de cada historia, en el [backlog](https://github.com/RestrepoJuanP/PaneLingo/issues).

Los casos automáticos se ejecutaron en el pipeline de integración continua sobre `main` (commit `13934c4`, 12/09/2026): 227 pruebas, todas en verde. Qué prueba automática verifica cada caso está en el anexo [Detalle de pruebas automáticas](Sprint-1-Trazabilidad).

| HU | CA | Criterio de aceptación | CP | Tipo | Ejecución | Resultado |
|---|---|---|---|---|---|---|
| [HU-01](https://github.com/RestrepoJuanP/PaneLingo/issues/1) | CA-01.3 | Dado que ya existe una cuenta con un correo, cuando un visitante intenta registrarse con ese correo, aunque cambie mayúsculas, entonces no se crea otra cuenta y se informa que el correo ya está registrado. | CP-01.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-01](https://github.com/RestrepoJuanP/PaneLingo/issues/1) | CA-01.4 | Dado que el usuario tiene la sesión iniciada, cuando abre la pantalla de registro, entonces el sistema lo lleva a "Mis álbumes". | CP-01.4 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-02](https://github.com/RestrepoJuanP/PaneLingo/issues/2) | CA-02.3 | Dado que el usuario inicia sesión, cuando marca la casilla "Mantener la sesión iniciada", entonces la sesión dura dos semanas; si no la marca, termina al cerrar el navegador. | CP-02.3 | Happy path | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-02](https://github.com/RestrepoJuanP/PaneLingo/issues/2) | CA-02.4 | Dado que un visitante intentó abrir una página privada, cuando inicia sesión, entonces llega a esa página; si la dirección de retorno apunta a otro sitio, llega a "Mis álbumes". | CP-02.4 | Happy path | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-02](https://github.com/RestrepoJuanP/PaneLingo/issues/2) | CA-02.5 | Dado que el usuario tiene la sesión iniciada, cuando abre la pantalla de inicio de sesión, entonces el sistema lo lleva a "Mis álbumes". | CP-02.5 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-03](https://github.com/RestrepoJuanP/PaneLingo/issues/3) | CA-03.3 | Dado que el usuario cerró sesión, cuando pulsa "Atrás" en el navegador, entonces no se muestra contenido privado. | CP-03.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-04](https://github.com/RestrepoJuanP/PaneLingo/issues/4) | CA-04.3 | Dado un enlace de recuperación ya usado, alterado, caducado o con identificador inválido, cuando el usuario lo abre, entonces se indica que no es válido, se ofrece solicitar otro y la contraseña no cambia. | CP-04.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-04](https://github.com/RestrepoJuanP/PaneLingo/issues/4) | CA-04.4 | Dado un enlace de recuperación vigente, cuando el usuario escribe una contraseña débil o dos contraseñas que no coinciden, entonces la contraseña no cambia y se informa el error. | CP-04.4 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-04](https://github.com/RestrepoJuanP/PaneLingo/issues/4) | CA-04.5 | Dado que el usuario tiene sesiones abiertas en otros navegadores, cuando restablece su contraseña, entonces esas sesiones dejan de ser válidas. | CP-04.5 | Happy path | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-05](https://github.com/RestrepoJuanP/PaneLingo/issues/5) | CA-05.3 | Dado que el formulario de creación se manipula para asignar el álbum a otra cuenta, cuando se envía, entonces el álbum se crea a nombre de la cuenta con la sesión iniciada. | CP-05.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-06](https://github.com/RestrepoJuanP/PaneLingo/issues/6) | CA-06.3 | Dado un álbum propio, cuando el usuario le pone un título de un solo carácter, como "凪", entonces el título se guarda. | CP-06.3 | Happy path | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-06](https://github.com/RestrepoJuanP/PaneLingo/issues/6) | CA-06.4 | Dado un álbum propio, cuando el usuario lo renombra, entonces sus idiomas y su estado no cambian. | CP-06.4 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-06](https://github.com/RestrepoJuanP/PaneLingo/issues/6) | CA-06.5 | Dado un álbum de otra cuenta, cuando el usuario intenta renombrarlo, entonces recibe "Página no encontrada" y el título no cambia. | CP-06.5 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-07](https://github.com/RestrepoJuanP/PaneLingo/issues/7) | CA-07.3 | Dado que el usuario crea o edita un álbum, cuando elige el mismo idioma como origen y como destino, entonces el álbum no se guarda y se informa el error. | CP-07.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-08](https://github.com/RestrepoJuanP/PaneLingo/issues/8) | CA-08.3 | Dado que el usuario edita un álbum, cuando envía datos inválidos, entonces no se guarda ningún cambio, ni siquiera parcial. | CP-08.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-08](https://github.com/RestrepoJuanP/PaneLingo/issues/8) | CA-08.4 | Dado un álbum de otra cuenta, cuando el usuario intenta editarlo, entonces recibe "Página no encontrada". Además, el estado del álbum no es editable. | CP-08.4 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | CA-09.3 | Dado un lote con imágenes válidas e inválidas, cuando el usuario lo carga, entonces las válidas se cargan y las inválidas se rechazan con su motivo. | CP-09.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | CA-09.4 | Dado el formulario de carga, cuando el usuario lo envía sin archivos, entonces ve "No seleccionaste ningún archivo." | CP-09.4 | Alternativo | Sin prueba automática | Pendiente |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | CA-09.5 | Dada una imagen válida de menos de 2 megapíxeles, cuando el usuario la carga, entonces se carga con un aviso de baja resolución. | CP-09.5 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | CA-09.6 | Dada la pantalla de carga, cuando el usuario elige o arrastra archivos, entonces ve su miniatura, nombre, tamaño y estado antes de cargarlos. | CP-09.6 | Happy path | Manual, en el navegador (04/09/2026) | Aprobada |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | CA-09.7 | Dado un álbum de otra cuenta, cuando el usuario intenta cargar páginas en él, entonces recibe "Página no encontrada" y no se guarda nada. | CP-09.7 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-10](https://github.com/RestrepoJuanP/PaneLingo/issues/10) | CA-10.3 | Dada una página de un álbum de otra cuenta, cuando el usuario intenta eliminarla, entonces recibe "Página no encontrada" y la página sigue intacta. | CP-10.3 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |
| [HU-10](https://github.com/RestrepoJuanP/PaneLingo/issues/10) | CA-10.4 | Dada una página propia, cuando se abre con GET la dirección de eliminación, entonces se muestra la confirmación y no se borra nada. | CP-10.4 | Alternativo | Automática, en el pipeline de CI (12/09/2026) | Aprobada |

**Resumen:** 23 casos adicionales; 21 aprobados con prueba automática, 1 aprobado con verificación manual y 1 pendiente (CP-09.4, sin prueba automática).

---

# Reporte de pruebas — Sprint 2

> Casos de prueba ejecutados y pruebas automáticas del Sprint 2. Cubre las historias ya fusionadas en `main` (PR #54, #56 y #62). Fuente versionada: [`docs/WIKI_SPRINT_2_REPORTE_PRUEBAS.md`](https://github.com/RestrepoJuanP/PaneLingo/blob/chore/test-coverage/docs/WIKI_SPRINT_2_REPORTE_PRUEBAS.md) (PR #64).

## 1. Resumen

| Indicador | Resultado |
|---|---|
| Historias cubiertas | HU-11, HU-12, HU-13, HU-14 y HU-15 |
| Casos de prueba diseñados | 23: CP-11.2, CP-11.4, CP-12.1 a CP-12.6, CP-13.1 a CP-13.5, CP-14.1 a CP-14.5 y CP-15.1 a CP-15.5 |
| Ejecución manual de los CP | 21 aprobados (CP-15.2 en parte), 1 bloqueado (CP-13.4) y 1 cubierto solo por pruebas automáticas (CP-13.5) |
| Pruebas automáticas en `main` | **365 ejecutadas, 365 aprobadas, 0 fallidas** (6,5 s) |
| Cobertura de código | **97 %** (1382 sentencias, 48 sin cubrir); mínimo exigido en la CI: 90 % |
| Integración continua | En cada PR hacia `main` corren Ruff, Black, `manage.py check`, las pruebas con cobertura y `pip-audit`. La regla de `main` impide fusionar si fallan |
| Bugs encontrados | 1, de redacción (sección 6) |

## 2. Estrategia de pruebas automáticas

Todas las pruebas usan el proveedor de OCR simulado (`FakeOcrProvider`) y Huey en modo inmediato. No dependen de la red ni de Azure, y cada una cita en su docstring el CP que verifica.

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| **HU-11** Vista de la página: datos y navegación anterior/siguiente | Integración Django (`TestCase` + `Client`) | Recorre la petición completa y comprueba lo que ve el usuario: datos, enlaces `rel="prev/next"` y saltos de páginas eliminadas |
| **HU-11** Imágenes y miniaturas protegidas (DT-02) | Integración de control de acceso, con `subTest` por dirección | Una sola regla (404 entre cuentas, inicio de sesión sin sesión) se comprueba en las tres direcciones y en la ruta `/media/` |
| **HU-12** Agrupación de líneas y orden de lectura | Unitarias con ejemplos | Algoritmo puro con entradas y salidas exactas |
| **HU-12** Adaptador de Azure AI Vision Read | Integración con la red simulada (`unittest.mock`) | Comprueba el contrato de la API y cada error HTTP sin gastar cuota |
| **HU-12** Procesamiento y estado "Error" | Escenarios, una clase por CP | Cada criterio de aceptación tiene su prueba, incluido el fallo del servicio |
| **HU-13** Reglas de revisión: umbral, texto vacío y alfabeto | Unitarias (`SimpleTestCase`) | Lógica pura y barata de probar con muchos ejemplos de cada alfabeto |
| **HU-13** Texto y confianza guardados por región | Escenarios con el proveedor simulado | El simulado devuelve confianzas exactas, así que se prueba justo por encima y por debajo del 70 % |
| **HU-13** Comando de precisión `ocr_accuracy_report` | Integración del comando con datos sintéticos | CA-13.4 depende del juego de páginas del PO; el comando queda probado y listo |
| **HU-14** Vista dividida, filtro "Por revisar" y página sin procesar | Integración de plantillas (`assertContains`) | Verifica el HTML que recibe el usuario: orden, tipo, confianza y marcas de revisión |
| **HU-14** Selección enlazada y uso con teclado | Contrato de marcado (anclas, `data-region`, `aria-label`) + ejecución manual | Funciona sin JavaScript gracias a las anclas; el resaltado con JavaScript y el foco visible se verifican a mano (sección 5) |
| **HU-15** Corregir, restaurar y región vacía | Escenarios por vista + unitarias del servicio `albums/corrections.py` | Cubre lo guardado y el cambio de estado de la página |
| **HU-15** Aislamiento: región de otra cuenta | Integración de control de acceso | Responde 404 y la región no cambia |

Todas las funcionalidades tienen al menos una prueba de *happy path* y otra de flujo alternativo, como pide el documento del Sprint 2.

## 3. Resultados de las pruebas automáticas

Ejecución del 21/10/2026 sobre `main` (commit `00bd938`), con `coverage run manage.py test -v 2`: **365 pruebas, 0 fallos**.

| CP | Pruebas automáticas | Resultado |
|---|---|---|
| CP-11.2 Seleccionar una página | 6 | ✅ Todas aprobadas |
| CP-11.4 Imágenes de otra cuenta | 9 | ✅ |
| CP-12.1 Procesar una página | 21 | ✅ |
| CP-12.2 Regiones en orden de lectura | 11 | ✅ |
| CP-12.3 Página sin texto | 4 | ✅ |
| CP-12.4 Falla el servicio | 11 | ✅ |
| CP-12.5 Volver a procesar | 4 | ✅ |
| CP-12.6 Solo páginas propias | 4 | ✅ |
| CP-13.1 Texto y confianza por región | 3 | ✅ |
| CP-13.2 Texto en otro alfabeto | 6 | ✅ |
| CP-13.3 Región con baja confianza | 6 | ✅ |
| CP-13.4 Precisión mínima por idioma | 7 (del comando) | ✅ |
| CP-13.5 Falla el OCR en una región | 2 | ✅ |
| CP-14.1 Vista dividida | 2 | ✅ |
| CP-14.2 Relacionar región y texto | 2 | ✅ |
| CP-14.3 Destacar lo que hay que revisar | 3 | ✅ |
| CP-14.4 Página sin procesar | 1 | ✅ |
| CP-14.5 Teclado y lector de pantalla | 2 | ✅ |
| CP-15.1 Corregir una región | 5 | ✅ |
| CP-15.2 La traducción usa la corrección | 1 | ✅ |
| CP-15.3 Restaurar el texto del OCR | 2 | ✅ |
| CP-15.4 Salir con cambios sin guardar | 2 | ✅ |
| CP-15.5 Dejar vacía una región | 1 | ✅ |

El resto de las 365 son del Sprint 1 (HU-01 a HU-10, HU-49 y HU-50) y de comprobaciones transversales: rutas privadas, higiene de plantillas y sistema de diseño. Todas siguen en verde.

## 4. Cobertura de código

Medida con coverage.py sobre `accounts`, `albums` y `config`. Excluye migraciones, pruebas y los puntos de arranque `asgi.py` y `wsgi.py`, que solo inician el servidor. La configuración está en `pyproject.toml`. La CI publica el resumen en cada PR, adjunta el reporte HTML como artefacto y **falla si la cobertura baja del 90 %**.

| Módulo | Sentencias | Sin cubrir | Cobertura |
|---|---|---|---|
| **Total** | **1382** | **48** | **97 %** |
| `albums/validators.py` | 52 | 8 | 85 % |
| `albums/signals.py` | 21 | 2 | 90 % |
| `albums/views.py` | 231 | 11 | 95 % |
| `albums/models.py` | 196 | 3 | 98 % |
| `albums/processing.py`, `services.py`, `ocr/fake.py`, `ocr/review.py`, `tasks.py` | — | 0 | 100 % |
| Otros 18 archivos | — | 0 | 100 % |

Lo que queda sin cubrir son sobre todo ramas defensivas: errores de Pillow con archivos corruptos poco comunes en `validators.py`, o fallos al borrar un archivo que ya no existe en `signals.py`.

## 5. Ejecución de los casos de prueba

**Entorno:**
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

## 6. Bugs encontrados

| Bug | CP | Descripción | Gravedad | Estado |
|---|---|---|---|---|
| [BUG-063](https://github.com/RestrepoJuanP/PaneLingo/issues/63) — Concordancia en el aviso de reprocesar | CP-12.5 | Con una sola corrección, el aviso dice "Se perderán **1 corrección** que hiciste a mano"; debería decir "Se perderá 1 corrección". Está en `templates/albums/page_detail.html` y la prueba lo da por bueno | Baja: solo redacción, no impide el resultado esperado | Registrado, pendiente de corrección |

### Observaciones (no son bugs)

- **El umbral del 70 % deja pasar texto mal leído.** En la página real de *Naruto* (355 × 563 px, por debajo de la resolución recomendada), Azure unió dos globos cercanos en la región 2 y confundió caracteres. Aun así, devolvió 80 % de confianza, así que la región no se marcó para revisión. Es un dato para que el PO fije el umbral definitivo y el juego de páginas de CA-13.4. Mientras tanto, HU-15 permite corregir la región a mano.
- **La barra lateral no acompaña el desplazamiento en `main`.** Al bajar hasta el final de una página larga, la barra lateral se queda arriba, como se ve en las capturas de CP-15.1 y CP-15.3. Ya estaba reportado y está corregido en la PR #61, pendiente de fusión.

## 7. Cómo reproducir

```bash
pip install -r requirements-dev.txt
coverage run manage.py test
coverage report
```

`coverage html` genera el reporte navegable en `htmlcov/`. En GitHub, cada PR muestra el resumen de cobertura en la pestaña *Checks* y adjunta el HTML como artefacto `cobertura-html`.

---

# Calidad del Software

## 1. Tecnologías base

Para el desarrollo de PaneLingo se utilizarán:

| Tecnología | Uso |
|---|---|
| **Python** | Lenguaje principal del backend |
| **Django** | Framework web |
| **HTML/CSS/JavaScript** | Interfaz web |
| **Django Templates** | Renderizado inicial de vistas |
| **Git + GitHub** | Control de versiones |
| **Ruff** | Análisis estático |
| **Black** | Formateo automático |
| **Pillow** | Validación de imágenes y generación de miniaturas |
| **SQLite / PostgreSQL** | Base de datos: SQLite en desarrollo, PostgreSQL previsto para despliegue |
| **pip-audit** | Análisis de vulnerabilidades de las dependencias |
| **GitHub Actions** | Integración continua |

---

## 2. Estándares de nombramiento

### 2.1 Estándares seleccionados

PaneLingo seguirá principalmente:

1. **PEP 8 – Style Guide for Python Code**.
2. **Django Coding Style** como referencia adicional específica del framework.

PEP 8 establece las convenciones oficiales para nombres de módulos, clases, funciones, variables y constantes en Python. Django indica además que, salvo excepciones propias del framework, su código debe seguir PEP 8.

### Convenciones de PaneLingo

| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables | `snake_case` | `current_user` |
| Funciones | `snake_case` | `create_album()` |
| Métodos | `snake_case` | `validate_password()` |
| Parámetros | `snake_case` | `album_id` |
| Clases | `PascalCase` | `AlbumService` |
| Modelos Django | `PascalCase` | `ComicAlbum` |
| Formularios | `PascalCase` + `Form` | `AlbumForm` |
| Vistas basadas en clases | `PascalCase` + `View` | `AlbumCreateView` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_FILE_SIZE` |
| Módulos Python | minúsculas / `snake_case` | `album_service.py` |
| Apps Django | minúsculas | `accounts`, `albums` |
| Tests | prefijo `test_` | `test_create_album()` |
| Archivos de tests | prefijo `test_` | `test_album_views.py` |

### Reglas adicionales

El código fuente utilizará nombres principalmente en **inglés**, manteniendo consistencia con Python, Django, librerías externas y APIs.

Se evitarán nombres ambiguos como:

```python
a = Album()
x = request.user
img = request.FILES["file"]
```

Se preferirán nombres descriptivos:

```python
album = ComicAlbum()
current_user = request.user
comic_page = request.FILES["page"]
```

Los booleanos utilizarán nombres semánticos:

```python
is_authenticated = True
has_pages = False
is_completed = False
```

### Referencias

- PEP 8: https://peps.python.org/pep-0008/
- Django Coding Style: https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/coding-style/

---

### 2.2 Ejemplo del estándar

#### Correcto

```python
MAX_FILE_SIZE = 10_000_000


class ComicAlbum:
    def __init__(self, title, source_language, target_language):
        self.title = title
        self.source_language = source_language
        self.target_language = target_language


def create_album(album_data):
    pass
```

#### Evitar

```python
maxfilesize = 10000000


class comic_album:
    def __init__(self, t, lang1, lang2):
        self.t = t
        self.lang1 = lang1
        self.lang2 = lang2


def CreateAlbum(x):
    pass
```

---

### 2.3 Justificación

La utilización de PEP 8 permite que todos los integrantes escriban código siguiendo convenciones reconocidas por la comunidad de Python.

Esto facilita:

- Lectura del código.
- Mantenimiento.
- Revisión mediante Pull Requests.
- Incorporación de nuevos desarrolladores.
- Uso de herramientas automáticas de calidad.

Además, el estándar es coherente con las recomendaciones oficiales de Django.

---

## 3. Análisis estático de código

### 3.1 Herramienta seleccionada: Ruff

Se utilizará **Ruff** como herramienta principal de análisis estático para Python.

Ruff puede configurarse desde `pyproject.toml` y permite ejecutar reglas relacionadas con errores de Python, estilo, complejidad y convenciones de nombres. También incluye soporte para reglas de `pep8-naming`.

### Instalación

```bash
python -m pip install ruff
```

### Uso

```bash
ruff check .
```

Para aplicar automáticamente correcciones seguras:

```bash
ruff check . --fix
```

### Referencia

- Ruff: https://docs.astral.sh/ruff/

---

## 4. Configuración de Ruff

Se utilizará `pyproject.toml` como archivo central de configuración.

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "N", "B", "I", "C90"]

[tool.ruff.lint.per-file-ignores]
# Las migraciones las genera Django automáticamente; solo se ignora E501,
# por cadenas help_text heredadas de AbstractUser que Black no puede partir.
"**/migrations/*.py" = ["E501"]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.black]
line-length = 88
target-version = ["py312"]
```

El único ajuste fuera de `select` es la excepción de `E501` en las migraciones: Django las genera automáticamente y no deben reescribirse a mano.

### Significado de las reglas

| Código | Función |
|---|---|
| `E` | Errores relacionados con estilo |
| `F` | Errores comunes de Python |
| `N` | Convenciones de nombres PEP 8 |
| `B` | Posibles errores mediante flake8-bugbear |
| `I` | Organización de imports |
| `C90` | Complejidad ciclomática |

La inclusión de `N` permite que la herramienta ayude a **hacer cumplir el estándar de nombramiento**.

---

## 5. Formateo automático

### 5.1 Herramienta seleccionada: Black

Se utilizará **Black** para mantener automáticamente un formato consistente en todos los archivos Python.

### Instalación

```bash
python -m pip install black
```

### Formatear el proyecto

```bash
black .
```

### Verificar sin modificar archivos

```bash
black --check .
```

Configuración:

```toml
[tool.black]
line-length = 88
```

La separación de responsabilidades será:

| Herramienta | Responsabilidad |
|---|---|
| **Ruff** | Analizar calidad y detectar problemas |
| **Ruff `--fix`** | Corregir automáticamente determinados problemas |
| **Black** | Formatear el código |
| **Django check** | Comprobar configuración del proyecto |

### Referencia

- Black: https://black.readthedocs.io/

---

## 6. Validaciones propias de Django

Django proporciona su propio sistema de comprobación.

Durante el desarrollo se ejecutará:

```bash
python manage.py check
```

Antes de un despliegue se utilizará:

```bash
python manage.py check --deploy
```

Estas comprobaciones ayudan a detectar problemas de configuración y seguridad propios del framework.

### Referencia

- Django Deployment Checklist: https://docs.djangoproject.com/en/stable/howto/deployment/checklist/

---

## 7. Pruebas automáticas

Para las primeras versiones se podrá utilizar el framework de pruebas integrado con Django.

Ejecutar todas las pruebas:

```bash
python manage.py test
```

La estructura real de las pruebas es:

```text
accounts/tests/   test_forms.py · test_models.py · test_password_reset.py · test_views.py
albums/tests/     test_detail.py · test_edit.py · test_forms.py · test_languages.py · test_models.py
                  test_page_delete.py · test_pages.py · test_rename.py · test_views.py
config/tests/     test_design_system.py · test_route_access.py · test_template_hygiene.py
```

Al cierre del sprint hay 227 pruebas, todas en verde. Las que verifican un caso de prueba lo citan en su docstring. Por ejemplo, de `albums/tests/test_rename.py`:

```python
def test_a_single_character_title_is_accepted(self):
    """Un título de un solo carácter es válido.

    PaneLingo traduce manga y el traductor puede introducir el título
    original; hay obras japonesas tituladas con un único kanji.
    """
    self.sign_in()

    self.client.post(self.rename_url(self.album), data={"title": "凪"})

    self.album.refresh_from_db()
    self.assertEqual(self.album.title, "凪")
```

Estas pruebas automáticas complementan, pero **no sustituyen**, los casos de prueba funcionales HU–CA–CP diseñados para el Sprint 1.

---

## 8. Estrategia de ramas

### GitHub Flow

Se utilizará **GitHub Flow** como estrategia de control de versiones.

La rama:

```text
main
```

contendrá código estable.

Cada historia de usuario se desarrollará en una rama independiente.

Ejemplos:

```text
feature/HU-01-create-account
feature/HU-05-create-album
feature/HU-09-upload-pages
feature/HU-10-delete-page
```

Para bugs:

```text
fix/BUG-043-upload-queue-feedback
```

Para documentación:

```text
docs/sprint-1-evidence
```

Para configuración:

```text
chore/project-bootstrap
```

### Flujo

```text
main
  │
  └── feature/HU-05-create-album
                │
                ▼
          Pull Request
                │
          ┌─────┴─────┐
          ▼           ▼
     Quality CI   Code Review
          │           │
          └─────┬─────┘
                ▼
             Approval
                │
                ▼
              Merge
                │
                ▼
              main
```

### Justificación

GitHub Flow facilita una integración frecuente de cambios y utiliza Pull Requests como punto central para revisión y validación antes de modificar la rama principal.

También permite asociar claramente cada historia de usuario o bug con una rama y Pull Request específicos.

---

## 9. Integración continua

### 9.1 GitHub Actions

El pipeline de **Continuous Integration (CI)** utilizará Python y Django.

Cada Pull Request hacia `main` deberá realizar:

```text
Pull Request
      ↓
Instalar Python
      ↓
Instalar dependencias
      ↓
Ruff
      ↓
Black --check
      ↓
Django check
      ↓
Django tests
      ↓
Security audit
      ↓
Pipeline Green
      ↓
Code Review
      ↓
Approval
      ↓
Merge
```

### Workflow implementado

Archivo:

```text
.github/workflows/quality.yml
```

```yaml
name: Quality Gate

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  quality:
    name: Analisis estatico, pruebas y auditoria
    runs-on: ubuntu-latest

    env:
      # Valores de prueba: en CI no se toca ningun dato real y la base es una
      # SQLite efimera creada por el propio ejecutor. El secreto real vive en
      # las variables de entorno del despliegue, nunca en el repositorio.
      DJANGO_SECRET_KEY: clave-solo-para-integracion-continua-no-usar-en-produccion
      DJANGO_DEBUG: "False"
      DJANGO_ALLOWED_HOSTS: localhost,127.0.0.1

    steps:
      - name: Descargar el repositorio
        uses: actions/checkout@v4

      - name: Preparar Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: requirements-dev.txt

      - name: Instalar dependencias
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt

      - name: Ruff (analisis estatico)
        run: ruff check .

      - name: Black (verificacion de formato)
        run: black --check .

      - name: Django system checks
        run: python manage.py check

      - name: Pruebas automaticas
        run: python manage.py test

      # pip-audit es un paso obligatorio del Quality Gate y no debe eliminarse.
      # Si una dependencia reporta una vulnerabilidad sin version corregida,
      # se anade aqui --ignore-vuln <ID> con un comentario que justifique la
      # excepcion y enlace el aviso; nunca se suprime el paso completo.
      - name: Auditoria de dependencias
        run: pip-audit -r requirements.txt
```

El nombre del job, `Analisis estatico, pruebas y auditoria`, es el que el ruleset de `main` exige como check obligatorio. GitHub identifica los checks por el nombre del job, no por el del workflow.

---

## 10. Protección de `main`

La configuración recomendada es:

| Regla | Configuración |
|---|---|
| Pull Request obligatorio | Sí |
| Aprobaciones mínimas | 1 |
| Quality pipeline | Obligatorio |
| Resolver conversaciones | Obligatorio |
| Push directo | No |
| Force push | No |
| Eliminar `main` | No |

Esto permite impedir un merge hasta tener el pipeline en verde y una aprobación de revisión de pares.

### Referencia

- GitHub Protected Branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

---

## 11. Análisis de vulnerabilidades

### 11.1 pip-audit

Para Python se utilizará **pip-audit**.

Esta herramienta analiza las dependencias del proyecto en busca de vulnerabilidades conocidas.

### Instalación

```bash
python -m pip install pip-audit
```

### Ejecución

```bash
pip-audit
```

También puede auditar directamente un archivo:

```bash
pip-audit -r requirements.txt
```

Se ejecutará automáticamente dentro del pipeline de CI.

### Referencia

- pip-audit: https://github.com/pypa/pip-audit

---

### 11.2 Seguridad específica de Django

Además de analizar las dependencias:

```bash
python manage.py check --deploy
```

permitirá verificar configuraciones relacionadas con seguridad.

En producción deberán protegerse especialmente elementos como:

```text
SECRET_KEY
DATABASE credentials
API keys
OCR credentials
AI service credentials
```

Estos valores **no deberán almacenarse directamente en Git**.

Por ejemplo:

```python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

---

## 12. Archivo `.gitignore`

El archivo `.gitignore` debe ajustarse al ecosistema Python/Django:

```gitignore
# Python
__pycache__/
*.py[cod]

# Entornos virtuales
.venv/
venv/
env/

# Django
db.sqlite3
# Se ignora el CONTENIDO de media/, no el directorio: Git no desciende en un
# directorio excluido, asi que la negacion del marcador no funcionaria.
media/*
!media/.gitkeep

# Variables de entorno y secretos
.env
.env.*
!.env.example

# Cobertura y cachés de herramientas
.coverage
htmlcov/
.pytest_cache/
.ruff_cache/

# Editores
.vscode/
.idea/
```

Especialmente:

```text
.env
```

no debe subirse al repositorio si contiene secretos. En cambio, `.env.example`, sin secretos, sí se versiona como plantilla.

---

## 13. Dependencias del proyecto

El proyecto conservará sus dependencias de ejecución en:

```text
requirements.txt
```

Contenido actual:

```text
Django>=5.2,<6.0
Pillow>=12.3,<13.0
python-dotenv>=1.0,<2.0
```

Las herramientas de desarrollo pueden almacenarse por separado:

```text
requirements-dev.txt
```

Contenido actual:

```text
-r requirements.txt

ruff>=0.9,<1.0
black>=25.0,<26.0
pip-audit>=2.7,<3.0
```

Esto evita mezclar herramientas utilizadas exclusivamente durante desarrollo con las dependencias necesarias para ejecutar PaneLingo.

---

## 14. Estructura del proyecto Django

La estructura actual del repositorio es:

```text
PaneLingo/
├── .github/workflows/quality.yml   Integración continua (Quality Gate)
├── accounts/                       Autenticación y modelo de usuario
├── albums/                         Álbumes, idiomas y páginas
├── config/                         Configuración del proyecto Django
├── design/                         Mockup aprobado, tokens de diseño y capturas
├── docs/                           Evidencias, trazabilidad y actas de ceremonias
├── media/                          Imágenes cargadas (no versionadas)
├── scripts/quality_gate.sh         Ejecución del Quality Gate con evidencia
├── static/                         CSS y JavaScript
├── templates/                      Plantillas de Django
├── manage.py
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

Esto queda alineado con las historias actuales:

- `accounts` → HU-01 a HU-04.
- `albums` → HU-05 a HU-10.
- `media` → almacenamiento local de imágenes durante desarrollo.

En Sprints posteriores podrán incorporarse aplicaciones independientes para OCR y traducción.

---

## 15. Configuración conjunta en `pyproject.toml`

Una parte importante de las reglas de calidad puede centralizarse en un único archivo:

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "N", "B", "I", "C90"]

[tool.ruff.lint.per-file-ignores]
# Las migraciones las genera Django automáticamente; solo se ignora E501,
# por cadenas help_text heredadas de AbstractUser que Black no puede partir.
"**/migrations/*.py" = ["E501"]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.black]
line-length = 88
target-version = ["py312"]
```

---

## 16. Quality Gate de PaneLingo

El Quality Gate se ejecuta en local al cierre de cada etapa, en este orden fijo:

| Paso | Comando | Propósito |
|---|---|---|
| 1 | `ruff check . --fix` | Aplicar las correcciones seguras, incluido el orden de imports |
| 2 | `black .` | Dar el formato definitivo |
| 3 | `ruff check .` | Verificar que no quedan errores de análisis estático |
| 4 | `black --check .` | Verificar que el formato es estable |
| 5 | `python manage.py check` | Comprobaciones del sistema de Django |
| 6 | `python manage.py test` | Pruebas automáticas |
| 7 | `pip-audit -r requirements.txt` | Vulnerabilidades conocidas en las dependencias |

El orden importa: Ruff corrige primero, Black da el formato final, y los pasos 3 y 4 verifican que ninguna herramienta deshace el trabajo de la otra.

Un Pull Request solamente puede integrarse a `main` cuando:

| Verificación | Condición |
|---|---|
| **CI** | ✅ Job `Analisis estatico, pruebas y auditoria` en verde |
| **Code Review** | ✅ Mínimo 1 aprobación de un par |
| **Conversaciones** | ✅ Resueltas |
| **Push directo y force push** | ❌ Bloqueados por el ruleset |

---

## 17. Flujo completo de calidad

```text
Historia de Usuario / Bug
            ↓
       Crear rama
            ↓
        Desarrollar
            ↓
       Ruff + Black
            ↓
       Django check
            ↓
      Pruebas locales
            ↓
        Commit/Push
            ↓
       Pull Request
            ↓
      GitHub Actions
 ┌──────────┼──────────┐
 ↓          ↓          ↓
Ruff      Tests    pip-audit
 ↓          ↓          ↓
 └──────────┼──────────┘
            ↓
      Pipeline Green
            ↓
        Code Review
            ↓
         Approval
            ↓
           Merge
            ↓
           main
```

---

## 18. Evidencias que deben guardarse

Para demostrar que esta sección no es únicamente teórica, se deben adjuntar en la Wiki evidencias reales del repositorio:

| Evidencia | Qué demuestra |
|---|---|
| `pyproject.toml` | Configuración de calidad |
| Captura de `ruff check .` | Análisis estático funcionando |
| Captura de `black --check .` | Formateador configurado |
| Captura de `manage.py check` | Validación Django |
| Resultado de `manage.py test` | Pruebas automáticas |
| Pull Request real | Uso de GitHub Flow |
| GitHub Action verde | Integración continua |
| Pull Request aprobado | Revisión por pares |
| Configuración de `main` | Protección de rama |
| Resultado de `pip-audit` | Análisis de vulnerabilidades |

No se debe afirmar que una práctica está **implementada** hasta que exista evidencia real en el repositorio.

---

## 19. Resumen final

| Requisito | Decisión para PaneLingo |
|---|---|
| Lenguaje | **Python** |
| Framework | **Django** |
| Estándar | **PEP 8 + Django Coding Style** |
| Análisis estático | **Ruff** |
| Estándar de nombres automático | **Ruff `pep8-naming`** |
| Formateador | **Black** |
| Validación framework | **Django System Checks** |
| Pruebas | **Django Test Framework** |
| Branching | **GitHub Flow** |
| CI | **GitHub Actions** |
| Security audit | **pip-audit + Django `check --deploy`** |
| Configuración central | **pyproject.toml** |

Con esta configuración, PaneLingo mantiene una estrategia de calidad coherente con **Python + Django** y cubre los elementos obligatorios y adicionales planteados para el Sprint 1.

## 20. Evidencias de calidad del software

Repositorio: https://github.com/RestrepoJuanP/PaneLingo
Evidencias en texto: `docs/evidence/sprint-1/`

### Cobertura de las evidencias exigidas

| # | Evidencia requerida | Qué demuestra | Dónde está |
|---|---|---|---|
| 1 | `pyproject.toml` | Configuración de calidad centralizada | [Ver archivo](https://github.com/RestrepoJuanP/PaneLingo/blob/main/pyproject.toml) |
| 2 | Salida de `ruff check .` | Análisis estático funcionando | [Etapa 12](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-1/etapa-12/E12-quality-gate-03-ruff-check.txt) · también está en cada etapa |
| 3 | Salida de `black --check .` | Formateador configurado | [Etapa 12](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-1/etapa-12/E12-quality-gate-04-black-check.txt) · también está en cada etapa |
| 4 | Salida de `manage.py check` | Validación del framework | [Etapa 12](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-1/etapa-12/E12-quality-gate-05-django-check.txt) · también está en cada etapa |
| 5 | Salida de `manage.py test` | 227 pruebas automáticas | [Etapa 12](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-1/etapa-12/E12-quality-gate-06-django-test.txt) · también está en cada etapa |
| 6 | Pull Request real | GitHub Flow, 17 PR en el sprint | [Lista de PR](https://github.com/RestrepoJuanP/PaneLingo/pulls?q=is%3Apr+is%3Aclosed) |
| 7 | GitHub Action en verde | Integración continua | [Capturas de integración continua](https://github.com/RestrepoJuanP/PaneLingo/wiki/Integración-continua-y-PR-aprobados-por-pares) |
| 8 | Pull Request aprobado | Revisión por pares en los 17 PR | [Capturas de PR aprobados por pares](https://github.com/RestrepoJuanP/PaneLingo/wiki/Integración-continua-y-PR-aprobados-por-pares) |
| 9 | Configuración de `main` | Protección de rama | Capturas, ver abajo |
| 10 | Salida de `pip-audit` | Análisis de vulnerabilidades | [Etapa 12](https://github.com/RestrepoJuanP/PaneLingo/blob/main/docs/evidence/sprint-1/etapa-12/E12-quality-gate-07-pip-audit.txt) · también está en cada etapa |

### Protección de la rama `main`

<img alt="image" src="https://github.com/user-attachments/assets/27d56196-a2ca-47e8-b967-b654d72d8d31" />

<img alt="image" src="https://github.com/user-attachments/assets/22f5c577-c075-4865-8c34-a4a854755b58" />

<img alt="image" src="https://github.com/user-attachments/assets/9d591a62-22da-4f06-8435-6cd5514c1ce6" />


Reglas activas: Pull Request obligatorio, mínimo 1 aprobación, status check
`Analisis estatico, pruebas y auditoria` requerido, conversaciones resueltas,
push directo y force push bloqueados.

### Resultado del Quality Gate al cierre del sprint

Los siete pasos, en el orden fijado, se ejecutaron al cierre de cada una de las 14 etapas. **Todas terminaron en 7/7 verde.**

| Paso | Comando | Resultado en la etapa 12 |
|---|---|---|
| 1 | `ruff check . --fix` | All checks passed |
| 2 | `black .` | Sin cambios |
| 3 | `ruff check .` | All checks passed |
| 4 | `black --check .` | Sin cambios |
| 5 | `python manage.py check` | Sin incidencias |
| 6 | `python manage.py test` | 227 pruebas, OK |
| 7 | `pip-audit -r requirements.txt` | Sin vulnerabilidades conocidas |

La captura de evidencias está automatizada en `scripts/quality_gate.sh`, que ejecuta los siete pasos aunque alguno falle y registra el código de salida de cada uno, con cabecera de fecha, rama, commit y versión de herramienta.

### Comprobaciones adicionales de cierre

| Comando | Resultado |
|---|---|
| `python manage.py makemigrations --check --dry-run` | *No changes detected* — no hay migraciones pendientes |
| `python manage.py check --deploy` | 4 advertencias, todas de configuración de HTTPS. Ver [Deudas técnicas y pendientes](#deudas-técnicas-y-pendientes) |

### Incidencias resueltas durante el sprint

- **Pillow 11.3.0** acumulaba 25 vulnerabilidades conocidas. Se actualizó a 12.3.0 en lugar de ignorarlas.
- **`E501` en migraciones autogeneradas:** las cadenas `help_text` que hereda `AbstractUser` no se pueden partir. Se añadió un `per-file-ignores` limitado a una regla y una ruta, con el motivo comentado.

---

# Desarrollo MVP V1

**Objetivo del sprint:** habilitar el acceso del usuario, la creación y configuración de proyectos, y la gestión inicial de páginas, incluyendo su carga y eliminación.

**Resultado:** objetivo cumplido. Las diez historias comprometidas están cerradas en el [hito Sprint 1](https://github.com/RestrepoJuanP/PaneLingo/milestone/1?closed=1) y el código está en el [repositorio](https://github.com/RestrepoJuanP/PaneLingo).

## Cumplimiento funcional

| HU | Título | Entregado | PR |
|---|---|---|---|
| [HU-01](https://github.com/RestrepoJuanP/PaneLingo/issues/1) | Crear cuenta | Registro con nombre, correo, contraseña con confirmación y aceptación de términos. Validación completa y autenticación automática tras el alta. | [#34](https://github.com/RestrepoJuanP/PaneLingo/pull/34) |
| [HU-02](https://github.com/RestrepoJuanP/PaneLingo/issues/2) | Iniciar sesión | Autenticación por correo. Mensaje de error genérico e idéntico para credenciales inválidas, correo inexistente y cuenta inactiva. Casilla de sesión persistente funcional. | [#35](https://github.com/RestrepoJuanP/PaneLingo/pull/35) |
| [HU-03](https://github.com/RestrepoJuanP/PaneLingo/issues/3) | Cerrar sesión | Cierre por POST desde el bloque de perfil, en escritorio y en móvil. Auditoría completa de acceso a vistas privadas. | [#36](https://github.com/RestrepoJuanP/PaneLingo/pull/36) |
| [HU-04](https://github.com/RestrepoJuanP/PaneLingo/issues/4) | Recuperar contraseña | Flujo de cuatro pantallas sobre las vistas nativas de Django, con correo en texto plano y HTML. Enlace de un solo uso con caducidad de una hora. | [#37](https://github.com/RestrepoJuanP/PaneLingo/pull/37) |
| [HU-05](https://github.com/RestrepoJuanP/PaneLingo/issues/5) | Crear álbum | Modelo de dominio (`Language`, `Album`), biblioteca con rejilla de tarjetas, portada determinista y creación como modal con degradación a página. | [#38](https://github.com/RestrepoJuanP/PaneLingo/pull/38) |
| [HU-06](https://github.com/RestrepoJuanP/PaneLingo/issues/6) | Título del álbum | Validación reforzada y renombrado rápido desde la biblioteca. | [#39](https://github.com/RestrepoJuanP/PaneLingo/pull/39) |
| [HU-07](https://github.com/RestrepoJuanP/PaneLingo/issues/7) | Idiomas del álbum | Selectores con apariencia de pill sobre grupos de radios nativos. Regla de origen distinto de destino. | [#40](https://github.com/RestrepoJuanP/PaneLingo/pull/40) |
| [HU-08](https://github.com/RestrepoJuanP/PaneLingo/issues/8) | Editar álbum | Pantalla de detalle completa y edición de la información. Cancelar sin escritura. | [#41](https://github.com/RestrepoJuanP/PaneLingo/pull/41) |
| [HU-09](https://github.com/RestrepoJuanP/PaneLingo/issues/9) | Cargar páginas | Modelo `ComicPage`, carga múltiple, validación real con Pillow, generación de miniaturas y cola de resultados por archivo. | [#42](https://github.com/RestrepoJuanP/PaneLingo/pull/42) y [#44](https://github.com/RestrepoJuanP/PaneLingo/pull/44) |
| [HU-10](https://github.com/RestrepoJuanP/PaneLingo/issues/10) | Eliminar páginas | Borrado con confirmación, limpieza de archivos en disco y cobertura del borrado en cascada. | [#45](https://github.com/RestrepoJuanP/PaneLingo/pull/45) y [#47](https://github.com/RestrepoJuanP/PaneLingo/pull/47) |

### Pantallas construidas

Autenticación (iniciar sesión, crear cuenta), recuperación de contraseña (solicitar, confirmación de envío, nueva contraseña, resultado), biblioteca de álbumes, crear álbum, detalle de álbum, editar álbum, renombrar álbum, cargar páginas, elegir álbum para cargar, eliminar página. Más `/design-system/`, que es una referencia de estilos solo para desarrollo.

## Gestión técnica del desarrollo

El Sprint 1 entrega el MVP de **autenticación y gestión de álbumes y páginas** de PaneLingo. Las diez historias de usuario están implementadas y sus veinte casos de prueba cubiertos por pruebas automáticas.

| Indicador | Valor |
|---|---|
| Historias de usuario entregadas | 10 de 10 |
| Casos de prueba cubiertos | 20 de 20, más 23 adicionales |
| Pruebas automáticas | 227, todas en verde |
| Quality Gate | 7 de 7 pasos en verde en las 14 etapas |
| Bugs registrados y cerrados | 2 |
| Módulos Python | 51 |
| Plantillas | 38 |

- **GitHub Flow:** una rama por historia de usuario (`feature/HU-XX-…`) y una por bug (`fix/BUG-XXX-…`). Ningún cambio entró a `main` sin pull request.
- **Revisión por pares:** los 17 pull requests del sprint tienen el pipeline en verde y la aprobación de un integrante distinto del autor. El ruleset de `main` lo exige (sección 20).
- **Commits:** formato Conventional Commits con el identificador de la historia o del bug, por ejemplo `feat(albums): HU-09 add page upload with image validation`.
- **Trabajo por etapas:** cada etapa terminó con el Quality Gate de 7 pasos en verde y su evidencia versionada en [`docs/evidence/sprint-1/`](https://github.com/RestrepoJuanP/PaneLingo/tree/main/docs/evidence/sprint-1). Las capturas están en el anexo [Evidencias de integración continua](Integración-continua-y-PR-aprobados-por-pares).
- **Backlog:** cada historia es un issue con sus criterios en formato Dado / cuando / entonces, sus casos de prueba, su talla y su responsable, en el tablero [PaneLingo Backlog](https://github.com/users/RestrepoJuanP/projects/3). La captura y la organización del tablero están en [Backlog y tablero](Backlog-y-tablero).

## Deudas técnicas y pendientes

Deudas registradas al cierre del sprint:

| ID | Deuda | Gravedad | Momento de resolverla |
|---|---|---|---|
| DT-01 | Sin pruebas de navegador para el JavaScript | Media | Cuando el equipo decida sobre el stack de pruebas de cliente |
| DT-02 | Los archivos de `media/` no tienen control de acceso | **Alta** | **Antes del primer despliegue** |
| DT-03 | Umbral de baja resolución sin calibrar | Baja | Cuando exista el OCR |
| DT-04 | `check --deploy`: cuatro advertencias de HTTPS | **Alta** | **Antes del primer despliegue** |
| DT-05 | Sin paginación en la biblioteca ni en la rejilla de páginas | Media | Cuando un álbum supere las ~100 páginas |
| DT-06 | Sin límite de archivos por lote de carga | Baja | Junto con DT-05 |

#### DT-02 y DT-04 merecen atención antes de cualquier despliegue

**DT-02 — Control de acceso a los archivos.** Verificado empíricamente: con `DEBUG=True`, una cuenta ajena y un visitante anónimo obtienen **200** al pedir la URL directa de una imagen privada. Las vistas HTML sí están protegidas —el detalle del álbum devuelve 404 a una cuenta ajena— pero el archivo se sirve sin comprobación.

El nombre en disco es un identificador aleatorio, así que la URL no es adivinable, pero **eso es ofuscación, no control de acceso**: quien obtenga la URL una vez la conserva.

Con `DEBUG=False` Django deja de servir esa ruta y responde 404, pero en un despliegue real el servidor web sirve `/media/` y el agujero reaparece salvo que se configure lo contrario.

**DT-04 — Configuración de HTTPS.** `check --deploy` reporta cuatro advertencias con `DEBUG=False`: `SECURE_HSTS_SECONDS`, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE` y `CSRF_COOKIE_SECURE`. Las cuatro son **aceptables en desarrollo** —activarlas rompería el servidor local, que no usa HTTPS— y **obligatorias antes de un despliegue real**. No se han silenciado.

Pendientes funcionales que pasan al Sprint 2:

- [HU-11](https://github.com/RestrepoJuanP/PaneLingo/issues/11) y [HU-21](https://github.com/RestrepoJuanP/PaneLingo/issues/21) quedaron adelantadas: la rejilla de páginas y la biblioteca de álbumes ya existen como apoyo de otras historias.
- CP-09.4 no tiene prueba automática (sección 7).
- Las solicitudes del Product Owner en la review: [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49) y [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50).

## Decisiones técnicas

Las decisiones de diseño del sprint, con su justificación, y las propuestas que quedaron abiertas para el Product Owner están en el anexo [Decisiones técnicas](Sprint-1-Desarrollo). En resumen:

- Modelo de usuario propio, identificado por el correo, desde la primera migración.
- Toda vista privada combina sesión obligatoria y prohibición de caché.
- Aislamiento por propietario en tres capas: formularios, vistas y consultas. Un recurso ajeno responde 404.
- El enlace de recuperación de contraseña caduca en una hora.
- La imagen se valida abriéndola con Pillow; el nombre en disco lo genera el servidor.
- Los archivos se borran con una señal, también al eliminar un álbum o una cuenta.
- Las páginas no se renumeran al borrar.

---

# Sustentación

## Sprint Review con el Product Owner

| Campo | Valor |
|---|---|
| Fecha | 9 de septiembre de 2026 |
| Modalidad | Videollamada con todo el equipo y el Product Owner |
| Duración | Aproximadamente 12 minutos |
| Grabación | Entregada en el formulario habilitado por el docente |
| Acta | [Acta de la Sprint Review](Acta-Review-Sprint-1) |

**Qué se presentó.** El problema que resuelve PaneLingo, las diez historias del sprint agrupadas por épica y una demostración en vivo: registro de una cuenta, creación y configuración de un álbum, renombrado, edición de idiomas y carga de varias páginas con el aviso de baja resolución.

**Observaciones del Product Owner.** Probó un título de álbum largo con caracteres de idiomas asiáticos y se mostró correctamente. No tuvo observaciones sobre lo implementado. Pidió dos funciones nuevas, porque tiene más de 200 trabajos, muchos con títulos parecidos, y hoy los localiza con la vista previa de Windows de la primera página.

**Compromisos.**

| # | Compromiso | Seguimiento |
|---|---|---|
| 1 | Permitir cambiar la imagen de portada de cada álbum | [HU-49](https://github.com/RestrepoJuanP/PaneLingo/issues/49) |
| 2 | Buscar los álbumes del usuario por título | [HU-50](https://github.com/RestrepoJuanP/PaneLingo/issues/50) |
| 3 | Presentar el alcance del siguiente sprint en la próxima review | Equipo |

Las deudas y los elementos que quedaron pendientes están en [Desarrollo MVP V1 › Deudas técnicas y pendientes](#deudas-técnicas-y-pendientes).

## Ceremonias del sprint

Durante el Sprint 1 no hubo dailies sincrónicas: el equipo se coordinó por su chat de WhatsApp. Tampoco hubo una retrospectiva como reunión; los acuerdos de mejora para el Sprint 2 surgieron en ese chat. Las actas de todas las ceremonias, desde la [validación del prototipo con el Product Owner](Acta-reunión-con-el-PO-Sprint-0) el 4 de agosto, están indexadas en el anexo [Ceremonias](Ceremonias) y en el repositorio, en [`docs/ceremonias/`](https://github.com/RestrepoJuanP/PaneLingo/tree/main/docs/ceremonias).

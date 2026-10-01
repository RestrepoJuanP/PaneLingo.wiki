> **Sprint 1 — índice de la entrega**
> [Caso de negocio](#caso-de-negocio) · [Casos de prueba](#casos-de-prueba) · [Calidad del software](#calidad-del-software) · [Evidencias de calidad](#evidencias-de-calidad-del-software) · [Acuerdos con el PO](#acuerdos-con-el-po-tras-la-review-del-sprint)
>
> Páginas relacionadas: [Desarrollo](Sprint-1-Desarrollo) · [Trazabilidad](Sprint-1-Trazabilidad) · [Ceremonias](Ceremonias) · [Integración continua y PR aprobados por pares](Integración-continua-y-PR-aprobados-por-pares) · [Backlog](https://github.com/RestrepoJuanP/PaneLingo/issues) · [Hito Sprint 1](https://github.com/RestrepoJuanP/PaneLingo/milestone/1?closed=1)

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

Cada historia tiene además sus criterios y casos de prueba en su issue del [backlog](https://github.com/RestrepoJuanP/PaneLingo/issues). Los casos de prueba adicionales, verificados con pruebas automáticas, están en [Sprint 1 — Trazabilidad](Sprint-1-Trazabilidad).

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

## 14. Estructura propuesta del proyecto Django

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

# Evidencias de Calidad del Software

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

<img width="2040" height="1544" alt="image" src="https://github.com/user-attachments/assets/27d56196-a2ca-47e8-b967-b654d72d8d31" />

<img width="1950" height="1546" alt="image" src="https://github.com/user-attachments/assets/22f5c577-c075-4865-8c34-a4a854755b58" />

<img width="1986" height="898" alt="image" src="https://github.com/user-attachments/assets/9d591a62-22da-4f06-8435-6cd5514c1ce6" />


Reglas activas: Pull Request obligatorio, mínimo 1 aprobación, status check
`Analisis estatico, pruebas y auditoria` requerido, conversaciones resueltas,
push directo y force push bloqueados.

---

## Acuerdos con el PO tras la review del sprint

La Sprint Review se hizo el **9 de septiembre de 2026** por videollamada, con todo el equipo y el Product Owner. La grabación se entregó en el formulario habilitado por el docente, y el acta está en [Ceremonias](Ceremonias).

El Product Owner dio por bueno el avance, sin observaciones sobre lo implementado. Probó un título de álbum largo con caracteres de idiomas asiáticos y se mostró correctamente. Pidió dos funciones nuevas, que ya están en el backlog:

1. [HU-49 — Cambiar la imagen de portada del álbum](https://github.com/RestrepoJuanP/PaneLingo/issues/49)
2. [HU-50 — Buscar álbumes por título](https://github.com/RestrepoJuanP/PaneLingo/issues/50)

Su motivo: tiene más de 200 trabajos, muchos con títulos parecidos o con caracteres complejos, y hoy los localiza con la vista previa de Windows de la primera página.
